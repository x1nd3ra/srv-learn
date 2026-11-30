# Start here

Keep this page open as an index. Each stage ends at a result you can check before moving on. If you are deciding whether to host the realm, read the [Introduction](introduction.md) first.

## Where you will work

| Place | What you do there |
| --- | --- |
| Windows | Open VirtualBox, start the SSH connection, and run the WoW client. |
| Debian console | Use the VM window during installation and when you need local access to troubleshoot SSH. |
| Debian over SSH | Build, configure, and administer the server. SSH lets the terminal on Windows send commands to Debian. |

A terminal window on Windows can show a Debian prompt. After SSH connects, commands in that session run on Debian. Run `whoami` to check your account and `hostname` to check the machine. Use your regular Debian account for sign-in. When a task needs administrator privileges, the guide marks the command with `sudo`.

## Keep your credentials

Save each password or passphrase in a password manager as you create it. Include the hostname and account name or key filename in the entry so you can identify which prompt it belongs to.

| Suggested label | What to save |
| --- | --- |
| Debian login | Debian hostname, username, and password. This is also the password you use when `sudo` asks for one. |
| Windows SSH key | Debian hostname, the private key's filename on Windows, and its passphrase. Keep a protected backup of the private key itself. |
| MySQL administrator | Record `sudo mysql` as the access method if you leave the MySQL root password blank. If you set a password, save it under a separate MySQL root entry. |
| AzerothCore database login | Debian hostname, MySQL username `acore`, and its generated password. |

Keep the password manager accessible from Windows while Debian is offline. Keep secrets out of terminal transcripts, screenshots you share, and repository files.

## Optional terminal preparation

If you are new to the command line, skim [Terminal preparation](debian/terminal-prep.md) for Bash, terminal tools, Git, and tmux. Try the examples after you have SSH access. You can also start the walkthrough below and use the reference when you need it.

## Follow the stages

1. **Create the Debian host.** Use NAT for play on the Windows host or select bridged networking for other PCs on your LAN. Follow [Debian in VirtualBox](debian/virtualbox.md). Pause when SSH connects from Windows and `sudo whoami` prints `root`. Key login is optional. A dedicated Debian machine joins the same walkthrough at that checkpoint. A separate physical installation walkthrough is planned.
2. **Install AzerothCore and Playerbots.** Follow the [draft installation chapter](wow/install.md). From the SSH checkpoint, the Debian steps are shared. You will build the server, prepare the databases and configuration, and start the game processes under the dedicated `azerothcore` account.
3. **Enter the realm and make a backup.** Follow the [draft first-play chapter](wow/first-play.md) to enter the realm. Then [make a Full backup and copy it off Debian](wow/backup-restore.md). The checkpoint is entering the world from the game client, then shutting down cleanly and verifying a Full backup. Network setup depends on where the client runs. See [coverage](coverage.md) for test results and pending checks.

After first play, use [Daily operation and game accounts](wow/daily-operation.md) to reopen the world console, stop the realm and manage logins.

## If a step goes differently

During the install, pause before confirming any disk write and check the target. If you set up SSH keys, keep your working session open while you test key login in a second window. Long build steps can spend time on one task. If a command reports an error, stop at that step and save the command and the exact output before retrying.

The written stages also serve as the order for the planned video walkthrough. Keep the relevant chapter open while following along so you can copy the commands and check the expected result.
