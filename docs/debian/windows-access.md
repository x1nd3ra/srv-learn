# Access the Debian server from Windows

Use WinSCP to copy files and HeidiSQL to inspect MySQL over SSH. Both use the SSH connection you already set up.

## Short version

Use the same Debian host, SSH port, and login as your terminal connection. For files, choose SFTP in WinSCP. For MySQL, open a local SSH tunnel and connect HeidiSQL to the Windows end of it.

## Before you start

Check that you can [connect over SSH](virtualbox.md#3-connect-from-windows). The HeidiSQL step also needs Windows OpenSSH and [MySQL running on Debian](../wow/install.md#2-install-the-build-tools-and-mysql). With a dedicated Debian machine, use the same address and port as your working SSH connection.

| Setup | SSH host | SSH port |
| --- | --- | --- |
| VirtualBox NAT, from the Windows host | `127.0.0.1` | `2222` |
| Bridged VM or dedicated Debian machine on the LAN | Debian’s LAN address | `22` unless you changed it |

## 1. Copy files with WinSCP

1. On Windows, open [WinSCP](https://winscp.net/eng/download.php) and select **New Site**.
2. Set **File protocol** to **SFTP**. Enter the SSH host and port from the table, then your regular Debian username.
3. Choose **Login**. Compare the host key fingerprint with the one you checked for SSH before accepting it. Enter your Debian login password when asked.

The Windows and Debian panels show the files on each machine. Try copying a file from your Debian home directory to a Windows folder you control, then open the Windows copy to check it. The [WinSCP connection guide](https://winscp.net/eng/docs/guide_connect) shows the login fields.

### Copy one protected configuration file

Debian restricts access to the server's live settings because they can contain passwords. To make a private copy of `worldserver.conf`, use the SSH terminal. This creates a temporary directory owned by your Debian login and copies the file into it with owner-only access.

~~~bash
export_dir=$(mktemp -d "$HOME/acore-export.XXXXXX") &&
  sudo install -m 600 -o "$(id -un)" /opt/azerothcore/env/dist/etc/worldserver.conf "$export_dir/" &&
  printf '%s\n' "$export_dir"
~~~

In WinSCP, open the Debian directory printed by the command and download the file. Keep it in a private Windows folder. After confirming the download, delete the temporary copy and its directory from your Debian home folder using WinSCP.

## 2. Connect HeidiSQL through SSH

Keep MySQL listening on Debian's loopback address. A tunnel carries the connection through SSH. Windows listens on port `3307` and passes the connection to Debian's `127.0.0.1:3306`.

In Windows PowerShell, replace `YOUR_USER` with your Debian username. For a LAN machine, change the address after `@` to its LAN address and change `2222` to your SSH port. Leave the two addresses in the `-L` option as written.

~~~powershell
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:3307:127.0.0.1:3306 -p 2222 YOUR_USER@127.0.0.1
~~~

After SSH authenticates, the terminal stays open without showing a shell prompt. This is normal. Leave it running while you use HeidiSQL.

1. Open HeidiSQL and create a session with the **MariaDB or MySQL (TCP/IP)** network type.
2. Set **Hostname / IP** to `127.0.0.1` and **Port** to `3307`.
3. Use a MySQL account allowed to connect over TCP. On a disposable test VM, you can use the `acore` account from the [installation guide](../wow/install.md#6-create-the-four-databases) and its generated database password.
4. Open the session and check that HeidiSQL lists the realm databases. For routine inspection, use a separate MySQL account granted only the read permissions it needs.

Close the HeidiSQL session when finished, then press Ctrl+C in the PowerShell window to close the tunnel.

## 3. Keep the LAN address stable

A bridged VM has its own address on your home network. Addresses such as `192.168.1.48` are private LAN addresses. Keep MySQL on loopback and leave router port forwarding off for this setup.

1. In Debian, run `ip -br -4 addr`. Note the IPv4 address of the active network interface. A trailing value such as `/24` describes the network and is left out of the address you enter in Windows tools.
2. In your router's DHCP or connected-devices menu, find Debian's lease by the address from step 1. Create a reservation for that device. A reservation tells the router to give the same address to that device on future boots.
3. Keep the bridged VM's network adapter MAC address fixed. Restart Debian at a time when nobody is using the realm, then verify the address again and reconnect.

For NAT on the Windows host, keep using `127.0.0.1:2222`. A LAN address reservation is useful when other devices connect directly to Debian.

## Check it worked

You have a readable copy of the file on Windows and can see the realm databases while the tunnel is open. If you made a DHCP reservation, confirm the same address is assigned after reboot.

## If it fails

| Symptom | What to check |
| --- | --- |
| WinSCP cannot sign in | Check the host, port, and Debian username against a working SSH login. A permissions error on a server file calls for a private copy as shown above. |
| SSH says port `3307` is in use | Close the other tunnel or choose an unused Windows port in both the first port position of `-L` and HeidiSQL. |
| HeidiSQL cannot connect | Check that the tunnel window is open, then confirm MySQL is listening on Debian’s port `3306`. Use MySQL credentials in HeidiSQL and Debian credentials for SSH. |
| Saved LAN connections stop working | Check Debian's current address and the router reservation. If the address changed, update the saved Windows sessions and any realm address using the old IP. |

## Sources

- [WinSCP SFTP connection](https://winscp.net/eng/docs/guide_connect)
- [HeidiSQL connection help](https://www.heidisql.com/help.php?place=connform)
- [OpenSSH port forwarding](https://man.openbsd.org/ssh)
