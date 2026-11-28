# Connect the Windows client and enter the realm

Your server is running. Now you will give the Windows game client its address, create a game account, and invite your first bot.

Start with a compatible Wrath of the Lich King 3.3.5a client on Windows and [both server programs running on Debian](install.md#8-start-the-server-and-check-playerbots). The maintainer reached the game world and added a party bot with the client and VirtualBox NAT on the same PC. Bridged Wi-Fi has passed SSH from the Windows host. Gameplay using the VM’s LAN address still needs a test.

## 1. Choose the address players will use

| Setup | Address to use in the client and realm settings |
| --- | --- |
| VirtualBox NAT, with the game on the same Windows PC | `127.0.0.1`, the Windows loopback address. Add the two VirtualBox forwarding rules below. |
| VirtualBox with a bridged adapter | The Debian VM’s LAN IPv4 address. Use the address you connected to over SSH. If it may have changed, run `ip -br -4 address` in the **Debian SSH session** and read the address without its `/prefix`. |
| Dedicated Debian host on your home network | The Debian host's LAN IPv4 address. In the **Debian SSH session**, run `ip -br -4 address` and read the address on the LAN interface without its `/prefix`. Use a DHCP reservation on your router if the address changes between boots. |

**VirtualBox NAT only.** On Windows, open the VM’s **Network** settings, then **Port Forwarding** for the NAT adapter. If both game rules below are already present, continue to step 2.

Keep the SSH rule. Use the green **+** to add each missing game rule, then click **OK** in both windows to save. Leave router port forwarding disabled.

If VirtualBox requires the VM to be powered off to edit its settings, first stop both game processes as described in step 2, then shut down Debian. Boot it and reconnect over SSH after saving the rules.

| Name | Protocol | Host IP | Host port | Guest IP | Guest port |
| --- | --- | --- | --- | --- | --- |
| WoW login | TCP | `127.0.0.1` | `3724` | Leave blank | `3724` |
| WoW world | TCP | `127.0.0.1` | `8085` | Leave blank | `8085` |

The first port reaches the login server. The second reaches the world server after you select a realm. Both rules are limited to the Windows host. A second PC needs a separate LAN configuration. [VirtualBox NAT port forwarding](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html)

## 2. Set the realm address

The login server sends the player a realm address from the `acore_auth.realmlist` table. Set it to the address Windows can reach.

**Warning** Stopping the game processes disconnects players. Finish any session before stopping them.

If the processes are still running, attach to `wow-world` from the **Debian SSH session**.

~~~bash
sudo -u azerothcore -H tmux attach -t wow-world
~~~

At the **worldserver console**, enter the following. Wait for the Bash prompt to return. Detach with `Ctrl+B`, then `D`.

~~~text
server shutdown 0
~~~

Back in the **Debian SSH session**, attach to `wow-auth`. Press `Ctrl+C` while `authserver` is running, wait for the Bash prompt, then detach with `Ctrl+B`, then `D`.

~~~bash
sudo -u azerothcore -H tmux attach -t wow-auth
~~~

Open MySQL from the **Debian SSH session**. If you set a MySQL root password during installation, add `-p` and enter it when prompted.

~~~bash
sudo mysql
~~~

At the **`mysql>` prompt**, run this read-only query. Check that the fresh installation has a single realm with ID `1`. If the result differs, stop and identify the correct row before changing settings.

~~~sql
SELECT id, name, address, localAddress, localSubnetMask, port FROM acore_auth.realmlist;
~~~

For VirtualBox NAT, use the following statement as written. For a bridged VM or a dedicated Debian host, replace **both** instances of `127.0.0.1` with the Debian LAN IPv4 address from step 1. You can keep the default realm name or replace `Home Realm` with a name using letters, numbers, and spaces. Setting both address fields to the same value makes both address choices point to the reachable endpoint for these single-network setups. [AzerothCore realm table](https://www.azerothcore.org/wiki/realmlist)

~~~sql
UPDATE acore_auth.realmlist
SET name = 'Home Realm', address = '127.0.0.1', localAddress = '127.0.0.1'
WHERE id = 1;
~~~

Run each statement separately. Confirm that both addresses and the realm name match your choices and the port is `8085` before exiting.

~~~sql
SELECT id, name, address, localAddress, port FROM acore_auth.realmlist WHERE id = 1;
EXIT;
~~~

## 3. Restart the processes and create a game account

Stopping a program in step 2 leaves its tmux session open. You can return to the same shell to start it again. If you rebooted Debian, the sessions are gone. In that case, follow the [first-start commands](install.md#8-start-the-server-and-check-playerbots) for both programs, then return here to create your account.

From the **Debian SSH prompt**, reopen the login console.

~~~bash
sudo -u azerothcore -H tmux attach -t wow-auth
~~~

At the **Bash prompt inside `wow-auth`**, start the login server:

~~~bash
./authserver --config /opt/azerothcore/env/dist/etc/authserver.conf
~~~

If the login server is already running, skip its start command. Once it is running, press `Ctrl+B`, release it, then press `D` to return to SSH.

From the **Debian SSH prompt**, reopen the world console:

~~~bash
sudo -u azerothcore -H tmux attach -t wow-world
~~~

At the **Bash prompt inside `wow-world`**, start the world server:

~~~bash
./worldserver --config /opt/azerothcore/env/dist/etc/worldserver.conf
~~~

If the world server is already running, skip its start command. Wait for `World Initialized In` and `PlayerbotWorldThreadProcessor initialized`, then stay in the world console for the next command.

If tmux reports a session is missing, recreate it using the corresponding [first-start commands](install.md#8-start-the-server-and-check-playerbots). If `new-session` reports `duplicate session`, the session already exists. Use `attach` as shown above.

### Create your game account

If you already created an account, keep using it and go to step 4.

At the **worldserver console**, enter a username and a unique game password in place of the example values. Save them under **WoW game account** with the realm name in your password manager. The game password is separate from the Debian and MySQL passwords. Keep console output containing it private.

~~~text
account create YOUR_GAME_USERNAME YOUR_GAME_PASSWORD
~~~

Check that the console confirms account creation. A regular account is enough to play. If you later need administrative commands, use a dedicated GM account. [AzerothCore account commands](https://www.azerothcore.org/wiki/creating-accounts)

## 4. Point the Windows client at the server

With both server programs running, check the two game ports from **Windows PowerShell**. For a bridged VM or a dedicated Debian host, replace `127.0.0.1` in both commands with the Debian LAN address from step 1. You can paste both lines together.

~~~powershell
Test-NetConnection 127.0.0.1 -Port 3724
Test-NetConnection 127.0.0.1 -Port 8085
~~~

Both results should show `TcpTestSucceeded : True`. If a check fails, confirm that the matching server process is listening on Debian. For a NAT VM, also check the matching forwarding rule in step 1. The SSH connection tests a separate port.

Close the game first. In **Windows File Explorer**, open the game folder and find `realmlist.wtf` under `Data` and the client locale folder, such as `Data\enUS`. Keep a copy of the original file. Edit the existing file in Notepad and replace its contents with the following line for VirtualBox NAT. For a bridged VM or a dedicated Debian host, use the Debian LAN address in place of `127.0.0.1`.

~~~text
set realmlist 127.0.0.1
~~~

Save the file. Turn on filename extensions in File Explorer and check that the name is `realmlist.wtf`. If Notepad added `.txt`, remove that ending.

Open `Wow.exe` and log in with the username and password saved under **WoW game account**. Choose your realm, click **Create New Character**, and create a character. Select that character and click **Enter World**.

Reaching the realm list verifies the login path. Entering the world verifies the second connection.

## 5. Invite your first bot

Once you can move your character, open the in-game chat with `Enter`. Type the following command, including the leading dot, and press `Enter` again.

~~~text
.playerbots bot addclass paladin
~~~

Look for a message that the bot joined your party and a second portrait beside yours. The VM test reached this point in Shadowglen. The login message `The server is configured with 0 bots` is expected here. Step 7 of the installation turns off the automatic random-bot population. Adding a party member by class still works.

## If login fails

| Symptom | What to check |
| --- | --- |
| The client cannot reach login | On Windows, run `Test-NetConnection 127.0.0.1 -Port 3724` in PowerShell, using the Debian LAN address for a bridged VM or a dedicated host. Check `TcpTestSucceeded` and the login process. For NAT, also check the matching forwarding rule. |
| Login works but selecting the realm fails | Repeat the PowerShell check with port `8085`. Check the world console and both addresses in the realm row. |
| The client reports a wrong version | Check for client version `3.3.5a` and confirm you launched the executable from the folder you edited. |
| The client rejects the credentials | Check that the world console confirmed account creation and use the credentials labeled **WoW game account**. |

## Next step

Log out of the game before shutting down the server. To leave it running, detach from tmux. To stop it cleanly, follow the world and auth shutdown steps in [step 2](#2-set-the-realm-address). To start the same realm again, use [step 3](#3-restart-the-processes-and-create-a-game-account) and sign in with your existing game account.

Return to [Start here](../start-here.md#follow-the-stages). The next checkpoint is a verified Full backup. The fresh-VM backup walkthrough is still pending.
