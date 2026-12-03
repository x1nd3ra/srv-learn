# srv-learn

Guides for setting up a Debian server on a home network. The first walkthrough covers a native AzerothCore installation with Playerbots for World of Warcraft 3.3.5a. It assumes a Windows PC and no prior terminal experience.

Read the [Introduction](docs/introduction.md) to decide whether to host a realm, then open [Start here](docs/start-here.md) for the setup checkpoints.

## Reading order

| Section | What it covers | Result |
| --- | --- | --- |
| [Start here](docs/start-here.md) | What runs on Windows, what runs on Debian, and what you need before starting. | Choose a virtual machine or a dedicated computer. |
| [Set up Debian in VirtualBox](docs/debian/virtualbox.md) | Install Debian, open PowerShell, connect over SSH, and use your own administrator account. | Connect over SSH and confirm that `sudo` works. |
| [Install AzerothCore and Playerbots](docs/wow/install.md) | Prepare Debian, install MySQL and build the server. | Both server programs and their configuration templates are installed. |
| [Configure AzerothCore and start it](docs/wow/configure.md) | Add game data, create databases, and configure the realm. | Both programs run and Playerbots initializes. |
| [Enter the realm](docs/wow/first-play.md) | Connect from Windows and invite your first bot. | Enter the world with a party member. |
| [Daily operation and game accounts](docs/wow/daily-operation.md) | Start, stop, reconnect and manage game logins. | Return to the realm with an existing character. |
| [Backup and restore](docs/wow/backup-restore.md) | Save the databases and configuration and keep a copy off Debian. | Recover a character on a disposable VM. |
| [Update and recovery](docs/wow/updates.md) · [Windows access](docs/debian/windows-access.md) | Prepare for updates and connect Windows tools. | Find the procedure for the task at hand. |

The Debian section starts with a Windows-hosted virtual machine. The dedicated-computer route joins it at the SSH and sudo checkpoint. Command blocks identify which machine and account to use. The walkthrough introduces each terminal tool at its first use and shows the expected result before moving on.

Operational scripts and their tests live in [server-lab](https://github.com/x1nd3ra/server-lab). The walkthrough is in development. See [coverage and test status](docs/coverage.md) for verified checkpoints and pending work.

See the [roadmap](ROADMAP.md) for the next work batches and their test checkpoints.

After installation, [Understanding your server](docs/understanding-your-server.md) is an optional reference for the files, accounts, connections and recovery steps.
