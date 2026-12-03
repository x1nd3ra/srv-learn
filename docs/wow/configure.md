# Configure AzerothCore and start it for the first time

Start here after [compiling and installing the programs](install.md#4-build-and-install-the-programs). Use the SSH terminal under your regular Debian account.

## 5. Add the server-side game data

The server uses extracted files for maps, movement, and game definitions. Playerbots needs the English US (`enUS`) spell data on Debian. The language of the Windows game client can differ.

Download and extract the data as the service account. Wait for the prompt to return before checking the four directories.

~~~bash
sudo -u azerothcore -H env DATAPATH=/opt/azerothcore/env/dist/bin \
  /opt/azerothcore/src/acore.sh client-data
~~~

Check that the server can find the four data directories.

~~~bash
sudo ls -ld /opt/azerothcore/env/dist/bin/{dbc,maps,vmaps,mmaps}
~~~

<details>
<summary>Download and extract the archive manually if the helper fails</summary>

Download the pre-extracted enUS data from the release linked in [AzerothCore's Linux server setup guide](https://www.azerothcore.org/wiki/linux-server-setup). The commands below use the v20 download. If the guide lists a different data version for your build, use that release's archive URL. The download and extraction need room for both the archive and the unpacked files.

~~~bash
sudo -u azerothcore -H wget -O /var/lib/azerothcore/Data.zip https://github.com/wowgaming/client-data/releases/download/v20.0/Data.zip
~~~

~~~bash
sudo -u azerothcore -H unzip -n /var/lib/azerothcore/Data.zip -d /opt/azerothcore/env/dist/bin
~~~

~~~bash
sudo ls -ld /opt/azerothcore/env/dist/bin/{dbc,maps,vmaps,mmaps}
~~~

Expect all four directories directly inside `bin`. If the download or extraction fails, stop at this step and keep the output. If startup later reports a data version mismatch, check which data release the checked-out core needs.

</details>

## 6. Create the four databases

The MySQL user `acore` is the login used by the server programs. It needs permissions on these four databases so that the first startup can create tables and apply updates.

| Database | Contents |
| --- | --- |
| `acore_auth` | Game accounts and the realm list |
| `acore_characters` | Characters and progress |
| `acore_world` | Quests, creatures, and other world data |
| `acore_playerbots` | Playerbots data |

### Check for an earlier attempt

In the SSH terminal, open MySQL as administrator. This command keeps the SQL you enter out of the MySQL history file.

~~~bash
sudo env MYSQL_HISTFILE=/dev/null mysql
~~~

At the `mysql>` prompt, check for the four databases and the local application login.

~~~sql
SHOW DATABASES WHERE `Database` IN ('acore_auth','acore_characters','acore_world','acore_playerbots');
SELECT User, Host FROM mysql.user WHERE User = 'acore';
~~~

On a fresh installation, both results say `Empty set`. If either result contains rows, use the recovery instructions below before changing anything.

### Create the login and databases

At `mysql>`, create the local application login and the four databases. This walkthrough uses the username and password `acore` from the server templates. Keep MySQL bound to loopback as configured in step 2.

~~~sql
CREATE USER 'acore'@'127.0.0.1' IDENTIFIED BY 'acore';

CREATE DATABASE acore_auth DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE acore_characters DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE acore_world DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE acore_playerbots DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
~~~

Look for five `Query OK` responses. MySQL can continue after an error in a pasted block. If you see an error, check what exists using the two queries above before continuing.

Once the login and all four databases exist, allow the local login to manage each database.

~~~sql
GRANT ALL PRIVILEGES ON `acore\_auth`.* TO 'acore'@'127.0.0.1';
GRANT ALL PRIVILEGES ON `acore\_characters`.* TO 'acore'@'127.0.0.1';
GRANT ALL PRIVILEGES ON `acore\_world`.* TO 'acore'@'127.0.0.1';
GRANT ALL PRIVILEGES ON `acore\_playerbots`.* TO 'acore'@'127.0.0.1';
~~~

Expect four `Query OK` responses. If a grant reports an error, resolve it before testing the login.

<details>
<summary>Resume a setup you started on this VM</summary>

Use the two read-only queries above to identify what exists. If the results include an unfamiliar database or account, pause and confirm which Debian machine you’re connected to.

For your own partial setup, run only the missing `CREATE` lines. If the local login already exists, keep its current password and use it for the login check. If the login is missing, run the `CREATE USER` line above.

Once the four databases and the login at `127.0.0.1` exist, repeat the four grants. Continue with the login check below.

</details>

### Test the server’s database login

At `mysql>`, enter `EXIT;` to return to the SSH terminal.

Test the login the server will use. At `Enter password:`, type `acore`, or use the existing password if you previously chose a different one and press Enter. Nothing appears while you type or paste it.

~~~bash
mysql --host=127.0.0.1 --port=3306 --user=acore --password -e 'SHOW DATABASES;'
~~~

Expect the four `acore_` databases in the list. MySQL also shows system databases such as `information_schema`. Continue once the server login works.

## 7. Set the server configuration

The three `.conf.dist` files are templates. The server reads the matching `.conf` files. Create those working copies first, then edit one file at a time.

### Create private working copies

Run this block from your regular SSH login. Only the commands inside the quoted block run as the service account. The copies are private and existing contents are preserved.

~~~bash
sudo -u azerothcore -H bash -c '
  cd /opt/azerothcore/env/dist/etc &&
  umask 077 &&
  cp --update=none authserver.conf.dist authserver.conf &&
  cp --update=none worldserver.conf.dist worldserver.conf &&
  cp --update=none modules/playerbots.conf.dist modules/playerbots.conf &&
  chmod 600 authserver.conf worldserver.conf modules/playerbots.conf &&
  ls -l authserver.conf worldserver.conf modules/playerbots.conf
'
~~~

Look for `-rw-------` and owner `azerothcore` on all three lines. If a template is missing, repeat the [installed file check](install.md#4-build-and-install-the-programs).

The copied templates already use the login from step 6. If you kept a custom password, edit the connection settings before continuing.

### Use an existing database password

If your local MySQL login already uses a custom password, keep it. Open the files using `wow-cfg-auth`, `wow-cfg-world`, and `wow-cfg-pb` in the SSH terminal. Replace only the fourth field in each matching database connection line with your existing password.

| File | Settings |
| --- | --- |
| `authserver.conf` | `LoginDatabaseInfo` |
| `worldserver.conf` | `LoginDatabaseInfo`, `WorldDatabaseInfo`, `CharacterDatabaseInfo` |
| `modules/playerbots.conf` | `PlayerbotsDatabaseInfo` |

Save and close each file, then continue with Playerbots.

### Edit Playerbots for the first start

~~~bash
wow-cfg-pb
~~~

Press Ctrl+W, type a setting name, then press Enter to find it. If the first match is a comment, press Alt+W for the next match. Set each value on its active line.

~~~ini
Playerbots.Enabled = 1
Playerbots.RandomBotAutologin = 1
Playerbots.MinRandomBots = 25
Playerbots.MaxRandomBots = 50
~~~

This is the modest starting range tested in the VM. Random bots log in automatically when autologin is enabled. To turn automatic logins off, set `Playerbots.RandomBotAutologin = 0` and both counts to `0`. Keep `Playerbots.Enabled = 1` to summon party bots manually.

If a name is missing, check the matching installed `.conf.dist` file and your [recorded source revisions](install.md#record-the-source-revisions) before adding a setting. Leave the database updater settings as installed.

Press Ctrl+O, then Enter to save. Press Ctrl+X to exit Nano.

The default `DataDir = "."` uses the working directory. The startup shortcut sets that directory to `env/dist/bin`. If you changed the data location, use `wow-cfg-world` to set `DataDir` before starting.

### Configure any optional modules

Skip this subsection if you built only Playerbots. For each chosen module, run its own block. Each block creates a private working copy from the installed template and preserves existing contents.

~~~bash
sudo -u azerothcore -H bash -c '
  cd /opt/azerothcore/env/dist/etc/modules &&
  umask 077 &&
  cp --update=none mod_ahbot.conf.dist mod_ahbot.conf &&
  chmod 600 mod_ahbot.conf
'
~~~

For Auction House Bot Plus, leave the seller disabled until you have created a regular character to serve as the auction seller. Use `wow-conf mod_ahbot` to enter its character GUID in `AuctionHouseBot.GUIDs` and set `AuctionHouseBot.EnableSeller = true`. Leave the buyer off for the first test. Keep that character separate from Playerbots.

~~~bash
sudo -u azerothcore -H bash -c '
  cd /opt/azerothcore/env/dist/etc/modules &&
  umask 077 &&
  cp --update=none transmog.conf.dist transmog.conf &&
  chmod 600 transmog.conf
'
~~~

For Transmog, leave the default settings or open them with `wow-conf transmog`. Leave database updates enabled so worldserver can apply the module SQL. After the realm starts, a GM can place the transmog NPC with `.npc add 190010`.

You can pause here with the configuration saved and both programs stopped.

## 8. Start the server and check Playerbots

Authserver handles login and realm selection. Start it, then attach to its tmux console to watch database initialization.

~~~bash
wow-start-auth
~~~

~~~bash
wow-auth
~~~

Read any prompt before confirming. The database name should match one you created in step 6. Once authserver is listening, detach with Ctrl+B, then D. Start worldserver and attach from the SSH terminal.

~~~bash
wow-start-world
~~~

~~~bash
wow-world
~~~

Watch for `World Initialized In` and `PlayerbotWorldThreadProcessor initialized`. Launch confirmation only means the process is present.

If a program exits with an error, open its console to read the retained output. After correcting the error, use the cleanup command printed when you retry startup and it detects the dead pane. Run only the command for the dead console you inspected, then retry the corresponding shortcut.

### Check it worked

Detach with `Ctrl+B`, then `D`. The server keeps running while you check both processes from the SSH terminal.

~~~bash
wow-status
~~~

Expect `wow-auth` and `wow-world`, both processes running, and TCP listeners on ports `3724` and `8085`. Before your first backup, the backup directory can be absent and its status can show `unknown`. If you want to see the `wow-world` console again, run `wow-world` from the SSH terminal.

## If a step fails

| Symptom | What to check |
| --- | --- |
| APT cannot find MySQL 8.4 or reports a signing error | If you installed Oracle’s setup package, run `sudo dpkg-reconfigure mysql-apt-config` and select `mysql-8.4-lts` again. For a signing error, check Oracle’s current setup package. Save the output of `sudo apt-get update --error-on=any` and `apt-cache policy mysql-server libmysqlclient-dev`. Resolve the repository error before installing packages. |
| MySQL fails to start after the configuration edit | Run `sudo journalctl -u mysql -n 40 --no-pager` in the SSH terminal. If the first error names an unknown option, check its spelling and that it sits under `[mysqld]`. Correct the line and retry the restart. |
| The compiler is killed | Check free disk space and available RAM. If Debian ran out of memory, retry the build with `--parallel 1` using the same build directory. |
| The server reports `Access denied` or `Unknown database` | Repeat the TCP login check in step 6. Verify the corresponding database name and all live connection settings. Remove passwords before sharing output. |
| The server reports missing or incompatible data files | Check the four data directories and the configured `DataDir`. Compare the data release with the core revision. |
| A Playerbots table is missing or the module does not initialize | Check the module appeared during CMake configuration, the live module configuration exists, and database updates are enabled. Save the first SQL error and the two source revisions before attempting manual imports. |
| A tmux session exists but its process is missing | Use the matching console shortcut and read the output. If the pane is marked dead, inspect the startup error and follow the cleanup instruction above. |

### Still stuck

Save the command, the first error, the Debian and MySQL versions, and both source revisions. Remove passwords and other secrets before sharing output.

## Next step

Once the process, port, and console checks pass, continue to [Connect the Windows client and enter the realm](first-play.md).

## Sources

- [Oracle’s MySQL APT setup and local administrator login](https://dev.mysql.com/doc/refman/8.4/en/linux-installation-apt-repo.html)
- [MySQL database grants](https://dev.mysql.com/doc/refman/8.4/en/grant.html)
- [authserver.conf.dist at the recorded revision](https://github.com/mod-playerbots/azerothcore-wotlk/blob/be923cbc45c3f1fab657f91d51fda999f6b81cc5/src/server/apps/authserver/authserver.conf.dist)
- [worldserver.conf.dist at the recorded revision](https://github.com/mod-playerbots/azerothcore-wotlk/blob/be923cbc45c3f1fab657f91d51fda999f6b81cc5/src/server/apps/worldserver/worldserver.conf.dist)
- [playerbots.conf.dist at the recorded revision](https://github.com/mod-playerbots/mod-playerbots/blob/63a27bf038a2215dc96d82b6a4b5027d4e8e9273/conf/playerbots.conf.dist)
