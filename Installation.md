## Installing Replugged

### ⚠️ WARNING - Read this first! ⚠️
Replugged is currently undergoing a rewrite. These instructions are for installing the rewritten version, which is in beta. However, this is **not intended for general use** yet and is **meant for developers only** to start writing plugins and themes. If you decide to use this, expect plenty of bugs and instability until the public release.

> **Note**
> In the future, there will be a GUI installer for general users. For now, you will have to use the command line. If you're not sure how to use the command line, you should wait for the public release.

### Prerequisites

- [Git](https://git-scm.com)
- [Node.js](https://nodejs.org)
- [pnpm](https://pnpm.io): `npm i -g pnpm`
- [Discord app](https://discord.com/download)

### Install

1. Clone the repository: `git clone https://github.com/replugged-org/replugged` and `cd replugged`
2. Install dependencies: `pnpm i`
3. Build Replugged: `pnpm build`
4. Plug into Discord: `pnpm run plug [stable|ptb|canary|development]`
5. Fully quit Discord and restart it

You can verify it's installed by going into Discord settings and looking for the "Replugged" tab.

### Uninstall

`pnpm run unplug [stable|ptb|canary|development]`