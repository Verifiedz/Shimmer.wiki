# Onboarding and Setup

Everything a new contributor needs to go from nothing to a working build, a passing test
suite and a first pull request.

> **Naming note.** The product is **Shimmer**, but the code still uses the placeholder
> command `swe` (crates `swe-*`, env vars `SWE_*`, data in `~/.local/share/swe`). A rename is
> tracked in issue #15. Until it lands, every command on this page uses `swe`.

---

## 1. What Shimmer is

A **local-first command center for software engineers**. One terminal tool tracks your
LeetCode practice and job applications, launches your whole dev setup with one command, and
(soon) schedules reminders, all on your own machine. There's no account,no server and no
cloud: your data is plain files you can read, edit and sync with git.

**How it's built, in one picture:**

```
CLI ─┐
TUI ─┼─→ unix socket ─→ daemon ─→ plain files (the truth) ─→ SQLite index (disposable)
GUI ─┘
```

- One background **daemon** owns all data. Everything else is a thin client talking to it over
  a Unix socket. You never start it by hand: the first `swe` command starts it.
- Features are **modules** inside the daemon (`records`, `workspaces`, …). They never call each
  other; they react to **events**.
- Everything durable is a human-readable file. The SQLite index is rebuilt from the event log
  whenever it's missing or corrupt.

**Read next, in this order:**

1. `CLAUDE.md`: the source of truth for the whole design. If code and CLAUDE.md disagree,
   CLAUDE.md wins.
2. `docs/protocol.md`: the exact messages between clients and the daemon.
3. `docs/decisions/`: ADRs, one file per design decision, numbered.
4. Code, for a first read: `crates/core/src/module.rs`, `ctx.rs`, `testing.rs`.

---

## 2. Team and ownership

| Dev | Owns | Must not touch |
|---|---|---|
| **A** | `crates/daemon`, `crates/store`, `crates/mockd`, `crates/app` | `crates/tui` |
| **B** | `crates/modules/*`, `crates/cli` | `crates/tui` |
| **C** | `crates/tui` | everything else (may add mock fixtures by PR) |

- `crates/core` and `crates/proto` are the **shared contract**. Changingthem needs an ADR plus
  sign-off from Dev A and Dev B; protocol changes also need Dev C notified (CLAUDE.md §4).
- Dev B may add a module-registration line in `crates/app/src/main.rs` without Dev A's review.

---

## 3. Choosing where to develop

| Your machine | Recommended |
|---|---|
| **Linux** (x86_64 or ARM) | Develop natively. Skip to [§5](#5-install-the-toolchain). |
| **macOS** (Apple Silicon or Intel) | Either natively, or in a **Linux VM** (§4). The team's main setup is a Debian VM on a Mac. |
| **Windows** | Not supported yet (Unix sockets, workspace scripts). Usea Linux VM or WSL2. |

**Why a Linux VM on a Mac?** It matches the primary target (Linux / Hyprland), keeps
experiments and AI-agent sessions isolated from your Mac, and it's easy to snapshot and reset.
Native macOS works too; CI tests both.

---

## 4. Setting up a Linux VM on a Mac

This mirrors the setup the team uses: **Debian 13 (trixie), ARM64, in a QEMU-based VM** (UTM
on Apple Silicon), reached from the Mac over SSH.

### 4.1 Create the VM

1. Install **UTM** (free, https://mac.getutm.app), or another QEMU-basedVM app.
2. Download the **Debian 13 netinst ISO** for your Mac's architecture:
   **arm64** for Apple Silicon (M1–M4), **amd64** for Intel.
3. In UTM: **Create a New Virtual Machine → Virtualize → Linux**, selectthe ISO.
4. Resources:

   | Resource | Minimum | Recommended | Why |
   |---|---|---|---|
   | CPU cores | 4 | 8 | Rust compiles in parallel |
   | RAM | 4 GB | 8 GB | Linking and tests |
   | Disk | 40 GB | **64 GB** | Rust `target/` folders grow to 10 GB+; 30 GB fills up |
   | Network | **Shared network** | same | Lets the Mac reach the VM by IP |

5. Install Debian. During installation:
   - Create your user account (skip a root password so your user gets `sudo`).
   - At **Software selection**, tick **SSH server** and **standard system utilities**.
     A desktop environment is optional; SSH access is enough.

### 4.2 Connect from your Mac over SSH

In the VM (UTM window), find its IP address:

```sh
ip -4 addr show | grep inet
```

With UTM's shared network it's usually `192.168.64.x`. From the **Mac's** terminal:

```sh
ssh yourname@192.168.64.x
```

Add a shortcut on the **Mac**, in `~/.ssh/config`:

```
Host shimmer-vm
    HostName 192.168.64.x
    User yourname
```

Now `ssh shimmer-vm` works. Copy your Mac's key over once so you're never asked for a
password: `ssh-copy-id shimmer-vm`.

**Editor:** VS Code's **Remote - SSH** extension (or JetBrains Gateway) opens folders inside the
VM as if they were local.

### 4.3 Things to know about the VM

- **Screenshots and files on your Mac aren't visible inside the VM.** A path like
  `/Users/you/…` doesn't exist there. Copy files across with `scp`, or paste text instead,
  e.g. into a Claude Code session running in the VM.
  - Mac → VM: `scp ./file.png shimmer-vm:~/`
  - VM → Mac: `scp shimmer-vm:~/file.md .`
- **`/tmp` is small** (about 4 GB, held in memory). Never build large projects in `/tmp`.
- **Snapshot the VM** (UTM → the VM → snapshots) before big changes, so you can roll back.
- **Disk fills up quietly.** Check with `df -h /`. Reclaim space with `cargo clean` in the repo
  (rebuilds on the next build) and `docker system prune -a` if you use Docker.

---

## 5. Install the toolchain

Inside the VM (or on your Linux/Mac machine):

```sh
# Debian/Ubuntu: compilers and basics (SQLite is built from source and needs a C compiler)
sudo apt update
sudo apt install -y build-essential git curl python3 socat

# Rust, via rustup (the repo pins "stable" in rust-toolchain.toml)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"
```

On **macOS natively**: install the Xcode command line tools (`xcode-select --install`), then
rustup as above. `socat` is optional (`brew install socat`).

Check: `rustc --version` and `cargo --version` both print a version.

---

## 6. GitHub access

1. Ask Dev A (the repo owner) to add you as a **collaborator** on `Verifiedz/Shimmer`, and
   accept the invite (email, or `github.com/Verifiedz/Shimmer/invitations`).
2. Create an SSH key **in the VM**, not on the Mac, since the VM is where you'll push from:
   ```sh
   ssh-keygen -t ed25519 -C "you@example.com"   # press Enter through the prompts
   cat ~/.ssh/id_ed25519.pub
   ```
3. Paste the output into **GitHub → Settings → SSH and GPG keys → New SSH key**.
4. Tell git who you are:
   ```sh
   git config --global user.name  "Your Name"
   git config --global user.email "you@example.com"
   ```

---

## 7. Clone, build, test

```sh
mkdir -p ~/Developer && cd ~/Developer
git clone git@github.com:Verifiedz/Shimmer.git
cd Shimmer
cargo build
cargo test --workspace
```

The first build takes several minutes; later ones are incremental. All tests should pass.

**The four checks CI runs.** Run them before every push:

```sh
python3 .dev/check-deps.py                                   # dependency rules (CLAUDE.md §3)
cargo fmt --all -- --check                                   # formatting
cargo clippy --workspace --all-targets -- -D warnings        # lints, warnings are errors
cargo test --workspace                                       # every test
```

(`cargo fmt --all` without `--check` fixes formatting for you.)

---

## 8. Make the `swe` command work anywhere

`cargo build` leaves the program at `target/debug/swe`, which isn't on your PATH. Install a
tiny launcher that always runs your **latest** code, rebuilding first ifanything changed:

```sh
cat > ~/.cargo/bin/swe <<'EOF'
#!/bin/sh
# Dev launcher: rebuilds swe from the Shimmer checkout if the code changed, then runs it.
exec cargo run -q --manifest-path "$HOME/Developer/Shimmer/Cargo.toml" -p swe -- "$@"
EOF
chmod +x ~/.cargo/bin/swe
```

(Adjust the path if your checkout isn't at `~/Developer/Shimmer`.) Open a new terminal and try:

```sh
swe ping                     # starts the daemon if needed → "pong (daemon up 0s)"
swe manifest                 # registered modules, their ops and lanes
swe --help
```

> **The daemon keeps running the code it started with.** After changing daemon or module
> code, run `swe shutdown`; the next command starts a fresh daemon. CLI-only changes apply
> immediately.

---

## 9. Using it

**Tracking records** (LeetCode is built in):

```sh
swe records add leetcode two-sum --title "Two Sum" --difficulty easy
swe records list leetcode --status todo
swe records complete leetcode/two-sum
swe records get leetcode/two-sum
swe records collections          # every tracker and its fields
```

**A new tracker needs no code.** Drop a TOML file into
`~/.local/share/swe/data/records/collections/`. Copy the built-in `leetcode.toml` there as a
starting point; its fields become command options (`--company`, `--stage`, …) automatically.

**Send any op by name**, e.g. for a module that has no CLI command yet:

```sh
swe call records.list '{"collection":"leetcode"}'
```

**Run the daemon in the foreground** to watch its logs: `swe daemon` in one terminal, other
commands in a second one. Logs are also written to `~/.local/share/swe/logs/daemon.log`.

**The mock daemon** (canned responses, for client work without a real daemon):

```sh
swe mockd --fixtures crates/mockd/fixtures --socket /tmp/mock.sock
swe manifest --socket /tmp/mock.sock        # any command, pointed at the mock
```

### Where your data lives

| Path (Linux; macOS uses `~/Library/Application Support/swe`) | What |
|---|---|
| `~/.local/share/swe/config.toml` | Settings: lane overrides, `[general] local_timezone` |
| `~/.local/share/swe/data/<module>/` | Each module's files, e.g. `data/records/items/leetcode/two-sum.toml` |
| `~/.local/share/swe/events/*.jsonl` | Append-only event log, one eventper line |
| `~/.local/share/swe/index.sqlite` | Derived index; safe to delete, it's rebuilt |
| `~/.local/share/swe/logs/` | Daemon log |

Set `SWE_HOME=/some/folder` to use a different data folder, e.g. a throwaway one while testing.

---

## 10. How we work

### Branches and pull requests
- **`master` is protected:** changes arrive only through PRs, which need**2 approvals**.
- **For a larger feature:** create a long-lived branch off `master` (e.g. `workspaces`), push
  it, and open a **draft PR** into `master`. Build each piece on a smallchild branch
  (`workspaces-module`, `workspaces-cli`) with its own PR **into the feature branch**. When the
  feature is done, mark the draft *Ready for review*.
- **Keep up with `master`** while you work: `git pull origin master` on your feature branch now
  and then, to avoid a pile of conflicts at the end.
- **Before pushing:** run the four checks from §7.
- Put `Fixes #NN` in a PR description to close that issue automatically on merge.

### Issues, labels, milestones
- **Every piece of work is an issue**, assigned to one person.
- **Labels:** `bug`, `enhancement`, `documentation`, `good first issue`,`help wanted`.
- **Milestones** follow CLAUDE.md §14 (M3 Workspaces, M4 Index + heatmap, …), plus
  *Housekeeping* for fixes that don't belong to a feature.

### Design decisions (ADRs)
When a design question isn't answered by CLAUDE.md, write an ADR insteadof deciding
silently in code (CLAUDE.md §12 rule 14):

1. Copy an existing file in `docs/decisions/` and take the next number.
2. Sections: **Context**, **Decision**, **Consequences** or **Not done here**, and a
   **Status** line (`proposed` → `accepted`) naming whose sign-off is needed.
3. Open it in a PR; the review is the discussion.

### Working with AI coding agents
The team uses Claude Code. It reads `CLAUDE.md` automatically, and §12 lists the agent rules:
never edit `core`/`proto` unless told to, never make one module call another, and **commit
before ending a session**. Review an agent's changes like any other PR, and don't commit code
you can't explain.

---

## 11. Troubleshooting

| Problem | Fix |
|---|---|
| `swe: command not found` | Install the launcher (§8), or run `./target/debug/swe` from the repo. |
| A command runs old behaviour | `swe shutdown`; the next command startsa daemon with the new code. |
| `Permission denied (publickey)` on push | SSH key not added to GitHub (§6), or you're not a collaborator yet. |
| `the daemon exited during startup` | Run `swe daemon` in the foreground and read the error, or check `logs/daemon.log`. |
| Dates stamped a day off | Check `[general] local_timezone` in `config.toml` (auto-detected on first start). |
| Build fails with "No space left on device" | `df -h /` and `df -h /tmp`; `cargo clean`; never build under `/tmp` in the VM. |
| `linker 'cc' not found` | Install the C toolchain: `sudo apt install build-essential`. |
| Want a clean slate | `swe shutdown`, then move `~/.local/share/swe` aside; the next command starts fresh. |
| Index errors in the log | The index rebuilds itself from the event logat startup; `swe shutdown` and run any command. |

---

## 12. Glossary

| Term | Meaning |
|---|---|
| **Daemon** | The one background process that owns all data. |
| **Client** | Anything that talks to the daemon: the CLI, the TUI. |
| **Module** | A feature inside the daemon (`records`, `workspaces`, …).|
| **Op** | A named request a module answers, e.g. `records.add`. |
| **Event** | A past-tense announcement, e.g. `records.item.completed`. Modules react to these. |
| **Lane** | A queue inside the task queue with its own concurrency limit. |
| **Collection** | A tracker definition (TOML): its fields and their types. |
| **Workspace** | A saved dev setup launched by numbered step scripts. |
| **ADR** | Architecture Decision Record, in `docs/decisions/`. |
| **`Ctx`** | The toolbox a module gets: store, events, queue, clock, launcher. |