---
name: remote-control-cli
description: >-
  Fork Peteroooooooo/remote-control, install the remote-control CLI, and control
  authorized computers with that CLI. Use when the user asks to fork
  remote-control, install remote-control, or run commands, copy files, or inspect
  a screen with remote-control. Do not use rcli or EigentLab/remote-cli.
---

# Fork remote-control, then control with the CLI

This skill is the workflow: fork [Peteroooooooo/remote-control](https://github.com/Peteroooooooo/remote-control), install the `remote-control` CLI, then control computers the user already authorized.

The product is **Remote Control**. The binary is `remote-control`. It is not `rcli`, and it is not [EigentLab/remote-cli](https://github.com/EigentLab/remote-cli).

`remote-control <command> --help` is the source of truth for flags. Read [reference/cli.md](reference/cli.md) before the first `exec`, `cp`, `shot`, or `ui` call.

## Rules

1. Control only devices the user named or that already appear in `remote-control devices`. Do not scan the LAN, print a connection code, or enroll a new device unless the user asked.
2. Ask first before deleting data, rebooting, changing network or proxy settings, or passing `--admin`.
3. Keep device keys, connection codes (`rc1…` / `rcb1…`), and passwords out of files, commits, logs, and replies.
4. Prefer `exec` for one-shot commands. `shell` and `view` are interactive and need a human at the keyboard.
5. Parse with `--json` when you read a value (`devices`, `exec`, `windows`, `shot` metadata). After `shot`, inspect the saved image; do not rely on `--json` image bytes.
6. On macOS, start the host through the `.app` with `open`. A process started over SSH does not get Screen Recording.

## 1. Fork and clone

Upstream: `https://github.com/Peteroooooooo/remote-control`

```bash
gh repo view Peteroooooooo/remote-control --json nameWithOwner,defaultBranchRef
gh api user --jq .login
```

If the signed-in account already has a fork, reuse it. Otherwise:

```bash
gh repo fork Peteroooooooo/remote-control --clone=false
```

Then clone the fork, not a random `remote-control` repo:

```bash
gh repo clone <owner>/remote-control
git -C remote-control remote add upstream https://github.com/Peteroooooooo/remote-control.git
git -C remote-control remote -v
```

Confirm `origin` is the fork and `upstream` (or the parent) is `Peteroooooooo/remote-control`.

If `gh repo fork` returns `403 Resource not accessible by integration`, stop. Ask the user to fork in the GitHub UI, then clone `https://github.com/<their-login>/remote-control`. Do not substitute EigentLab/remote-cli, and do not publish an Origin draft unless the user asked for that fallback.

Details: [reference/fork-install.md](reference/fork-install.md).

## 2. Install the CLI

Skip install when `remote-control -V` already works.

On macOS, download the latest release zip named in `latest-macos.json`, check SHA-256, unpack `Remote Control.app`, and put the binary on `PATH`:

```bash
export PATH="$HOME/.local/bin:$PATH"
remote-control -V
remote-control id
```

The macOS app binary lives at:

`$HOME/Applications/Remote Control.app/Contents/MacOS/remote-control`

or `/Applications/Remote Control.app/Contents/MacOS/remote-control`.

Bare `remote-control` fails until `$HOME/.local/bin` is on `PATH`.

## 3. Bring this machine online

CLI commands reuse a running lobby or host. On macOS the host must be the app bundle:

```bash
APP="$HOME/Applications/Remote Control.app"
[ -d "$APP" ] || APP="/Applications/Remote Control.app"
if ! pgrep -f "Remote Control.app/Contents/MacOS/remote-control" >/dev/null; then
  open -n "$APP" --stdout /tmp/remote-control-host.out --stderr /tmp/remote-control-host.err --args host
fi
remote-control id
remote-control devices --json
```

`devices --json` returning `[]` means no device is in the list yet. Report that and wait for the user. Do not invent a device.

macOS hosts need Screen Recording and Accessibility. If the host log says those are missing, tell the user; do not try to grant TCC from the agent.

## 4. Control with the CLI

Discover first:

```bash
remote-control devices --json
```

Pass the device name or id as `<device>`.

**Run a command**

```bash
remote-control exec <device> 'uname -a'
remote-control exec <device> --timeout 60 --max-output 32768 --json 'git status'
remote-control exec <device> --stdin << 'EOF'
ls -la
EOF
```

**Copy files**

```bash
remote-control cp ./report.pdf <device>:Desktop
remote-control cp --exclude .git --exclude target --exclude node_modules ./proj <device>:proj
```

**Inspect or drive the GUI** (Windows / macOS hosts; macOS `shot` needs 14+)

```bash
remote-control windows <device> --json
remote-control ui tree <device> --hwnd <HWND> --json
remote-control shot <device> ./shot.jpg
```

Use `windows` then `ui tree` before clicking. Use `shot` when the tree has no labels, or to confirm the result.

## Done when

- The fork exists and the clone's remotes point at `Peteroooooooo/remote-control`.
- `remote-control -V` and `remote-control id` succeed.
- `remote-control devices --json` lists the target, or you reported that the list is empty.
- The requested CLI action ran on that device, and you reported the actual output.
