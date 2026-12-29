# remote-control CLI

Run `remote-control <command> --help` before using a flag for the first time.

## Local checks

| Command | Purpose |
| --- | --- |
| `remote-control -V` | Installed version |
| `remote-control id` | This device's id |
| `remote-control devices --json` | Saved device list (`[]` if empty) |
| `remote-control doctor` | Hole punching, IPv6, proxy/TUN, firewall, relay |
| `remote-control host` | Stay online without the lobby window |
| `remote-control code` | One-time `rc1…` code; only when the user asked to pair |

`devices --json` works on Windows and macOS. On Linux, `devices` prints tab-separated id, status, and name.

## exec

```bash
remote-control exec <device> 'git status'
remote-control exec <device> --cwd '/tmp' --shell sh 'uname -a'
remote-control exec <device> --timeout 60 --max-output 32768 --json 'cargo test'
remote-control exec <device> --detach 'cargo build --release'
remote-control exec <device> --stdin << 'EOF'
ls -la
EOF
```

- Multiline commands, `$`, quotes, or long scripts: use `--stdin` with `<< 'EOF'` or `--file`.
- Default timeout 120s. Exit `124` means timeout. Exit `255` means local or connection error. Otherwise the exit code is the remote command's.
- `--detach` returns `pid=` and `log=` and leaves the process running.
- `--admin` is Windows service mode only. Ask first.

## cp

Remote side is `device:path`. Relative remote paths start at the remote home directory.

```bash
remote-control cp ./report.pdf <device>:Desktop
remote-control cp <device>:logs ./logs
remote-control cp --exclude .git --exclude target --exclude node_modules ./proj <device>:proj
```

## GUI

```bash
remote-control windows <device> [--filter NAME] [--wait 5] [--json]
remote-control ui tree <device> --hwnd <HWND> [--json]
remote-control ui invoke <device> --hwnd <HWND> --name 'Save'
remote-control ui set-value <device> --hwnd <HWND> --auto-id 'txtPath' 'D:\out.txt'
remote-control shot <device> [out.jpg] [--hwnd <HWND> | --monitor 0 | --region x,y,w,h]
remote-control ui click <device> <x> <y> [--hwnd <HWND>]
remote-control ui type <device> 'hello' [--hwnd <HWND>] [--enter]
remote-control ui key <device> 'ctrl+s' [--hwnd <HWND>]
remote-control ui scroll <device> <x> <y> -360
remote-control ui focus <device> --hwnd <HWND>
```

Order: `windows` → `ui tree` → invoke/set-value/click. Screenshot only when the tree is not enough, or to verify.

macOS hosts need Screen Recording for `shot` and Accessibility for `ui`. `ui click --bg` is Windows-only. Headless Linux hosts support `exec`, `cp`, and `shell` only.
