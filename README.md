# TON 618 node

TON 618 node is the small program you put on a computer so that your TON 618 can use it: run jobs there (tests, builds, scripts),
open a terminal on it, and read or write files in folders you choose. It runs from a terminal, shows a code, and once paired with your
TON 618 it keeps running in the background and starts again by itself.

Only the program's releases live in this repository.

- Linux, any distribution, Intel/AMD or ARM. Windows 10 or 11, Intel/AMD. Android phones (64-bit ARM) in Termux.
- Installs in your own profile. Needs no administrator.
- Talks only to the one TON 618 it paired with, encrypted end to end, with keys made when you pair.

## 1. Install and start it

Open a terminal on the computer you want to add.

Linux:

```sh
curl -fsSL https://github.com/Ton618-OS/ton618-node/releases/latest/download/ton-node-setup.sh -o ton-node-setup.sh && sh ton-node-setup.sh
```

Android phone: install Termux from F-Droid (and Termux:Boot, to start it with the phone; open Termux:Boot once). In Termux, the same
command as Linux:

```sh
curl -fsSL https://github.com/Ton618-OS/ton618-node/releases/latest/download/ton-node-setup.sh -o ton-node-setup.sh && sh ton-node-setup.sh
```

Windows 10 or 11 (PowerShell or Windows Terminal):

```powershell
curl.exe -fsSLo ton-node.exe https://github.com/Ton618-OS/ton618-node/releases/latest/download/ton-node.exe; .\ton-node.exe
```

It puts itself in `~/.ton-node` (Linux and Termux) or `%LOCALAPPDATA%\ton-node` (Windows) and opens its panel in that same terminal.

On Windows, if a window says Windows protected your PC, press More info, then Run anyway (the program is not signed yet).

## 2. The panel

The panel shows:

- a six-digit pairing code, in large digits;
- this computer's name, system, processor and memory;
- its addresses on your network.

Keys: `q` closes the panel. On a paired computer, `u` pressed twice unpairs it.

If the computer has a firewall that would keep TON 618 out:

- Linux (ufw or firewalld): the panel asks first. Press `Y` to open its one port (4781) for your home network only (sudo asks your
  password), or any other key to leave it closed.
- Windows: Windows asks by itself. Tick Private networks and press Allow. If Windows calls your network Public, set it to Private in
  Settings > Network.

## 3. Pair it with your TON 618

In TON 618 open Computers > Add a computer. The computer appears in the list after a few seconds (same network).

1. Press Pair.
2. Type the six digits from the panel.
3. Choose how its jobs run: in a box (apart from your files; Linux) or free (as your user). Windows and Android run free only for now.
4. Press Pair.

The panel says Paired. You can close the terminal: the program keeps running in the background.

Not in the list? Press Not here? > By address and type the address the panel shows. Use this for another network, a guest network, or
a Tailscale address (100.x.x.x) when the computer is far away.

A wrong code makes the panel show a new one. After five wrong codes it stops: start it again.

## 4. After pairing

It starts again by itself:

- Linux: as a service of your user (`ton-node.service`). With lingering it starts when the computer starts; otherwise when you sign in.
  Check it with `systemctl --user status ton-node`.
- Android: when the phone starts, through Termux:Boot (its script is `~/.termux/boot/ton-node`; it keeps the phone awake with
  `termux-wake-lock`). In Android's battery settings, let Termux run unrestricted, or Android may stop it.
  Termux reaches the phone's photos and downloads only after `termux-setup-storage` and your yes: leave it off unless you want
  TON 618's jobs to work with those files.
- Windows: when you sign in, with no window (`ton-node-quiet.exe` in the Run list of your user). You see `ton-node.exe` in Task Manager.

To open the panel again (to see its state, or to unpair with `u` twice):

- Linux: `~/.ton-node/bin/ton-node setup --dir ~/.ton-node/state`
- Windows: `& "$env:LOCALAPPDATA\ton-node\bin\ton-node.exe"`

## 5. What this computer allows

Its own policy is set only on this computer. TON 618 cannot loosen it. It prints the policy after each change.

Linux:

```sh
~/.ton-node/bin/ton-node policy --dir ~/.ton-node/state                     # show it
~/.ton-node/bin/ton-node policy --dir ~/.ton-node/state boxed              # jobs in a box (needs bubblewrap)
~/.ton-node/bin/ton-node policy --dir ~/.ton-node/state free               # jobs as your user
~/.ton-node/bin/ton-node policy --dir ~/.ton-node/state --terminal off     # no terminal from TON 618
~/.ton-node/bin/ton-node policy --dir ~/.ton-node/state --folders /home/me/projects:/srv/data
~/.ton-node/bin/ton-node policy --dir ~/.ton-node/state --jobs 4 --memory 8192 --network off
```

On Windows use the same commands with `& "$env:LOCALAPPDATA\ton-node\bin\ton-node.exe"` and `--dir "$env:LOCALAPPDATA\ton-node\state"`.
Separate folders with `;`, for example `--folders "C:\Users\me\Projects;D:\Data"`.

To try everything a job needs and see what is missing: `ton-node check --dir <its folder>`.

## 6. Remove it

From TON 618: Computers > the computer > Remove > Delete it there too. The computer deletes the program, its keys, what its jobs left,
its start at sign-in, and (Linux) the line TON 618 added to `~/.ssh/authorized_keys`.

On the computer itself:

- Linux: `~/.ton-node/bin/ton-node uninstall --dir ~/.ton-node/state`
- Windows: `& "$env:LOCALAPPDATA\ton-node\bin\ton-node.exe" uninstall --dir "$env:LOCALAPPDATA\ton-node\state"`

To only unpair it and keep it installed, press `u` twice on its panel, or run `ton-node unpair --dir <its folder>`.

## 7. If something does not work

- It does not appear in Add a computer: use By address. Both computers must be on the same network for it to appear by itself.
- TON 618 cannot reach it: a firewall is in the way. Open port 4781 for your home network (section 2).
- It went offline after pairing: open the panel again (section 4) and look at what it says.

Other commands: `version`, `notices` (the third-party notices), `key --dir <folder>` (this computer's public key).

## 8. Check a download

Each release has `SHA256SUMS`.

- Linux: `sha256sum -c SHA256SUMS --ignore-missing`
- Windows: `Get-FileHash ton-node.exe`, then compare with the line in `SHA256SUMS`.

## 9. Notices

The third-party code built into the program and its licences are listed in `THIRD-PARTY-NOTICES.txt`.
