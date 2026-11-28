# Introduction

This walkthrough shows you how to set up a private World of Warcraft: Wrath of the Lich King server at home. Start here to decide whether you want to run the server yourself and what you need before you begin.

## What you are setting up

You play from Windows using the Wrath of the Lich King game client, version **3.3.5a**. The client is the program you open to play. It connects to the server you set up, where your accounts, characters, and progress are stored. A realm is the game world you select after logging in.

**AzerothCore** is the open-source software that runs the server. It aims to reproduce the game from that era. Some quests, encounters, and other details can behave differently from the original game.

**Playerbots** adds computer-controlled characters that can join your group. You can fill party slots with bots to attempt dungeons and raids by yourself or with friends. How well a group handles an encounter depends on the encounter and the bots' behavior.

## Is hosting a realm for you?

This setup suits solo play with bots or a small group that wants its own world. As the administrator, you control when the realm runs and can change server settings. You also look after the installation, backups, and updates.

Hosting takes time before you can play. You will install Linux, run commands, and edit settings. If your goal is to log in and play today, joining an existing realm saves you the setup and maintenance work.

## What you need

- **A Windows PC and a compatible game client.** Arrange your own 3.3.5a client before the first login. The walkthrough covers that version of Wrath of the Lich King.
- **A place to run Debian 13.** Debian is the Linux operating system used for the server. The walkthrough starts with VirtualBox, which runs Debian in a virtual machine on your Windows PC. A dedicated computer running Debian can join the same walkthrough once remote login and administrator access work.
- **Time for setup.** Plan for several sessions on a first install. Building the server means turning its source code into programs that Debian can run. This is a long step. On the maintainer's dedicated machine, builds have taken roughly an hour to an hour and a half. Build time varies with the machine and the resources available to Debian.
- **Time for upkeep.** The realm is available while Debian and the server programs are running. Set aside time to back up your characters and configuration, apply updates, and investigate problems when they occur.

## What the walkthrough covers

The intended endpoint is a working realm with Playerbots. You log in from the Windows client, enter the game world, stop the server cleanly, and verify a Full backup. A Full backup includes the server configuration and all four databases, which hold the accounts, characters, world data, and Playerbots data.

The walkthrough starts with play from the same Windows PC that runs VirtualBox. Play from a second PC on the same home network is planned as a separate test. Public internet hosting is outside the scope.

**Draft status.** The first Windows VM and SSH pass has been reported working. The fresh AzerothCore installation, first login and backup along this route, and second-PC play still need to be exercised. The [installation chapter](wow/install.md) is available as a draft. The first-play, backup, and routine operation chapters are in preparation.

## Before you begin

Read each step through before running its commands. Check whether it belongs in PowerShell on Windows or in the Debian session. If a command reports an error, stop at that step and save the command and its exact output before retrying.

Continue to [Start here](start-here.md) for the setup stages and the result to check at the end of each stage.
