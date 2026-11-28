# AzerothCore walkthrough roadmap

Use this page to choose the next work batch. [Coverage and test status](docs/coverage.md) records evidence. [Start here](docs/start-here.md) is the reader's route through the guide.

## 1. Revise the VirtualBox setup

- [ ] Record the VirtualBox version and exact settings on the Windows test host. Check the motherboard, CPU, acceleration, disk, display, and network settings before installing Debian.
- [ ] Test the proposed VM settings in a clean Debian 13 amd64 guest. Record any unavailable toggles and whether the settings differ between Intel and AMD hosts.
- [ ] Test bridged networking on a trusted home LAN. Choose the Windows adapter actually connected to the LAN, keep the guest MAC fixed, and reserve an IPv4 address in the router's DHCP settings. Confirm the reservation survives a cold boot. Record Ethernet and Wi-Fi results separately.
- [ ] Confirm key-based SSH and sudo from Windows, then log in and enter the realm from a second LAN PC. Confirm that the client and realm settings use the guest LAN IP and that MySQL still listens on loopback.
- [ ] Once bridged passes, make it the documented LAN route and keep NAT with loopback forwarding for same-PC use or where bridging fails. Recheck SSH commands, realm address examples, and troubleshooting in both chapters.
- [ ] Document the physical Debian route through the shared SSH and sudo checkpoint.

## 2. Re-run the installation from a blank VM

- [ ] Check the Windows 3.3.5a client before starting. Record the Debian, VirtualBox, MySQL, core, module, and guide versions.
- [ ] Verify the MySQL repository package signature procedure, package candidates, local administrator access, listening addresses, and binary logging after restart.
- [ ] Run the combined build and install block, the upstream game-data helper and its fallback, and the pinned configuration helper. Check both binaries, templates, data directories, and config permissions.
- [ ] Verify fresh database imports and the four scoped grants. Exercise partial SQL recovery. Evaluate a single setup helper only if it can resume safely and preserve the visible login check.
- [ ] Read and execute at a relaxed pace. Target 30–60 minutes for careful reading and active work. Record compilation, downloads, and database import waits separately. Capture each spot where the reader guessed, reread, or switched consoles unexpectedly.

## 3. First play and routine scripts

- [ ] Test whether a realm address change takes effect after the auth server refreshes while both processes remain running. Enter the world from Windows before removing the restart sequence.
- [ ] Check the installed server-lab scripts against the fresh service account, paths, and tmux sessions. Audit start, clean stop, status, console access, and first-start prompts. Use one documented checkout or installation step and keep manual recovery commands available.
- [ ] Verify the first party bot on both supported routes. Explain zero random bots and offer a separate optional population setup.
- [ ] Make and verify a Full backup on the fresh VM. Document Standard versus Full, off-host copies, and a restore test on a disposable VM. Confirm restored login and character progress.

## 4. Operations and follow-up chapters

- [ ] Document the update cycle, including pre-update backup, core and module revisions, rebuild, template review, database updates, and recovery.
- [ ] Document stable addressing, headless operation, Windows file access, and GUI database access through SSH. Evaluate optional boot-time startup with systemd separately.
- [ ] Add game administration and Playerbots coverage, including GM accounts, chat and console commands, party strategies, and a separate bot-load test.
- [ ] Add optional modules, client addons, and customization after documenting compatibility checks and rollback. Track raw SQL and single-character exports separately.
- [ ] Reconcile the coverage page with each test run. Produce the video walkthrough after the written route is stable.

## Review cadence

Finish a batch by recording the route, versions, expected result, observed result, and the smallest confirmed fix for each failure. Review instructions in reading order before publishing. For each proposed change, identify the exact place the reader gets stuck and the result that would show the change helped.
