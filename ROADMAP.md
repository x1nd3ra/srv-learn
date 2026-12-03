# AzerothCore walkthrough roadmap

Use this page to choose the next work batch. [Coverage and test status](docs/coverage.md) records evidence. [Start here](docs/start-here.md) is the reader's route through the guide.

## Scripts batch status

Batch 1 passed all nine live stages on Debian 13 in VirtualBox at `server-lab` commit `61f43df`. Use the [Batch 1 regression baseline](docs/coverage.md#batch-1-regression-baseline) for future work. A full installation or repeat of all nine stages is needed only for changes that warrant that coverage.

Batch A is closed. The shared Bash UI and scoped fast-forward source updates passed targeted VM verification at `server-lab` commit `eb72af0`. The presentation follow-up has targeted automated coverage. Batch B is in review on `testing`. The open checks cover startup diagnostics, optional modules and the revised installation flow.

## Highest priority: reduce setup fatigue

- [ ] Walk through Debian setup, WoW installation, and first play in reading order. Mark every switch between Windows, SSH, the VM console, MySQL, tmux, and a browser. Group work in the same place and put instructions and expected output beside the action. Keep references for background and troubleshooting.
- [ ] Compare the structure and pacing with the older [WoW installation](https://github.com/x1nd3ra/server-learn/blob/main/docs/wow/10-installation.md) and [Debian installation](https://github.com/x1nd3ra/server-learn/blob/main/docs/00-debian/00-installation.md) guides. Review any corresponding material in server-lab too.
- [x] Restore terminal basics, terminal tools, Git, and tmux as [optional preparation](docs/debian/terminal-prep.md). Link it from Start here and keep the essential commands in the walkthrough.
- [ ] Label optional commands, settings, modules, and addons where the choice appears. Explain who benefits and where readers continue if they skip it.
- [x] Use the VM-tested random-bot range of 25 to 50 and document how to disable automatic logins.
- [ ] After release, consider a startup progress indicator.
- [ ] End each walkthrough stage with a safe stopping point. State what should be complete, whether anything needs to stay running, and exactly where to resume.

## 1. Revise the VirtualBox setup

- [ ] Record the VirtualBox version and exact settings on the Windows test host. Check the motherboard, CPU, acceleration, disk, display, and network settings before installing Debian.
- [ ] Test the proposed VM settings in a clean Debian 13 amd64 guest. Record any unavailable toggles and whether the settings differ between Intel and AMD hosts.
- [ ] Test bridged networking on a trusted home LAN. Choose the Windows adapter actually connected to the LAN, keep the guest MAC fixed, and reserve an IPv4 address in the router's DHCP settings. Confirm the reservation survives a cold boot. Record Ethernet and Wi-Fi results separately.
- [ ] Confirm SSH and sudo from Windows, including password login and the optional key setup, then log in and enter the realm from a second LAN PC. Confirm that the client and realm settings use the guest LAN IP and that MySQL still listens on loopback.
- [x] Lead with NAT for same-PC play and one concrete Windows command, `ssh -p 2222 YOUR_USER@127.0.0.1`. Signpost bridged networking for LAN play. Password login completes the walkthrough. SSH keys are optional.
- [x] Identify 4 vCPUs, 8 GB RAM and an 80 GB disk as the allocation used in four drills.
- [ ] Assess the proposed 40 GB disk using the three `df -h /` readings in coverage. Record other hardware settings individually.
- [ ] Write a dedicated hardware guide covering boot media, disk selection, headless Debian, LAN access, and SSH with optional key setup. Join the common install at the SSH and sudo checkpoint.

## 2. Installation-specific checks for a blank VM

- [ ] Add optional Auction House Bot and Transmog choices to `install.md` before the first build so readers can include either without a second compile. For each, document the supported revision, installation, configuration, recommended values and tradeoffs, success check, and how to skip it. Test the base install and both modules together.
- [ ] Provide a short command-first route for experienced users, following the older guide's short version. Retain prerequisites, checks, prompts, and paste boundaries. Choose inline summaries or one quick guide based on which is easier to keep synchronized with the full route.
- [ ] Check the Windows 3.3.5a client before starting. Record the Debian, VirtualBox, MySQL, core, module, and guide versions.
- [ ] Verify that APT authenticates the MySQL 8.4 LTS source. Check both package candidates, local administrator access, listening addresses, and binary logging after restart.
- [ ] Run the combined build and install block, the upstream game-data helper and its fallback, and the pinned configuration helper. Check both binaries, templates, data directories, and config permissions.
- [ ] Verify fresh database imports and the four scoped grants. Exercise partial SQL recovery. Evaluate a single setup helper only if it can resume safely and preserve the visible login check.
- [ ] Read and execute at a relaxed pace. Target 30–60 minutes for careful reading and active work. Record compilation, downloads, and database import waits separately. Capture each spot where the reader guessed, reread, or switched consoles unexpectedly.

## 3. First play and routine scripts

- [ ] Test whether a realm address change takes effect after the auth server refreshes while both processes remain running. Enter the world from Windows before removing the restart sequence.
- [ ] Inventory all server-lab scripts and map them to the guide steps they can simplify. Use tested scripts in the normal path wherever they replace tedious or error-prone multiline commands. Explain what each script changes and how to verify the result.
- [ ] Check the installed server-lab scripts against the fresh service account, paths, and tmux sessions. Audit start, clean stop, status, console access, and first-start prompts. Use one documented checkout or installation step and keep manual recovery commands available.
- [ ] Verify the first party bot on both supported routes. Recommend Botraiser as an optional client addon for controlling a party or raid through its configurable panel. Cover installation, the first in-game check, and the built-in command for readers who skip it.
- [x] Document [Standard and Full backups, archive checks, off-host transfer and disposable restore](docs/wow/backup-restore.md).
- [ ] Exercise the published route on the fresh VM and recover the saved character on a disposable VM.

## 4. Operations and follow-up chapters

- [ ] Complete the update cycle around the existing [update safety steps](docs/wow/updates.md). Add the revision check, source update for core and installed modules, rebuild, database update on startup, and return-to-play check.
- [x] Document saved WinSCP and HeidiSQL connections over SSH and stable LAN addressing in [Windows access](docs/debian/windows-access.md).
- [ ] Document starting a headless VM and reconnecting after reboot. Evaluate optional boot-time startup with systemd separately.
- [ ] Add game administration and Playerbots coverage, including GM accounts, chat and console commands, party strategies, and a separate bot-load test.
- [ ] Add optional modules, client addons, and customization after documenting compatibility checks and rollback. Track raw SQL and single-character exports separately.
- [ ] Reconcile the coverage page with each test run. Produce the video walkthrough after the written route is stable.

- [ ] Run the update safety and Windows access procedures on a disposable VM. Check snapshot recovery, the config helpers, SFTP download, HeidiSQL, and the LAN address after a reboot.

## QoL to place

Convenience material from the earlier `server-learn` repository that `srv-learn` does not carry yet. Each row names the source and the chapter where it saves the reader time. Move a row to the chapter in the same commit that writes it, then tick it here.

Two rules for every row. First, rewrite in your own words and link the source (AGENTS.md ground rule 2). The tips from the "QoL guide" are another author's work, so keep private source mappings in maintainer materials and cite public upstream documentation for commands. Second, adapt paths and accounts to this guide: the server lives in `/opt/azerothcore` and runs as the service account `azerothcore`. The old tips use `~/azerothcore-wotlk` and root.

Source names: **QoL** is `docs/reference/original-guides/qol guide.txt`. **Tools**, **Ops**, **Updates**, **DB** and **Post-install** are the pages in `docs/00-debian/` and `docs/wow/` of `server-learn`, named in each row.

### Update chapter (batch 4)

- [x] [Snapshot before an update](docs/wow/updates.md#optional-virtualbox-snapshot).
- [x] [New config options after an update](docs/wow/updates.md#2-review-configuration-after-rebuilding).
- [x] [Build-failure ladder, in this order](docs/wow/updates.md#3-if-the-build-fails).
- [x] [After any source edit: rebuild, then restart](docs/wow/updates.md#3-if-the-build-fails).

### Terminal preparation (`docs/debian/terminal-prep.md`)

- [x] **Midnight Commander setup.** Document installation, Nano, the Debian wrapper, and panel preferences. [Terminal preparation](docs/debian/terminal-prep.md#midnight-commander)
- [x] **Midnight Commander keys.** Document navigation, search, file operations, and terminal fallback. [Keyboard shortcuts](docs/debian/terminal-prep.md#keyboard-shortcuts)
- [ ] **Open decision: `mc` and the service account.** Files under `/opt/azerothcore` belong to `azerothcore`, so `mc` as your own user may not edit them. Decide whether the page shows `sudo -u azerothcore -H mc` or leaves `mc` for your own files. Needs a test on Debian.
- [ ] **Other tools.** Terminal preparation covers `htop`, `ncdu`, `tree`, `ss`, `journalctl` and `systemctl`. Review `fastfetch` and `lsof` and decide whether the existing tool examples need more detail. Decide which belong in terminal-prep and which in the troubleshooting tables. Source: Tools §3 to §8.

### Shortcut commands (new page, suggested `docs/wow/commands.md`)

- [ ] **The `wow-*` shortcuts.** Start, stop, console access, build, update preview, config editing, backup and restore. A draft exists (`wow-commands.md`, delivered with this list) and needs the script fixes applied before it goes in. Source: Ops §7; `bashrc-aliases.md`.
- [x] [Orderly stop, process check and power-off](docs/wow/daily-operation.md#4-stop-the-realm-and-optionally-power-off). Integrate `wow-stop` with the shortcut batch.
- [x] [Game accounts and console commands](docs/wow/daily-operation.md#5-manage-game-accounts). Covers player creation, GM access, password reset, online accounts and server information.

### Optional customisation chapter (after batch 4)

- [ ] **Source-code tweaks.** Two edits from the QoL guide: remove the LFG cooldown and dungeon deserter debuff (`LFGMgr.cpp`, two places) and stop hunter pets losing happiness (`Pet.cpp`). Describe what to change and link the applicable upstream source revision. Do not paste the code (AGENTS.md ground rule 2). Include the rescue (`git restore`), the rebuild note, and a warning that updates can overwrite the edits. Source: QoL, "Source code changes".
- [ ] **Client comfort.** Unbind keys you do not use, the author's key list, the Bartender4 shortcut `/bt`, and turning off the full-screen glow with `/console ffxglow 0`. Source: QoL, "Favorite keybinds".
- [ ] **Macros.** `.playerbot bot init=auto` on F1 to change a bot's spec and level it to yours. `/p attack` on T so all bots attack. The macro pattern that mutes the sound effect while no target exists, then restores it. Source: QoL, "Macros". Check the sound pattern on the 3.3.5a client before publishing.

### Playerbots chapter (batch 4, "game administration and Playerbots")

- [ ] **Make bots use objects.** Whisper `los` to list nearby objects, then `u` plus a shift-clicked object link, for example a summoning stone. Source: QoL, "Bot commands".
- [ ] **Set a bot's spec for a dungeon.** `talents spec list`, `talents spec SPEC pve`, then `maintenance` and `autogear`. This reaches specs that the `init=auto` cycle skips, such as feral cat or PvP specs. Specs persist after logout. Source: QoL.
- [ ] **Strategies.** Combat (`co`) and non-combat (`nc`) strategies, `?` to list them, examples (`-dps assist` for a healer, `+cc` for crowd control, `+tremor`, `-save mana`). Strategies reset when a bot logs in again. Source: QoL, "Bot strategies".
- [ ] **Server-wide default strategies.** `AiPlayerbot.RandomBotCombatStrategies` and `AiPlayerbot.CombatStrategies` in the Playerbots config, then restart. Open it with `wow-conf playerbots`. Source: QoL.
- [ ] **Label the author's opinions as opinions.** The QoL guide says some strategies "seem to do more damage" and that disabling `save mana` may help. These are untested claims. Either test them or leave them out.

### Windows access and network (batch 4, "stable addressing, Windows file access")

- [x] [Copy configs to Windows](docs/debian/windows-access.md#copy-one-protected-configuration-file).
- [x] [Private LAN address](docs/debian/windows-access.md#3-keep-the-lan-address-stable).
- [x] [Security boundaries](docs/debian/windows-access.md#3-keep-the-lan-address-stable).
- [x] [HeidiSQL through SSH](docs/debian/windows-access.md#2-connect-heidisql-through-ssh).

## Scripts and documentation status

The [script command reference](https://github.com/x1nd3ra/server-lab/blob/35cd159e60c597a162714ed3164c9aab774f08ca/scripts/wow/README.md) lists the commands on server-lab main.

| Area | Landed | Pending |
| --- | --- | --- |
| Installation and first play | VirtualBox, SSH, MySQL, build, manual configuration, and first login. The local database login matches the templates. | Installation-specific checks, second-PC play, disk measurements and population tuning. |
| Daily operation | Manual guide and game accounts. Scripts provide start, stop, separate auth/world starts, console access, `wow-status` and `wow-help`. | Link the command reference from the public guide. |
| Build, updates and config | Build helpers, Git module discovery, preview commands, config lookup and installed merge/reset/revert wrappers. | Complete the update walkthrough and verify startup after updates. Preview fetches changes without applying them. |
| Archives | Backup/restore chapter, shared overridable Standard and Full lists and provenance lookup under the source checkout. Batch 1 covered real MySQL and both restore modes. | Refresh the public guide’s pinned script instructions and check off-host character recovery separately. |
| Shared Bash UI | Restore has terminal-aware colours. | Review the shared Bash UI revision and its targeted regression checks. |

See [coverage](docs/coverage.md) for live results. Apply the [script rules](STYLE.md#13-scripts) to new work. The scripts repository still needs a decision on a pointer or local copy of those rules.

## Review cadence

The assistant takes the first pass through each batch, checks commands and published instructions, and brings the maintainer only the decisions and live tests that need their input. Consolidate review notes so the maintainer can read one stable revision per batch.

Work independently within the approved batch. Ask one focused question when a decision changes scope or is costly to reverse. At handoff, summarize the result, consequential decisions, checks performed, and remaining uncertainty. Recommend the next batch, mention alternatives when they matter, and wait for the maintainer’s choice.

Assume a reader has never used a terminal. Explain the immediate goal before the command, define unfamiliar terms where they first matter, and show what success looks like before introducing another task. Keep technical detail and give readers time to absorb it.

Whenever the full procedure changes, review the corresponding quick-guide commands in the same change. Check prerequisites, command order, paste boundaries, prompts, and success checks against the full procedure.

Finish a batch by recording the route, versions, expected result, observed result, and the smallest confirmed fix for each failure. Review instructions in reading order before publishing. For each proposed change, identify the exact place the reader gets stuck and the result that would show the change helped.
