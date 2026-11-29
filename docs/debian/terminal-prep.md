# Terminal preparation

Read this optional reference if you are new to the command line. You can read it before creating the VM and try the examples once [Debian SSH works](virtualbox.md#3-connect-from-windows). Start with the section you need.

- [Terminal basics](#terminal-basics) for finding your bearings and working with files.
- [Terminal tools](#terminal-tools) for reading settings and checking disk, memory, and services.
- [Git](#git) for identifying the source you are about to build.
- [tmux](#tmux) for leaving and reopening the game server consoles.

## Terminal basics

A shell reads commands and runs programs. Bash is the shell used in this guide on Debian. Check the prompt before pasting a command.

| Where you are | What belongs there |
| --- | --- |
| Windows PowerShell, with a prompt such as `PS C:\Users\WindowsUser>` | Windows commands such as `ssh` and `Test-NetConnection`. |
| Debian Bash, in the VM console or after SSH login, normally with a prompt ending in `$` | Commands such as `pwd`, `ls`, and `sudo apt update`. |
| MySQL, at `mysql>` | SQL statements such as `SHOW DATABASES;`. Enter `EXIT;` to return to Bash. |
| AzerothCore world console in `wow-world` | Server commands such as `account create` and `server shutdown 0`. |
| World of Warcraft chat | In-game commands such as `.playerbots bot addclass paladin`. |

In **Debian Bash**, paste these read-only checks together. Copy only the lines in the command block.

~~~bash
whoami
hostname
pwd
ls -lah
~~~

The first three commands identify your account, machine, and current directory. The last command shows the files in that directory, including names beginning with a dot. The output depends on your installation.

A path beginning with `/` starts at the top of the filesystem. A relative path starts in the directory printed by `pwd`. Use quotes around a path that contains spaces. Debian treats uppercase and lowercase names as different.

| Command | What changes |
| --- | --- |
| `cd ~` | Go to your home directory. |
| `cd ..` | Go up one directory. |
| `cd -` | Return to the previous directory. |
| `ls -l /etc` | List details for files in `/etc`. Your current directory stays the same. |

Use the regular Debian account for SSH. `sudo` grants administrator privileges to the command it precedes. Follow the guide’s exact use of `sudo`. Later, `sudo -u azerothcore -H` runs a command as the game service account using its home directory. The installation keeps the game files under `/opt/azerothcore` and the service account’s home under `/var/lib/azerothcore`.

To copy or rename a file in your own directory, use `cp -i SOURCE DESTINATION` or `mv -i SOURCE DESTINATION`, substituting the two paths. The `-i` option asks before replacing an existing file. Deleting with `rm` bypasses the recycle bin. Use `pwd` and `ls` to check the target before a file operation.

## Terminal tools

The installation chapter installs Nano, Git, and tmux when it adds the build tools. The other optional packages below can wait until you need them.

| Goal | Debian Bash command or tool |
| --- | --- |
| Read a short text file | `cat /etc/hostname` |
| Read a long file one screen at a time | `less FILE` if installed. Use `/` to search and `q` to quit. |
| See the last 30 lines of a log file | `tail -n 30 FILE` |
| See free disk space and memory | `df -h /opt /var/lib` and `free -h` |
| Check SSH service state and recent messages | `systemctl is-active ssh` and `sudo journalctl -u ssh -n 30 --no-pager` |
| See TCP ports listening on Debian | `sudo ss -ltnp`. To test whether Windows can reach a game port, use the PowerShell checks in [first play](../wow/first-play.md#4-point-the-windows-client-at-the-server). |
| Watch CPU, memory, and processes | `top`, or the optional `htop` package. Press `q` to quit. |
| Find which folders take up space | The optional `ncdu` package. Use `ncdu -rr ~` to browse your home directory in read-only mode. |
| Browse files in two panels or print a directory tree | See [Midnight Commander](#midnight-commander), or use the optional `tree` package. Use `tree -L 2` to limit the listing to two levels. |

Run `nano FILE` to open a text file, replacing `FILE` with the path. For a system file, follow the exact command shown in the install chapter. Nano displays `^` for the Ctrl key. Press `Ctrl+O`, then Enter to confirm the filename, then `Ctrl+X` to leave. Check the filename before saving. When Nano is open, typing goes into the file. Return to the Bash prompt before running shell commands.

### Midnight Commander

Midnight Commander (`mc`) shows two folders side by side in the SSH terminal. Use it as your regular Debian user to browse and organise files you own. For protected server files, follow the editing command in the chapter that uses them.

Refresh Debian’s package list.

~~~bash
sudo apt update
~~~

Install Midnight Commander and Nano.

~~~bash
sudo apt install mc nano
~~~

Open the file manager in your home folder.

~~~bash
mc ~
~~~

The highlight shows which file you are on. Press Tab to switch panels. For a copy or move, open the destination folder in the other panel first.

#### Keyboard shortcuts

| Key | Action |
| --- | --- |
| Up or Down, then Enter | Choose and open a folder. Select `..` to go up. |
| Tab | Switch panels. |
| Insert | Mark or unmark a file for a group operation. |
| `+` with the command line empty | Mark files by pattern, such as `*.txt`. |
| Alt+I | Show the current folder in the other panel. |
| Alt+? | Find files by name or by text inside them. On many keyboards, press Alt+Shift+/. |
| F3 / F4 | View / edit the selected file. |
| F5 / F6 | Copy / move the selection. Check the destination before confirming. |
| Shift+F6 | Rename one file in the current folder if your terminal sends the shortcut. |
| F8 | Delete the selection. |
| F9 / F10 | Open the menu bar / exit Midnight Commander. |

**Warning** F8 deletes files without putting them in the Windows Recycle Bin. Check the active panel and all marked files before confirming.

#### Keep your preferences

To save panel settings on exit, turn on **Options → Panel Options → Auto save panels setup**. To use Nano with F4, turn off **Options → Configuration → Use internal editor**. Use **Options → Save setup** to keep these choices.

Exit with F10, then open your Bash settings.

~~~bash
nano ~/.bashrc
~~~

Add these lines once. The first sets your preferred editor for terminal programs. The second loads Debian’s Midnight Commander wrapper, so your shell stays in the active panel’s folder when you quit.

~~~bash
export EDITOR=nano
[ -r /usr/share/mc/bin/mc.sh ] && . /usr/share/mc/bin/mc.sh
~~~

Save and exit Nano. Open a new SSH terminal to load the settings.

#### Check it worked

Open `mc`, enter a subfolder you own, and quit with F10. Run `pwd` in the SSH terminal. The path should match the last active panel.

#### If it fails

If a shortcut goes to Windows, open the action from the menu bar or use **Options → Learn keys**. If `pwd` shows the original directory, check `type mc` in the new SSH terminal to see whether Bash loaded the wrapper alias.

[Midnight Commander manual for Debian 13](https://manpages.debian.org/trixie/mc-data/mc.1.en.html) · [Debian package file list](https://packages.debian.org/trixie/amd64/mc/filelist)

## Git

Git tracks a project’s files and history in a **repository**. A **clone** is your local copy. A **remote** is the upstream address, a **branch** is a line of development, and a **commit** identifies one saved revision. The branch name can stay the same while its latest commit changes.

| Checkout | Debian path | Branch used by the walkthrough |
| --- | --- | --- |
| AzerothCore fork for Playerbots | `/opt/azerothcore/src` | `Playerbot` |
| Playerbots module | `/opt/azerothcore/src/modules/mod-playerbots` | `master` |

The core and module have separate Git histories even though one is inside the other. The browser-based guide lives in `srv-learn`. Operational scripts live in `server-lab`.

After [cloning both sources](../wow/install.md#3-create-the-service-account-and-get-the-source), paste these read-only commands together in **Debian Bash**. They run under the same service account that owns the checkouts.

~~~bash
sudo -u azerothcore -H git -C /opt/azerothcore/src status --short --branch
sudo -u azerothcore -H git -C /opt/azerothcore/src/modules/mod-playerbots status --short --branch
~~~

Expect a branch summary for each command. Extra lines show changed or untracked files. The core may list the separately cloned module as an untracked directory. Record the two commit IDs with the [revision check](../wow/install.md#record-the-source-revisions) before building. A later `git pull` updates only the checkout you run it against. Applying a source update to the running game server also takes a rebuild and restart.

## tmux

tmux keeps terminal sessions running inside Debian after you disconnect from SSH. The walkthrough opens two sessions as `azerothcore`. `wow-auth` holds the login server console. `wow-world` holds the world server console.

**Detach** to leave a session running. Press `Ctrl+B`, release both keys, then press `D`. A detach message appears and you return to the regular SSH shell. You can now close the SSH client and reconnect later. A Debian shutdown ends both sessions.

Once the [first startup](../wow/install.md#8-start-the-server-and-check-playerbots) is complete, run these commands one at a time from **Debian Bash outside tmux**. List the sessions first. Then attach to the one you want.

~~~bash
sudo -u azerothcore -H tmux list-sessions
sudo -u azerothcore -H tmux attach -t wow-world
~~~

Use `wow-auth` as the target to open the login console. If a session is missing after a reboot, return to first startup to recreate it. If the session opens to a Bash prompt, the program inside has exited or been stopped. Read the console output before restarting. Use the [clean shutdown steps](../wow/first-play.md#2-set-the-realm-address) when you intend to stop the realm.

Return to [Start here](../start-here.md#follow-the-stages) to pick up the walkthrough.
