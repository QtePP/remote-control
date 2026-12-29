# Fork and install

## Identify the repo

| | Use | Do not use |
| --- | --- | --- |
| GitHub | `Peteroooooooo/remote-control` | `EigentLab/remote-cli` |
| CLI | `remote-control` | `rcli` |
| Release | GitHub Releases / `latest-macos.json` | remote-cli installers |

A clone whose `origin` is not a fork of `Peteroooooooo/remote-control` is the wrong tree. Check with:

```bash
gh api repos/<owner>/remote-control --jq '{fork:.fork,parent:.parent.full_name,full_name:.full_name}'
```

## Fork

```bash
login=$(gh api user --jq .login)
if gh api "repos/${login}/remote-control" --jq .fork >/dev/null 2>&1; then
  echo "fork already exists: ${login}/remote-control"
else
  gh repo fork Peteroooooooo/remote-control --clone=false
fi
gh repo clone "${login}/remote-control"
```

`gh repo fork` from a GitHub App token can fail with `403 Resource not accessible by integration`. That is a permission limit, not a missing repo. Ask the user to create the fork, then clone it.

Keep `upstream` on the original repo so later fetches stay tied to `Peteroooooooo/remote-control`.

## macOS install from the release zip

Read the current version, URL, and SHA-256 from:

`https://github.com/Peteroooooooo/remote-control/releases/latest/download/latest-macos.json`

Pick `arm64` or `x86_64` from `uname -m`. Download the zip, verify `shasum -a 256`, then:

```bash
mkdir -p "$HOME/Applications" "$HOME/.local/bin"
# unzip into a temp dir, then:
rm -rf "$HOME/Applications/Remote Control.app"
mv "Remote Control.app" "$HOME/Applications/Remote Control.app"
ln -sfn "$HOME/Applications/Remote Control.app/Contents/MacOS/remote-control" "$HOME/.local/bin/remote-control"
export PATH="$HOME/.local/bin:$PATH"
remote-control -V
```

Being controlled on macOS requires the `.app`. A bare `cargo build` binary can act as a controller; it cannot host with Screen Recording.

Start the host with `open -n`, never by executing the inner Mach-O over SSH:

```bash
open -n "$HOME/Applications/Remote Control.app" \
  --stdout /tmp/remote-control-host.out \
  --stderr /tmp/remote-control-host.err \
  --args host
```

If `remote-control code` fails, the lobby or host is not running. Start the app, then retry.

## Other platforms

- Windows: `remote-control.exe` from the latest release.
- Linux desktop or headless: the matching `.deb` or `remote-control-headless_*` tarball.

Match the installed version on every machine that will connect. Mixed major versions may fail to connect.
