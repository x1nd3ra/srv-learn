# Prepare an AzerothCore update and recover from build failures

Keep a way back to the working realm before changing its source, configuration, or databases.

## Short version

Record the source revisions and make a verified Full backup. On VirtualBox, take a snapshot after shutting Debian down. Review the new configuration templates before starting the updated server.

## Before you start

Use the SSH terminal with your regular Debian account. The examples use the [installation layout](install.md#3-create-the-service-account-and-get-the-source). Read the release notes for your core and installed modules before choosing the revisions to build.

## 1. Save the working state

Record the core and module commit IDs with the [revision checks](install.md#record-the-source-revisions). Record the revision for every additional module. Check each checkout for local edits with `git status --short` and preserve those edits and any untracked files in a separate copy before changing the source.

Use the [orderly stop procedure](first-play.md#2-set-the-realm-address) for both programs. Make and verify a Full backup of the databases and configuration using your installed [server-lab backup tools](https://github.com/x1nd3ra/server-lab/tree/main/scripts/wow). Copy the verified archive off the Debian machine. Confirm the backup covers any extra databases your modules use.

### Optional VirtualBox snapshot

A snapshot saves the VM's state so you can return to it if the update fails. Check free space on the Windows drive that holds the VM. The files used to record later changes grow as the VM writes to disk.

**Warning** Shutting down Debian disconnects SSH. Finish the backup and stop both server programs first.

~~~bash
sudo shutdown now
~~~

When VirtualBox shows **Powered Off**, select the VM in VirtualBox Manager. Open **Snapshots**, choose **Take**, and give the snapshot a name you can recognise. Check that it appears in the list. Start Debian again and reconnect before updating.

**Warning** Restoring a snapshot rolls the VM's disks and settings back to that point, including database progress and files created afterward. Save anything you need from the current state before choosing **Restore**. Keep the off-VM backup available if you need to recover on another machine. [VirtualBox snapshots](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/working-with-vms.html#snapshots)

## 2. Review configuration after rebuilding

Build and install the chosen core and module revisions together using the [build procedure](install.md#4-build-and-install-the-programs). Keep the server stopped while you review the new `.conf.dist` templates against the live `.conf` files. New options in a template need a decision before you add them to a live file.

| Approach | When to use it |
| --- | --- |
| Merge into the live files | Use this for routine updates. Keep the existing values, read the descriptions of new and changed options, and add what your installation needs. If you installed `wow-config-update`, review each proposal from its interactive merger. |
| Reset from the new templates | Use this when you want to rebuild the configuration. **Warning** This replaces live settings, including database credentials and module choices. Verify your config backup first. If you installed `wow-config-overwrite`, review the target list before confirming, then re-enter and check your values before startup. |

Check the database connections, data directory, and each module you enabled. Keep configuration copies private because they can contain passwords. Use the same [startup checks](install.md#8-start-the-server-and-check-playerbots) when the new settings are ready. Startup can apply database migrations, so keep the pre-update backup until you have entered the world and checked your character.

### Check it worked

Confirm the server reaches world startup with the intended modules. Log in, enter the realm, and check that your character and progress are present before retiring the rollback copy.

## 3. If the build fails

1. Save the first compiler or CMake error. Check disk space with `df -h /opt` and memory with `free -h`. If the compiler was killed because Debian ran out of memory, retry with `--parallel 1`.
2. Confirm the configured source and that CMake lists the modules you intend to build. If stale output is suspected, use a clean build with the same revisions. With the admin commands installed, use `wow-compile`, or add `--clean-first` to the build command in the install guide.
3. If the error names an optional module, check which core revision it supports. For diagnosis, move that checkout outside the source tree, configure again, and try a clean build. Keep the checkout and local edits so you can put them back. If needed, repeat with only Playerbots to see whether the base setup builds.
4. If local source edits are involved, compare the failing files with the recorded revision. **Warning** `git restore` can discard tracked edits. Save your changes first and restore only the identified paths, or try a separate checkout of the recorded revisions.
5. If you need to roll back after activating the update, restore the powered-off snapshot, or rebuild the recorded source revisions and restore the matching configuration and databases from the verified Full backup. Restore to a disposable VM first if recovery is uncertain. Check the realm before returning it to service.

A build with modules temporarily removed is a diagnostic result. Return the modules you need, configure again, rebuild, and restart with the intended set. Source edits take effect after a rebuild and restart.
