# Installing Replugged
:warning: Switching from Powercord to Replugged? Follow [these steps](#migrating-from-powercord) instead.

## Prerequisites
  1. `git` – https://git-scm.com/downloads
  2. `node` and `npm` (v10.0.0 or later; **LTS is recommended***) – https://nodejs.org
  3. `Discord`
     - macOS: https://discord.com/api/download?platform=osx
     - Windows: https://discord.com/api/download?platform=win
     - Linux (deb): https://discord.com/api/download?platform=linux
     - Linux (tar.gz): https://discord.com/api/download?platform=linux&format=tar.gz

> **Note**: You cannot have both Replugged and another client mod injected at the same time. If you have one installed, you must first uninstall it from your Discord installation before proceeding to installation.

## Installation
Here we will assume that you have correctly installed ‘Git’ and ‘Node’ and are using ‘Discord’. It is also worth mentioning that if you are on Linux, we highly recommend that you leave Discord running while going through Steps 1 and 2.

  1. Open a command prompt / terminal of your choice (e.g. `CMD` if you’re on Windows, or `Terminal` if you’re using Linux / macOS) - Windows users: please do **NOT** select “Run as an Administrator” as Replugged will fail to inject if you do so.
  2. In chronological order, type each of these commands into the same command prompt / terminal opened in Step 1:
      1. `git clone https://github.com/replugged-org/replugged`
      2. `cd replugged`
      3. `npm i`
      4. `npm run plug` (Linux users: you’ll need to run this command with `sudo`)
  3. Completely “kill” your Discord client (right-click in the [System Tray](https://www.techopedia.com/definition/3439) -> “Quit Discord”).
  4. Start Discord back up, and Replugged should be injected!

To specify which branch of Discord (stable/PTB/development/canary - default is stable) you wish to use with Replugged, add the name of the branch to the end of the `plug` command:

- Stable: `npm run plug stable`
- PTB: `npm run plug ptb`
- Development: `npm run plug dev`
- Canary: `npm run plug canary`

## Uninstallation
  1. Open a command prompt / terminal of your choice.
  2. Navigate to your existing Replugged installation (e.g. `cd replugged`).
  3. Type `npm run unplug` (Linux users: you’ll need to run this command with `sudo`). As with the `plug` command, you can specify the branch of Discord to unplug from.
  4. Completely “kill” your Discord client (right-click in the [System Tray](https://www.techopedia.com/definition/3439) -> “Quit Discord”).
  5. Start Discord back up and Replugged should no longer be injected.

> **IMPORTANT**: Make sure to do this **BEFORE** deleting Replugged's files, or else you’ll risk ending up with a corrupted Discord installation!

## Walkthrough
The following preview shows how to install Replugged on a Windows device. However, the installation process remains similar, if not the same on other platforms.

![video](https://cdn.discordapp.com/attachments/437423765006057472/777802088700706826/walkthrough.gif)

# Migrating from Powercord
Open your local powercord folder in terminal and run these commands:
```
git remote set-url origin https://github.com/replugged-org/replugged.git
git fetch -p
git checkout main
npm i
```
Then reload Discord

Open Discord settings go to "Updater". If it says "Replugged is up to date", you're good to go!
# Need help?
Ask in our [Discord server](https://discord.gg/3hmBrW72qd)