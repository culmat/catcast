# Install on Linux

Two programs, each a single file. You don't need root for either.

- **`catc`** goes on the machine you drive stages from (the operator).
- **`catstage`** goes on a machine that is a screen (the stage).

Builds exist for **x86-64** only (`uname -m` prints `x86_64`).

## Operator: install catc

Paste into a terminal:

```sh
(
  [ "$(uname -m)" = x86_64 ] || { echo "Sorry: catcast has x86-64 Linux builds only."; exit 1; }
  u=https://github.com/baloise/catcast/releases/latest/download/catc-linux-x64
  cd "$(mktemp -d)" &&
  curl -fsSL -O "$u" -O "$u.sha256" &&
  sha256sum -c catc-linux-x64.sha256 &&
  mkdir -p ~/.local/bin &&
  install -m 755 catc-linux-x64 ~/.local/bin/catc
) &&
{ grep -qs '.local/bin' ~/.bashrc || echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc; } &&
export PATH="$HOME/.local/bin:$PATH" &&
catc --version
```

It downloads the latest release, checks the SHA-256, installs
`~/.local/bin/catc` and adds `~/.local/bin` to your `PATH` in `~/.bashrc`.
If the check fails, nothing is installed. On zsh, change `~/.bashrc` to
`~/.zshrc`.

Then:

```sh
catc init --socks wss://catsocks.<your-acct>.workers.dev/r/<your-room>
catc stage add kitchen
catc status
catc completion install     # TAB completion for the shell you are in
```

`catc init` writes `~/.config/catc/catc.toml`.

## Stage: install catstage

catstage needs WebKitGTK 4.1. Most desktop installs already have it. If
`catstage --version` complains about a missing `.so`, install the package
(Debian / Ubuntu 22.04+):

```sh
sudo apt install libwebkit2gtk-4.1-0
```

On Fedora it is `webkit2gtk4.1` and on Arch `webkit2gtk-4.1`. Then paste the
install block for `catstage`:

```sh
(
  [ "$(uname -m)" = x86_64 ] || { echo "Sorry: catcast has x86-64 Linux builds only."; exit 1; }
  u=https://github.com/baloise/catcast/releases/latest/download/catstage-linux-x64
  cd "$(mktemp -d)" &&
  curl -fsSL -O "$u" -O "$u.sha256" &&
  sha256sum -c catstage-linux-x64.sha256 &&
  mkdir -p ~/.local/bin &&
  install -m 755 catstage-linux-x64 ~/.local/bin/catstage
) &&
{ grep -qs '.local/bin' ~/.bashrc || echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc; } &&
export PATH="$HOME/.local/bin:$PATH" &&
catstage --version
```

Make it start at login and start it now:

```sh
catstage --install-autostart --start --socks wss://catsocks.<your-acct>.workers.dev/r/<your-room> --name lobby
```

`--install-autostart` writes `~/.config/autostart/catstage.desktop`, which
GNOME, KDE, XFCE, LXQt and most other desktops run at login. `--name`,
`--screen` and the remembered `--socks` work as on the other platforms (see
[macOS](macos.md#stage-install-catstage-on-a-mac-screen)). The stage's own
files are in `~/.config/catcast/`.

## Updating

```sh
catc version          # is there a newer release?
catc self-update      # update catc in place
catc stage update     # update every stage
```

## Uninstall

```sh
rm -f ~/.config/autostart/catstage.desktop     # stage only
rm -f ~/.local/bin/catc ~/.local/bin/catstage
rm -rf ~/.config/catc ~/.config/catcast
```

## Building from source

See [CONTRIBUTING.md](../../CONTRIBUTING.md#local-development).
