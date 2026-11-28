# Install Debian in VirtualBox on Windows

This draft takes you from a blank VM to a working SSH login from the Windows PC running VirtualBox. A first pass on Windows reached the Debian SSH prompt. A repeat run and second-PC gameplay test are pending.

## 1. Create the VM

Download [VirtualBox for Windows hosts](https://www.virtualbox.org/wiki/Downloads) and the [Debian 13 amd64 netinst ISO](https://www.debian.org/releases/trixie/debian-installer/). The ISO is the installer image. Keep it as a file on Windows.

In VirtualBox Manager, create a VM called `debian-game-test`. Select the Debian ISO and disable unattended installation so you can follow the Debian installer. On a Windows host with 40 GiB of RAM, use 4 virtual CPUs, 8 GiB of RAM, and a new dynamically allocated 80 GiB virtual disk as starting settings for this test. The virtual disk grows as the guest writes data. It still needs enough free space on Windows.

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

### Network

Bridged networking is the planned route for LAN play. Select the connected Windows Ethernet or Wi-Fi adapter and keep the MAC shown in VirtualBox. On the router, reserve the VM's LAN IP using the guest identity shown in its DHCP lease list. The MAC identifies the VM. The DHCP reservation keeps the IP stable. Check the address after a cold boot and verify access from a second PC before relying on this route. The [roadmap](../../ROADMAP.md#1-revise-the-virtualbox-setup) tracks the test.

For the tested same-PC path, keep Adapter 1 attached to **NAT**. Open **Port Forwarding** for that adapter. Use the green **+** to add all three rules below. Click **OK** in the rules window, then **OK** again to save the VM settings.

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

In the **Debian VM console**, sign in as your normal user and display the server’s ED25519 host-key fingerprint:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

In **Windows PowerShell**, replace `youruser` with the Debian username you created:

```powershell
ssh -p 2222 youruser@127.0.0.1
```

On the first connection, compare the displayed ED25519 fingerprint with the one in the VM console before accepting it. Enter the Debian user’s password when prompted. If Windows cannot find `ssh`, install the [Windows OpenSSH Client](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?pivots=windows-11).

In the **Debian SSH session**, run:

```bash
whoami
hostname
sudo whoami
```

Expect your Debian username, `debian-game-test`, and `root`, respectively. The last result confirms that sudo elevated that one command.

If `sudo whoami` prints `root`, the Debian setup is complete. Continue to the [AzerothCore installation](../wow/install.md), or set up key login below.

## 4. Optional: Set up key login

SSH keys let you sign in using a private key stored on Windows. If you choose this option, keep your working SSH session open while you test the key.

In a **second Windows PowerShell window**, create a dedicated key and copy its public half to the VM. Choose a passphrase when asked. Save it under **Windows SSH key** with the private key filename and Debian hostname. If the key file already exists, skip the generation command and reuse it.

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.ssh" | Out-Null
ssh-keygen -t ed25519 -f "$env:USERPROFILE\.ssh\debian-game-test"
Get-Content "$env:USERPROFILE\.ssh\debian-game-test.pub" |
  ssh -p 2222 youruser@127.0.0.1 'umask 077; mkdir -p ~/.ssh && tee -a ~/.ssh/authorized_keys >/dev/null'
ssh -o IdentitiesOnly=yes -o PreferredAuthentications=publickey -i "$env:USERPROFILE\.ssh\debian-game-test" -p 2222 youruser@127.0.0.1
```

The copy can ask for your Debian password. The final login may ask for the Windows key’s passphrase. Confirm that the final login succeeds and `sudo whoami` prints `root` before closing the first session.

| Symptom | Check |
| --- | --- |
| SSH refuses the connection | Confirm that the VM is running, the NAT rule is saved, and `sudo systemctl status ssh` in the Debian VM console shows the service is active. |
| The public-key login fails | Keep the working session open. Check the username, the path supplied to `-i`, and whether the public key was added to that user’s `~/.ssh/authorized_keys`. |

## Optional LAN gameplay

For a household where other PCs need to join, the planned route is a **bridged adapter** on the active Windows network interface, preferably wired Ethernet. This puts Debian on the home network with its own LAN address. The WoW clients and the realm configuration use that address. Test from a second PC on the same home network. The two default game ports are TCP 3724 and 8085. Keep MySQL local to Debian and leave router port forwarding disabled. This branch still needs a second-PC test, especially on Wi-Fi.

See the [VirtualBox networking manual](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html) and [AzerothCore networking guide](https://www.azerothcore.org/wiki/networking).

## Next step

Return to [Start here](../start-here.md#follow-the-stages) after confirming SSH and sudo. The AzerothCore installation chapter starts from that same Debian checkpoint for both a VM and a dedicated machine.
