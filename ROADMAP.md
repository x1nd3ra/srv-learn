# AzerothCore walkthrough roadmap

Use this page to choose the next work batch. [Coverage and test status](docs/coverage.md) records evidence. [Start here](docs/start-here.md) is the reader's route through the guide.

## Highest priority: reduce setup fatigue

- [ ] Walk through Debian setup, WoW installation, and first play in reading order. Mark every switch between Windows, SSH, the VM console, MySQL, tmux, and a browser. Group work in the same place and put instructions and expected output beside the action. Keep references for background and troubleshooting.
- [ ] Compare the structure and pacing with the older [WoW installation](https://github.com/x1nd3ra/server-learn/blob/main/docs/wow/10-installation.md) and [Debian installation](https://github.com/x1nd3ra/server-learn/blob/main/docs/00-debian/00-installation.md) guides. Review any corresponding material in server-lab too.
- [x] Restore terminal basics, terminal tools, Git, and tmux as [optional preparation](docs/debian/terminal-prep.md). Link it from Start here and keep the essential commands in the walkthrough.
- [ ] Label optional commands, settings, modules, and addons where the choice appears. Explain who benefits and where readers continue if they skip it.
- [ ] Before release, remove test-only settings and procedures from the walkthrough. Move test evidence to coverage. Replace the forced zero random Playerbots setting with optional, tested recommendations for different host capacities and play styles.
- [ ] End each walkthrough stage with a safe stopping point. State what should be complete, whether anything needs to stay running, and exactly where to resume.

## 1. Revise the VirtualBox setup

- [ ] Record the VirtualBox version and exact settings on the Windows test host. Check the motherboard, CPU, acceleration, disk, display, and network settings before installing Debian.
- [ ] Test the proposed VM settings in a clean Debian 13 amd64 guest. Record any unavailable toggles and whether the settings differ between Intel and AMD hosts.
- [ ] Test bridged networking on a trusted home LAN. Choose the Windows adapter actually connected to the LAN, keep the guest MAC fixed, and reserve an IPv4 address in the router's DHCP settings. Confirm the reservation survives a cold boot. Record Ethernet and Wi-Fi results separately.
- [ ] Confirm SSH and sudo from Windows, including password login and the optional key setup, then log in and enter the realm from a second LAN PC. Confirm that the client and realm settings use the guest LAN IP and that MySQL still listens on loopback.
- [ ] Lead with NAT for same-PC play and one concrete Windows command, `ssh -p 2222 YOUR_USER@127.0.0.1`. Signpost bridged networking for LAN play. Password login completes the walkthrough. SSH keys are optional.
- [ ] Describe 4 vCPUs, 8 GB RAM and an 80 GB virtual disk as the allocation used successfully in four drills. Record other hardware settings individually. Minimum and recommended hardware remain open.
- [ ] Write a dedicated hardware guide covering boot media, disk selection, headless Debian, LAN access, and SSH with optional key setup. Join the common install at the SSH and sudo checkpoint.

## 2. Re-run the installation from a blank VM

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
- [ ] Make and verify a Full backup on the fresh VM. Document Standard versus Full, off-host copies, and a restore test on a disposable VM. Confirm restored login and character progress.

## 4. Operations and follow-up chapters

- [ ] Document the update cycle, including pre-update backup, core and module revisions, rebuild, template review, database updates, and recovery.
- [ ] Document stable addressing, headless operation, Windows file access, and GUI database access through SSH. Evaluate optional boot-time startup with systemd separately.
- [ ] Add game administration and Playerbots coverage, including GM accounts, chat and console commands, party strategies, and a separate bot-load test.
- [ ] Add optional modules, client addons, and customization after documenting compatibility checks and rollback. Track raw SQL and single-character exports separately.
- [ ] Reconcile the coverage page with each test run. Produce the video walkthrough after the written route is stable.

## QoL to place

Convenience material from the earlier `server-learn` repository that `srv-learn` does not carry yet. Each row names the source and the chapter where it saves the reader time. Move a row to the chapter in the same commit that writes it, then tick it here.

Two rules for every row. First, rewrite in your own words and link the source (AGENTS.md ground rule 2). The tips from the "QoL guide" are another author's work, so keep private source mappings in maintainer materials and cite public upstream documentation for commands. Second, adapt paths and accounts to this guide: the server lives in `/opt/azerothcore` and runs as the service account `azerothcore`. The old tips use `~/azerothcore-wotlk` and root.

Source names: **QoL** is `docs/reference/original-guides/qol guide.txt`. **Tools**, **Ops**, **Updates**, **DB** and **Post-install** are the pages in `docs/00-debian/` and `docs/wow/` of `server-learn`, named in each row.

### Update chapter (batch 4)

- [ ] **Snapshot before an update.** Stop the server, `shutdown now`, take a VirtualBox snapshot, start the VM, then update. Source: QoL, "Updating AzerothCore". Reader benefit: a one-click way back if the build or database update breaks.
- [ ] **New config options after an update.** An update never touches your config files, so new options do not appear. Explain the two ways to get them (merge by hand, or reset to the new template and re-enter your settings) and why the first is safer. Use `wow-config-update` and `wow-config-overwrite` instead of the old `cp` commands. Source: QoL; Updates §6.
- [ ] **Build-failure ladder, in this order.** Record the first error, preserve local edits and module revisions, then try a fresh build (`wow-compile`) → temporarily move suspected module checkouts outside the build source tree, then rebuild → keep only the Playerbots module and rebuild → `git restore` in the core and in the Playerbots module → last resort: back up the databases, reinstall, import. Run it as `azerothcore`, and state that `git restore` also throws away your own source edits. Source: QoL; Updates §5.3. Old path `var/build` is now `/opt/azerothcore/build`.
- [ ] **After any source edit: rebuild, then restart.** The change takes effect only after `wow-build` and a stop and start. An update that touches the same files can undo or conflict with the edit. Source: QoL, "Source code changes".

### Terminal preparation (`docs/debian/terminal-prep.md`)

- [ ] **Midnight Commander setup.** Install `mc`. Add the `mc-wrapper` alias to `~/.profile` so the shell stays in the folder you left. Set `EDITOR=nano`. Turn on **Options → Panel Options → Auto save panels setup**. Today the page has one line for `mc`. Source: QoL; Tools §2.
- [ ] **Midnight Commander keys.** Table: search files and text (Alt+Shift+?), view F3, edit F4, copy F5, move F6, rename Shift+F6, delete F8, close F10, menu F9, mark Insert, same folder in the other panel Alt+i, select by pattern Shift++, move with arrows and Enter. Source: QoL; Tools §2.1.
- [ ] **Open decision: `mc` and the service account.** Files under `/opt/azerothcore` belong to `azerothcore`, so `mc` as your own user may not edit them. Decide whether the page shows `sudo -u azerothcore -H mc` or leaves `mc` for your own files. Needs a test on Debian.
- [ ] **Other tools.** `htop`, `ncdu`, `fastfetch`, `tree`, `lsof`, `ss`, `journalctl`, `systemctl`. The old page had a section for each. Decide which belong in terminal-prep and which in the troubleshooting tables. Source: Tools §3 to §8.

### Shortcut commands (new page, suggested `docs/wow/commands.md`)

- [ ] **The `wow-*` shortcuts.** Start, stop, console access, build, update preview, config editing, backup and restore. A draft exists (`wow-commands.md`, delivered with this list) and needs the script fixes applied before it goes in. Source: Ops §7; `bashrc-aliases.md`.
- [ ] **Power off the machine after a stop.** `wow-stop`, check both processes are gone, then `shutdown now`. Source: Ops §5.4.
- [ ] **Accounts and GM commands.** Create an account, set GM level, change a password, list online accounts, show server information, and which commands run in the console versus in game. Source: Ops §6. Keep the old rule that console commands and shell commands are never mixed.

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

- [ ] **Copy configs to Windows.** `sftp` to the VM, go to the `etc` folder, `get -R *`. Check read permission first, because the files belong to `azerothcore`. Source: QoL, last section. WinSCP version: Post-install §8.3.
- [ ] **Private LAN address.** What `192.168.x.x` means and why it does not reach the internet. Source: Post-install §7.1 and §7.2. Fits next to the DHCP reservation text in the VirtualBox chapter.
- [ ] **Security boundaries.** What to expose, what to keep local (MySQL on loopback, no router forwarding). Source: Post-install §10.
- [ ] **HeidiSQL through SSH.** Source: DB §3. Already planned in batch 4 under "GUI database access".

## Scripts and `server-lab`

- [ ] **Shared script library.** Create `lib/bash/ui.sh` (colours, headings, status words) and `lib/bash/common.sh` (paths, prerequisite checks, environment). Respect `NO_COLOR`, a non-terminal output and `TERM=dumb`. Colour is only a hint, and every message still says what it means in words. Scripts load the library from their own location, not from a fixed path. The library must not take on game logic such as update, database or config handling, and it must stay smaller than the scripts it serves. Today only `wow-restore.sh` has colours, so move those first and test that nothing else changes.
- [ ] **No hardcoding, no tricky methods.** This is a rule for every script, in STYLE.md section 13. No module names, no fixed paths, ports or counts. Values that differ between sites go in one settings block with defaults. A trick needs a comment that says why it is there.
- [ ] **Remaining hardcoded items found in the review.** Database names in `wow-backup.sh` and `wow-restore.sh` (including `acore_playerbots`) must come from one explicit, overridable list in the settings block used by both scripts, and a test on a real MySQL server. The legacy `wow-start.sh` should be retired. The defaults in `wow-config-*.sh` still use the old home-folder layout. Details: script fix notes in the feedback for the writing assistant.
- [ ] **Decide where script rules live.** `server-lab` has no AGENTS.md or STYLE.md, so an agent that only opens that repository does not see the rules. Choose one: a short pointer file in `server-lab`, or copy STYLE.md section 13 there.

The maintainer is checking the patch on a Debian VM. Preserve user-defined shortcuts on re-source. The branch author is handling the `wow-pb` cleanup fix.

## Review cadence

The assistant takes the first pass through each batch, checks commands and published instructions, and brings the maintainer only the decisions and live tests that need their input. Consolidate review notes so the maintainer can read one stable revision per batch.

Work independently within the approved batch. Ask one focused question when a decision changes scope or is costly to reverse. At handoff, summarize the result, consequential decisions, checks performed, and remaining uncertainty. Recommend the next batch, mention alternatives when they matter, and wait for the maintainer’s choice.

Assume a reader has never used a terminal. Explain the immediate goal before the command, define unfamiliar terms where they first matter, and show what success looks like before introducing another task. Keep technical detail and give readers time to absorb it.

Whenever the full procedure changes, review the corresponding quick-guide commands in the same change. Check prerequisites, command order, paste boundaries, prompts, and success checks against the full procedure.

Finish a batch by recording the route, versions, expected result, observed result, and the smallest confirmed fix for each failure. Review instructions in reading order before publishing. For each proposed change, identify the exact place the reader gets stuck and the result that would show the change helped.
