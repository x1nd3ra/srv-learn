# Install Debian in VirtualBox on Windows

Set up a Debian 13 virtual machine (VM) and sign in from Windows. You’ll use that connection to install AzerothCore.

SSH (Secure Shell) lets you type commands on Debian from a Windows terminal. The VM window is the VirtualBox window showing Debian’s own screen.

## Before you start

Download [VirtualBox for Windows](https://www.virtualbox.org/wiki/Downloads) and the [Debian 13 amd64 netinst ISO](https://www.debian.org/releases/trixie/debian-installer/). Install VirtualBox and keep the ISO on Windows. It contains the Debian installer. For help reading prompts, see [Terminal preparation](terminal-prep.md).

## Short version

Create the VM, install Debian with **SSH server** selected, then connect from Windows and check administrator access. The numbered steps walk you through each part. Copy the commands in each command block together. Prompts and example output are there to read.

## 1. Create the VM

On Windows, press Ctrl+Shift+Esc to open **Task Manager**. Under **Performance**, choose **CPU** and find **Cores**, then choose **Memory** and check how much is available. In File Explorer, open **This PC** and check free space on the drive where you’ll keep the VM.

Four installations used 4 virtual CPUs, 8 GiB of memory and an 80 GB disk. Leave CPU time and memory for Windows and the game client. Place the VM on an SSD (SATA or NVMe). A dynamically allocated disk starts small and grows as Debian writes files, so leave room for that growth.

1. In VirtualBox Manager, choose **New**, give the VM a name you’ll recognize and select the Debian ISO.
2. Uncheck **Install OS Using Unattended Installation**. If you see **Skip Unattended Installation**, check it instead. This lets you choose your own Debian login and software during installation.
3. Set the CPU count, memory and disk size, then finish creating the VM.

With the VM powered off, check the settings needed for this installation.

| Setting | Value for this guide | Why |
| --- | --- | --- |
| Storage | Debian ISO attached to the optical drive, virtual disk attached | Debian boots from the ISO and installs onto the disk. |
| System → Motherboard → I/O APIC | Enabled | VirtualBox needs this for multiple virtual CPUs. |
| System → Motherboard → EFI | Disabled | This guide uses the BIOS boot route. Keep the same boot mode after installation. |

Use these resource settings as a starting point.

| Setting | Suggested value | Change it if |
| --- | --- | --- |
| System → Processor | 4 virtual CPUs, 100% execution cap | Choose fewer CPUs if Windows needs more processing time. |
| System → Motherboard → Base Memory | 8 GiB (8192 MiB) | Choose less if Windows and your client need the memory. |
| Virtual disk | 80 GB, dynamically allocated | Choose more if you plan to store other services or data in Debian. |

For a Debian server with a text screen, leave these hardware settings as shown.

| Setting | Value | What it controls |
| --- | --- | --- |
| Motherboard → Chipset | PIIX3 | The virtual motherboard. |
| Motherboard → Boot Order | Optical and Hard Disk enabled | First boot from the ISO, then from the installed disk. |
| Processor → PAE/NX | Enabled | Makes the processor’s memory protection available to Debian. |
| Processor → Nested VT-x/AMD-V | Disabled | Needed only to run another VM inside Debian. |
| Acceleration → Paravirtualization | Default | VirtualBox chooses the interface for Debian. |
| Acceleration → Nested Paging | Enabled if available | Helps map the VM’s memory. Leave it as shown if unavailable. |
| Display → Graphics Controller | VMSVGA, 3D acceleration disabled | Provides the VM screen. Debian will run without a desktop. |

### Network for this PC

Start with NAT (network address translation). Debian shares the Windows PC’s network connection for downloads, and VirtualBox can pass connections from that PC to Debian.

For play from another computer on your home network, finish installing Debian with NAT first. Then follow the [bridged route](#bridged-network-for-lan-play) so the VM has its own address on your network.

An IP address identifies the machine you want to reach. A port number selects the program listening there. Add these rules so Windows can reach SSH now and the game later.

1. In **Settings → Network → Adapter 1**, select **NAT**.
2. Open **Port Forwarding** and use the green **+** to add each rule below.

| Name | Protocol | Host IP | Host port | Guest IP | Guest port |
| --- | --- | --- | --- | --- | --- |
| SSH | TCP | `127.0.0.1` | `2222` | Leave blank | `22` |
| WoW Login | TCP | `127.0.0.1` | `3724` | Leave blank | `3724` |
| WoW World | TCP | `127.0.0.1` | `8085` | Leave blank | `8085` |

Click **OK** in the rules window, then **OK** again to save the VM settings.

A Windows connection to `127.0.0.1:2222` goes to SSH on port `22` in Debian. The other two rules do the same for the game once it is running. The loopback address `127.0.0.1` limits these connections to the Windows host.

The VM now has a disk, an installer, and a network route. Start it to install Debian.

## 2. Install Debian

1. In the VM window, choose **Graphical install**. The installer has a graphical interface. Debian will run without a desktop after setup.
2. Choose a hostname, the name Debian uses for this machine. For example, use `homeserver`, `debian-lab` or `game-server`. Use letters, digits and optional hyphens between them. Leave the domain blank.
3. Leave **Root password** blank. Debian disables password login for root and lets your regular user run administrator commands with `sudo`.
4. Create your regular user. Save the hostname, username and password under `Debian login` in your password manager.
5. Choose **Guided – use entire disk**. **Warning:** Writing the partition table erases data on the selected disk. Confirm it is the VM’s new virtual disk before approving the write.
6. At software selection, clear the desktop and desktop environment entries. Select **SSH server** and **standard system utilities**.
7. Finish installation and reboot. If the installer opens again, eject the ISO from the VM's optical drive and reboot.

When the VM window shows `login:`, Debian is ready. For another PC on your home network, follow [Bridged network for LAN play](#bridged-network-for-lan-play) now. For same-PC play, leave Debian running and continue below.

## 3. Connect from Windows

Choose Windows PowerShell or PuTTY. Both use the Debian username and password you created. The first time you connect, SSH asks whether to remember the machine’s identity, called its host key.

For the local NAT rule you just created, accept the first prompt by typing `yes` in PowerShell or clicking **Accept** in PuTTY. For a bridged VM or dedicated machine, you can compare the host key before accepting (see the optional check below). Nothing appears while you type your Debian password. This is normal.

In Windows PowerShell, replace `YOUR_USER` with your Debian username. For NAT, run this command.

```powershell
ssh -p 2222 YOUR_USER@127.0.0.1
```

For bridged networking, replace `VM_IP` with the address from the VM window. SSH uses port `22` by default.

```powershell
ssh YOUR_USER@VM_IP
```

If Windows cannot find `ssh`, install the [OpenSSH Client](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?pivots=windows-11) or use PuTTY.

In [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html), select **SSH**. For NAT, enter `YOUR_USER@127.0.0.1` in **Host Name** and `2222` in **Port**. For bridged, enter `YOUR_USER@VM_IP` and port `22`. Name the connection under **Saved Sessions**, click **Save**, then **Open**.

<details>
<summary>Optional identity check for a bridged VM or dedicated machine</summary>

At the machine’s own screen, sign in and display its ED25519 host key fingerprint.

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Compare the SHA256 fingerprint with the ED25519 fingerprint in the Windows prompt. Accept when they match. If SSH later warns that a remembered key has changed, confirm the address and key at the machine before reconnecting.

</details>

### Check it worked

In the SSH terminal, run the first two checks.

```bash
whoami
hostname
```

Check administrator access. If `sudo` asks for a password, use your Debian login password.

```bash
sudo whoami
```

Look for your username, the hostname you chose, and `root`, in that order. You can pause here. Type `exit` to disconnect, then repeat the SSH command or double-click the saved PuTTY session to reconnect.

### If it fails

Match the connection problem to your network route.

| Symptom | What to do |
| --- | --- |
| NAT connection fails | Start the VM and check the SSH forwarding rule. Host `127.0.0.1` on port `2222` must forward to guest port `22`. |
| Bridged connection fails | Check the selected Windows adapter and run `ip -br -4 addr` again in the VM window. Use the current VM address and port `22`. |
| SSH still fails | In the VM window, run `sudo systemctl status ssh` and look for `active (running)`. If the service is missing, install it with `sudo apt install openssh-server`. |

## 4. Optional SSH key login

Skip to the [next step](#next-step) unless you want to sign in without typing your Debian password. To set up a key with Windows OpenSSH, keep the working SSH terminal open and use a second PowerShell window.

Replace `YOUR_USER` with your Debian username. For a bridged VM, use its LAN address in place of `127.0.0.1` and set `$port` to `22`.

```powershell
$destination = 'YOUR_USER@127.0.0.1'
$port = 2222
$key = "$env:USERPROFILE\.ssh\debian-game-test"
New-Item -ItemType Directory -Force "$env:USERPROFILE\.ssh" | Out-Null
```

If that key pair already exists, reuse it and skip this command. Otherwise, enter the same new passphrase at both prompts and save it under `Windows SSH key` with the key filename.

```powershell
ssh-keygen -t ed25519 -f $key
```

Copy the public key. Enter your Debian login password if prompted.

```powershell
Get-Content "$key.pub" | ssh -p $port $destination 'umask 077; mkdir -p ~/.ssh && tee -a ~/.ssh/authorized_keys >/dev/null'
```

Test a new connection with the key. If asked, unlock it with the key passphrase.

```powershell
ssh -o IdentitiesOnly=yes -o PreferredAuthentications=publickey -i $key -p $port $destination
```

Run `whoami` and `sudo whoami` again before closing the original session. If key login fails, check the username, key filename, and public key in `~/.ssh/authorized_keys` from the working session.

In a new PowerShell window, set the destination, port, and key variables again before running the key login command.

## Bridged network for LAN play

Bridged networking puts Debian on the same home network as your Windows PC. Other computers can reach the VM directly at its own address.

Sign in at the VM window and run `sudo poweroff`. Once VirtualBox shows **Powered Off**, select **Bridged Adapter** under **Settings → Network → Adapter 1**. Choose the Ethernet or Wi-Fi adapter Windows uses for your home network. Use wired Ethernet if available.

Start the VM again, sign in at the VM window and find its IPv4 address.

```bash
ip -br -4 addr
```

Example output (the interface name and address on your VM can differ):

```text
lo       UNKNOWN  127.0.0.1/8
enp1s0   UP       192.168.1.115/24
```

Ignore `lo`, which points back to Debian itself. In this example, the address to enter on Windows is `192.168.1.115` from the `UP` row. Leave off `/24`. Enter `22` separately as the SSH port.

Return to [Connect from Windows](#3-connect-from-windows) for the SSH login.

For a reusable LAN setup, keep the VM’s MAC address (its network adapter identifier) fixed. In the router's DHCP lease list, find the VM and reserve its LAN address so the router assigns it the same address after restart.

Later, use the VM’s LAN address for the realm and all game clients. The game uses TCP ports `3724` and `8085`. Keep MySQL local to Debian and leave router port forwarding disabled. Use the [first-play port checks](../wow/first-play.md#4-point-the-windows-client-at-the-server) from a second PC to check LAN access.

## Next step

Once you can reconnect and `sudo whoami` prints `root`, continue to [AzerothCore installation](../wow/install.md). The same chapter works from a VM or a dedicated Debian machine.

## Sources

- [VirtualBox VM settings](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/working-with-vms.html)
- [VirtualBox networking](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html)
- [Debian 13 installation guide](https://www.debian.org/releases/trixie/amd64/)
- [AzerothCore networking](https://www.azerothcore.org/wiki/networking)
