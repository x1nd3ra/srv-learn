# AzerothCore walkthrough roadmap

Use this page to choose the next work batch. [Coverage and test status](docs/coverage.md) records evidence. [Start here](docs/start-here.md) is the reader's route through the guide.

## Highest priority: reduce setup fatigue

- [ ] Walk through Debian setup, WoW installation, and first play in reading order. Mark every switch between Windows, SSH, the VM console, MySQL, tmux, and a browser. Group work in the same place and put instructions and expected output beside the action. Keep references for background and troubleshooting.
- [ ] Compare the structure and pacing with the older [WoW installation](https://github.com/x1nd3ra/server-learn/blob/main/docs/wow/10-installation.md) and [Debian installation](https://github.com/x1nd3ra/server-learn/blob/main/docs/00-debian/00-installation.md) guides. Review any corresponding material in server-lab too.
- [ ] Restore useful server-learn introductions to terminal basics, terminal tools, Git, and tmux. Adapt paths and examples to the current setup. Offer them before installation as optional preparation, with essential instructions repeated briefly where used.
- [ ] Label optional commands, settings, modules, and addons where the choice appears. Explain who benefits and where readers continue if they skip it.
- [ ] Before release, remove test-only settings and procedures from the walkthrough. Move test evidence to coverage. Replace the forced zero random Playerbots setting with optional, tested recommendations for different host capacities and play styles.
- [ ] End each walkthrough stage with a safe stopping point. State what should be complete, whether anything needs to stay running, and exactly where to resume.

## 1. Revise the VirtualBox setup

- [ ] Record the VirtualBox version and exact settings on the Windows test host. Check the motherboard, CPU, acceleration, disk, display, and network settings before installing Debian.
- [ ] Test the proposed VM settings in a clean Debian 13 amd64 guest. Record any unavailable toggles and whether the settings differ between Intel and AMD hosts.
- [ ] Test bridged networking on a trusted home LAN. Choose the Windows adapter actually connected to the LAN, keep the guest MAC fixed, and reserve an IPv4 address in the router's DHCP settings. Confirm the reservation survives a cold boot. Record Ethernet and Wi-Fi results separately.
- [ ] Confirm SSH and sudo from Windows, including password login and the optional key setup, then log in and enter the realm from a second LAN PC. Confirm that the client and realm settings use the guest LAN IP and that MySQL still listens on loopback.
- [ ] Once bridged passes, make it the documented LAN route and keep NAT with loopback forwarding for same-PC use or where bridging fails. Recheck SSH commands, realm address examples, and troubleshooting in both chapters.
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

## Review cadence

The assistant takes the first pass through each batch, checks commands and published instructions, and brings the maintainer only the decisions and live tests that need their input. Consolidate review notes so the maintainer can read one stable revision per batch.

Work independently within the approved batch. Ask one focused question when a decision changes scope or is costly to reverse. At handoff, summarize the result, consequential decisions, checks performed, and remaining uncertainty. Recommend the next batch, mention alternatives when they matter, and wait for the maintainer’s choice.

Assume a reader has never used a terminal. Explain the immediate goal before the command, define unfamiliar terms where they first matter, and show what success looks like before introducing another task. Keep technical detail and give readers time to absorb it.

Whenever the full procedure changes, review the corresponding quick-guide commands in the same change. Check prerequisites, command order, paste boundaries, prompts, and success checks against the full procedure.

Finish a batch by recording the route, versions, expected result, observed result, and the smallest confirmed fix for each failure. Review instructions in reading order before publishing. For each proposed change, identify the exact place the reader gets stuck and the result that would show the change helped.
