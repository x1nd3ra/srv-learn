# Run the realm and manage game accounts

Use this page after [first play](first-play.md). You can leave the realm running when you close SSH, or stop it and return to the same characters after a reboot.

## Before you start

Connect to Debian over SSH as your regular user. The service account `azerothcore` owns the two tmux sessions. Each is a screen you can reopen. `wow-auth` holds the login server and `wow-world` holds the world and its command console.

## Short version

In the SSH terminal, check the two processes and their sessions.

~~~bash
ps -C authserver,worldserver -o user:16,pid,comm
sudo -u azerothcore -H tmux list-sessions
~~~

| Goal | Action |
| --- | --- |
| Open the `wow-world` console | In the SSH terminal, run `sudo -u azerothcore -H tmux attach -t wow-world`. Use `wow-auth` for the login console. |
| Leave the realm running | Press Ctrl+B, release both keys, then press D. |
| Start after reboot | Follow [start the realm](#2-start-the-realm), login server first. |
| Stop for the night | In `wow-world`, enter `server shutdown 0`. Once it finishes, press Ctrl+C in `wow-auth`. [Check both processes stopped](#4-stop-the-realm-and-optionally-power-off). |
| Manage a game login | Open the running `wow-world` console and choose an [account task](#5-manage-game-accounts). |

## 1. See what is running

Run the two checks in the short version. The first lists programs. The second lists screens that can stay open even after a program exits.

Use the results for each program separately.

| What you see | What to do |
| --- | --- |
| A process owned by `azerothcore` and its named session | The program is running. Attach to its session to read its output. |
| A named session and no corresponding process | Attach to the existing session. Read the last messages before starting the program again. |
| Neither process nor session | Create the missing session using the linked startup step below. After a reboot, tmux can report `no server running`. This is normal. |
| A running process without its expected session | Leave it running. Check how it was started before launching another copy. |

## 2. Start the realm

After a Debian reboot, connect over SSH and check that MySQL is ready.

~~~bash
systemctl is-active mysql
~~~

Look for `active`. If both sessions are gone, use the [startup commands](install.md#8-start-the-server-and-check-playerbots) to create them and start both programs. Return here once the world has initialized. Your existing game account and characters are stored in MySQL.

If only one session is missing, use the linked startup commands for that program alone, in login-then-world order. For an existing session, use the steps below. Start with the login server. Skip its start command if its process is already running.

~~~bash
sudo -u azerothcore -H tmux attach -t wow-auth
~~~

At the shell prompt inside `wow-auth`, start the login server.

~~~bash
/opt/azerothcore/env/dist/bin/authserver --config /opt/azerothcore/env/dist/etc/authserver.conf
~~~

Once it connects to the account database and stays running, press Ctrl+B, release both keys, then press D. Back in the SSH terminal, open the world session.

~~~bash
sudo -u azerothcore -H tmux attach -t wow-world
~~~

If the world process is stopped, run this at the shell prompt inside `wow-world`. Keep its working directory in `bin`, as in the installation chapter.

~~~bash
cd /opt/azerothcore/env/dist/bin &&
  ./worldserver --config /opt/azerothcore/env/dist/etc/worldserver.conf
~~~

Wait for `World Initialized In` and `PlayerbotWorldThreadProcessor initialized`. If the shell prompt returns early, read the first error on that screen.

## 3. Leave and come back

While viewing either console, press Ctrl+B, release both keys, then press D. Back at your regular SSH prompt, you can type `exit` and close the window. Leave Debian running while anyone is playing.

Next time, reconnect over SSH and attach to `wow-world` as shown above. At the `wow-world` console, enter this read-only command.

~~~text
server info
~~~

Look for the server version and uptime. Server output can scroll while you type. Detach again when you finish.

## 4. Stop the realm and optionally power off

**Warning:** Stopping the realm disconnects players. Let everyone log out before you start.

Open the running `wow-world` console. Enter the shutdown command there and wait for the shell prompt to return.

~~~text
server shutdown 0
~~~

Detach with Ctrl+B, then D. From the SSH terminal, attach to `wow-auth`.

~~~bash
sudo -u azerothcore -H tmux attach -t wow-auth
~~~

With `authserver` running on that screen, press Ctrl+C once. Wait for the shell prompt, then detach. Back in the SSH terminal, check the processes.

~~~bash
ps -C authserver,worldserver -o user:16,pid,comm
~~~

A header with no process rows means both programs have stopped. If either name remains, return to its console and read the last messages. The empty tmux screens can stay open for the next start.

You can pause here with Debian running. To turn off the entire Debian machine, first finish any other work on it, then run this in the SSH terminal.

~~~bash
sudo poweroff
~~~

SSH disconnects as Debian shuts down. For a VM, wait until VirtualBox shows **Powered Off**. After the next boot, reconnect and resume at [Start the realm](#2-start-the-realm).

## 5. Manage game accounts

Use the running `wow-world` console for these tasks. A game account is the login you enter in the Windows game client.

In the console, type `server info`. In game chat, the same command is `.server info`. In-game commands depend on the account’s permissions.

### Create a player login

Choose a username and a unique game password without spaces. Replace both placeholders before entering the command. The password appears on the console, so keep it out of screenshots and shared logs.

~~~text
account create YOUR_GAME_USERNAME YOUR_GAME_PASSWORD
~~~

Wait for the account creation confirmation. Save the credentials under `WoW game account` and sign in from the client. For an existing account, use its current login or reset its password below.

### Reset a game password

Replace the username and both copies of `NEW_GAME_PASSWORD`. Type the identical new password twice.

~~~text
account set password YOUR_GAME_USERNAME NEW_GAME_PASSWORD NEW_GAME_PASSWORD
~~~

After the console confirms the change, update the saved password and use it at the next game login.

### Optional Game Master account

Skip this section if you only want to play. A Game Master (GM) can use administrative commands in game. Create a separate game account for that work using the creation step above.

Choose the account and realm before assigning permissions. The example gives level `2` (Game Master) on realm `1`, the ID checked in [first play](first-play.md#2-set-the-realm-address). If your realm has another ID, substitute it. The other levels are `0` for player, `1` for moderator and `3` for administrator.

~~~text
account set gmlevel YOUR_GM_USERNAME 2 1
~~~

Check the console confirmation. If the GM account was logged in, log out fully and sign back in. To return that account to ordinary player access on the same realm, use the same command with level `0` in place of `2`.

### See who is online

At the `wow-world` console, list the connected accounts.

~~~text
account onlinelist
~~~

Look for your own account while your character is in the world. The output can include player connection details, so keep it private.

## Check it worked

For a running realm, reopen the `wow-world` console and run `server info`. After a stop and restart, sign in with your existing game account and enter the world with the same character. For a stopped realm, use the process check in step 4.

## If it fails

| Symptom | What to do |
| --- | --- |
| tmux says `duplicate session` | The named screen already exists. Use the matching attach command from step 2. |
| tmux cannot find a session you saw earlier | Check the session list as `azerothcore`. If Debian rebooted, use step 2 to recreate the missing session. |
| The shell reports `account: command not found` | You entered a world command at a shell prompt. Check that `worldserver` is running and attach to `wow-world`. |
| A session opens at a shell prompt immediately after startup | Read the first error above the prompt. Use the [installation recovery table](install.md#if-a-step-fails) before retrying. |

## Next step

Detach to keep playing, or pause after the shutdown check. Before changing the server, read [update and recovery](updates.md).

## Sources

- [AzerothCore game accounts and realm permissions](https://www.azerothcore.org/wiki/creating-accounts)
- [Playerbots fork account commands](https://github.com/mod-playerbots/azerothcore-wotlk/blob/Playerbot/src/server/scripts/Commands/cs_account.cpp)
- [Playerbots fork server commands](https://github.com/mod-playerbots/azerothcore-wotlk/blob/Playerbot/src/server/scripts/Commands/cs_server.cpp)
