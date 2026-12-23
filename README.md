# Arcane Bastion: tester downloads

A tower-defense game. Hold the road to your Vault against the Blight, realm by realm.

Click the file for your computer. You don't need a GitHub account.

| Your computer | Download |
|---|---|
| Windows 10 or 11, 64-bit | **[Windows zip (30 MB)](https://github.com/mikeyb20/arcane-bastion-downloads/raw/main/arcane_bastion-264c299-windows-x64.zip)** |
| Linux, 64-bit (Ubuntu 24.04, Pop!_OS 24.04, Mint 22, Debian 13, Fedora 39, or newer) | **[Linux tar.gz (28 MB)](https://github.com/mikeyb20/arcane-bastion-downloads/raw/main/arcane_bastion-264c299-linux-x86_64.tar.gz)** |

Current build: `264c299`, 2026-12-23. It has new art for the outer-realm enemies and the Wyrm, clearer fights, and a Blighted Wyrm that circles twice near the Vault before it strikes. The Windows version has not been run on a real Windows PC yet: if it does not start, please send `arcane_bastion.log`.

## Start it

**Windows:** right-click the zip, choose **Extract All** into Desktop or Documents, open the new folder and double-click `ArcaneBastion.exe`. Windows will say "Windows protected your PC" because the game is not code-signed: click **More info**, then **Run anyway**.

**Linux:** in a terminal, in the folder you downloaded to:

```
tar xzf arcane_bastion-*-linux-x86_64.tar.gz
cd arcane_bastion-*-linux-x86_64
./run.sh
```

If a library is missing, `run.sh` tells you what to install.

## Play and report

`HOW_TO_PLAY.txt` in the folder has the controls, the rules, saves and troubleshooting. To keep your progress in a newer build, copy `saves` and the `bastion_*.json` files into the new folder.

Send feedback and bugs to whoever gave you this link, with `arcane_bastion.log` and the newest `stand_*.json` and `balance_*.ndjson` from `saves`.
