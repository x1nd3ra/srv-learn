# srv-learn

Guides for setting up a Debian game server on a home network. The first walkthrough covers a native AzerothCore installation with Playerbots for World of Warcraft 3.3.5a. It assumes a Windows PC and no prior terminal experience.

Read the [Introduction](docs/introduction.md) to decide whether to host a realm, then open [Start here](docs/start-here.md) for the setup checkpoints.

## Reading order

| Section | What it covers | Result |
| --- | --- | --- |
| [Start here](docs/start-here.md) | What runs on Windows, what runs on Debian, and what you need before starting. | Choose a virtual machine or a dedicated computer. |
| [Set up Debian in VirtualBox](docs/debian/virtualbox.md) | Install Debian, open PowerShell, connect over SSH, and use your own administrator account. | Connect over SSH and confirm that `sudo` works. |
| [Install AzerothCore and Playerbots](docs/wow/install.md) | Create the service account and directories, install dependencies, build the server, prepare MySQL, and configure the realm. | Start the authentication and world processes as the `azerothcore` user and confirm Playerbots initialized. |
| [Enter the realm](docs/wow/first-play.md) and make a first backup | Connect the game client, enter the realm, shut down cleanly, and check a Full backup. | Verify an archive containing all four databases and the server configuration. |
| [Update and recovery](docs/wow/updates.md) · [Windows access](docs/debian/windows-access.md) | Start and stop the realm, inspect the console, back up and restore, troubleshoot, and update. | Find the procedure for the task at hand. |

The Debian section starts with a Windows-hosted virtual machine. The dedicated-computer route joins it at the SSH and sudo checkpoint. Command blocks identify which machine and account to use. The walkthrough introduces each terminal tool at its first use and shows the expected result before moving on.

Operational scripts and their tests live in [server-lab](https://github.com/x1nd3ra/server-lab). The walkthrough is in development. See [coverage and test status](docs/coverage.md) for verified checkpoints and pending work.

See the [roadmap](ROADMAP.md) for the next work batches and their test checkpoints.
