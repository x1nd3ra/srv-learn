# Install AzerothCore and Playerbots on Debian 13

By the end of this chapter, your Debian machine will be running a Wrath of the Lich King realm. One program handles logins. The other runs the world you will enter from Windows in the next chapter.

The longest wait is the build in step 4. Once it finishes, you can take a break before downloading the game data. The maintainer followed this route on a fresh Debian 13 VM through first login and adding a party bot.

Before you start, open your Wrath of the Lich King client on Windows and check that the login screen shows version `3.3.5a`. Reaching that screen is enough for now. You will connect the client to your realm after the server is running.

## 1. Check the Debian host

Start from the [SSH and sudo checkpoint](../debian/virtualbox.md#4-set-up-key-login). The same Debian commands apply to a VM and a dedicated machine. Use a fresh 64-bit Intel or AMD Debian 13 installation with internet access and room for the source, build, game data, and databases. If the host already runs AzerothCore or has MySQL or MariaDB data you want to keep, use a separate test VM for this walkthrough.

Run the Bash commands in your **Debian SSH session** as your regular Debian user. `sudo` gives an individual command administrator privileges. `sudo -u azerothcore -H` runs a command as the service account and uses that account's home directory. Follow the separate labels for the MySQL prompt and tmux consoles.

**Copying commands.** Run multi-command blocks one command at a time unless the step says **Paste the whole block**. Wait for the prompt to return and stop if a command fails. A Bash command spread over lines ending in a backslash is one command. Paste those lines together. Configuration blocks show what to edit in a file.

~~~bash
sudo whoami
cat /etc/os-release
dpkg --print-architecture
df -h /opt /var/lib
free -h
~~~

Check for `root`, Debian 13, and `amd64`. The last two commands show free disk space and available memory inside Debian. The [VirtualBox chapter](../debian/virtualbox.md#1-create-the-vm) gives example VM settings. The build uses two parallel jobs below. Lower the job count if Debian runs out of memory.

## 2. Install the build tools and MySQL

AzerothCore is built from source. Git downloads the source, CMake prepares the build, and Clang compiles the server programs. MySQL stores accounts, characters, and game data. Its development library also lets the build link the database client into the server.

In the **Debian SSH session**, run each command and wait for it to finish. Read the package list before confirming.

~~~bash
sudo apt update
sudo apt install ca-certificates curl wget gnupg openssl python3 git cmake make gcc g++ clang libssl-dev libbz2-dev libreadline-dev libncurses-dev libboost-all-dev libjemalloc-dev unzip nano tmux
~~~

### Choose MySQL 8.4

Use Oracle's MySQL APT repository for MySQL 8.4 LTS. APT is Debian's package manager. Choose the repository package filename listed on [MySQL's APT download page](https://dev.mysql.com/downloads/repo/apt/) and substitute it in the variable below. Check its authenticity using [MySQL's package signature instructions](https://dev.mysql.com/doc/refman/8.4/en/checking-gpg-signature.html) before installing it.

~~~bash
cd ~
mysql_repo_package='REPLACE_WITH_MYSQL_APT_CONFIG_FILENAME'
wget "https://dev.mysql.com/get/$mysql_repo_package"
~~~

After verifying the downloaded file, run the following command on its own in the **Debian SSH session**. The package installer can open a text menu in that same terminal.

~~~bash
sudo dpkg -i "./$mysql_repo_package"
~~~

In **Configuring mysql-apt-config**, look at **MySQL Server & Cluster**. If it shows **Currently selected: mysql-8.4-lts**, use the arrow keys to highlight the **Ok** row in the list and press `Enter` to save. If another series is selected, use the troubleshooting note below. If the installer returns to Bash without showing a menu, continue with the same check.

Back at the Debian prompt, run these commands one at a time.

~~~bash
sudo apt update
apt-cache policy mysql-server libmysqlclient-dev
~~~

Both **Candidate** versions should start with `8.4.`, and both should come from `trixie/mysql-8.4-lts`. Once they match, continue to **Install MySQL**.

<details>
<summary>Choose MySQL 8.4 LTS if another series is selected or the candidates are missing</summary>

If the menu has closed, reopen it from the Debian prompt.

~~~bash
sudo dpkg-reconfigure mysql-apt-config
~~~

1. Highlight **MySQL Server & Cluster** and press `Enter`.
2. Select `mysql-8.4-lts` and press `Enter`.
3. In the main list, highlight the **Ok** row and press `Enter`.
4. Back at the Debian prompt, repeat the two APT commands above. If either candidate still fails the check, stop before installing MySQL and save the output of both commands.

</details>

### Install MySQL

Run this command on its own. When **Configuring mysql-community-server** asks for a root password, **leave it blank and press `Enter`**. If it asks again, leave that field blank too.

~~~bash
sudo apt install mysql-server libmysqlclient-dev
~~~

Leaving the field blank lets you administer MySQL locally with `sudo mysql`. Save that command under **MySQL administrator** in your password manager. You will generate a separate password for AzerothCore in step 6.

Once the installer returns to Bash, check the service and version. **Paste the whole block.**

~~~bash
systemctl is-active mysql
sudo mysql -e 'SELECT VERSION();'
~~~

Expect `active` and a server version starting with `8.4.`. If MySQL asks for a root password because you set one, save it under **MySQL root** in your password manager. Add `-p` to the MySQL administrator commands and enter that password at the prompt. [MySQL APT installation manual](https://dev.mysql.com/doc/refman/8.4/en/linux-installation-apt-repo.html)

### Keep the database local and limit log growth

Keep MySQL on Debian's loopback address, which is reachable from Debian itself. This standalone setup disables binary logging with `skip-log-bin` to limit disk growth during imports and play. Binary logs record database changes for replication and point-in-time recovery. With logging disabled, the backup workflow restores to the time of a saved backup. Keep binary logging enabled if you use replication or rely on point-in-time recovery. [MySQL binary logging options](https://dev.mysql.com/doc/refman/8.4/en/replication-options-binary-log.html)

From your **Debian SSH session**, open the MySQL settings in Nano.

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

Restart MySQL on its own. If it reports an error, check the MySQL row in **If a step fails** before continuing.

~~~bash
sudo systemctl restart mysql
~~~

Check the new settings. **Paste the whole block.**

~~~bash
systemctl is-active mysql
sudo ss -ltnp '( sport = :3306 or sport = :33060 )'
sudo mysql -e 'SELECT @@GLOBAL.log_bin AS binary_logging;'
~~~

Expect `active`, `127.0.0.1:3306`, and `binary_logging` equal to `0` for the standalone setup. If MySQL's optional X Protocol port `33060` is present, it should also use loopback. Stop here if either MySQL port listens on all interfaces or the service fails to start.

## 3. Create the service account and get the source

The `azerothcore` account owns the server files and runs the game processes. You continue to sign in with your regular Debian account. The service account has no interactive login.

~~~bash
sudo useradd --system --user-group --create-home --home-dir /var/lib/azerothcore --shell /usr/sbin/nologin azerothcore
sudo chmod 700 /var/lib/azerothcore
sudo install -d -m 0700 -o azerothcore -g azerothcore /opt/azerothcore
getent passwd azerothcore
sudo ls -ld /opt/azerothcore /var/lib/azerothcore
~~~

Check that the account ends with `/var/lib/azerothcore:/usr/sbin/nologin` and both directories belong to `azerothcore`. If the account or installation already exists, stop and check whether you are on the fresh host intended for this chapter.

Playerbots needs its own fork of AzerothCore, a version with changes that the module depends on. Clone the fork's `Playerbot` branch into `/opt/azerothcore/src`. Put the Playerbots module inside its `modules` directory so the build can find it.

~~~bash
sudo -u azerothcore -H git clone --branch Playerbot https://github.com/mod-playerbots/azerothcore-wotlk.git /opt/azerothcore/src
sudo -u azerothcore -H git clone --branch master https://github.com/mod-playerbots/mod-playerbots.git /opt/azerothcore/src/modules/mod-playerbots
~~~

Check the two source checkouts in your **Debian SSH session**. These checks use the source under `/opt/azerothcore/src` and work without a `server-lab` checkout.

Check the core. Expect `Playerbot` on the first line and the exact Git revision on the second. **Paste the whole block.**

~~~bash
sudo -u azerothcore -H git -C /opt/azerothcore/src branch --show-current
sudo -u azerothcore -H git -C /opt/azerothcore/src rev-parse HEAD
~~~

Check the module. Expect `master` on the first line and the module revision on the second. **Paste the whole block.**

~~~bash
sudo -u azerothcore -H git -C /opt/azerothcore/src/modules/mod-playerbots branch --show-current
sudo -u azerothcore -H git -C /opt/azerothcore/src/modules/mod-playerbots rev-parse HEAD
~~~

Save both revision lines with any test results. Branch contents can change between installs. If Git reports a missing directory under `/opt/azerothcore/src`, return to the corresponding clone command above and check its output. [Playerbots installation guide](https://github.com/mod-playerbots/mod-playerbots/wiki/Installation-Guide)

## 4. Build and install the programs

The source stays in `src`. CMake puts temporary build files in `build` and installs the finished programs and configuration templates in `env/dist`. Run the following in your **Debian SSH session**. **Paste the whole block.** The backslashes join these lines into one CMake command.

~~~bash
sudo -u azerothcore -H cmake -S /opt/azerothcore/src -B /opt/azerothcore/build \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX=/opt/azerothcore/env/dist \
  -DCMAKE_C_COMPILER=/usr/bin/clang \
  -DCMAKE_CXX_COMPILER=/usr/bin/clang++ \
  -DSCRIPTS=static -DMODULES=static
~~~

Look for `Configuring done` and `Generating done`. Check that the module list includes `mod-playerbots` before compiling. The static settings build the scripts and module into the server programs. [AzerothCore Linux build instructions](https://www.azerothcore.org/wiki/linux-core-installation)

Once CMake has finished and you have confirmed that it found `mod-playerbots`, **paste the whole block**. Keep the SSH window open. The second command runs automatically when compilation succeeds. On the maintainer's dedicated machine, compilation took roughly an hour to an hour and a half. Progress can stay on one line while Clang compiles a large file.

~~~bash
sudo -u azerothcore -H cmake --build /opt/azerothcore/build --parallel 2 &&
  sudo -u azerothcore -H cmake --install /opt/azerothcore/build
~~~

When both commands finish successfully, check the installed programs and templates. **Paste the whole block.**

~~~bash
sudo ls -l /opt/azerothcore/env/dist/bin/{authserver,worldserver}
sudo ls -l /opt/azerothcore/env/dist/etc/{authserver.conf.dist,worldserver.conf.dist,modules/playerbots.conf.dist}
~~~

Expect both programs and all three templates. Keep the source directory in place. The database updater reads SQL files from the checkout during startup.

## 5. Add the server-side game data

The server uses extracted files for maps, movement, and game definitions. Playerbots needs the English US (`enUS`) spell data on Debian. The language of the Windows game client can differ.

If you installed the build tools from an earlier revision of this guide, install `curl` first with `sudo apt install curl`.

In your **Debian SSH session**, paste this command as a whole. The download runs as the service account and extracts the files directly into the installed server's data directory. Wait until it returns to Bash.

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
sudo -u azerothcore -H unzip -n /var/lib/azerothcore/Data.zip -d /opt/azerothcore/env/dist/bin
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

Run this in your **Debian SSH session** to generate the password for `acore`.

~~~bash
openssl rand -hex 24
~~~

Save the single line of output under **AzerothCore database login** in your password manager. Record the Debian hostname and username `acore` with it. Keep that entry open. You will use it to create the login, test it, and configure the game server.

### Open MySQL

In your **Debian SSH session**, run this at the usual Bash prompt ending in `$`. It opens MySQL as administrator and skips saving these commands to the MySQL history file.

~~~bash
sudo env MYSQL_HISTFILE=/dev/null mysql
~~~

Wait for the `mysql>` prompt. Run the SQL below at that prompt, with the semicolon at the end of each statement.

### Create the databases

Run each line separately. Wait for `Query OK` and the next `mysql>` prompt. Stop if you get an error. If a database or user already exists, check that you are on the intended fresh host and whether you already ran part of this step.

~~~sql
CREATE DATABASE acore_auth DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE acore_characters DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE acore_world DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE acore_playerbots DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
~~~

### Create the login and grant access

In the next command, replace only `YOUR_DATABASE_PASSWORD` with the generated password saved under **AzerothCore database login**. Keep the single quotes and the final semicolon. Run the edited command at `mysql>` and wait for `Query OK`.

~~~sql
CREATE USER 'acore'@'127.0.0.1' IDENTIFIED BY 'YOUR_DATABASE_PASSWORD';
~~~

Still at `mysql>`, run each grant separately and wait for `Query OK` after each one.

~~~sql
GRANT ALL PRIVILEGES ON acore_auth.* TO 'acore'@'127.0.0.1';
GRANT ALL PRIVILEGES ON acore_characters.* TO 'acore'@'127.0.0.1';
GRANT ALL PRIVILEGES ON acore_world.* TO 'acore'@'127.0.0.1';
GRANT ALL PRIVILEGES ON acore_playerbots.* TO 'acore'@'127.0.0.1';
~~~

### Test the game server’s database login

At `mysql>`, enter `EXIT;`. Wait for the Debian Bash prompt ending in `# Install AzerothCore and Playerbots on Debian 13

By the end of this chapter, your Debian machine will be running a Wrath of the Lich King realm. One program handles logins. The other runs the world you will enter from Windows in the next chapter.

The longest wait is the build in step 4. Once it finishes, you can take a break before downloading the game data. The maintainer followed this route on a fresh Debian 13 VM through first login and adding a party bot.

Before you start, open your Wrath of the Lich King client on Windows and check that the login screen shows version `3.3.5a`. Reaching that screen is enough for now. You will connect the client to your realm after the server is running.

## 1. Check the Debian host

Start from the [SSH and sudo checkpoint](../debian/virtualbox.md#4-set-up-key-login). The same Debian commands apply to a VM and a dedicated machine. Use a fresh 64-bit Intel or AMD Debian 13 installation with internet access and room for the source, build, game data, and databases. If the host already runs AzerothCore or has MySQL or MariaDB data you want to keep, use a separate test VM for this walkthrough.

Run the Bash commands in your **Debian SSH session** as your regular Debian user. `sudo` gives an individual command administrator privileges. `sudo -u azerothcore -H` runs a command as the service account and uses that account's home directory. Follow the separate labels for the MySQL prompt and tmux consoles.

**Copying commands.** Run multi-command blocks one command at a time unless the step says **Paste the whole block**. Wait for the prompt to return and stop if a command fails. A Bash command spread over lines ending in a backslash is one command. Paste those lines together. Configuration blocks show what to edit in a file.

~~~bash
sudo whoami
cat /etc/os-release
dpkg --print-architecture
df -h /opt /var/lib
free -h
~~~

Check for `root`, Debian 13, and `amd64`. The last two commands show free disk space and available memory inside Debian. The [VirtualBox chapter](../debian/virtualbox.md#1-create-the-vm) gives example VM settings. The build uses two parallel jobs below. Lower the job count if Debian runs out of memory.

## 2. Install the build tools and MySQL

AzerothCore is built from source. Git downloads the source, CMake prepares the build, and Clang compiles the server programs. MySQL stores accounts, characters, and game data. Its development library also lets the build link the database client into the server.

In the **Debian SSH session**, run each command and wait for it to finish. Read the package list before confirming.

~~~bash
sudo apt update
sudo apt install ca-certificates curl wget gnupg openssl python3 git cmake make gcc g++ clang libssl-dev libbz2-dev libreadline-dev libncurses-dev libboost-all-dev libjemalloc-dev unzip nano tmux
~~~

### Choose MySQL 8.4

Use Oracle's MySQL APT repository for MySQL 8.4 LTS. APT is Debian's package manager. Choose the repository package filename listed on [MySQL's APT download page](https://dev.mysql.com/downloads/repo/apt/) and substitute it in the variable below. Check its authenticity using [MySQL's package signature instructions](https://dev.mysql.com/doc/refman/8.4/en/checking-gpg-signature.html) before installing it.

~~~bash
cd ~
mysql_repo_package='REPLACE_WITH_MYSQL_APT_CONFIG_FILENAME'
wget "https://dev.mysql.com/get/$mysql_repo_package"
~~~

After verifying the downloaded file, run the following command on its own in the **Debian SSH session**. The package installer can open a text menu in that same terminal.

~~~bash
sudo dpkg -i "./$mysql_repo_package"
~~~

In **Configuring mysql-apt-config**, look at **MySQL Server & Cluster**. If it shows **Currently selected: mysql-8.4-lts**, use the arrow keys to highlight the **Ok** row in the list and press `Enter` to save. If another series is selected, use the troubleshooting note below. If the installer returns to Bash without showing a menu, continue with the same check.

Back at the Debian prompt, run these commands one at a time.

~~~bash
sudo apt update
apt-cache policy mysql-server libmysqlclient-dev
~~~

Both **Candidate** versions should start with `8.4.`, and both should come from `trixie/mysql-8.4-lts`. Once they match, continue to **Install MySQL**.

<details>
<summary>Choose MySQL 8.4 LTS if another series is selected or the candidates are missing</summary>

If the menu has closed, reopen it from the Debian prompt.

~~~bash
sudo dpkg-reconfigure mysql-apt-config
~~~

1. Highlight **MySQL Server & Cluster** and press `Enter`.
2. Select `mysql-8.4-lts` and press `Enter`.
3. In the main list, highlight the **Ok** row and press `Enter`.
4. Back at the Debian prompt, repeat the two APT commands above. If either candidate still fails the check, stop before installing MySQL and save the output of both commands.

</details>

### Install MySQL

Run this command on its own. When **Configuring mysql-community-server** asks for a root password, **leave it blank and press `Enter`**. If it asks again, leave that field blank too.

~~~bash
sudo apt install mysql-server libmysqlclient-dev
~~~

Leaving the field blank lets you administer MySQL locally with `sudo mysql`. Save that command under **MySQL administrator** in your password manager. You will generate a separate password for AzerothCore in step 6.

Once the installer returns to Bash, check the service and version. **Paste the whole block.**

~~~bash
systemctl is-active mysql
sudo mysql -e 'SELECT VERSION();'
~~~

Expect `active` and a server version starting with `8.4.`. If MySQL asks for a root password because you set one, save it under **MySQL root** in your password manager. Add `-p` to the MySQL administrator commands and enter that password at the prompt. [MySQL APT installation manual](https://dev.mysql.com/doc/refman/8.4/en/linux-installation-apt-repo.html)

### Keep the database local and limit log growth

Keep MySQL on Debian's loopback address, which is reachable from Debian itself. This standalone setup disables binary logging with `skip-log-bin` to limit disk growth during imports and play. Binary logs record database changes for replication and point-in-time recovery. With logging disabled, the backup workflow restores to the time of a saved backup. Keep binary logging enabled if you use replication or rely on point-in-time recovery. [MySQL binary logging options](https://dev.mysql.com/doc/refman/8.4/en/replication-options-binary-log.html)

From your **Debian SSH session**, open the MySQL settings in Nano.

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

Restart MySQL on its own. If it reports an error, check the MySQL row in **If a step fails** before continuing.

~~~bash
sudo systemctl restart mysql
~~~

Check the new settings. **Paste the whole block.**

~~~bash
systemctl is-active mysql
sudo ss -ltnp '( sport = :3306 or sport = :33060 )'
sudo mysql -e 'SELECT @@GLOBAL.log_bin AS binary_logging;'
~~~

Expect `active`, `127.0.0.1:3306`, and `binary_logging` equal to `0` for the standalone setup. If MySQL's optional X Protocol port `33060` is present, it should also use loopback. Stop here if either MySQL port listens on all interfaces or the service fails to start.

## 3. Create the service account and get the source

The `azerothcore` account owns the server files and runs the game processes. You continue to sign in with your regular Debian account. The service account has no interactive login.

~~~bash
sudo useradd --system --user-group --create-home --home-dir /var/lib/azerothcore --shell /usr/sbin/nologin azerothcore
sudo chmod 700 /var/lib/azerothcore
sudo install -d -m 0700 -o azerothcore -g azerothcore /opt/azerothcore
getent passwd azerothcore
sudo ls -ld /opt/azerothcore /var/lib/azerothcore
~~~

Check that the account ends with `/var/lib/azerothcore:/usr/sbin/nologin` and both directories belong to `azerothcore`. If the account or installation already exists, stop and check whether you are on the fresh host intended for this chapter.

Playerbots needs its own fork of AzerothCore, a version with changes that the module depends on. Clone the fork's `Playerbot` branch into `/opt/azerothcore/src`. Put the Playerbots module inside its `modules` directory so the build can find it.

~~~bash
sudo -u azerothcore -H git clone --branch Playerbot https://github.com/mod-playerbots/azerothcore-wotlk.git /opt/azerothcore/src
sudo -u azerothcore -H git clone --branch master https://github.com/mod-playerbots/mod-playerbots.git /opt/azerothcore/src/modules/mod-playerbots
~~~

Check the two source checkouts in your **Debian SSH session**. These checks use the source under `/opt/azerothcore/src` and work without a `server-lab` checkout.

Check the core. Expect `Playerbot` on the first line and the exact Git revision on the second. **Paste the whole block.**

~~~bash
sudo -u azerothcore -H git -C /opt/azerothcore/src branch --show-current
sudo -u azerothcore -H git -C /opt/azerothcore/src rev-parse HEAD
~~~

Check the module. Expect `master` on the first line and the module revision on the second. **Paste the whole block.**

~~~bash
sudo -u azerothcore -H git -C /opt/azerothcore/src/modules/mod-playerbots branch --show-current
sudo -u azerothcore -H git -C /opt/azerothcore/src/modules/mod-playerbots rev-parse HEAD
~~~

Save both revision lines with any test results. Branch contents can change between installs. If Git reports a missing directory under `/opt/azerothcore/src`, return to the corresponding clone command above and check its output. [Playerbots installation guide](https://github.com/mod-playerbots/mod-playerbots/wiki/Installation-Guide)

## 4. Build and install the programs

The source stays in `src`. CMake puts temporary build files in `build` and installs the finished programs and configuration templates in `env/dist`. Run the following in your **Debian SSH session**. **Paste the whole block.** The backslashes join these lines into one CMake command.

~~~bash
sudo -u azerothcore -H cmake -S /opt/azerothcore/src -B /opt/azerothcore/build \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX=/opt/azerothcore/env/dist \
  -DCMAKE_C_COMPILER=/usr/bin/clang \
  -DCMAKE_CXX_COMPILER=/usr/bin/clang++ \
  -DSCRIPTS=static -DMODULES=static
~~~

Look for `Configuring done` and `Generating done`. Check that the module list includes `mod-playerbots` before compiling. The static settings build the scripts and module into the server programs. [AzerothCore Linux build instructions](https://www.azerothcore.org/wiki/linux-core-installation)

Once CMake has finished and you have confirmed that it found `mod-playerbots`, **paste the whole block**. Keep the SSH window open. The second command runs automatically when compilation succeeds. On the maintainer's dedicated machine, compilation took roughly an hour to an hour and a half. Progress can stay on one line while Clang compiles a large file.

~~~bash
sudo -u azerothcore -H cmake --build /opt/azerothcore/build --parallel 2 &&
  sudo -u azerothcore -H cmake --install /opt/azerothcore/build
~~~

When both commands finish successfully, check the installed programs and templates. **Paste the whole block.**

~~~bash
sudo ls -l /opt/azerothcore/env/dist/bin/{authserver,worldserver}
sudo ls -l /opt/azerothcore/env/dist/etc/{authserver.conf.dist,worldserver.conf.dist,modules/playerbots.conf.dist}
~~~

Expect both programs and all three templates. Keep the source directory in place. The database updater reads SQL files from the checkout during startup.

## 5. Add the server-side game data

The server uses extracted files for maps, movement, and game definitions. Playerbots needs the English US (`enUS`) spell data on Debian. The language of the Windows game client can differ.

If you installed the build tools from an earlier revision of this guide, install `curl` first with `sudo apt install curl`.

In your **Debian SSH session**, paste this command as a whole. The download runs as the service account and extracts the files directly into the installed server's data directory. Wait until it returns to Bash.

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
sudo -u azerothcore -H unzip -n /var/lib/azerothcore/Data.zip -d /opt/azerothcore/env/dist/bin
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

Run this in your **Debian SSH session** to generate the password for `acore`.

~~~bash
openssl rand -hex 24
~~~

Save the single line of output under **AzerothCore database login** in your password manager. Record the Debian hostname and username `acore` with it. Keep that entry open. You will use it to create the login, test it, and configure the game server.

### Open MySQL

In your **Debian SSH session**, run this at the usual Bash prompt ending in `$`. It opens MySQL as administrator and skips saving these commands to the MySQL history file.

~~~bash
sudo env MYSQL_HISTFILE=/dev/null mysql
~~~

Wait for the `mysql>` prompt. Run the SQL below at that prompt, with the semicolon at the end of each statement.

### Create the databases

Run each line separately. Wait for `Query OK` and the next `mysql>` prompt. Stop if you get an error. If a database or user already exists, check that you are on the intended fresh host and whether you already ran part of this step.

~~~sql
CREATE DATABASE acore_auth DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE acore_characters DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE acore_world DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE acore_playerbots DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
~~~

### Create the login and grant access

In the next command, replace only `YOUR_DATABASE_PASSWORD` with the generated password saved under **AzerothCore database login**. Keep the single quotes and the final semicolon. Run the edited command at `mysql>` and wait for `Query OK`.

~~~sql
CREATE USER 'acore'@'127.0.0.1' IDENTIFIED BY 'YOUR_DATABASE_PASSWORD';
~~~

Still at `mysql>`, run each grant separately and wait for `Query OK` after each one.

~~~sql
GRANT ALL PRIVILEGES ON acore_auth.* TO 'acore'@'127.0.0.1';
GRANT ALL PRIVILEGES ON acore_characters.* TO 'acore'@'127.0.0.1';
GRANT ALL PRIVILEGES ON acore_world.* TO 'acore'@'127.0.0.1';
.

Back at the **Debian Bash prompt**, run this command to test the login the game server will use.

~~~bash
mysql --host=127.0.0.1 --port=3306 --user=acore --password -e 'SHOW DATABASES;'
~~~

Wait for `Enter password:`. Copy the generated password saved under **AzerothCore database login**. If your terminal supports right-click paste, right-click in the terminal to paste it. If right-click opens a menu, choose **Paste**. The terminal displays no characters while you type or paste the password. Press `Enter` once to submit it.

Expect the four `acore_` databases in the list. MySQL also shows system databases such as `information_schema`. Continue once the server login works.

## 7. Set the server configuration

You will use the password from step 6 once more. One command writes it into all three configuration files. It also starts the realm with zero random bots. You can still invite a bot to your party on demand.

Run the command in the **Debian SSH session**, before starting the game server. It creates the three live configuration files from their installed templates. If you already copied the files or edited them, it keeps the other settings and replaces the database connections, game data path, and initial bot population settings.

If you followed an earlier version of this guide and Python is missing, run `sudo apt install python3` first.

**Paste the whole block.** It downloads the project's [configuration helper](https://github.com/x1nd3ra/server-lab/blob/01ee2027f97d3bf12ba34582c9deb9d2202065d6/scripts/wow/wow-configure.py) at a fixed revision and runs it only if the download succeeds.

~~~bash
(
  wow_config_script=$(mktemp) || exit 1
  trap 'rm -f "$wow_config_script"' EXIT
  wget -O "$wow_config_script" https://raw.githubusercontent.com/x1nd3ra/server-lab/01ee2027f97d3bf12ba34582c9deb9d2202065d6/scripts/wow/wow-configure.py &&
  sudo -u azerothcore -H python3 - < "$wow_config_script"
)
~~~

If `sudo` asks first, use your Debian login password. At `AzerothCore database password:`, use your terminal’s paste action to enter the generated password you tested in step 6. The terminal keeps it hidden. Press `Enter` to continue.

Expect three `Configured` lines and a return to the Debian prompt. The command checks every setting before replacing any live file. If a template or setting is missing, stop and check that the build installed the expected templates. The resulting files are private to the service account. Database update settings are kept as they are, and Playerbots starts enabled with random bots disabled.

## 8. Start the server and check Playerbots

`authserver` handles login and realm selection. `worldserver` runs the game world. Start each in its own tmux session. A tmux session keeps its console available after you detach or disconnect from SSH. For the first start, use a shell in each session so startup output stays visible if the program exits.

In the **Debian SSH session**, open the auth session. The last part of the command starts Bash explicitly for this console.

~~~bash
sudo -u azerothcore -H tmux new-session -s wow-auth -c /opt/azerothcore/env/dist/bin /bin/bash --noprofile --norc -i
~~~

At the **Bash prompt inside `wow-auth`**, start the login server.

~~~bash
./authserver --config /opt/azerothcore/env/dist/etc/authserver.conf
~~~

Watch for a successful connection to `acore_auth` and wait for it to finish applying any authentication database updates. A return to the Bash prompt means the program exited. If it stays running without a fatal error, detach by pressing `Ctrl+B`, releasing it, then pressing `D`. Look for a message that you detached from `wow-auth`.

Back in the **Debian SSH session**, open the world session.

~~~bash
sudo -u azerothcore -H tmux new-session -s wow-world -c /opt/azerothcore/env/dist/bin /bin/bash --noprofile --norc -i
~~~

At the **Bash prompt inside `wow-world`**, start the world server.

~~~bash
./worldserver --config /opt/azerothcore/env/dist/etc/worldserver.conf
~~~

On the first start, the server fills the empty databases and loads the world. If it asks to populate a database, check that it is one of the four you created in step 6, then confirm.

Wait for the world to finish loading. On the test VM, the console showed:

~~~text
WORLD: World Initialized In 1 Minutes 15 Seconds
AC> PlayerbotWorldThreadProcessor initialized
~~~

The time will vary. The second line confirms that Playerbots started. If the console returns to Bash before you see these messages, save the first error before trying again.

Press `Ctrl+B`, release it, then press `D` to return to SSH and leave the world running. Check that both programs are running and ready for connections. **Paste the whole block.**

~~~bash
sudo -u azerothcore -H tmux list-sessions
ps -C authserver,worldserver -o user:16,pid,comm
sudo ss -ltnp '( sport = :3724 or sport = :8085 )'
~~~

Expect `wow-auth` and `wow-world`, both processes owned by `azerothcore`, and TCP listeners on ports `3724` and `8085`. If you want to see the world console again, run `sudo -u azerothcore -H tmux attach -t wow-world` from the Debian SSH session.

## If a step fails

| Symptom | What to check |
| --- | --- |
| APT cannot find MySQL 8.4 or reports a signing error | Check the Oracle repository package, release selection, and output from `sudo apt update`. Resolve the repository error before installing packages. |
| MySQL fails to start after the configuration edit | Run `sudo journalctl -u mysql -n 40 --no-pager` in the Debian SSH session and check the first configuration error. |
| The compiler is killed | Check free disk space and available RAM. If Debian ran out of memory, retry the build with `--parallel 1` using the same build directory. |
| The server reports `Access denied` or `Unknown database` | Repeat the TCP login check in step 6. Verify the corresponding database name and all live connection settings. Remove passwords before sharing output. |
| The server reports missing or incompatible data files | Check the four data directories and the configured `DataDir`. Compare the data release with the core revision. |
| A Playerbots table is missing or the module does not initialize | Check the module appeared during CMake configuration, the live module configuration exists, and database updates are enabled. Save the first SQL error and the two source revisions before attempting manual imports. |
| A tmux session exists but its process is missing | Attach to the session and read the console. The shell stays open when the server process exits. |

## Next step

Once the process, port, and console checks pass, continue to [Connect the Windows client and enter the realm](first-play.md).
