# Install AzerothCore and Playerbots, part 1

Prepare Debian and compile the server. In Part 2 you will configure it and start it for the first time.

The build tools prepare the programs. MySQL and tmux are used when running the realm. The setup downloads use curl, wget and GnuPG. The configuration update shortcut uses Python 3, and the build uses the OpenSSL development libraries.

ShellCheck is for script development.

## Short version

Check SSH and the Windows client, then install MySQL and the build tools. Clone and build AzerothCore and Playerbots.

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

**Warning:** Restarting MySQL disconnects its clients. Complete this step before starting the server.

Restart MySQL. If the restart fails, see [If a step fails](configure.md#if-a-step-fails).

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

## Install the server shortcuts

In the SSH terminal as your regular Debian user, clone the tools into your home directory. Select the pinned testing revision for these steps.

~~~bash
git clone https://github.com/x1nd3ra/server-lab.git "$HOME/server-lab" &&
  git -C "$HOME/server-lab" switch --detach a3f60e9a5a7fa842896f2fc394f4b9da9a5b2d4a
~~~

If you already have that checkout, check its revision with `git -C "$HOME/server-lab" rev-parse HEAD` before continuing.

Install the archive and configuration scripts together.

~~~bash
sudo install -D -o root -g root -m 0644 \
    "$HOME/server-lab/scripts/wow/lib/bash/ui.sh" /usr/local/lib/server-lab/wow/lib/bash/ui.sh &&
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

If Git reports a missing directory, check the output of the corresponding clone command above. Before building, [record the source revisions](#record-the-source-revisions). The branch names stay the same as their commits advance. [Playerbots installation guide](https://github.com/mod-playerbots/mod-playerbots/wiki/Installation-Guide)

### Record the source revisions

In the SSH terminal, run the revision checks. Save both revisions. For each optional module you install, also run the same revision check with its checkout path. If compilation fails, include the revisions with the first build error.

~~~bash
sudo -u azerothcore -H git -C /opt/azerothcore/src rev-parse HEAD
sudo -u azerothcore -H git -C /opt/azerothcore/src/modules/mod-playerbots rev-parse HEAD
~~~

### Optional modules before compilation

Skip to [the build](#4-build-and-install-the-programs) for the basic realm. Each module below is a separate choice. The listed revisions await a combined build and runtime check with the Playerbots fork.

#### Auction House Bot Plus

This module can stock the auction house. Upstream needs AzerothCore changes through commit `3f46e05`. The module has no SQL files to apply or additional package steps in its installation instructions. [Auction House Bot Plus](https://github.com/NathanHandley/mod-ah-bot-plus)

~~~bash
sudo -u azerothcore -H git clone --branch master https://github.com/NathanHandley/mod-ah-bot-plus /opt/azerothcore/src/modules/mod-ah-bot-plus &&
  sudo -u azerothcore -H git -C /opt/azerothcore/src/modules/mod-ah-bot-plus switch --detach f685832994c825f90aa5a3dc0e1620aa568e875b
~~~

#### Transmog

Transmog lets players change the appearance of equipment. Upstream needs core changes through `b6cb924` and documents an NPC text conflict on cores older than `b34bc28`. Use the default feature set.

The optional TransmogPlus subscription features use a separate module. Leave them disabled. [Transmog](https://github.com/azerothcore/mod-transmog)

~~~bash
sudo -u azerothcore -H git clone --branch master https://github.com/azerothcore/mod-transmog /opt/azerothcore/src/modules/mod-transmog &&
  sudo -u azerothcore -H git -C /opt/azerothcore/src/modules/mod-transmog switch --detach c13689cbaba4f53f0cfcfaa1fd83a0dae5b36582
~~~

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

Look for `Configuring done` and `Generating done`. Check that the module list includes `mod-playerbots` before compiling. If you chose extra modules, check those names too.

The static settings build the scripts and modules into the server programs. [AzerothCore Linux build instructions](https://www.azerothcore.org/wiki/linux-core-installation)

### Compile and install

Once CMake lists `mod-playerbots`, start the build. The first command compiles the programs. If compilation succeeds, the second installs them and their configuration templates in `env/dist`.

Keep the SSH window open. Allow two hours or more on a VM, and expect progress to stay on one line while a large file compiles. Two parallel jobs limit how much memory the compiler uses at once.

~~~bash
sudo -u azerothcore -H cmake --build /opt/azerothcore/build --parallel 2 &&
  sudo -u azerothcore -H cmake --install /opt/azerothcore/build
~~~

### Check it worked

When both commands finish successfully, check the installed programs and templates.

~~~bash
sudo ls -l /opt/azerothcore/env/dist/bin/{authserver,worldserver}
sudo ls -l /opt/azerothcore/env/dist/etc/{authserver.conf.dist,worldserver.conf.dist,modules/playerbots.conf.dist}
~~~

Expect both programs and all three templates. Keep the source directory in place. The database updater reads SQL files from the checkout during startup.

You can pause here. The programs and templates stay on disk after you disconnect or shut down Debian. Reconnect and continue with [Part 2 — Configuration and first startup](configure.md).


## If it fails

For APT, MySQL and build errors, see [the recovery table](configure.md#if-a-step-fails).
