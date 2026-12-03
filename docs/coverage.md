# Walkthrough coverage and test status

This page tracks the Debian 13 AzerothCore and Playerbots walkthrough. **Documented** means a procedure is available in the repository. **Observed** means a result was reported from a test run. Record the route and exact revisions when promoting a checkpoint to verified.

## Batch 1 regression baseline

On 1 December 2026 the maintainer confirmed that all nine live verification stages passed on Debian 13 in VirtualBox with `server-lab` at `61f43df`. The run covered real tmux and MySQL tests, configuration recovery, Standard and Full database restoration, random bots, gameplay and incremental compilation.

Use this run as the regression baseline. For later changes, run the automated checks for the affected behavior and repeat a live step only when the change calls for it. Earlier observations and open measurements below describe their own runs.

## Batch A targeted VM verification

The maintainer confirmed the Debian 13 VM check at `server-lab` commit `eb72af0`. The terminal UI and administration test suites passed, the installed UI library worked, and `wow-help` listed the new update-pull commands. The follow-up adds colour to help and status output and was checked with targeted automated tests.

## Batch B installation candidate

The maintainer previously verified 25 to 50 random bots on the Debian 13 VM. The recorded Playerbots template at `63a27bf` defines `Playerbots.RandomBotAutologin` and both population settings.

Source inspection of Playerbot core `45aabaa60ce2ec7f545a01ca5f5cc85ebcc958b8` found a seed realm with both addresses set to loopback and an authserver realm-list refresh timer with a 20-second template default. Check the installed revision and observe a fresh client login before changing the guide's restart instructions.

Auction House Bot Plus `f685832994c825f90aa5a3dc0e1620aa568e875b` and Transmog `c13689cbaba4f53f0cfcfaa1fd83a0dae5b36582` were inspected. Combined compile, SQL application and in-game operation with Playerbots are pending on the existing VM.

The isolated administration, status, UI, path, CMake, configuration, backup and restore checks passed. The execution environment blocked the real tmux harness before startup at its private socket. The intermittent shutdown timeout reported in a separate sandbox still needs diagnosis. The VM harness now prints fixture events and process and pane state on failure.

## Setup through first play

| Area | Coverage | Evidence or remaining work |
| --- | --- | --- |
| Debian and SSH | [VirtualBox install, SSH, and sudo](debian/virtualbox.md). The dedicated-host route joins at the SSH checkpoint. | On 2026-11-28, Debian 13 was installed in VirtualBox using NAT, then switched to bridged Wi-Fi. PuTTY running in Cmder on the Windows host reached the VM over SSH, and `sudo whoami` returned `root`. Double-clicking the saved PuTTY session reopened the Debian shell. Optional key login was observed in an earlier VM test. DHCP reservation and address stability after a cold boot, Ethernet bridging, and gameplay from a second LAN PC are pending. A physical Debian install chapter is pending. |
| MySQL 8.4 | [APT source, administrator access, loopback binding, and binary logging](wow/install.md#2-install-the-build-tools-and-mysql). Use `skip-log-bin` on the standalone route and check for `binary_logging = 0`. | The earlier VM run used Oracle’s repository configuration menu and showed both 8.4 candidates. Oracle’s Debian 13 repository metadata and the signing fingerprint were checked for the direct APT source. A fresh VM run needs to confirm that APT accepts the signature and selects both candidates. MySQL accepted the administrator commands. Binary logging was on before the configuration change. Record the post-restart setting and listener checks. |
| Service account and source | [Dedicated account and private paths, plus the Playerbots fork and module](wow/install.md#3-create-the-service-account-and-get-the-source). | VM confirmed core `be923cbc45c3f1fab657f91d51fda999f6b81cc5` on `Playerbot` and module `63a27bf038a2215dc96d82b6a4b5027d4e8e9273` on `master`. |
| Build and game data | [CMake build and install](wow/install.md#4-build-and-install-the-programs), followed by [enUS server data](wow/configure.md#5-add-the-server-side-game-data). | Build reached its final stages and the data download was underway. Capture the installed binaries, templates, archive version, and successful data load on first boot. |
| First database import | [Four schemas and scoped grants](wow/configure.md#6-create-the-four-databases), live configs, and startup with database updates enabled. | Startup on the migrated host used existing databases. Fresh import on the VM still needs confirmation. Record the first SQL error if one occurs. |
| First startup | [Auth and world consoles, process ownership, listeners, and Playerbots initialization](wow/configure.md#8-start-the-server-and-check-playerbots). | On the fresh VM, worldserver reported ready after 1 minute 15 seconds and printed `PlayerbotWorldThreadProcessor initialized`. The output for process ownership and both listeners is still pending, along with orderly stop and restart. |
| Realm and Windows client | [Realm addresses, account creation, client configuration, and login checks](wow/first-play.md). Same-PC VirtualBox NAT and LAN addressing for bridged VMs and dedicated hosts are documented. | On the earlier same-PC NAT run, Windows reached both game ports. The maintainer reported entering the world in Shadowglen. Gameplay using the bridged VM’s LAN address and gameplay from a second PC are pending. |
| First bot and first backup | The maintainer tested automatic random bots with a range of 25 to 50. The guide also gives a way to disable automatic logins. | The maintainer reported adding a party bot on the earlier NAT VM. The command and expected result are in [first play](wow/first-play.md#5-invite-your-first-bot). The [backup chapter](wow/backup-restore.md) includes script installation. Verify a Full archive on the fresh VM. |

### Manual configuration and shortcut startup

The maintainer reported completing the build. The three live configs were owned by `azerothcore` with mode `600`. From the regular SSH login, `wow-start` submitted both launches and `wow-world` attached and detached. Status showed both processes running, their tmux sessions present, listeners on `3724` and `8085`, and MySQL active.

The backup directory was absent. The root filesystem showed 12G used after startup. Intermediate disk readings, client login on this run and the first backup remain open.

## Installation-specific follow-up

Use these checks when revisiting installation or collecting the missing measurements. Use the Debian 13 VM and its existing 80 GB virtual disk. Keep the bridge for a first test of gameplay at the VM’s LAN address and record the route used.

- [ ] Before the build, check the Windows client version, note the Debian and VirtualBox versions, check that APT authenticates the MySQL source and selects both 8.4 candidates, and save the MySQL version, loopback listeners, and binary logging result. Record both Git revisions.
- [ ] After the build, check both binaries, the three configuration templates, and the four data directories. Save the build duration separately from download time.
- [ ] Run `df -h /` after compilation, after extracting the game data, and after the first database import. Record the `Used` value for `/` at each point to help assess the proposed 40 GB disk.
- [ ] On first startup, record whether the empty databases populate and both consoles reach their expected startup messages. Save the process ownership and listener checks. Remove credentials before sharing output.
- [ ] Test both game ports from Windows using the address in first play. Enter the world and invite a party bot.
- [ ] Log out, stop both programs cleanly, and restart them using the same build. Log back in with the existing character and confirm that the realm still works.

## Follow-up coverage

| Area | Pending work |
| --- | --- |
| Backup and restore | The [archive and restore procedure](wow/backup-restore.md) was checked against the pinned scripts. The Windows transfer and disposable-VM character recovery drill remains pending. Cover raw SQL imports and single-character export separately. |
| Daily operation and updates | [Daily operation and game accounts](wow/daily-operation.md) covers start and stop, both consoles, power-off, and account tasks. Confirm restart with the same character, password reset on a spare login, and realm-specific GM assignment and removal after signing back in. Document recording revisions, backing up before updates, updating core and module together, rebuilding, reviewing changed templates, and troubleshooting build failures. A VM snapshot can supplement the backup before an update. |
| Host and database administration | [Windows access](debian/windows-access.md) covers saved WinSCP and HeidiSQL connections, private config exports and DHCP reservations. Reopen both saved connections on Windows and confirm the reserved LAN address after a cold boot. Headless VM operation is pending. |
| Boot-time startup | Optional systemd procedure. Verify service-account ownership, working directories and MySQL readiness, restart behavior, orderly stop, and console access on Debian. |
| Game administration and Playerbots | Cover dedicated GM accounts, password changes, console versus in-game command syntax, bot commands and chat scope, spec and gear changes, object interaction, and combat/non-combat strategies. Test login under bot load separately from the first-bot checkpoint. |
| Optional customization | Document module compatibility, configuration, and rollback before covering extras such as auction house bots, transmog, account-wide mounts, or race/class changes. Keep client addons and macros, the web map, and source-code customization outside first setup. |

## Record failures and fixes

Record the checkpoint, the first relevant error with secrets removed, the expected result, the Debian and MySQL versions when relevant, and the core and module revisions. Also record the smallest change that fixed it and the result when the checkpoint was rerun. Put confirmed recovery steps beside the affected procedure.

An earlier VM run confirmed that the MySQL root password prompt accepts a blank value for socket access and that the Git checks read both source checkouts under `/opt/azerothcore/src`. The `server-lab` checkout is needed later for backup tools.

Historical workarounds need matching evidence. The old January 30 InnoDB migration file was unavailable at its cited path in the tested module checkout. Confirm fresh import rather than altering an update file preemptively.

The pinned module template already sets `Playerbots.BotActiveAlone = 10`. Investigate current logs and load if authentication stalls before changing that value.
