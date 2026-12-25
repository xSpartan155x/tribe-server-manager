<div align="center">

<img src="img/icon.png" width="120" alt="">

# Tribe

**Your ARK server, ready without touching a file.**

Server manager for ARK: Survival Evolved. Free, for Windows and Linux.

[**Download**](https://github.com/xSpartan155x/tribe-server-manager/releases/latest) · [Website](https://xspartan155x.github.io/tribe-server-manager/en/) · [Italiano](README.it.md) · [Buy me a coffee](https://ko-fi.com/xspartan155x)

<img src="img/home-en.webp" alt="Server page">

</div>

Tribe creates, starts and looks after ARK: Survival Evolved servers. Pick a map, press Start and invite your tribe.

## What it does

- **Multipliers explained**: harvesting, taming, experience: every rule says what changes in game and what the normal value is.
- **Workshop mods**: paste the mod link or number: Tribe downloads it, installs it and keeps it in order.
- **Clusters**: link several maps and travel between them with your character.
- **Automatic backups**: at intervals and always before an update. Restore with one click.
- **Gets back up**: after a crash the server restarts, with a limit on attempts. It always saves before stopping.
- **Updates and restarts**: choose the times. Players are warned first, if the game allows it.
- **Ports without headaches**: it tells you which ones you need, what blocks them and how to fix it. It always asks before opening them.
- **Web panel**: manage the server from your phone, with users and roles. On Windows it is off until you turn it on.
- **Simple or advanced**: a few clear choices, or every setting. In Italian and English, light and dark theme.

## Screenshots

<table>
<tr><td width="50%"><img src="img/rules-en.webp" alt="Rules explained"><br><b>Rules explained</b></td><td width="50%"><img src="img/mods-en.webp" alt="Mods"><br><b>Mods</b></td></tr>
<tr><td width="50%"><img src="img/backups-en.webp" alt="Backups"><br><b>Backups</b></td><td width="50%"><img src="img/auto-en.webp" alt="Automatic schedule"><br><b>Automatic schedule</b></td></tr>
<tr><td width="50%"><img src="img/connections-en.webp" alt="Ports and web panel"><br><b>Ports and web panel</b></td><td width="50%"><img src="img/create-en.webp" alt="Guided creation"><br><b>Guided creation</b></td></tr>
<tr><td width="50%"><img src="img/options-en.webp" alt="Options"><br><b>Options</b></td><td width="50%"><img src="img/people-en.webp" alt="People"><br><b>People</b></td></tr>
</table>

<div align="center"><img src="img/phone-en.webp" width="280" alt="Web panel on a phone"><br><b>The web panel, on a phone</b></div>

## Install

**Windows 10 / 11**

1. Download `Tribe-1.0.1-Setup.exe` from the [releases page](https://github.com/xSpartan155x/tribe-server-manager/releases/latest).
2. Open it. The installer is not signed, so Windows may show a warning: check that the SHA-256 fingerprint matches the one in the release, then choose **More info** and **Run anyway**.
3. The guide creates the server and downloads everything from official sources.

**Linux** (x86_64, systemd)

```
tar -xzf tribe-1.0.1-linux.tar.gz
cd tribe-1.0.1-linux
sudo ./install.sh
```

At the end you get the panel address and a code to create the first administrator.

**Updates**: on Windows the program tells you when a new version is out and installs it when you press the button, saving the worlds first. On Linux it shows the command to copy. A required update, for example for security, is needed to keep using it. If you have 1.0.0, download 1.0.1 by hand, just once.

The server needs about 24 GB of free disk space and 8 GB of RAM.

## Ports

| Port | What for | Open it? |
|---|---|---|
| 7777, 7778 UDP | Game | Yes |
| 27015 UDP | Being found on Steam | Yes |
| 27020 TCP | Remote commands (RCON) | No, never |
| 8601 TCP | Web panel | Only if you want to use it from outside |

More servers use different ports, chosen automatically: find them in Connections.

## Data and privacy

Tribe sends no data to its developer. It only asks GitHub whether there is a new version. Servers, settings and backups stay on your computer, passwords and tokens are encrypted. Uninstalling does not delete servers and backups. [Privacy and legal notes](https://xspartan155x.github.io/tribe-server-manager/en/privacy.html)

## Support it

Donations are optional. [Buy me a coffee on Ko-fi](https://ko-fi.com/xspartan155x)

## Licence

Free to use. The source code is not public: here you find installers, documentation and issues. See [LICENSE.txt](LICENSE.txt). Game images and owners: [PHOTOS.md](PHOTOS.md).

Independent project, not affiliated with or endorsed by Studio Wildcard. ARK: Survival Evolved is a trademark of Studio Wildcard.
