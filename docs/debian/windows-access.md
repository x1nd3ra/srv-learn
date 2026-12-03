# Access the Debian server from Windows

Use WinSCP to download a file or HeidiSQL to browse the realm databases. Both are optional. You can return to [first play](../wow/first-play.md) whenever you finish the task you came for.

## Before you start

Use the Debian username and password from your [working SSH connection](virtualbox.md#3-connect-from-windows). Choose the same address and port you use to sign in.

| Where Debian runs | SSH host to enter on Windows | SSH port |
| --- | --- | --- |
| VirtualBox with NAT on this PC | `127.0.0.1` | `2222` |
| Bridged VM or dedicated machine | Debian’s LAN address | `22`, unless you changed it |

## Short version

Save an SFTP site in WinSCP for files. For databases, save a MySQL session in HeidiSQL and select its SSH tunnel network type. Each app opens its own connection.

## 1. Copy files with WinSCP

SFTP transfers files over SSH. You can try this as soon as Debian accepts your SSH login.

1. On Windows, open [WinSCP](https://winscp.net/eng/download.php) and choose **New Site**.
2. Select **SFTP** under **File protocol**. Enter the host and port from the table and your regular Debian username.
3. Choose **Save**, name the site `Debian files`, then choose **Login**. Enter your Debian password when asked.

On the first connection, WinSCP may ask whether to remember the server’s host key. For the NAT rule you created on this PC, accept the first prompt. For a LAN machine, the [SSH identity check](virtualbox.md#3-connect-from-windows) shows where to find its fingerprint.

In WinSCP, open `/etc` on Debian, select `hostname`, and choose **Download**. Pick a folder on Windows and open the downloaded file in a text editor. Seeing your Debian hostname confirms the transfer. Next time, open the saved site.

### Copy one protected configuration file

After [server configuration](../wow/configure.md#7-set-the-server-configuration), Debian restricts access to the server's live settings because they can contain passwords. To make a private copy of `worldserver.conf`, use the SSH terminal. This creates a temporary directory owned by your Debian login and copies the file into it with owner-only access.

~~~bash
export_dir=$(mktemp -d "$HOME/acore-export.XXXXXX") &&
  sudo install -m 600 -o "$(id -un)" /opt/azerothcore/env/dist/etc/worldserver.conf "$export_dir/" &&
  printf '%s\n' "$export_dir"
~~~

In WinSCP, open the Debian directory printed by the command and download the file. Keep it in a private Windows folder. After confirming the download, delete the temporary copy and its directory from your Debian home folder using WinSCP.

## 2. Connect HeidiSQL through SSH

Start here once the [database login check](../wow/configure.md#6-create-the-four-databases) shows the four realm databases. HeidiSQL opens an SSH connection to Debian, then reaches MySQL from inside Debian. MySQL can keep listening on `127.0.0.1`.

On Windows, open [HeidiSQL](https://www.heidisql.com/download.php). In the session manager, choose **New**, name the session `Realm databases`, and select the MariaDB/MySQL network type that includes **SSH tunnel**.

Fill in the two tabs. On a practice VM, use `acore` as the MySQL username and password in the first row. For routine browsing on a live realm, use a MySQL account with read access to the databases you need.

| Tab | Host and port | Username and password |
| --- | --- | --- |
| **Settings** | `127.0.0.1`, port `3306` | MySQL username (on the practice VM, `acore`) and its password |
| **SSH tunnel** | SSH host and port from the table at the top | Regular Debian username and Debian login password |

On **SSH tunnel**, use the supplied SSH client (`plink.exe` in the Windows installer) and set **Local port** to `3307`. This port belongs to HeidiSQL on Windows. Leave the database port on **Settings** at `3306`.

Choose **Save**, then **Open**. With the practice login, look for `acore_auth`, `acore_characters`, `acore_world` and `acore_playerbots` in the left pane. Disconnect when finished. Opening the saved session again also reopens the tunnel.

## 3. Keep the LAN address stable

Skip this section for same-PC NAT. For a bridged VM or dedicated machine, a DHCP reservation tells your router to give Debian the same LAN address each time it connects.

1. In the SSH terminal, run `ip -br -4 addr`. Find the active adapter’s address and leave off the suffix such as `/24`. The [bridged example](virtualbox.md#bridged-network-for-lan-play) shows which row to use.
2. In your router’s connected-device or DHCP settings, find that address and reserve it for Debian’s adapter. Keep the adapter’s MAC address fixed so the router recognizes it. Leave router port forwarding off.
3. At the next planned reboot, check the address in the VM window or at the Debian machine. Open the saved Windows connection to confirm it still reaches Debian.

## Check it worked

Reopen the saved site or session for the task you chose. WinSCP should let you download `/etc/hostname` again. In HeidiSQL, expand a realm database to browse it. You can close both apps when finished and leave the realm running.

## If it fails

Use the message to identify which connection to check first.

| What you see | What to do |
| --- | --- |
| WinSCP or the SSH tunnel cannot sign in | Try your saved SSH terminal connection. Copy its host, port and Debian username into the app. |
| WinSCP can download `hostname` but gets permission denied on a server config | Use the private copy procedure above for that file. |
| Local port `3307` is in use | Close the other session using it or choose an unused **Local port** on **SSH tunnel**. Keep **Settings** at `3306`. |
| SSH connects but MySQL reports access denied | Check the MySQL username and password on **Settings**. Repeat the [TCP login check](../wow/configure.md#6-create-the-four-databases) in the SSH terminal. |
| SSH connects but MySQL refuses the connection | Check **Settings** for `127.0.0.1` and `3306`, then check [MySQL’s service and listener](../wow/install.md#keep-the-database-local-and-limit-log-growth). |
| Saved LAN connections fail after reboot | Read Debian’s current address at its screen. Correct the router reservation and update any saved host or realm address that still uses the old IP. |

## Sources

- [WinSCP connection guide](https://winscp.net/eng/docs/guide_connect)
- [HeidiSQL session and SSH tunnel settings](https://www.heidisql.com/help.php?place=connform)
