# Understanding your server

This optional reference explains the realm you built. If you want to play now, go straight to [first play](wow/first-play.md).

## What happens when you enter the world?

The Windows client reads the address in `realmlist.wtf` and connects to `authserver` on TCP port `3724`. That program checks your game login against MySQL and gives the client the address of the realm you select.

The client then connects to `worldserver` on port `8085`. This program runs the world, loads your character and runs the Playerbots module. Both server programs talk to MySQL inside Debian at `127.0.0.1:3306`.

With same-PC NAT, Windows connects to its own loopback address and VirtualBox forwards the two game ports to Debian. With bridged networking, the client uses Debian’s LAN address. Seeing the realm list checks the first connection. Entering the world checks the second.

## Whose prompt am I using?

Look at the name before the `@` in your Debian shell prompt. The account determines which files you can edit and which shortcuts Bash has loaded.

| Identity | What it does |
| --- | --- |
| Your Debian login | Opens the SSH terminal and loads the `wow-*` commands from your Bash settings. Uses `sudo` for administrator tasks. |
| Debian service account `azerothcore` | Owns the installation and runs the two server programs. Its home directory is `/var/lib/azerothcore`. |
| Debian account `mysql` | Runs the database service and manages its on-disk files. |
| MySQL login `acore` | Lets the server programs read and update the realm databases. Its credentials come from the server configuration. |
| Your game account | Signs in through the Windows client. Characters belong to this account. |

After editing settings in the service account shell, type `exit` once to return to your regular login. That’s where `wow-help`, `wow-start` and `wow-status` are available.

## Where did the files go?

The [build chapter](wow/install.md) and [configuration chapter](wow/configure.md) follow these directories in order. The source, build and installed programs have separate directories so you can rebuild the software while keeping your settings and game data.

| Location | What you’ll find there |
| --- | --- |
| `/opt/azerothcore/src` | The core source and its database updates. Installed module source lives under `modules/` in this checkout. |
| `/opt/azerothcore/build` | CMake’s saved build settings and intermediate files. You can recreate these from the source and build options. |
| `/opt/azerothcore/env/dist/bin` | The runnable programs and extracted game data, including maps. |
| `/opt/azerothcore/env/dist/etc` | Installed templates ending in `.conf.dist` and your active `.conf` files. Module settings live in `modules/`. |
| `~/server-lab` | The tools checkout in your regular user’s home. Your Bash settings load the shortcuts from here. |
| `/usr/local/lib/server-lab/wow` | Administrator-owned copies of the archive and configuration scripts. |
| `/srv/backups/azerothcore` | Completed backup folders after you make a backup. A copy on the same virtual disk shares that disk’s fate. |

## What do the shortcuts do?

Run `wow-help` in your regular SSH terminal for the command list. These four explain most of what you see during play.

| Command | Behind the scenes |
| --- | --- |
| `wow-start` | Launches the login and world programs as `azerothcore` in named tmux sessions. A session keeps its console available after you disconnect. |
| `wow-world` | Attaches your terminal to the existing `wow-world` console. Press Ctrl+B, release both keys, then press D to leave it running. |
| `wow-stop` | Requests world shutdown, waits for it to finish, then stops the login server. Debian and MySQL stay available. |
| `wow-status` | Checks processes, sessions, listening ports, MySQL, disk space and backup age. Before the first archive, a missing backup directory can appear beside healthy process checks. |

## What would I need after a disk failure?

A fresh build can reproduce the server programs. Keep the exact core and module revisions, your build options, any private source edits and access to matching game data. Your characters and realm settings need backups of their own.

A Standard backup saves game accounts and the realm list in `acore_auth`, plus characters and progress in `acore_characters`. A Full backup also saves `acore_world` and `acore_playerbots` with the guide’s default database list. Both capture the installed configuration. Check coverage separately for any extra module database.

Keep a verified copy outside the Debian machine and its virtual disk. On a replacement machine, rebuild the matching software, provide game data, recreate the MySQL login and grants, and restore the databases. Review the saved configuration separately because the restore tool leaves live configuration files in place.

The recovery check is to log in and enter the world with a character whose saved state you recognize. The [backup and restore guide](wow/backup-restore.md) walks through that check on a disposable VM.
