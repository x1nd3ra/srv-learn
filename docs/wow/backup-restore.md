# Back up and restore the realm

Save the realm after first play and keep a copy outside Debian. Later, use a disposable VM to confirm that the backup brings back your character.

## Before you start

Start in the SSH terminal as your regular Debian user. You need the [working realm](first-play.md), local MySQL administrator access through `sudo mysql`, and private storage on Windows for the off-host copy.

Choose the backup that covers the change you want to recover from. Both types include the installed configuration directory, which contains database credentials.

| Type | Databases included by these scripts | When to use it |
| --- | --- | --- |
| Standard | `acore_auth`, `acore_characters` | Save game accounts and character progress between sessions. Restoring it leaves world and Playerbots data at their current state. |
| Full | Both above, plus `acore_world` and `acore_playerbots` | Make your first backup, or save the four databases together before an update. |

Additional module databases need separate coverage. Keep your source revisions, local source changes and matching game data available separately. A fresh machine also needs the server programs, MySQL login and grants from the [installation guide](install.md).

## Short version

With the tools installed and both game processes stopped, run `wow-backup-full`, then `wow-restore --check`. Select the new archive by name and copy it off Debian using step 4. For routine Standard backups use `wow-backup`.

## 1. Install the archive tools

Use a separate checkout for these archive tools. This keeps any existing scripts branch in its own directory.

~~~bash
git clone https://github.com/x1nd3ra/server-lab.git "$HOME/server-lab-archive-tools" &&
  git -C "$HOME/server-lab-archive-tools" switch --detach 01ee2027f97d3bf12ba34582c9deb9d2202065d6
~~~

If that folder already exists, run `git -C "$HOME/server-lab-archive-tools" rev-parse HEAD`. Continue when it prints the revision above.

Install the two scripts together so the restore tool can call its matching backup tool.

~~~bash
sudo install -d -o root -g root -m 0755 /usr/local/lib/server-lab/wow &&
  sudo install -o root -g root -m 0644 "$HOME"/server-lab-archive-tools/scripts/wow/wow-{backup,restore}.sh /usr/local/lib/server-lab/wow/
~~~

Load the commands in your SSH terminal.

~~~bash
source "$HOME/server-lab-archive-tools/scripts/wow/acore-admin.bash"
~~~

Run `type -t wow-backup-full` and look for `function`. Source the same file again in a new SSH terminal if needed. When moving to a reviewed newer release, refresh both installed scripts and load the matching functions together.

## 2. Make the first Full backup

Note one character’s name, level and location so you can recognize its saved state later. Log out. Follow the [orderly stop and process check](daily-operation.md#4-stop-the-realm-and-optionally-power-off). Leave Debian and MySQL running.

Keep other database writers stopped until the backup finishes. Each database is dumped separately. Save the [core and module revisions](install.md#record-the-source-revisions) alongside your backup record, including revisions for any extra modules.

Check free space on the backup drive. Allow room for all four dumps and the configuration.

~~~bash
df -h /srv
~~~

Start the Full backup.

~~~bash
wow-backup-full
~~~

Wait for the last line beginning with `ARCHIVE_PATH=`. Save the whole path. It names a timestamped directory under `/srv/backups/azerothcore`. An interrupted run can leave a staging folder. Choose a completed archive for the next step.

## 3. Check the archive

In the SSH terminal, open the archive checker. This mode can also run while the realm is online.

~~~bash
wow-restore --check
~~~

Select the number for the Full archive you just made. Check that it passes the completion marker, manifest, database list, file checksums, and compressed dump checks. A checksum is a fingerprint of a file’s contents. The checker also looks inside each dump for the expected database and its completion line.

You can [start the realm again](daily-operation.md#2-start-the-realm) after a successful backup. The archive checks establish that its files are intact. Step 5 checks whether a player can actually return to the saved world.

## 4. Keep a copy on Windows

The archive is private to the Debian administrator. Package it for transfer without changing the original permissions. Replace `ARCHIVE_FOLDER` with the last part of the saved archive path, including its timestamp and suffix.

~~~bash
archive=ARCHIVE_FOLDER
export_dir=$(mktemp -d "$HOME/realm-backup.XXXXXX") &&
  sudo tar -C /srv/backups/azerothcore -cf - "$archive" > "$export_dir/$archive.tar" &&
  sha256sum "$export_dir/$archive.tar"
~~~

Save the printed hash and path. In [WinSCP](../debian/windows-access.md#1-copy-files-with-winscp), download that tar file to a private Windows folder. It contains the database dumps and configuration passwords.

In Windows PowerShell, replace `PATH_TO_TAR` with the downloaded file’s path.

~~~powershell
Get-FileHash -Algorithm SHA256 -LiteralPath 'PATH_TO_TAR'
~~~

Compare all the characters with the Debian hash. Uppercase and lowercase letters mean the same thing here. If they match, remove the temporary tar file and its temporary folder from your Debian home using WinSCP. Keep the original archive and the Windows copy.

You can stop here. Leave Debian running only if people are playing or it provides other services. Resume at step 5 when you have a disposable recovery machine.

## 5. Restore on a disposable VM

Use a separate Debian VM with the matching server revisions, game data, configs, MySQL login and grants. Use a private test network or separate NAT rules so the client reaches that VM. Log in over SSH, install the same archive tools there, and stop both game processes.

Upload your own verified tar file to your regular user’s home on the recovery VM. Replace `ARCHIVE_FOLDER` below with the original folder name. Check the uploaded hash against the hash saved in step 4.

~~~bash
archive=ARCHIVE_FOLDER
sha256sum "$HOME/$archive.tar"
~~~

After it matches, place the archive under the backup root. Use a fresh recovery VM with no existing archive of that name.

~~~bash
sudo install -d -o root -g root -m 0700 /srv/backups/azerothcore &&
  sudo test ! -e "/srv/backups/azerothcore/$archive" &&
  sudo tar -C /srv/backups/azerothcore -xf "$HOME/$archive.tar"
~~~

Run `wow-restore --check` on the recovery VM and select the transferred Full archive. After it passes, run `hostname` and confirm you are connected to the disposable machine.

**Warning:** Restore drops and recreates the databases listed in its preview. Check the target machine, archive name, date and database list before confirming.

~~~bash
wow-restore
~~~

Select the Full archive and read the preview. For this drill, type `RESTORE FULL` only when all four targets and the timestamp match. A Standard restore asks for `RESTORE STANDARD` and replaces only its two databases.

The tool makes and verifies a safety backup of the target state before replacing databases. If a target database is missing, it creates an empty one for that backup. The import replaces the database so tables added after the backup cannot survive by accident.

Wait for `Restore finished.` and save the safety backup path. Restore leaves the VM’s configuration files in place. If recovering onto a different installation, compare the archive’s `config/` with `/opt/azerothcore/env/dist/etc/` and reconcile paths, credentials and module settings before startup. Keep live files private to `azerothcore`.

### Check it worked

[Start the recovery realm](daily-operation.md#2-start-the-realm). Check its realm address and point the Windows client at the recovery VM using [first play](first-play.md). Sign in with the backed-up game account and enter the world. Compare the character’s name, level and location with your notes.

You can stop the recovery VM after this check. Keep the last working off-host copy when clearing older backups. To undo a restore, keep both game processes stopped and select the safety backup printed by that run. Confirm its timestamp and scope before proceeding.

## If it fails

| What you see | What to do |
| --- | --- |
| A game process is still running | Stop it through its console and repeat the process check. The archive tools leave shutdown to you. |
| A database is missing or local MySQL access fails during backup | Check `sudo mysql` and the [four databases](install.md#6-create-the-four-databases). Resolve the missing data before making a Full backup. |
| An archive fails a checksum or dump check | Keep the failed copy for diagnosis. Check the original. Transfer again if the original passes, or choose an earlier verified backup. |
| The safety backup fails | Read the first error and check free space and MySQL access. Resolve it before attempting replacement. |
| An import fails after replacement starts | Keep both programs stopped. Record the database name, first error and safety backup path. Fix the cause, then use the verified safety backup to recover the pre-restore database contents. A partial import needs recovery before play. |

## Next step

Keep the verified off-host copy and its source revisions. Use [update and recovery](updates.md) when you are ready to change the server.

## Sources

- [Archive scripts and installation paths](https://github.com/x1nd3ra/server-lab/tree/01ee2027f97d3bf12ba34582c9deb9d2202065d6/scripts/wow)
