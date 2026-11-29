# Install Debian in VirtualBox on Windows

Set up a Debian 13 virtual machine and sign in from Windows. You can start the AzerothCore guide once SSH and `sudo` work.

## Short version

Create the VM, install Debian with **SSH server** selected, then connect from Windows and check `sudo`.

## Before you start

Download [VirtualBox for Windows](https://www.virtualbox.org/wiki/Downloads) and the [Debian 13 amd64 netinst ISO](https://www.debian.org/releases/trixie/debian-installer/). Keep the Debian installer file on Windows. If you are new to terminals, see [Terminal preparation](terminal-prep.md).

## 1. Create the VM

1. In VirtualBox Manager, create a VM named `debian-game-test` and select the Debian ISO.
2. Clear **Install OS Using Unattended Installation**. If your version shows **Skip Unattended Installation**, select it. The Debian installer will then let you choose the login and software yourself.
3. Start with 4 virtual CPUs, 8 GiB of RAM, and an 80 GB dynamically allocated virtual disk. Leave CPU and memory available for Windows.

Place the VM on an SSD, such as a SATA or NVMe drive. Avoid mechanical hard drives for this walkthrough. A dynamically allocated disk file grows as Debian writes to it, so check that the Windows drive has room for that growth.

With the VM powered off, check these settings. Keep the ISO attached to the virtual optical drive until Debian finishes installing.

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

### Network for this PC

Use NAT if you will run the WoW client on the same Windows PC. For play from other computers on your home network, use the [bridged route](#bridged-network-for-lan-play).

1. In **Settings → Network → Adapter 1**, select **NAT**.
2. Open **Port Forwarding** and use the green **+** to add each rule below.
3. Click **OK** in the rules window, then **OK** again to save the VM settings.

| Name | Protocol | Host IP | Host port | Guest IP | Guest port |
| --- | --- | --- | --- | --- | --- |
| SSH | TCP | `127.0.0.1` | `2222` | Leave blank | `22` |
| WoW Login | TCP | `127.0.0.1` | `3724` | Leave blank | `3724` |
| WoW World | TCP | `127.0.0.1` | `8085` | Leave blank | `8085` |

A Windows connection to `127.0.0.1:2222` goes to SSH on port `22` in Debian. The other two rules do the same for the game once it is running. The loopback address `127.0.0.1` limits these connections to the Windows host.

The VM now has a disk, an installer, and a network route. Start it to install Debian.

## 2. Install Debian

1. In the VM window, choose **Graphical install**. The installer has a graphical interface. Debian will run without a desktop after setup.
2. Set the hostname to `debian-game-test` and leave the domain blank.
3. Leave **Root password** blank. Debian gives the first user `sudo` access when you leave this field blank.
4. Create your regular user. Save the hostname, username and password under `Debian login` in your password manager.
5. Choose **Guided – use entire disk**. **Warning** Writing the partition table erases data on the selected disk. Confirm it is the VM’s new virtual disk before approving the write.
6. At software selection, clear the desktop and desktop environment entries. Select **SSH server** and **standard system utilities**.
7. Finish installation and reboot. If the installer opens again, eject the ISO from the VM's optical drive and reboot.

When the VM window shows `login:`, Debian is ready. Keep this window open while you connect from Windows.

## 3. Connect from Windows

Sign in at `login:` in the VM window. Run this command there to display the fingerprint that identifies your Debian SSH server.

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

In Windows PowerShell, replace `YOUR_USER` with your Debian username and run the command below. If Windows cannot find `ssh`, install the [OpenSSH Client](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?pivots=windows-11). For a bridged VM, use the [LAN connection details](#bridged-network-for-lan-play).

```powershell
ssh -p 2222 YOUR_USER@127.0.0.1
```

With [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html), enter `YOUR_USER@127.0.0.1` in **Host Name**, set **Port** to `2222`, and select **SSH**. Enter a name in **Saved Sessions**, click **Save**, then **Open**.

Compare the ED25519 fingerprint Windows displays with the one in the VM window. Accept it if they match. When SSH asks for your password, the screen stays blank while you type. This is normal.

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

Look for your username, `debian-game-test`, and `root`, in that order. You can pause here. Type `exit` to disconnect, then repeat the SSH command or double-click the saved PuTTY session to reconnect.

### If it fails

| Symptom | What to do |
| --- | --- |
| NAT connection fails | Start the VM and check the SSH forwarding rule. Host `127.0.0.1` on port `2222` must forward to guest port `22`. |
| Bridged connection fails | Check the selected Windows adapter and run `ip -br -4 addr` again in the VM window. Use the current VM address and port `22`. |
| SSH still fails | In the VM window, run `sudo systemctl status ssh` and look for `active (running)`. If the service is missing, install it with `sudo apt install openssh-server`. |

## 4. Optional SSH key login

Password login is enough for the rest of the guide. To set up a key with Windows OpenSSH, keep the working SSH terminal open and use a second PowerShell window.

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

With the VM powered off, select **Bridged Adapter** under **Settings → Network → Adapter 1**. Choose the Ethernet or Wi-Fi adapter Windows uses for your home network. Use wired Ethernet if available.

Once Debian is running, sign in at the VM window and find its IPv4 address.

```bash
ip -br -4 addr
```

Read the address on the active interface. Ignore `lo` and leave off the slash and prefix length. Use this address in place of `127.0.0.1` in the SSH instructions, with port `22`.

Keep the VM's MAC address fixed. In the router's DHCP lease list, find the VM and reserve its LAN address so the router assigns it the same address after restart.

Use the VM’s LAN address for the realm and all game clients. The game uses TCP ports `3724` and `8085`. Keep MySQL local to Debian and leave router port forwarding disabled. Use the [first-play port checks](../wow/first-play.md#4-point-the-windows-client-at-the-server) from a second PC to check LAN access.

## Next step

Once you can reconnect and `sudo whoami` prints `root`, continue to [AzerothCore installation](../wow/install.md). The same chapter works from a VM or a dedicated Debian machine.

## Sources

- [VirtualBox VM settings](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/working-with-vms.html)
- [VirtualBox networking](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html)
- [Debian 13 installation guide](https://www.debian.org/releases/trixie/amd64/)
- [AzerothCore networking](https://www.azerothcore.org/wiki/networking)
