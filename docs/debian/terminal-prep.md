# Terminal preparation

Read this optional reference if you are new to the command line. You can read it before creating the VM and try the examples once [Debian SSH works](virtualbox.md#3-connect-from-windows). Start with the section you need.

- [Terminal basics](#terminal-basics) for finding your bearings and working with files.
- [Terminal tools](#terminal-tools) for reading settings and checking disk, memory, and services.
- [Git](#git) for identifying the source you are about to build.
- [tmux](#tmux) for leaving and reopening the game server consoles.

## Terminal basics

A terminal is the window where you type commands and read their output. A shell is the program that reads what you type and asks the operating system to carry it out. This guide uses PowerShell on Windows and Bash on Debian.

SSH (Secure Shell) connects your terminal to Debian. Once you sign in, commands in that window run on Debian until you disconnect. The prompt is the text that tells you a program is ready for input.

Use the prompt or screen below to decide where a command belongs. Copy only the command itself.

| Where you are | Example prompt or screen | What to enter |
| --- | --- | --- |
| Windows PowerShell | `PS C:\Users\Reader>` | Windows commands from the guide, including `ssh` and `Test-NetConnection`. |
| SSH terminal or VM window after Debian login | `reader@homeserver:~$` | Debian shell commands such as `pwd`, `ls` and `sudo apt update`. |
| MySQL | `mysql>` | SQL statements such as `SHOW DATABASES;`. Enter `EXIT;` to return to the shell. |
| `wow-world` console | World server startup messages and an `AC>` prompt | Server commands such as `account create` and `server shutdown 0`. |
| World of Warcraft chat | Chat entry box inside the game | In-game commands such as `.playerbots bot addclass paladin`. |

Command Prompt (`cmd.exe`) is another Windows shell. If your Windows command uses PowerShell syntax such as `$env:USERPROFILE`, open Windows PowerShell.

In the SSH terminal, copy these four lines and paste them to see where you are. Read the output on screen. You can leave it there.

~~~bash
whoami
hostname
pwd
ls -lah
~~~

The first three commands identify your account, machine, and current directory. The last command shows the files in that directory, including names beginning with a dot. The output depends on your installation.

A path beginning with `/` starts at the top of the filesystem. A relative path starts in the directory printed by `pwd`. Use quotes around a path that contains spaces. Debian treats uppercase and lowercase names as different.

Use these commands to move between folders or see what a folder contains.

| Command | What it does |
| --- | --- |
| `cd ~` | Go to your home directory. |
| `cd ..` | Go up one directory. |
| `cd -` | Return to the previous directory. |
| `ls -l /etc` | List details for files in `/etc`. Your current directory stays the same. |

Sign in over SSH as the regular user you created. Leaving the root password blank during Debian installation disables password login for root. Use `sudo` where the guide shows it to run one command with administrator privileges.

Later, `sudo -u azerothcore -H` runs a command as the game service account using its home directory. The installation keeps the game files under `/opt/azerothcore` and the service account’s home under `/var/lib/azerothcore`.

To copy or rename a file in your own directory, use `cp -i SOURCE DESTINATION` or `mv -i SOURCE DESTINATION`, substituting the two paths. The `-i` option asks before replacing an existing file. Deleting with `rm` bypasses the recycle bin. Use `pwd` and `ls` to check the target before a file operation.

## Terminal tools

Debian uses `apt` to download, install and update software packages. The installation chapter adds the tools needed to build the server. You can install the optional tools below when you need them.

A service is a program Debian manages in the background, such as the SSH server that accepts your login. Use this table for everyday tasks in the SSH terminal. Replace `FILE` with the path of the file you want to read.

| Goal | Command or tool |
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

Nano is a text editor that opens inside your terminal. Run `nano FILE` to open a file, replacing `FILE` with its path. For a system file, follow the exact command shown in the install chapter.

Nano displays `^` for the Ctrl key. Press `Ctrl+O`, then Enter to confirm the filename, then `Ctrl+X` to leave. Check the filename before saving.

When Nano is open, typing goes into the file. Return to the shell prompt before running shell commands.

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

Use these keys inside the file manager. The bottom row of the screen shows the function keys for the current view.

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

**Warning:** F8 deletes files without putting them in the Windows Recycle Bin. Check the active panel and all marked files before confirming.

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

Open `mc`, enter a subfolder you own, and quit with F10. Run `pwd` in the SSH terminal. Look for the path of the last active panel.

#### If it fails

If a shortcut goes to Windows, open the action from the menu bar or use **Options → Learn keys**. If `pwd` shows the original directory, check `type mc` in the new SSH terminal to see whether Bash loaded the wrapper alias.

[Midnight Commander manual for Debian 13](https://manpages.debian.org/trixie/mc-data/mc.1.en.html) · [Debian package file list](https://packages.debian.org/trixie/amd64/mc/filelist)

## Git

Git tracks a project’s files and history in a repository. A clone is your local copy. A remote is the upstream address, a branch is a line of development, and a commit identifies one saved revision. The branch name can stay the same while its latest commit changes.

The installation downloads two repositories. Use these paths to tell them apart.

| Checkout | Debian path | Branch used by the walkthrough |
| --- | --- | --- |
| AzerothCore fork for Playerbots | `/opt/azerothcore/src` | `Playerbot` |
| Playerbots module | `/opt/azerothcore/src/modules/mod-playerbots` | `master` |

The core and module have separate Git histories even though one is inside the other. The browser-based guide lives in `srv-learn`. Operational scripts live in `server-lab`.

After [cloning both sources](../wow/install.md#3-create-the-service-account-and-get-the-source), check both repositories from the SSH terminal. These commands run as the service account that owns the files.

~~~bash
sudo -u azerothcore -H git -C /opt/azerothcore/src status --short --branch
sudo -u azerothcore -H git -C /opt/azerothcore/src/modules/mod-playerbots status --short --branch
~~~

Expect a branch summary for each command. Extra lines show changed or untracked files, including a separately cloned module.

Record the two commit IDs with the [revision check](../wow/install.md#record-the-source-revisions) before building. CMake prepares the build from the source and the options you choose.

A later `git pull` updates only the checkout you run it against. Applying a source update to the running game server also takes a rebuild and restart.

## tmux

tmux (terminal multiplexer) gives you separate command-line screens, called sessions, that keep running on Debian when you disconnect. The walkthrough opens two sessions as `azerothcore`. `wow-auth` holds the login server console. `wow-world` holds the world server console.

Detach when you want to leave the server running. Press `Ctrl+B`, release both keys, then press `D`. A detach message appears and you return to the SSH terminal.

You can now close the SSH client and reconnect later. A Debian shutdown ends both sessions.

Once the [first startup](../wow/install.md#8-start-the-server-and-check-playerbots) is complete, list the sessions from the SSH terminal after detaching.

~~~bash
sudo -u azerothcore -H tmux list-sessions
~~~

If the list includes `wow-world`, attach to it to see the world server console again.

~~~bash
sudo -u azerothcore -H tmux attach -t wow-world
~~~

Use `wow-auth` as the target to open the login console. If a session is missing after a reboot, return to first startup to recreate it.

If the session opens to a shell prompt, the program inside has exited or been stopped. Read the console output before restarting. Use the [clean shutdown steps](../wow/first-play.md#2-set-the-realm-address) when you intend to stop the realm.

Return to [Start here](../start-here.md#follow-the-stages) to pick up the walkthrough.
