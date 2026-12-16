# TON 618 node

The small program that lets a TON 618 reach this computer. Once paired, TON 618 can run jobs here, open a terminal and read the folders
you choose. Nothing else of TON 618 lives in this repository: only the program's releases.

## Install

Linux (any distribution, Intel/AMD or ARM):

```sh
curl -fsSL https://github.com/GabCenR/ton618-node/releases/latest/download/ton-node-setup.sh -o ton-node-setup.sh && sh ton-node-setup.sh
```

Windows 10 or 11 (PowerShell):

```powershell
curl.exe -fsSLo ton-node.exe https://github.com/GabCenR/ton618-node/releases/latest/download/ton-node.exe; .\ton-node.exe
```

It installs itself in your own profile (`~/.ton-node` on Linux, `%LOCALAPPDATA%\ton-node` on Windows), needs no administrator, and shows
a six-digit code. In TON 618, open Computers > Add a computer, pick this computer and type the code. On Windows, if it says it protected
your PC, press More info, then Run anyway (the program is not signed yet).

## Check a download

Each release has `SHA256SUMS`. On Linux: `sha256sum -c SHA256SUMS --ignore-missing`. On Windows: `Get-FileHash ton-node.exe` and compare.

## Remove it

From TON 618: Computers > the computer > Remove > Delete it there too. On the computer itself:
`~/.ton-node/bin/ton-node uninstall --dir ~/.ton-node/state` (Linux) or
`%LOCALAPPDATA%\ton-node\bin\ton-node.exe uninstall --dir %LOCALAPPDATA%\ton-node\state` (Windows).

## Notices

The third-party code built into the program and its licences: `THIRD-PARTY-NOTICES.txt`.
