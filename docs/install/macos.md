# Install on macOS

Two programs, each a single file. You don't need admin rights, Homebrew or
Xcode.

- **`catc`** goes on the Mac you drive stages from (the operator).
- **`catstage`** goes on a Mac that is a screen (the stage).

Builds exist for **Apple Silicon** (M1 and later) only. Run `uname -m`: it
must print `arm64`. Intel Macs have no build yet.

## Operator: install catc

Open **Terminal**, paste this block, press Return:

```sh
(
  [ "$(uname -m)" = arm64 ] || { echo "Sorry: catcast has Apple Silicon builds only."; exit 1; }
  u=https://github.com/baloise/catcast/releases/latest/download/catc-macos-arm64
  cd "$(mktemp -d)" &&
  curl -fsSL -O "$u" -O "$u.sha256" &&
  shasum -a 256 -c catc-macos-arm64.sha256 &&
  mkdir -p ~/.local/bin &&
  install -m 755 catc-macos-arm64 ~/.local/bin/catc
) &&
{ grep -qs '.local/bin' ~/.zshrc || echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc; } &&
export PATH="$HOME/.local/bin:$PATH" &&
catc --version
```

It downloads the latest release from GitHub, checks the SHA-256, installs
`~/.local/bin/catc` and adds `~/.local/bin` to your `PATH` in `~/.zshrc`.
If the check fails, nothing is installed. It ends by printing
`catc <version>`.

Then connect to your broker and add your stages:

```sh
catc init --socks wss://catsocks.<your-acct>.workers.dev/r/<your-room>
catc stage add kitchen
catc status
catc completion install zsh     # TAB completion for commands and stage names
```

`catc init` writes `~/Library/Application Support/catc/catc.toml`. If you
don't have a broker yet, see step 1 of the
[Quick start](../../README.md#quick-start).

## Stage: install catstage on a Mac screen

On the Mac that shows the pages, paste the same block for `catstage`:

```sh
(
  [ "$(uname -m)" = arm64 ] || { echo "Sorry: catcast has Apple Silicon builds only."; exit 1; }
  u=https://github.com/baloise/catcast/releases/latest/download/catstage-macos-arm64
  cd "$(mktemp -d)" &&
  curl -fsSL -O "$u" -O "$u.sha256" &&
  shasum -a 256 -c catstage-macos-arm64.sha256 &&
  mkdir -p ~/.local/bin &&
  install -m 755 catstage-macos-arm64 ~/.local/bin/catstage
) &&
{ grep -qs '.local/bin' ~/.zshrc || echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc; } &&
export PATH="$HOME/.local/bin:$PATH" &&
catstage --version
```

Then make it start at login and start it now:

```sh
catstage --install-autostart --start --socks wss://catsocks.<your-acct>.workers.dev/r/<your-room> --name lobby
```

- `--install-autostart` writes a LaunchAgent,
  `~/Library/LaunchAgents/dev.catcast.app.catstage.plist`, so macOS starts the
  stage at every login. `--start` also starts it now, in this Terminal
  window. Leave the window open until the next login.
- `--name` is what you pass to `catc stage add` on the operator Mac.
  Without it, the stage uses the Mac's hostname.
- `--screen 2` picks the second display (1-based). An unknown number falls
  back to the main display.
- `--socks` is remembered in `~/Library/Application Support/catcast/`, so a
  later plain `catstage` connects to the same broker.

The stage opens fullscreen on its `catcast://about` page, which shows its
name and connection state. **F1** brings that page back from anywhere.

**Make the Mac a kiosk.** catstage does not keep the display awake. In
System Settings:

- **Lock Screen**: set "Start Screen Saver when inactive" and "Turn display
  off when inactive" to *Never*.
- **Users & Groups**: turn on automatic login for the stage's user, so the
  stage comes back after a power cut.

**Mirrors.** A Mac stage can show a mirror (`--mirror`) but cannot be the
relay that sends one: screen capture is not implemented on macOS yet. See
[mirror.md](../mirror.md).

## Updating

Nothing updates by itself. From the operator Mac:

```sh
catc version          # is there a newer release?
catc self-update      # update catc in place
catc stage update     # update every stage, Mac or not
```

Both check the SHA-256 and the release signature before swapping the
binary. Updating in place works because `~/.local/bin` belongs to you.
Pasting the install block again also updates.

## Uninstall

```sh
rm -f ~/Library/LaunchAgents/dev.catcast.app.catstage.plist     # stage only
rm -f ~/.local/bin/catc ~/.local/bin/catstage
rm -rf ~/Library/Application\ Support/catc ~/Library/Application\ Support/catcast
```

From the operator, `catc autostart uninstall --name lobby` removes the
LaunchAgent from a running stage. The `PATH` line in `~/.zshrc` is
harmless, but you can delete it.

## Troubleshooting

- **"catc" cannot be opened because the developer cannot be verified.**
  The file was downloaded with a browser, which flags it for Gatekeeper.
  Files fetched by `curl`, as above, are not flagged. Clear the flag with
  `xattr -d com.apple.quarantine ~/.local/bin/catc`.
- **`command not found: catc`.** Open a new Terminal window, or run
  `export PATH="$HOME/.local/bin:$PATH"`. If you use bash rather than zsh,
  add that line to `~/.bash_profile`.
- **`curl: (6) Could not resolve host` or a TLS error behind a corporate
  proxy.** Set `export HTTPS_PROXY=http://proxy:port` first. catc honours
  the same variable for its release checks.
- **`shasum: WARNING: 1 computed checksum did NOT match`.** The download was
  altered on the way, often by a proxy. Nothing was installed; try again
  from another network.
