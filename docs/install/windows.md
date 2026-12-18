# Install on Windows

Two programs, each a single `.exe`. You don't need admin rights for either.

- **`catc.exe`** goes on the machine you drive stages from (the operator).
- **`catstage.exe`** goes on a machine that is a screen (the stage). It uses
  the WebView2 runtime, which Windows 10 and 11 already include.

Builds exist for **x64** only.

## Operator: install catc

Open **PowerShell** (not as administrator), paste this block, press Enter:

```powershell
& {
  $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue'
  $d = "$env:LOCALAPPDATA\Programs\catcast"; $f = 'catc-windows-x64.exe'
  $u = "https://github.com/baloise/catcast/releases/latest/download/$f"
  Invoke-WebRequest $u -OutFile "$env:TEMP\$f" -UseBasicParsing
  Invoke-WebRequest "$u.sha256" -OutFile "$env:TEMP\$f.sha256" -UseBasicParsing
  $want = ((Get-Content "$env:TEMP\$f.sha256" -Raw).Trim() -split '\s+')[0]
  if ((Get-FileHash "$env:TEMP\$f" -Algorithm SHA256).Hash -ne $want) { throw 'SHA-256 mismatch: nothing installed.' }
  New-Item -ItemType Directory -Force $d | Out-Null
  Move-Item -Force "$env:TEMP\$f" "$d\catc.exe"
  $p = [Environment]::GetEnvironmentVariable('Path', 'User')
  if (";$p;" -notlike "*;$d;*") { [Environment]::SetEnvironmentVariable('Path', "$p;$d", 'User') }
  if (";$env:Path;" -notlike "*;$d;*") { $env:Path += ";$d" }
  catc --version
}
```

It downloads the latest release, checks the SHA-256, installs
`%LOCALAPPDATA%\Programs\catcast\catc.exe` and adds that folder to your
user `PATH`. If the check fails, nothing is installed.

Then:

```powershell
catc init --socks wss://catsocks.<your-acct>.workers.dev/r/<your-room>
catc stage add kitchen
catc status
catc completion install     # TAB completion, added to $PROFILE
```

`catc init` prints where it wrote `catc.toml`.

## Stage: install catstage

The same block with `catc` replaced by `catstage`:

```powershell
& {
  $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue'
  $d = "$env:LOCALAPPDATA\Programs\catcast"; $f = 'catstage-windows-x64.exe'
  $u = "https://github.com/baloise/catcast/releases/latest/download/$f"
  Invoke-WebRequest $u -OutFile "$env:TEMP\$f" -UseBasicParsing
  Invoke-WebRequest "$u.sha256" -OutFile "$env:TEMP\$f.sha256" -UseBasicParsing
  $want = ((Get-Content "$env:TEMP\$f.sha256" -Raw).Trim() -split '\s+')[0]
  if ((Get-FileHash "$env:TEMP\$f" -Algorithm SHA256).Hash -ne $want) { throw 'SHA-256 mismatch: nothing installed.' }
  New-Item -ItemType Directory -Force $d | Out-Null
  Move-Item -Force "$env:TEMP\$f" "$d\catstage.exe"
  $p = [Environment]::GetEnvironmentVariable('Path', 'User')
  if (";$p;" -notlike "*;$d;*") { [Environment]::SetEnvironmentVariable('Path', "$p;$d", 'User') }
  if (";$env:Path;" -notlike "*;$d;*") { $env:Path += ";$d" }
  catstage --version
}
```

You don't have to use the block. `catstage.exe` runs from any folder you
can write to, so dropping the EXE from the
[release page](https://github.com/baloise/catcast/releases/latest) works
too. Then make it start at login and start it now:

```powershell
catstage --install-autostart --start --socks wss://catsocks.<your-acct>.workers.dev/r/<your-room> --name kitchen --screen 2
```

- `--install-autostart` puts `catstage.lnk` in your Startup folder
  (`shell:startup`). `--start` also starts the stage now.
- `--name` is what you pass to `catc stage add`. Without it, the stage uses
  the machine's hostname.
- `--screen 2` picks the second monitor (1-based). An unknown number falls
  back to the primary monitor.
- `--socks` is remembered, so a later plain `catstage` connects to the same
  broker.

**MSI.** Each release also has a `CatStage_<version>_x64_en-US.msi` for
software-deployment tools. It installs per machine, which needs admin
rights. A normal user can't write to `Program Files`, so
`catc stage update` can't swap the binary there. For stages you update with
catc, use the EXE.

**Corporate proxy and single sign-on.** If the kiosk lands on the proxy's
login page, or pages lose their images and scripts behind an
authenticating proxy, see [catproxy](../../workers/catproxy/README.md).

## Updating

```powershell
catc version          # is there a newer release?
catc self-update      # update catc in place
catc stage update     # update every stage (--stream if the kiosk's proxy blocks the download)
```

A stage keeps the replaced binary as `catstage.exe.old` until its next
start, so you can undo a bad update by renaming it back.

## Uninstall

```powershell
catc autostart uninstall --name kitchen          # or delete shell:startup\catstage.lnk on the stage
Remove-Item "$env:LOCALAPPDATA\Programs\catcast" -Recurse
```

Remove the folder from your user `PATH` in *Settings → System → About →
Advanced system settings → Environment Variables*.
