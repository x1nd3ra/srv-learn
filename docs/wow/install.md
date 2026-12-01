# Install AzerothCore and Playerbots on Debian 13

Build AzerothCore, set up its databases, and start the server. In the next chapter you will connect from Windows and enter the world.

## Short version

Check SSH and the Windows client, then install MySQL and the build tools. Clone and build AzerothCore and Playerbots, add the game data, then create the databases and configure the server. Start both programs and check that they are listening before opening the game.

## Before you start

Use a fresh Debian 13 `amd64` machine with internet access. If your Debian machine already holds a server or databases you want to keep, use a separate VM for this walkthrough. On Windows, check that your Wrath of the Lich King client shows version `3.3.5a` on its login screen.

Start in the SSH terminal as your regular Debian user. Copy one command block at a time. Lines ending in a backslash continue the same command. Blocks marked as output or file contents show what to look for or edit.

## 1. Check the Debian host

Start with a working SSH login and `sudo`. [VirtualBox connection steps](../debian/virtualbox.md#3-connect-from-windows)

~~~bash
sudo whoami
~~~

~~~bash
cat /etc/os-release
dpkg --print-architecture
df -h /opt /var/lib
free -h
~~~

Look for `root`, Debian 13, and `amd64`, followed by disk space and memory. [VirtualBox settings](../debian/virtualbox.md#1-create-the-vm)

## 2. Install the build tools and MySQL

Git downloads the source. CMake prepares it for Clang, which builds the server programs. MySQL stores the realm, accounts, and characters.

Refresh the package list. Once that succeeds, install the build tools and read the package list before confirming.

~~~bash
sudo apt update
~~~

~~~bash
sudo apt install ca-certificates curl wget gnupg openssl python3 git cmake make gcc g++ clang libssl-dev libbz2-dev libreadline-dev libncurses-dev libboost-all-dev libjemalloc-dev unzip nano tmux
~~~

### Add the MySQL 8.4 LTS repository

Oracle’s setup package adds the package source and its signing key. If this VM already has an Oracle MySQL source, skip the download and start at the package list refresh below.

In the SSH terminal, download the setup package from Oracle. The menu opens during installation.

~~~bash
wget -O "$HOME/mysql-apt-config.deb" https://repo.mysql.com/apt/debian/pool/mysql-apt-config/m/mysql-apt-config/mysql-apt-config_0.8.40-1_all.deb &&
  sudo apt install "$HOME/mysql-apt-config.deb"
~~~

1. Open the server version entry and choose `mysql-8.4-lts`.
2. Back in the main menu, check that the server entry shows 8.4 LTS.
3. Select **Ok** and press Enter to save. You’re back in the SSH terminal when the menu closes.

If the download is unavailable, check the filename on [Oracle’s APT download page](https://dev.mysql.com/downloads/repo/apt/) before retrying.

Refresh the package list. If APT accepts the source, check the two candidates.

~~~bash
sudo apt-get update --error-on=any
~~~

~~~bash
apt-cache policy mysql-server libmysqlclient-dev
~~~

Both **Candidate** versions should start with `8.4.`. Under each candidate’s version table entry, look for `repo.mysql.com` and `trixie/mysql-8.4-lts`. If APT reports a signing error or either candidate differs, stop before installing MySQL and save the output from both commands. [Oracle’s Debian 13 repository](https://repo.mysql.com/apt/debian/dists/trixie/)

### Install MySQL

If **Configuring mysql-community-server** asks for a root password, leave it blank and press Enter. Leave the confirmation blank if it appears.

~~~bash
sudo apt install mysql-server libmysqlclient-dev
~~~

With the field blank, MySQL uses your local Debian administrator identity. Run `sudo mysql` when the guide asks you to administer the databases. If `sudo` asks for a password, enter your Debian login password.

Once the installer closes, check that the service is running.

~~~bash
systemctl is-active mysql
~~~

Once the service reports `active`, check the version.

~~~bash
sudo mysql -e 'SELECT VERSION();'
~~~

Look for a server version starting with `8.4.`. If you deliberately set a MySQL root password, add `-p` to the administrator’s MySQL command and enter that password when prompted.

### Keep the database local and limit log growth

Bind MySQL to loopback so only programs on Debian can connect. The standalone setup uses `skip-log-bin` to limit log growth. Keep binary logging enabled if you use replication or need to restore changes made after your most recent backup. [MySQL binary logging options](https://dev.mysql.com/doc/refman/8.4/en/replication-options-binary-log.html)

Open the MySQL settings in Nano.

~~~bash
sudo nano /etc/mysql/my.cnf
~~~

In Nano, go to the bottom and add the settings below. If you chose to keep binary logging, omit the last line.

~~~ini
[mysqld]
bind-address = 127.0.0.1
mysqlx-bind-address = 127.0.0.1
skip-log-bin
~~~

Save with `Ctrl+O`, press `Enter` to confirm the filename, then exit with `Ctrl+X`.

**Warning:** Restarting MySQL disconnects its clients. Complete this step before starting the game server.

Restart MySQL. If the restart fails, see [If a step fails](#if-a-step-fails).

~~~bash
sudo systemctl restart mysql
~~~

Check the new settings.

~~~bash
systemctl is-active mysql
sudo ss -ltnp '( sport = :3306 or sport = :33060 )'
sudo mysql -e 'SELECT @@GLOBAL.log_bin AS binary_logging;'
~~~

Expect `active`, `127.0.0.1:3306`, and `binary_logging` equal to `0` with logging disabled (or `1` if you kept it enabled). If MySQL's optional X Protocol port `33060` is present, it should also use loopback. Stop here if either MySQL port listens on all interfaces or the service fails to start.

### Install the server shortcuts

In the SSH terminal as your regular Debian user, clone the tools into your home directory and select the revision used by this guide.

~~~bash
git clone https://github.com/x1nd3ra/server-lab.git "$HOME/server-lab" &&
  git -C "$HOME/server-lab" switch --detach 35cd159e60c597a162714ed3164c9aab774f08ca
~~~

If you already have that checkout, check its revision with `git -C "$HOME/server-lab" rev-parse HEAD` before continuing.

Install the archive and configuration scripts together.

~~~bash
sudo install -d -o root -g root -m 0755 /usr/local/lib/server-lab/wow &&
  sudo install -o root -g root -m 0644 \
    "$HOME"/server-lab/scripts/wow/wow-{archive-settings,backup,restore,config-update,config-overwrite,config-revert}.sh \
    /usr/local/lib/server-lab/wow/
~~~

Load the shortcuts in your current SSH session and open their reference.

~~~bash
source "$HOME/server-lab/scripts/wow/acore-admin.bash" &&
  wow-help
~~~

To load them automatically whenever you connect, open `nano ~/.bashrc` and add this line once at the end. Save with Ctrl+O, press Enter, then exit with Ctrl+X.

~~~bash
source "$HOME/server-lab/scripts/wow/acore-admin.bash"
~~~

If a later SSH session reports `command not found` for a `wow-*` command, run that source line again. Use `wow-help` whenever you need to look up a command.

## 3. Create the service account and get the source

The `azerothcore` service account owns the server files and runs both programs. You keep signing in as your regular user. If either directory or the account already exists, check that you are on the intended fresh Debian machine before continuing.

~~~bash
sudo useradd --system --user-group --create-home --home-dir /var/lib/azerothcore --shell /usr/sbin/nologin azerothcore &&
  sudo chmod 700 /var/lib/azerothcore &&
  sudo install -d -m 0700 -o azerothcore -g azerothcore /opt/azerothcore
~~~

~~~bash
getent passwd azerothcore
sudo ls -ld /opt/azerothcore /var/lib/azerothcore
~~~

Check that the account ends with `/var/lib/azerothcore:/usr/sbin/nologin` and that both directories belong to `azerothcore`.

Playerbots uses a modified version of AzerothCore. Clone its `Playerbot` branch first, then clone Playerbots into its `modules` directory.

~~~bash
sudo -u azerothcore -H git clone --branch Playerbot https://github.com/mod-playerbots/azerothcore-wotlk.git /opt/azerothcore/src
~~~

~~~bash
sudo -u azerothcore -H git clone --branch master https://github.com/mod-playerbots/mod-playerbots.git /opt/azerothcore/src/modules/mod-playerbots
~~~

Check the branches in the SSH terminal. Expect `Playerbot` followed by `master`.

~~~bash
sudo -u azerothcore -H git -C /opt/azerothcore/src branch --show-current
sudo -u azerothcore -H git -C /opt/azerothcore/src/modules/mod-playerbots branch --show-current
~~~

If Git reports a missing directory, check the output of the corresponding clone command above. Before building, [record the two source revisions](#record-the-source-revisions). The branch names stay the same as their commits advance. [Playerbots installation guide](https://github.com/mod-playerbots/mod-playerbots/wiki/Installation-Guide)

## 4. Build and install the programs

### Configure the first build

Run this command to prepare the build. CMake reads the source in `src` and writes the build instructions and saved settings to `build`. This selects Clang, a Release build, scripts and modules built into the programs, and `env/dist` as the install destination.

The first configuration creates `build/CMakeCache.txt`. The shortcuts need that file. For later builds, use `wow-build` to reuse compiled files where possible or `wow-compile` to clean and rebuild from the saved settings.

~~~bash
sudo -u azerothcore -H cmake -S /opt/azerothcore/src -B /opt/azerothcore/build \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX=/opt/azerothcore/env/dist \
  -DCMAKE_C_COMPILER=/usr/bin/clang \
  -DCMAKE_CXX_COMPILER=/usr/bin/clang++ \
  -DSCRIPTS=static -DMODULES=static
~~~

Look for `Configuring done` and `Generating done`. Check that the module list includes `mod-playerbots` before compiling. The static settings build the scripts and module into the server programs. [AzerothCore Linux build instructions](https://www.azerothcore.org/wiki/linux-core-installation)

### Compile and install

Once CMake lists `mod-playerbots`, start the build. The first command compiles the programs. If compilation succeeds, the second installs them and their configuration templates in `env/dist`. Keep the SSH window open. Allow two hours or more on a VM, and expect progress to stay on one line while a large file compiles. Two parallel jobs limit how much memory the compiler uses at once.

~~~bash
sudo -u azerothcore -H cmake --build /opt/azerothcore/build --parallel 2 &&
  sudo -u azerothcore -H cmake --install /opt/azerothcore/build
~~~

When both commands finish successfully, check the installed programs and templates.

~~~bash
sudo ls -l /opt/azerothcore/env/dist/bin/{authserver,worldserver}
sudo ls -l /opt/azerothcore/env/dist/etc/{authserver.conf.dist,worldserver.conf.dist,modules/playerbots.conf.dist}
~~~

Expect both programs and all three templates. Keep the source directory in place. The database updater reads SQL files from the checkout during startup.

You can pause here. The programs and templates stay on disk after you disconnect or shut down Debian. Reconnect and resume at step 5.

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

Expect all four directories directly inside `bin`. If the download or extraction fails, stop at this step and keep the output. If startup later reports a data version mismatch, check the data release required by the checked-out core.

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

### Test the game server’s database login

At `mysql>`, enter `EXIT;` to return to the SSH terminal.

Test the login the server will use. At `Enter password:`, type `acore`, or use the existing password if you previously chose a different one and press Enter. Nothing appears while you type or paste it.

~~~bash
mysql --host=127.0.0.1 --port=3306 --user=acore --password -e 'SHOW DATABASES;'
~~~

Expect the four `acore_` databases in the list. MySQL also shows system databases such as `information_schema`. Continue once the server login works.

## 7. Set the server configuration

The three `.conf.dist` files are templates. The server reads the matching `.conf` files. Create those working copies first, then edit one file at a time.

### Create private working copies

In the SSH terminal, open a shell as the service account. You’ll stay in this shell for all three edits.

~~~bash
sudo -u azerothcore -H bash
~~~

Move to the installed settings directory.

~~~bash
cd /opt/azerothcore/env/dist/etc && pwd
~~~

Once you see `/opt/azerothcore/env/dist/etc`, paste the next block together. The copies start private. Existing files keep their contents, and the final command restricts access to their owner.

~~~bash
umask 077 &&
  cp --update=none authserver.conf.dist authserver.conf &&
  cp --update=none worldserver.conf.dist worldserver.conf &&
  cp --update=none modules/playerbots.conf.dist modules/playerbots.conf &&
  chmod 600 authserver.conf worldserver.conf modules/playerbots.conf
~~~

Silence is normal. If a template is missing, stop and repeat the [installed file check](#4-build-and-install-the-programs). Otherwise, check the working copies before editing Playerbots.

~~~bash
ls -l authserver.conf worldserver.conf modules/playerbots.conf
~~~

Look for `-rw-------` and owner `azerothcore` on all three lines.

The copied templates already use the login from step 6. Continue to Playerbots. If you kept a different MySQL password from an earlier setup, see [Use an existing database password](#use-an-existing-database-password) first.

### Edit Playerbots for the first start

~~~bash
nano modules/playerbots.conf
~~~

Press Ctrl+F, type a setting name, then press Enter to find it. If the first match is a comment, press Alt+F for the next match. Set each value on its active line.

~~~ini
Playerbots.Enabled = 1
Playerbots.RandomBotAutologin = 0
Playerbots.MinRandomBots = 0
Playerbots.MaxRandomBots = 0
~~~

This first-start profile enables the module and leaves automatic random-bot population off. You can still invite a party bot in first play. Later, reopen this file in Nano to tune the population for your machine.

If a name is missing, check the matching installed `.conf.dist` file and your [recorded source revisions](#record-the-source-revisions) before adding a setting. Leave the database updater settings as installed.

Press Ctrl+O, then Enter to save. Press Ctrl+X to exit Nano. At the service account’s shell prompt, return to your regular SSH login.

~~~bash
exit
~~~

Check that your prompt shows your regular Debian username again. The `wow-*` shortcuts are loaded in that account’s shell.

You can pause here with the three files saved and both server programs stopped. Resume at step 8 in the SSH terminal as your regular Debian user.

## 8. Start the server and check Playerbots

`authserver` handles login and realm selection. `worldserver` runs the world. Open each in tmux so you can detach and return later. The commands open Bash without startup files so the console remains available if the program exits.

In the SSH terminal, open the `wow-auth` console.

~~~bash
sudo -u azerothcore -H tmux new-session -s wow-auth -c /opt/azerothcore/env/dist/bin /bin/bash --noprofile --norc -i
~~~

In the `wow-auth` console, start `authserver`.

~~~bash
./authserver --config /opt/azerothcore/env/dist/etc/authserver.conf
~~~

Wait for `authserver` to connect to `acore_auth` and finish any updates. If Bash reappears, the program exited. If it stays running, press `Ctrl+B`, release it, then press `D` to detach.

Back in the SSH terminal, open the `wow-world` console.

~~~bash
sudo -u azerothcore -H tmux new-session -s wow-world -c /opt/azerothcore/env/dist/bin /bin/bash --noprofile --norc -i
~~~

In the `wow-world` console, start `worldserver`.

~~~bash
./worldserver --config /opt/azerothcore/env/dist/etc/worldserver.conf
~~~

On the first start, the server fills the empty databases and loads the world. If it asks to populate a database, check that it is one of the four you created in step 6, then confirm.

Look for these lines. The elapsed time will vary.

~~~text
WORLD: World Initialized In 1 Minutes 15 Seconds
AC> PlayerbotWorldThreadProcessor initialized
~~~

The second line confirms that Playerbots started. If the console returns to Bash before you see these messages, save the first error before trying again.

### Check it worked

Detach with `Ctrl+B`, then `D`. The server keeps running while you check both processes from the SSH terminal.

~~~bash
wow-status
~~~

Expect `wow-auth` and `wow-world`, both processes owned by `azerothcore`, and TCP listeners on ports `3724` and `8085`. Before your first backup, the backup directory can be absent and its status can show `unknown`. If you want to see the world console again, run `wow-world` from the SSH terminal.

## If a step fails

| Symptom | What to check |
| --- | --- |
| APT cannot find MySQL 8.4 or reports a signing error | If you installed Oracle’s setup package, run `sudo dpkg-reconfigure mysql-apt-config` and select `mysql-8.4-lts` again. For a signing error, check Oracle’s current setup package. Save the output of `sudo apt-get update --error-on=any` and `apt-cache policy mysql-server libmysqlclient-dev`. Resolve the repository error before installing packages. |
| MySQL fails to start after the configuration edit | Run `sudo journalctl -u mysql -n 40 --no-pager` in the SSH terminal. If the first error names an unknown option, check its spelling and that it sits under `[mysqld]`. Correct the line and retry the restart. |
| The compiler is killed | Check free disk space and available RAM. If Debian ran out of memory, retry the build with `--parallel 1` using the same build directory. |
| The server reports `Access denied` or `Unknown database` | Repeat the TCP login check in step 6. Verify the corresponding database name and all live connection settings. Remove passwords before sharing output. |
| The server reports missing or incompatible data files | Check the four data directories and the configured `DataDir`. Compare the data release with the core revision. |
| A Playerbots table is missing or the module does not initialize | Check the module appeared during CMake configuration, the live module configuration exists, and database updates are enabled. Save the first SQL error and the two source revisions before attempting manual imports. |
| tmux reports `duplicate session` | From the SSH terminal, run `sudo -u azerothcore -H tmux attach -t wow-auth` or use `wow-world` for the world console. Start the program only if the console is at Bash. |
| A tmux session exists but its process is missing | Attach to the session and read the console. The shell stays open when the server process exits. |

### Record the source revisions

In the SSH terminal, run the revision checks. Save both revisions for the test record. If compilation fails, include them with the first build error.

~~~bash
sudo -u azerothcore -H git -C /opt/azerothcore/src rev-parse HEAD
sudo -u azerothcore -H git -C /opt/azerothcore/src/modules/mod-playerbots rev-parse HEAD
~~~

### Still stuck

Save the command, the first error, the Debian and MySQL versions, and both source revisions. Remove passwords and other secrets before sharing output.

## Next step

Once the process, port, and console checks pass, continue to [Connect the Windows client and enter the realm](first-play.md).

### Use an existing database password

If your local MySQL login already uses a custom password, keep it. In step 7, while in the service account shell in the configuration directory, open each file in Nano. Replace only the fourth field in each matching database connection line with your existing password.

| File | Settings |
| --- | --- |
| `authserver.conf` | `LoginDatabaseInfo` |
| `worldserver.conf` | `LoginDatabaseInfo`, `WorldDatabaseInfo`, `CharacterDatabaseInfo` |
| `modules/playerbots.conf` | `PlayerbotsDatabaseInfo` |

Save and close each file, then continue with step 7.

## Sources

- [Oracle’s MySQL APT setup and local administrator login](https://dev.mysql.com/doc/refman/8.4/en/linux-installation-apt-repo.html)
- [MySQL database grants](https://dev.mysql.com/doc/refman/8.4/en/grant.html)
- [authserver.conf.dist at the recorded revision](https://github.com/mod-playerbots/azerothcore-wotlk/blob/be923cbc45c3f1fab657f91d51fda999f6b81cc5/src/server/apps/authserver/authserver.conf.dist)
- [worldserver.conf.dist at the recorded revision](https://github.com/mod-playerbots/azerothcore-wotlk/blob/be923cbc45c3f1fab657f91d51fda999f6b81cc5/src/server/apps/worldserver/worldserver.conf.dist)
- [playerbots.conf.dist at the recorded revision](https://github.com/mod-playerbots/mod-playerbots/blob/63a27bf038a2215dc96d82b6a4b5027d4e8e9273/conf/playerbots.conf.dist)
