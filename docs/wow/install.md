# Install AzerothCore and Playerbots on Debian 13

Build the Wrath of the Lich King server, prepare its databases, and start both server programs. This chapter ends when `authserver` and `worldserver` are running as the dedicated `azerothcore` account and the world console reports that Playerbots initialized.

**Draft status.** The maintainer built and started the server under this service account layout on a dedicated Debian 13 machine with existing databases. This fresh database setup and the full chapter on a clean Debian VM still need a test run.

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
sudo apt install ca-certificates wget gnupg openssl git cmake make gcc g++ clang libssl-dev libbz2-dev libreadline-dev libncurses-dev libboost-all-dev libjemalloc-dev unzip nano tmux
~~~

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

In the **Configuring mysql-apt-config** menu, check the **MySQL Server & Cluster** row. If it already says **Currently selected: mysql-8.4-lts**, use the arrow keys to highlight the **Ok** row in the list and press `Enter` to save. If another series is selected, open **MySQL Server & Cluster** with `Enter`, select `mysql-8.4-lts`, then highlight **Ok** in the main list and press `Enter`. If the install completes without showing a menu, continue to the APT check below.

When you are back at the Debian prompt, refresh APT and check the versions it would install.

~~~bash
sudo apt update
apt-cache policy mysql-server libmysqlclient-dev
~~~

Confirm that both candidates are version `8.4` and come from `trixie/mysql-8.4-lts`. If either candidate is missing or comes from another release series, run `sudo dpkg-reconfigure mysql-apt-config`, select `mysql-8.4-lts`, and repeat the APT check.

When the **Configuring mysql-community-server** screen asks for the root password, leave the field blank and press `Enter`. If asked to repeat it, leave that field blank too. This enables local socket authentication. Debian's root user can then open the MySQL administrator prompt with `sudo mysql`. Record that access method under **MySQL administrator** in your password manager. MySQL root is a database administrator account, separate from the Debian login.

~~~bash
sudo apt install mysql-server libmysqlclient-dev
systemctl is-active mysql
sudo mysql -e 'SELECT VERSION();'
~~~

Expect `active` and a server version starting with `8.4.`. If MySQL asks for a root password because you set one, save it under **MySQL root** in your password manager. Add `-p` to the MySQL administrator commands and enter that password at the prompt. [MySQL APT installation manual](https://dev.mysql.com/doc/refman/8.4/en/linux-installation-apt-repo.html)

Keep MySQL on Debian's loopback address, which is reachable from Debian itself. This standalone setup disables binary logging with `skip-log-bin` to limit disk growth during imports and play. Binary logs record database changes for replication and point-in-time recovery. With logging disabled, the backup workflow restores to the time of a saved backup. Keep binary logging enabled if you use replication or rely on point-in-time recovery. [MySQL binary logging options](https://dev.mysql.com/doc/refman/8.4/en/replication-options-binary-log.html) Open the MySQL option file as your regular user with `sudo`. At the end, add the following section. In Nano, save with `Ctrl+O`, confirm the filename with `Enter`, then exit with `Ctrl+X`.

~~~bash
sudo nano /etc/mysql/my.cnf
~~~

~~~ini
[mysqld]
bind-address = 127.0.0.1
mysqlx-bind-address = 127.0.0.1
skip-log-bin
~~~

**Warning** Restarting MySQL disconnects its clients. Complete this step before starting the game server.

~~~bash
sudo systemctl restart mysql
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

Keep the SSH window open for the build. Progress can stay on the same line while Clang compiles a large file. The maintainer's dedicated machine took roughly an hour to an hour and a half per build. Wait for the build to finish successfully before running the install command.

~~~bash
sudo -u azerothcore -H cmake --build /opt/azerothcore/build --parallel 2
~~~

~~~bash
sudo -u azerothcore -H cmake --install /opt/azerothcore/build
sudo ls -l /opt/azerothcore/env/dist/bin/{authserver,worldserver}
sudo ls -l /opt/azerothcore/env/dist/etc/{authserver.conf.dist,worldserver.conf.dist,modules/playerbots.conf.dist}
~~~

Expect both programs and all three templates. Keep the source directory in place. The database updater reads SQL files from the checkout during startup.

## 5. Add the server-side game data

The server uses extracted files for maps, movement, and game definitions. Playerbots needs the English US (`enUS`) spell data on Debian. The language of the Windows game client can differ.

Download the pre-extracted enUS data from the release linked in [AzerothCore's Linux server setup guide](https://www.azerothcore.org/wiki/linux-server-setup). The commands below use the v20 download. If the guide lists a different data version for your build, use that release's archive URL. The download and extraction need room for both the archive and the unpacked files.

~~~bash
sudo -u azerothcore -H wget -O /var/lib/azerothcore/Data.zip https://github.com/wowgaming/client-data/releases/download/v20.0/Data.zip
sudo -u azerothcore -H unzip -n /var/lib/azerothcore/Data.zip -d /opt/azerothcore/env/dist/bin
sudo ls -ld /opt/azerothcore/env/dist/bin/{dbc,maps,vmaps,mmaps}
~~~

Expect all four directories directly inside `bin`. If the download or extraction fails, stop at this step and keep the output. If startup later reports a data version mismatch, check the data release required by the checked-out core.

## 6. Create the four databases

The MySQL user `acore` is the login used by the server programs. It needs permissions on these four databases so that the first startup can create tables and apply updates.

| Database | Contents |
| --- | --- |
| `acore_auth` | Game accounts and the realm list |
| `acore_characters` | Characters and progress |
| `acore_world` | Quests, creatures, and other world data |
| `acore_playerbots` | Playerbots data |

Generate a database password in the **Debian SSH session**. Save the result under **AzerothCore database login** in your password manager, with the Debian hostname and MySQL username `acore`. The command prints a string of hexadecimal characters, which fits in both the SQL statement and server settings below.

~~~bash
openssl rand -hex 24
~~~

### Open MySQL

Run this in the **Debian SSH session**, at your usual `# Install AzerothCore and Playerbots on Debian 13

Build the Wrath of the Lich King server, prepare its databases, and start both server programs. This chapter ends when `authserver` and `worldserver` are running as the dedicated `azerothcore` account and the world console reports that Playerbots initialized.

**Draft status.** The maintainer built and started the server under this service account layout on a dedicated Debian 13 machine with existing databases. This fresh database setup and the full chapter on a clean Debian VM still need a test run.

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
sudo apt install ca-certificates wget gnupg openssl git cmake make gcc g++ clang libssl-dev libbz2-dev libreadline-dev libncurses-dev libboost-all-dev libjemalloc-dev unzip nano tmux
~~~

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

In the **Configuring mysql-apt-config** menu, check the **MySQL Server & Cluster** row. If it already says **Currently selected: mysql-8.4-lts**, use the arrow keys to highlight the **Ok** row in the list and press `Enter` to save. If another series is selected, open **MySQL Server & Cluster** with `Enter`, select `mysql-8.4-lts`, then highlight **Ok** in the main list and press `Enter`. If the install completes without showing a menu, continue to the APT check below.

When you are back at the Debian prompt, refresh APT and check the versions it would install.

~~~bash
sudo apt update
apt-cache policy mysql-server libmysqlclient-dev
~~~

Confirm that both candidates are version `8.4` and come from `trixie/mysql-8.4-lts`. If either candidate is missing or comes from another release series, run `sudo dpkg-reconfigure mysql-apt-config`, select `mysql-8.4-lts`, and repeat the APT check.

When the **Configuring mysql-community-server** screen asks for the root password, leave the field blank and press `Enter`. If asked to repeat it, leave that field blank too. This enables local socket authentication. Debian's root user can then open the MySQL administrator prompt with `sudo mysql`. Record that access method under **MySQL administrator** in your password manager. MySQL root is a database administrator account, separate from the Debian login.

~~~bash
sudo apt install mysql-server libmysqlclient-dev
systemctl is-active mysql
sudo mysql -e 'SELECT VERSION();'
~~~

Expect `active` and a server version starting with `8.4.`. If MySQL asks for a root password because you set one, save it under **MySQL root** in your password manager. Add `-p` to the MySQL administrator commands and enter that password at the prompt. [MySQL APT installation manual](https://dev.mysql.com/doc/refman/8.4/en/linux-installation-apt-repo.html)

Keep MySQL on Debian's loopback address, which is reachable from Debian itself. This standalone setup disables binary logging with `skip-log-bin` to limit disk growth during imports and play. Binary logs record database changes for replication and point-in-time recovery. With logging disabled, the backup workflow restores to the time of a saved backup. Keep binary logging enabled if you use replication or rely on point-in-time recovery. [MySQL binary logging options](https://dev.mysql.com/doc/refman/8.4/en/replication-options-binary-log.html) Open the MySQL option file as your regular user with `sudo`. At the end, add the following section. In Nano, save with `Ctrl+O`, confirm the filename with `Enter`, then exit with `Ctrl+X`.

~~~bash
sudo nano /etc/mysql/my.cnf
~~~

~~~ini
[mysqld]
bind-address = 127.0.0.1
mysqlx-bind-address = 127.0.0.1
skip-log-bin
~~~

**Warning** Restarting MySQL disconnects its clients. Complete this step before starting the game server.

~~~bash
sudo systemctl restart mysql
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

Keep the SSH window open for the build. Progress can stay on the same line while Clang compiles a large file. The maintainer's dedicated machine took roughly an hour to an hour and a half per build. Wait for the build to finish successfully before running the install command.

~~~bash
sudo -u azerothcore -H cmake --build /opt/azerothcore/build --parallel 2
~~~

~~~bash
sudo -u azerothcore -H cmake --install /opt/azerothcore/build
sudo ls -l /opt/azerothcore/env/dist/bin/{authserver,worldserver}
sudo ls -l /opt/azerothcore/env/dist/etc/{authserver.conf.dist,worldserver.conf.dist,modules/playerbots.conf.dist}
~~~

Expect both programs and all three templates. Keep the source directory in place. The database updater reads SQL files from the checkout during startup.

## 5. Add the server-side game data

The server uses extracted files for maps, movement, and game definitions. Playerbots needs the English US (`enUS`) spell data on Debian. The language of the Windows game client can differ.

Download the pre-extracted enUS data from the release linked in [AzerothCore's Linux server setup guide](https://www.azerothcore.org/wiki/linux-server-setup). The commands below use the v20 download. If the guide lists a different data version for your build, use that release's archive URL. The download and extraction need room for both the archive and the unpacked files.

~~~bash
sudo -u azerothcore -H wget -O /var/lib/azerothcore/Data.zip https://github.com/wowgaming/client-data/releases/download/v20.0/Data.zip
sudo -u azerothcore -H unzip -n /var/lib/azerothcore/Data.zip -d /opt/azerothcore/env/dist/bin
sudo ls -ld /opt/azerothcore/env/dist/bin/{dbc,maps,vmaps,mmaps}
~~~

Expect all four directories directly inside `bin`. If the download or extraction fails, stop at this step and keep the output. If startup later reports a data version mismatch, check the data release required by the checked-out core.

## 6. Create the four databases

The MySQL user `acore` is the login used by the server programs. It needs permissions on these four databases so that the first startup can create tables and apply updates.

| Database | Contents |
| --- | --- |
| `acore_auth` | Game accounts and the realm list |
| `acore_characters` | Characters and progress |
| `acore_world` | Quests, creatures, and other world data |
| `acore_playerbots` | Playerbots data |

Generate a database password in the **Debian SSH session**. Save the result under **AzerothCore database login** in your password manager, with the Debian hostname and MySQL username `acore`. The command prints a string of hexadecimal characters, which fits in both the SQL statement and server settings below.

~~~bash
openssl rand -hex 24
~~~

 prompt. It opens MySQL as administrator and tells the client to skip saving this session’s commands to its history file.

~~~bash
sudo env MYSQL_HISTFILE=/dev/null mysql
~~~

Wait for `mysql>`. That prompt means you are inside MySQL. Enter the SQL statements below there, including the semicolon at the end of each statement.

### Create the databases

Run each line separately. Wait for `Query OK` and the next `mysql>` prompt before continuing. If MySQL reports an error, stop and keep the error message. If a database or user already exists, check whether you are on the intended fresh host or already ran part of this step.

~~~sql
CREATE DATABASE acore_auth DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE acore_characters DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE acore_world DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE acore_playerbots DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
~~~

### Create the login and grant access

Copy the next line into a local text editor. Replace only `YOUR_DATABASE_PASSWORD` with the password saved under **AzerothCore database login**. Keep the single quotes around the password and the semicolon at the end. Paste the edited line at `mysql>` and wait for `Query OK`. Close the editor without saving the temporary text.

~~~sql
CREATE USER 'acore'@'127.0.0.1' IDENTIFIED BY 'YOUR_DATABASE_PASSWORD';
~~~

Still at `mysql>`, run the four `GRANT` lines separately. Wait for `Query OK` after each one. Then run `EXIT;` to return to the Debian `# Install AzerothCore and Playerbots on Debian 13

Build the Wrath of the Lich King server, prepare its databases, and start both server programs. This chapter ends when `authserver` and `worldserver` are running as the dedicated `azerothcore` account and the world console reports that Playerbots initialized.

**Draft status.** The maintainer built and started the server under this service account layout on a dedicated Debian 13 machine with existing databases. This fresh database setup and the full chapter on a clean Debian VM still need a test run.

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
sudo apt install ca-certificates wget gnupg openssl git cmake make gcc g++ clang libssl-dev libbz2-dev libreadline-dev libncurses-dev libboost-all-dev libjemalloc-dev unzip nano tmux
~~~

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

In the **Configuring mysql-apt-config** menu, check the **MySQL Server & Cluster** row. If it already says **Currently selected: mysql-8.4-lts**, use the arrow keys to highlight the **Ok** row in the list and press `Enter` to save. If another series is selected, open **MySQL Server & Cluster** with `Enter`, select `mysql-8.4-lts`, then highlight **Ok** in the main list and press `Enter`. If the install completes without showing a menu, continue to the APT check below.

When you are back at the Debian prompt, refresh APT and check the versions it would install.

~~~bash
sudo apt update
apt-cache policy mysql-server libmysqlclient-dev
~~~

Confirm that both candidates are version `8.4` and come from `trixie/mysql-8.4-lts`. If either candidate is missing or comes from another release series, run `sudo dpkg-reconfigure mysql-apt-config`, select `mysql-8.4-lts`, and repeat the APT check.

When the **Configuring mysql-community-server** screen asks for the root password, leave the field blank and press `Enter`. If asked to repeat it, leave that field blank too. This enables local socket authentication. Debian's root user can then open the MySQL administrator prompt with `sudo mysql`. Record that access method under **MySQL administrator** in your password manager. MySQL root is a database administrator account, separate from the Debian login.

~~~bash
sudo apt install mysql-server libmysqlclient-dev
systemctl is-active mysql
sudo mysql -e 'SELECT VERSION();'
~~~

Expect `active` and a server version starting with `8.4.`. If MySQL asks for a root password because you set one, save it under **MySQL root** in your password manager. Add `-p` to the MySQL administrator commands and enter that password at the prompt. [MySQL APT installation manual](https://dev.mysql.com/doc/refman/8.4/en/linux-installation-apt-repo.html)

Keep MySQL on Debian's loopback address, which is reachable from Debian itself. This standalone setup disables binary logging with `skip-log-bin` to limit disk growth during imports and play. Binary logs record database changes for replication and point-in-time recovery. With logging disabled, the backup workflow restores to the time of a saved backup. Keep binary logging enabled if you use replication or rely on point-in-time recovery. [MySQL binary logging options](https://dev.mysql.com/doc/refman/8.4/en/replication-options-binary-log.html) Open the MySQL option file as your regular user with `sudo`. At the end, add the following section. In Nano, save with `Ctrl+O`, confirm the filename with `Enter`, then exit with `Ctrl+X`.

~~~bash
sudo nano /etc/mysql/my.cnf
~~~

~~~ini
[mysqld]
bind-address = 127.0.0.1
mysqlx-bind-address = 127.0.0.1
skip-log-bin
~~~

**Warning** Restarting MySQL disconnects its clients. Complete this step before starting the game server.

~~~bash
sudo systemctl restart mysql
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

Keep the SSH window open for the build. Progress can stay on the same line while Clang compiles a large file. The maintainer's dedicated machine took roughly an hour to an hour and a half per build. Wait for the build to finish successfully before running the install command.

~~~bash
sudo -u azerothcore -H cmake --build /opt/azerothcore/build --parallel 2
~~~

~~~bash
sudo -u azerothcore -H cmake --install /opt/azerothcore/build
sudo ls -l /opt/azerothcore/env/dist/bin/{authserver,worldserver}
sudo ls -l /opt/azerothcore/env/dist/etc/{authserver.conf.dist,worldserver.conf.dist,modules/playerbots.conf.dist}
~~~

Expect both programs and all three templates. Keep the source directory in place. The database updater reads SQL files from the checkout during startup.

## 5. Add the server-side game data

The server uses extracted files for maps, movement, and game definitions. Playerbots needs the English US (`enUS`) spell data on Debian. The language of the Windows game client can differ.

Download the pre-extracted enUS data from the release linked in [AzerothCore's Linux server setup guide](https://www.azerothcore.org/wiki/linux-server-setup). The commands below use the v20 download. If the guide lists a different data version for your build, use that release's archive URL. The download and extraction need room for both the archive and the unpacked files.

~~~bash
sudo -u azerothcore -H wget -O /var/lib/azerothcore/Data.zip https://github.com/wowgaming/client-data/releases/download/v20.0/Data.zip
sudo -u azerothcore -H unzip -n /var/lib/azerothcore/Data.zip -d /opt/azerothcore/env/dist/bin
sudo ls -ld /opt/azerothcore/env/dist/bin/{dbc,maps,vmaps,mmaps}
~~~

Expect all four directories directly inside `bin`. If the download or extraction fails, stop at this step and keep the output. If startup later reports a data version mismatch, check the data release required by the checked-out core.

## 6. Create the four databases

The MySQL user `acore` is the login used by the server programs. It needs permissions on these four databases so that the first startup can create tables and apply updates.

| Database | Contents |
| --- | --- |
| `acore_auth` | Game accounts and the realm list |
| `acore_characters` | Characters and progress |
| `acore_world` | Quests, creatures, and other world data |
| `acore_playerbots` | Playerbots data |

Generate a database password in the **Debian SSH session**. Save the result under **AzerothCore database login** in your password manager, with the Debian hostname and MySQL username `acore`. The command prints a string of hexadecimal characters, which fits in both the SQL statement and server settings below.

~~~bash
openssl rand -hex 24
~~~

### Open MySQL

Run this in the **Debian SSH session**, at your usual `# Install AzerothCore and Playerbots on Debian 13

Build the Wrath of the Lich King server, prepare its databases, and start both server programs. This chapter ends when `authserver` and `worldserver` are running as the dedicated `azerothcore` account and the world console reports that Playerbots initialized.

**Draft status.** The maintainer built and started the server under this service account layout on a dedicated Debian 13 machine with existing databases. This fresh database setup and the full chapter on a clean Debian VM still need a test run.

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
sudo apt install ca-certificates wget gnupg openssl git cmake make gcc g++ clang libssl-dev libbz2-dev libreadline-dev libncurses-dev libboost-all-dev libjemalloc-dev unzip nano tmux
~~~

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

In the **Configuring mysql-apt-config** menu, check the **MySQL Server & Cluster** row. If it already says **Currently selected: mysql-8.4-lts**, use the arrow keys to highlight the **Ok** row in the list and press `Enter` to save. If another series is selected, open **MySQL Server & Cluster** with `Enter`, select `mysql-8.4-lts`, then highlight **Ok** in the main list and press `Enter`. If the install completes without showing a menu, continue to the APT check below.

When you are back at the Debian prompt, refresh APT and check the versions it would install.

~~~bash
sudo apt update
apt-cache policy mysql-server libmysqlclient-dev
~~~

Confirm that both candidates are version `8.4` and come from `trixie/mysql-8.4-lts`. If either candidate is missing or comes from another release series, run `sudo dpkg-reconfigure mysql-apt-config`, select `mysql-8.4-lts`, and repeat the APT check.

When the **Configuring mysql-community-server** screen asks for the root password, leave the field blank and press `Enter`. If asked to repeat it, leave that field blank too. This enables local socket authentication. Debian's root user can then open the MySQL administrator prompt with `sudo mysql`. Record that access method under **MySQL administrator** in your password manager. MySQL root is a database administrator account, separate from the Debian login.

~~~bash
sudo apt install mysql-server libmysqlclient-dev
systemctl is-active mysql
sudo mysql -e 'SELECT VERSION();'
~~~

Expect `active` and a server version starting with `8.4.`. If MySQL asks for a root password because you set one, save it under **MySQL root** in your password manager. Add `-p` to the MySQL administrator commands and enter that password at the prompt. [MySQL APT installation manual](https://dev.mysql.com/doc/refman/8.4/en/linux-installation-apt-repo.html)

Keep MySQL on Debian's loopback address, which is reachable from Debian itself. This standalone setup disables binary logging with `skip-log-bin` to limit disk growth during imports and play. Binary logs record database changes for replication and point-in-time recovery. With logging disabled, the backup workflow restores to the time of a saved backup. Keep binary logging enabled if you use replication or rely on point-in-time recovery. [MySQL binary logging options](https://dev.mysql.com/doc/refman/8.4/en/replication-options-binary-log.html) Open the MySQL option file as your regular user with `sudo`. At the end, add the following section. In Nano, save with `Ctrl+O`, confirm the filename with `Enter`, then exit with `Ctrl+X`.

~~~bash
sudo nano /etc/mysql/my.cnf
~~~

~~~ini
[mysqld]
bind-address = 127.0.0.1
mysqlx-bind-address = 127.0.0.1
skip-log-bin
~~~

**Warning** Restarting MySQL disconnects its clients. Complete this step before starting the game server.

~~~bash
sudo systemctl restart mysql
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

Keep the SSH window open for the build. Progress can stay on the same line while Clang compiles a large file. The maintainer's dedicated machine took roughly an hour to an hour and a half per build. Wait for the build to finish successfully before running the install command.

~~~bash
sudo -u azerothcore -H cmake --build /opt/azerothcore/build --parallel 2
~~~

~~~bash
sudo -u azerothcore -H cmake --install /opt/azerothcore/build
sudo ls -l /opt/azerothcore/env/dist/bin/{authserver,worldserver}
sudo ls -l /opt/azerothcore/env/dist/etc/{authserver.conf.dist,worldserver.conf.dist,modules/playerbots.conf.dist}
~~~

Expect both programs and all three templates. Keep the source directory in place. The database updater reads SQL files from the checkout during startup.

## 5. Add the server-side game data

The server uses extracted files for maps, movement, and game definitions. Playerbots needs the English US (`enUS`) spell data on Debian. The language of the Windows game client can differ.

Download the pre-extracted enUS data from the release linked in [AzerothCore's Linux server setup guide](https://www.azerothcore.org/wiki/linux-server-setup). The commands below use the v20 download. If the guide lists a different data version for your build, use that release's archive URL. The download and extraction need room for both the archive and the unpacked files.

~~~bash
sudo -u azerothcore -H wget -O /var/lib/azerothcore/Data.zip https://github.com/wowgaming/client-data/releases/download/v20.0/Data.zip
sudo -u azerothcore -H unzip -n /var/lib/azerothcore/Data.zip -d /opt/azerothcore/env/dist/bin
sudo ls -ld /opt/azerothcore/env/dist/bin/{dbc,maps,vmaps,mmaps}
~~~

Expect all four directories directly inside `bin`. If the download or extraction fails, stop at this step and keep the output. If startup later reports a data version mismatch, check the data release required by the checked-out core.

## 6. Create the four databases

The MySQL user `acore` is the login used by the server programs. It needs permissions on these four databases so that the first startup can create tables and apply updates.

| Database | Contents |
| --- | --- |
| `acore_auth` | Game accounts and the realm list |
| `acore_characters` | Characters and progress |
| `acore_world` | Quests, creatures, and other world data |
| `acore_playerbots` | Playerbots data |

Generate a database password in the **Debian SSH session**. Save the result under **AzerothCore database login** in your password manager, with the Debian hostname and MySQL username `acore`. The command prints a string of hexadecimal characters, which fits in both the SQL statement and server settings below.

~~~bash
openssl rand -hex 24
~~~

 prompt. It opens MySQL as administrator and tells the client to skip saving this session’s commands to its history file.

~~~bash
sudo env MYSQL_HISTFILE=/dev/null mysql
~~~

Wait for `mysql>`. That prompt means you are inside MySQL. Enter the SQL statements below there, including the semicolon at the end of each statement.

### Create the databases

Run each line separately. Wait for `Query OK` and the next `mysql>` prompt before continuing. If MySQL reports an error, stop and keep the error message. If a database or user already exists, check whether you are on the intended fresh host or already ran part of this step.

~~~sql
CREATE DATABASE acore_auth DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE acore_characters DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE acore_world DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE acore_playerbots DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
~~~

### Create the login and grant access

Copy the next line into a local text editor. Replace only `YOUR_DATABASE_PASSWORD` with the password saved under **AzerothCore database login**. Keep the single quotes around the password and the semicolon at the end. Paste the edited line at `mysql>` and wait for `Query OK`. Close the editor without saving the temporary text.

~~~sql
CREATE USER 'acore'@'127.0.0.1'  prompt.

~~~sql
GRANT ALL PRIVILEGES ON acore_auth.* TO 'acore'@'127.0.0.1';
GRANT ALL PRIVILEGES ON acore_characters.* TO 'acore'@'127.0.0.1';
GRANT ALL PRIVILEGES ON acore_world.* TO 'acore'@'127.0.0.1';
GRANT ALL PRIVILEGES ON acore_playerbots.* TO 'acore'@'127.0.0.1';
EXIT;
~~~

Back in **Bash**, test the same TCP connection the game server will use. Enter the generated password at the prompt. The terminal displays no characters while you type it.

~~~bash
mysql --host=127.0.0.1 --port=3306 --user=acore --password -e 'SHOW DATABASES;'
~~~

Expect the four `acore_` databases in the list. MySQL also shows system databases such as `information_schema`. Continue once the server login works.

## 7. Set the server configuration

The installed `.conf.dist` files are templates. Copy each to a live `.conf` file. The `--no-clobber` option preserves an existing destination. If a live file already exists, inspect it before changing it.

~~~bash
sudo -u azerothcore -H cp --no-clobber /opt/azerothcore/env/dist/etc/authserver.conf{.dist,}
sudo -u azerothcore -H cp --no-clobber /opt/azerothcore/env/dist/etc/worldserver.conf{.dist,}
sudo -u azerothcore -H cp --no-clobber /opt/azerothcore/env/dist/etc/modules/playerbots.conf{.dist,}
sudo chmod 600 /opt/azerothcore/env/dist/etc/{authserver.conf,worldserver.conf,modules/playerbots.conf}
~~~

Open one file at a time under the service account. In Nano, press `Ctrl+W` and search for the setting name. Find the active assignment line, which starts with the setting name, and replace it in place. Save and exit before opening the next file.

- **`authserver.conf`**

  ~~~bash
  sudo -u azerothcore -H nano /opt/azerothcore/env/dist/etc/authserver.conf
  ~~~

  ~~~ini
  LoginDatabaseInfo = "127.0.0.1;3306;acore;YOUR_DATABASE_PASSWORD;acore_auth"
  ~~~

- **`worldserver.conf`**

  ~~~bash
  sudo -u azerothcore -H nano /opt/azerothcore/env/dist/etc/worldserver.conf
  ~~~

  ~~~ini
  LoginDatabaseInfo = "127.0.0.1;3306;acore;YOUR_DATABASE_PASSWORD;acore_auth"
  WorldDatabaseInfo = "127.0.0.1;3306;acore;YOUR_DATABASE_PASSWORD;acore_world"
  CharacterDatabaseInfo = "127.0.0.1;3306;acore;YOUR_DATABASE_PASSWORD;acore_characters"
  DataDir = "/opt/azerothcore/env/dist/bin"
  ~~~

- **`modules/playerbots.conf`**

  ~~~bash
  sudo -u azerothcore -H nano /opt/azerothcore/env/dist/etc/modules/playerbots.conf
  ~~~

  ~~~ini
  PlayerbotsDatabaseInfo = "127.0.0.1;3306;acore;YOUR_DATABASE_PASSWORD;acore_playerbots"
  Playerbots.Enabled = 1
  Playerbots.RandomBotAutologin = 0
  Playerbots.MinRandomBots = 0
  Playerbots.MaxRandomBots = 0
  ~~~

Use the same generated password in all five connection strings. Each string holds the host, port, user, password, and database in that order. Keep the database update settings at their template defaults for first startup. The Playerbots settings keep the module enabled and start with no random bot population. The connection address for Windows players is handled in the first-play stage.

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

The first run populates empty databases and applies SQL updates. If asked to populate one of the four databases you just created, check its name before confirming. Leave the console open while it imports data and loads the world. Look for `World Initialized In` and `Playerbots World Thread Processor initialized`. A return to Bash means the server exited. Save the first fatal error before retrying.

Detach with `Ctrl+B`, then `D`. In the **Debian SSH session**, check both running processes and the listening ports.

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
