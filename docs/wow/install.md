# Install AzerothCore and Playerbots on Debian 13

By the end of this chapter, your Debian machine will be running a Wrath of the Lich King realm. One program handles logins. The other runs the world you will enter from Windows in the next chapter.

The longest wait is the build in step 4. Once it finishes, you can take a break before downloading the game data. The maintainer followed this route on a fresh Debian 13 VM through first login and adding a party bot.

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
sudo apt install ca-certificates wget gnupg openssl python3 git cmake make gcc g++ clang libssl-dev libbz2-dev libreadline-dev libncurses-dev libboost-all-dev libjemalloc-dev unzip nano tmux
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

In the **Configuring mysql-apt-config** menu, check the **MySQL Server & Cluster** row. If it already says **Currently selected: mysql-8.4-lts**, use the arrow keys to highlight the **Ok** row in the list and press `Enter` to save. If another series is selected, open **MySQL Server & Cluster** with `Enter`, select `mysql-8.4-lts`, then highlight **Ok** in the main list and press `Enter`. If the install completes without showing a menu, continue to the APT check below.

When you are back at the Debian prompt, refresh APT and check the versions it would install.

~~~bash
sudo apt update
apt-cache policy mysql-server libmysqlclient-dev
~~~

Confirm that both candidates are version `8.4` and come from `trixie/mysql-8.4-lts`. If either candidate is missing or comes from another release series, run `sudo dpkg-reconfigure mysql-apt-config`, select `mysql-8.4-lts`, and repeat the APT check.

### Install MySQL

Run this command on its own. It opens the password screen during installation.

~~~bash
sudo apt install mysql-server libmysqlclient-dev
~~~

When the **Configuring mysql-community-server** screen asks for the root password, leave the field blank and press `Enter`. If asked to repeat it, leave that field blank too. This enables local socket authentication. Debian's root user can then open the MySQL administrator prompt with `sudo mysql`. Record that access method under **MySQL administrator** in your password manager. MySQL root is a database administrator account, separate from the Debian login.

Once the installer returns to Bash, check the service and version. **Paste the whole block.**

~~~bash
systemctl is-active mysql
sudo mysql -e 'SELECT VERSION();'
~~~

Expect `active` and a server version starting with `8.4.`. If MySQL asks for a root password because you set one, save it under **MySQL root** in your password manager. Add `-p` to the MySQL administrator commands and enter that password at the prompt. [MySQL APT installation manual](https://dev.mysql.com/doc/refman/8.4/en/linux-installation-apt-repo.html)

### Keep the database local and limit log growth

Keep MySQL on Debian's loopback address, which is reachable from Debian itself. This standalone setup disables binary logging with `skip-log-bin` to limit disk growth during imports and play. Binary logs record database changes for replication and point-in-time recovery. With logging disabled, the backup workflow restores to the time of a saved backup. Keep binary logging enabled if you use replication or rely on point-in-time recovery. [MySQL binary logging options](https://dev.mysql.com/doc/refman/8.4/en/replication-options-binary-log.html)

Open the MySQL option file as your regular user with `sudo`. 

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

Still at `mysql>`, run each grant separately and check for `Query OK` each time. Then run `EXIT;` to return to Bash.

~~~sql
GRANT ALL PRIVILEGES ON acore_auth.* TO 'acore'@'127.0.0.1';
GRANT ALL PRIVILEGES ON acore_characters.* TO 'acore'@'127.0.0.1';
GRANT ALL PRIVILEGES ON acore_world.* TO 'acore'@'127.0.0.1';
GRANT ALL PRIVILEGES ON acore_playerbots.* TO 'acore'@'127.0.0.1';
EXIT;
~~~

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

**Paste the whole block**, including the final `PY`. You do not need to edit any lines inside it. If `sudo` asks first, use your Debian login password. When you see `AzerothCore database password:`, enter the generated password you tested in step 6. You can right-click to paste it if your terminal supports that. The password stays hidden. Press `Enter` to continue.

~~~bash
sudo -u azerothcore -H python3 - <<'PY'
import getpass
import os
import re
import tempfile
import warnings
from pathlib import Path

warnings.simplefilter("error", getpass.GetPassWarning)
try:
    password = getpass.getpass("AzerothCore database password: ")
except (getpass.GetPassWarning, EOFError):
    raise SystemExit("Open an interactive Debian SSH session and try again.")
if not re.fullmatch(r"[0-9a-f]{48}", password):
    raise SystemExit("Use the 48-character password generated in step 6.")

def connection(database):
    return f'"127.0.0.1;3306;acore;{password};{database}"'

config_dir = Path("/opt/azerothcore/env/dist/etc")
settings = {
    "authserver.conf": {
        "LoginDatabaseInfo": connection("acore_auth"),
    },
    "worldserver.conf": {
        "LoginDatabaseInfo": connection("acore_auth"),
        "WorldDatabaseInfo": connection("acore_world"),
        "CharacterDatabaseInfo": connection("acore_characters"),
        "DataDir": '"/opt/azerothcore/env/dist/bin"',
    },
    "modules/playerbots.conf": {
        "PlayerbotsDatabaseInfo": connection("acore_playerbots"),
        "Playerbots.Enabled": "1",
        "Playerbots.RandomBotAutologin": "0",
        "Playerbots.MinRandomBots": "0",
        "Playerbots.MaxRandomBots": "0",
    },
}

updates = {}
for name, values in settings.items():
    path = config_dir / name
    source = path if path.exists() else path.with_suffix(".conf.dist")
    try:
        content = source.read_text(encoding="utf-8")
    except OSError as error:
        raise SystemExit(f"Could not read {source}: {error.strerror}")
    for key, value in values.items():
        pattern = rf"^[ \t]*{re.escape(key)}[ \t]*=.*$"
        content, matches = re.subn(
            pattern, lambda _: f"{key} = {value}", content, flags=re.MULTILINE
        )
        if matches != 1:
            raise SystemExit(f"{source}: expected one active setting for {key}.")
    updates[path] = content

with tempfile.TemporaryDirectory(dir=config_dir) as staging:
    staged = {}
    for i, (path, content) in enumerate(updates.items()):
        with tempfile.NamedTemporaryFile(
            mode="w", encoding="utf-8", dir=staging, prefix=f"{i}-", delete=False
        ) as output:
            output.write(content)
        staged[path] = output.name
    for path, temporary_path in staged.items():
        os.replace(temporary_path, path)
        print(f"Configured {path}")
PY
~~~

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
