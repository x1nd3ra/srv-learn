# Install Debian in VirtualBox on Windows

This draft takes you from a blank VM to a working SSH login from the Windows PC running VirtualBox. A Debian 13 VM installed with NAT was switched to bridged Wi-Fi and verified from the Windows host through PuTTY login, sudo, and saved-session reconnect. Gameplay from a second PC is pending. See [coverage and test status](../coverage.md).

## 1. Create the VM

Download [VirtualBox for Windows hosts](https://www.virtualbox.org/wiki/Downloads) and the [Debian 13 amd64 netinst ISO](https://www.debian.org/releases/trixie/debian-installer/). The ISO is the installer image. Keep it as a file on Windows.

In VirtualBox Manager, create a VM called `debian-game-test`. Select the Debian ISO and **disable unattended installation**. Clear **Install OS Using Unattended Installation**, or check **Skip Unattended Installation** if your version shows that label.

Unattended installation lets VirtualBox answer installer prompts using settings you provide ahead of time. It still installs Debian on the VM’s virtual disk. This guide uses the Debian installer directly so you can leave the root password blank, create a normal user with `sudo` access, and select **SSH server** during software selection. [VirtualBox installation options](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/working-with-vms.html)

On a Windows host with 40 GiB of RAM, use 4 virtual CPUs, 8 GiB of RAM, and a new dynamically allocated 80 GiB virtual disk as starting settings for this test. The virtual disk grows as the guest writes data. It still needs enough free space on Windows.

Before starting Debian, confirm the ISO is mounted, the new disk is attached, and EFI is disabled for this BIOS-mode walkthrough. On a smaller host, leave enough memory and CPU capacity for Windows. The [hardware settings table](#hardware-settings-for-the-next-clean-vm-test) lists the remaining baseline settings.

### Network

Choose one route with the VM powered off. Keep that choice when connecting from Windows.

**Bridged adapter — for home LAN access.** In **Settings → Network → Adapter 1**, select **Bridged Adapter** and choose the Ethernet or Wi-Fi interface Windows currently uses. Debian gets its own LAN address. Keep the VM’s MAC address fixed. After installation, find the VM in the router’s DHCP lease list and reserve its assigned address. A reservation tells the router to give the VM the same address after a restart.

**NAT — for play on the Windows host.** Select **NAT** for Adapter 1. Open **Port Forwarding** for that adapter. Use the green **+** to add all three rules below. Click **OK** in the rules window, then **OK** again to save the VM settings.

| Name | Protocol | Host IP | Host port | Guest IP | Guest port |
| --- | --- | --- | --- | --- | --- |
| SSH | TCP | `127.0.0.1` | `2222` | Leave blank | `22` |
| WoW Login | TCP | `127.0.0.1` | `3724` | Leave blank | `3724` |
| WoW World | TCP | `127.0.0.1` | `8085` | Leave blank | `8085` |

Windows connects to its own loopback address, `127.0.0.1`. VirtualBox passes that connection to Debian. These rules are reachable only from the Windows host. SSH uses the first rule. The game uses the other two after the server starts. See the [VirtualBox networking manual](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html).

## 2. Install Debian

1. Start the VM and choose **Graphical install**. This is the installer interface. The installed server can run without a desktop.
2. Set the hostname to `debian-game-test`. Leave the domain blank. Leave the **root password** blank, then create your normal user and give it a password. Save the hostname, username, and password under **Debian login** in your password manager. Debian grants that first user sudo access when the root password is left blank.
3. Use **Guided – use entire disk**. Before confirming the write, check that the disk shown matches the new virtual disk you created.
4. In software selection, clear the desktop and desktop environment entries. Select **SSH server** and **standard system utilities**.
5. Finish installation and reboot. If the installer reappears, eject the ISO from the VM’s optical drive and reboot.

See the [Debian 13 installation guide](https://www.debian.org/releases/trixie/amd64/).

## 3. Connect from Windows

SSH opens a terminal on Debian from Windows. Start in the **Debian VM console**. Sign in with the account created during installation and display the server’s host-key fingerprint. This identifies the server when you first connect.

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

For **bridged networking**, also run `ip -br -4 addr` in the VM console. Use the IPv4 address on the active network interface. For example, if it shows `192.168.1.48/24`, use `192.168.1.48`. Ignore the loopback interface named `lo`.

Choose one Windows client. Replace `youruser` with your Debian username and `LAN_IP` with the bridged VM’s address.

| VM network | OpenSSH command in Windows PowerShell | PuTTY Host Name | PuTTY Port |
| --- | --- | --- | --- |
| NAT | `ssh -p 2222 youruser@127.0.0.1` | `youruser@127.0.0.1` | `2222` |
| Bridged | `ssh youruser@LAN_IP` | `youruser@LAN_IP` | `22` |

- **PowerShell.** Run the command for your row. If Windows cannot find `ssh`, install the [Windows OpenSSH Client](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?pivots=windows-11).
- **PuTTY.** Open [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html). On **Session**, choose **SSH** and enter the host name and port from your row. Under **Saved Sessions**, enter a name such as `Debian VM NAT` or `Debian VM Bridged`, click **Save**, then **Open**.

On first connection, compare the ED25519 fingerprint with the one on the VM console. Accept it if they match. At the password prompt, type your Debian user's password and press Enter. The terminal shows no characters while you type. A Debian shell prompt means the login succeeded.

In that **Debian SSH session**, run:

```bash
whoami
hostname
sudo whoami
```

Expect your Debian username, then `debian-game-test`. If sudo asks for a password, use the same Debian password. The final output should be `root`.

**You can stop here.** Type `exit` to close the SSH session. Leave the VM running if you plan to reconnect now. From PowerShell, repeat the command in your row. From PuTTY, double-click your saved session. Once reconnected, continue to the [AzerothCore installation](../wow/install.md). Key login is optional.

## 4. Optional: Set up key login

Use this section if you want PowerShell to authenticate with a key stored on Windows. Keep your working Debian session open. In a **second Windows PowerShell window**, set the destination for your route. Replace the username and, for bridged mode, the IP address.

**NAT**

```powershell
$destination = 'youruser@127.0.0.1'
$port = 2222
```

**Bridged**

```powershell
$destination = 'youruser@LAN_IP'
$port = 22
```

In that same PowerShell window, select a key filename:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.ssh" | Out-Null
$key = "$env:USERPROFILE\.ssh\debian-game-test"
```

If you already have that key pair, skip generation. Otherwise, run the next command. At the two passphrase prompts, enter and repeat a new passphrase to protect the private key. Save the passphrase in your password manager with the key filename.

```powershell
ssh-keygen -t ed25519 -f $key
```

Copy the **public** key to your Debian account. Enter your **Debian password** if asked.

```powershell
Get-Content "$key.pub" | ssh -p $port $destination 'umask 077; mkdir -p ~/.ssh && tee -a ~/.ssh/authorized_keys >/dev/null'
```

Test a fresh login using only public-key authentication. If prompted to unlock the local key, enter its **key passphrase**.

```powershell
ssh -o IdentitiesOnly=yes -o PreferredAuthentications=publickey -i $key -p $port $destination
```

At the Debian prompt, run `whoami` and `sudo whoami` again. Once those return your username and `root`, you can close the original session. For future key logins in a new PowerShell window, set the same destination, port and key variables again before running the login command.

| Symptom | Check |
| --- | --- |
| NAT connection fails | Check that the VM is running and the SSH rule forwards Windows `127.0.0.1:2222` to guest port `22`. |
| Bridged connection fails | Confirm the selected Windows adapter is connected to the home LAN. Check the current Debian IPv4 address in the VM console and use port `22`. |
| Either route still fails | Run `sudo systemctl status ssh` in the Debian VM console and look for `active (running)`. |
| Public-key login fails | Keep the first session open. Check the username, private key filename and that the matching public key reached that user's `~/.ssh/authorized_keys`. |

## Optional LAN gameplay

For a household where other PCs need to join, the planned route is a **bridged adapter** on the active Windows network interface, preferably wired Ethernet. This puts Debian on the home network with its own LAN address. The WoW clients and the realm configuration use that address. Test from a second PC on the same home network. The two default game ports are TCP 3724 and 8085. Keep MySQL local to Debian and leave router port forwarding disabled. This branch still needs a second-PC test, especially on Wi-Fi.

See the [VirtualBox networking manual](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html) and [AzerothCore networking guide](https://www.azerothcore.org/wiki/networking).

### Hardware settings for the next clean-VM test

Set these with the VM powered off. The values below are the proposed baseline for a 64-bit Debian game server. The next clean install will verify the full set together.

| Setting | Value | When to change it |
| --- | --- | --- |
| System → Motherboard → Chipset | PIIX3 | Use another chipset only for a specific guest requirement. |
| System → Motherboard → I/O APIC | Enabled | Keep it enabled for this multi-CPU guest. |
| System → Motherboard → EFI | Disabled | Enable before installation if testing UEFI. Keep the installed VM's boot mode. |
| System → Motherboard → Boot Order | Optical and Hard Disk enabled | Eject the ISO after installation. |
| System → Processor | 4 CPUs, 100% execution cap | Use fewer CPUs on a smaller host. Leave capacity for Windows. |
| System → Processor → PAE/NX | Enabled | Keep NX available to the guest. |
| System → Processor → Nested VT-x/AMD-V | Disabled | Enable only if Debian itself will run virtual machines. |
| System → Acceleration → Paravirtualization | Default | Let VirtualBox choose for the Linux guest. |
| System → Acceleration → Nested Paging | Enabled if available | Leave the setting as shown if the host makes it unavailable. |
| Display → Graphics Controller | VMSVGA, 3D acceleration disabled | The Debian server uses a text console after installation. |

[VirtualBox settings reference](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/working-with-vms.html)

## Next step

Return to [Start here](../start-here.md#follow-the-stages) after confirming SSH and sudo. The AzerothCore installation chapter starts from that same Debian checkpoint for both a VM and a dedicated machine.
