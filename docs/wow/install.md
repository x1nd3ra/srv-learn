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

Add Oracle’s MySQL 8.4 LTS source so APT can verify the packages. If you already added Oracle’s source on this VM, go to the package candidate check below.

Download Oracle’s signing key, then display its fingerprint.

~~~bash
wget -O "$HOME/mysql-repo-key.asc" https://repo.mysql.com/RPM-GPG-KEY-mysql-2025
~~~

~~~bash
gpg --show-keys --fingerprint "$HOME/mysql-repo-key.asc"
~~~

Under **MySQL Release Engineering**, expect the fingerprint below. Compare all 40 characters before continuing. If the download fails, the fingerprint differs, or GnuPG reports an expired key, stop and check Oracle’s current key before installing it. [Oracle’s MySQL signing key documentation](https://dev.mysql.com/doc/refman/8.4/en/checking-gpg-signature.html)

~~~text
BCA4 3417 C3B4 85DD 128E  C6D4 B7B3 B788 A8D3 785C
~~~

After the fingerprint matches, create the key directory and install the key.

~~~bash
sudo install -d -m 0755 /etc/apt/keyrings &&
  sudo install -m 0644 "$HOME/mysql-repo-key.asc" /etc/apt/keyrings/mysql.asc
~~~

Add the source file. `Signed-By` tells APT which key can authenticate this source. [Debian APT source format](https://manpages.debian.org/trixie/apt/sources.list.5.en.html)

~~~bash
sudo tee /etc/apt/sources.list.d/mysql-8.4.sources >/dev/null <<'EOF'
Types: deb
URIs: https://repo.mysql.com/apt/debian/
Suites: trixie
Components: mysql-8.4-lts
Architectures: amd64
Signed-By: /etc/apt/keyrings/mysql.asc BCA43417C3B485DD128EC6D4B7B3B788A8D3785C
EOF
~~~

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

Leaving the field blank lets you administer MySQL locally with `sudo mysql`. Save that command under `MySQL administrator` in your password manager. You will generate a separate password for AzerothCore in step 6.

Once the installer returns to Bash, check the service and version.

~~~bash
systemctl is-active mysql
~~~

Once the service reports `active`, check the version.

~~~bash
sudo mysql -e 'SELECT VERSION();'
~~~

Expect `active` and a server version starting with `8.4.`. If MySQL asks for a root password because you set one, save it under `MySQL root` in your password manager. Add `-p` to the MySQL administrator commands and enter that password at the prompt. [MySQL APT installation manual](https://dev.mysql.com/doc/refman/8.4/en/linux-installation-apt-repo.html)

### Keep the database local and limit log growth

Bind MySQL to loopback so only programs on Debian can connect. The standalone setup uses `skip-log-bin` to limit log growth. Keep binary logging enabled if you use replication or need to restore changes made after your most recent backup. [MySQL binary logging options](https://dev.mysql.com/doc/refman/8.4/en/replication-options-binary-log.html)

Open the MySQL settings in Nano.

~~~bash
sudo nano /etc/mysql/my.cnf
~~~

In Nano, go to the bottom and paste these four lines together.

~~~ini
[mysqld]
bind-address = 127.0.0.1
mysqlx-bind-address = 127.0.0.1
skip-log-bin
~~~

Save with `Ctrl+O`, press `Enter` to confirm the filename, then exit with `Ctrl+X`.

**Warning** Restarting MySQL disconnects its clients. Complete this step before starting the game server.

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

Expect `active`, `127.0.0.1:3306`, and `binary_logging` equal to `0` for the standalone setup. If MySQL's optional X Protocol port `33060` is present, it should also use loopback. Stop here if either MySQL port listens on all interfaces or the service fails to start.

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

Check the branches in your **Debian SSH session**. Expect `Playerbot` followed by `master`.

~~~bash
sudo -u azerothcore -H git -C /opt/azerothcore/src branch --show-current
sudo -u azerothcore -H git -C /opt/azerothcore/src/modules/mod-playerbots branch --show-current
~~~

If Git reports a missing directory, check the output of the corresponding clone command above. Before building, [record the two source revisions](#record-the-source-revisions). The branch names stay the same as their commits advance. [Playerbots installation guide](https://github.com/mod-playerbots/mod-playerbots/wiki/Installation-Guide)

## 4. Build and install the programs

CMake reads from `src`, builds in `build`, and installs the programs and configuration templates in `env/dist`.

~~~bash
sudo -u azerothcore -H cmake -S /opt/azerothcore/src -B /opt/azerothcore/build \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX=/opt/azerothcore/env/dist \
  -DCMAKE_C_COMPILER=/usr/bin/clang \
  -DCMAKE_CXX_COMPILER=/usr/bin/clang++ \
  -DSCRIPTS=static -DMODULES=static
~~~

Look for `Configuring done` and `Generating done`. Check that the module list includes `mod-playerbots` before compiling. The static settings build the scripts and module into the server programs. [AzerothCore Linux build instructions](https://www.azerothcore.org/wiki/linux-core-installation)

Once CMake lists `mod-playerbots`, start the build. Keep the SSH window open. Allow two hours or more on a VM, and expect progress to stay on one line while a large file compiles. Two parallel jobs limit how much memory the compiler uses at once.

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

### Generate and save the password

Generate the password for the server’s MySQL login.

~~~bash
openssl rand -hex 24
~~~

Save the output under `AzerothCore database login` in your password manager. Include the Debian hostname and MySQL username `acore`. Keep the entry open for the login test and configuration.

### Open MySQL

Open MySQL as the administrator. This command keeps what you type, including the new password, out of the MySQL history file.

~~~bash
sudo env MYSQL_HISTFILE=/dev/null mysql
~~~

Wait for the `mysql>` prompt. Run the SQL below at that prompt, with the semicolon at the end of each statement.

### Create the databases

At the `mysql>` prompt, run the blocks in order. After each one, check for `Query OK`. If a database or user already exists, see the resume instructions below.

~~~sql
CREATE DATABASE acore_auth DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
~~~

~~~sql
CREATE DATABASE acore_characters DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
~~~

~~~sql
CREATE DATABASE acore_world DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
~~~

~~~sql
CREATE DATABASE acore_playerbots DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
~~~

<details>
<summary>Resume after a database already exists</summary>

At `mysql>`, run `SHOW DATABASES;`. On the fresh host you have been setting up, compare the four `acore_` names in the table above with the output. Run only the CREATE statements for names that are missing. If you are unsure where an existing database came from, stop and check before using it.

If you already created the `acore` login in this walkthrough, keep the password you saved, skip CREATE USER, and run the four grants again. Then test the login below.

</details>

### Create the login and grant access

In the next command, replace only `YOUR_DATABASE_PASSWORD` with the generated password saved under `AzerothCore database login`. Keep the single quotes and the final semicolon. Run the edited command at `mysql>` and wait for `Query OK`.

~~~sql
CREATE USER 'acore'@'127.0.0.1' IDENTIFIED BY 'YOUR_DATABASE_PASSWORD';
~~~

Check for `Query OK` after each grant before moving to the next.

~~~sql
GRANT ALL PRIVILEGES ON acore_auth.* TO 'acore'@'127.0.0.1';
~~~

~~~sql
GRANT ALL PRIVILEGES ON acore_characters.* TO 'acore'@'127.0.0.1';
~~~

~~~sql
GRANT ALL PRIVILEGES ON acore_world.* TO 'acore'@'127.0.0.1';
~~~

~~~sql
GRANT ALL PRIVILEGES ON acore_playerbots.* TO 'acore'@'127.0.0.1';
~~~

### Test the game server’s database login

At `mysql>`, enter `EXIT;` to return to the SSH terminal.

Test the login the server will use. At `Enter password:`, paste the saved database password and press Enter. Nothing appears while you type or paste it.

~~~bash
mysql --host=127.0.0.1 --port=3306 --user=acore --password -e 'SHOW DATABASES;'
~~~

Expect the four `acore_` databases in the list. MySQL also shows system databases such as `information_schema`. Continue once the server login works.

## 7. Set the server configuration

Run the configuration helper before starting the server. It creates the three live files from the installed templates and sets the database connections, the data path, and the initial bot population. If the files exist, it preserves the other settings.

This block downloads the helper at a fixed revision and runs it only after the download succeeds. At `AzerothCore database password:`, paste the password from step 6. The prompt keeps it hidden. If `sudo` asks for a password first, use your Debian login password.

~~~bash
(
  wow_config_script=$(mktemp) || exit 1
  trap 'rm -f "$wow_config_script"' EXIT
  wget -O "$wow_config_script" https://raw.githubusercontent.com/x1nd3ra/server-lab/01ee2027f97d3bf12ba34582c9deb9d2202065d6/scripts/wow/wow-configure.py &&
  sudo -u azerothcore -H python3 - < "$wow_config_script"
)
~~~

Look for three `Configured` lines. The helper checks each setting before replacing files, keeps database update settings, and makes the resulting files private to the service account. Random bots start disabled and you can still invite a party bot. If a template is missing, check the installed files in step 4.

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

The time will vary. The second line confirms that Playerbots started. If the console returns to Bash before you see these messages, save the first error before trying again.

### Check it worked

Detach with `Ctrl+B`, then `D`. The server keeps running while you check both processes from the SSH terminal.

~~~bash
sudo -u azerothcore -H tmux list-sessions
ps -C authserver,worldserver -o user:16,pid,comm
sudo ss -ltnp '( sport = :3724 or sport = :8085 )'
~~~

Expect `wow-auth` and `wow-world`, both processes owned by `azerothcore`, and TCP listeners on ports `3724` and `8085`. If you want to see the world console again, run `sudo -u azerothcore -H tmux attach -t wow-world` from the Debian SSH session.

## If a step fails

| Symptom | What to check |
| --- | --- |
| APT cannot find MySQL 8.4 or reports a signing error | Check the signing key fingerprint and the source fields in **Add the MySQL 8.4 LTS repository**. Save the output of `sudo apt-get update --error-on=any` and `apt-cache policy mysql-server libmysqlclient-dev`. Resolve the repository error before installing packages. |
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

## Sources

- [Pinned configuration helper](https://github.com/x1nd3ra/server-lab/blob/01ee2027f97d3bf12ba34582c9deb9d2202065d6/scripts/wow/wow-configure.py)
