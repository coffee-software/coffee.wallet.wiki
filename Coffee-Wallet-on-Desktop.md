**Warning: desktop version was deprecated in favour of [PWA version](https://github.com/fsw/coffee.wallet/wiki/Coffee-Wallet-PWA) and future Electrino version. Electron version was removed in commit [e9e5002](https://github.com/fsw/coffee.wallet/commit/e9e5002818d77dd3e6ff48909d5d6df1afced294) this page is just left here for reference.**


To run Coffee Wallet on desktop, download version for your OS, unzip and run executable ("coffeewallet" for Linux, "coffeewallet.exe" for Windows or "Electron" for Mac):

* [MacOS](https://wallet.coffee/dist/coffee-v0.8.1-darwin-x64.zip)
* [Linux](https://wallet.coffee/dist/coffee-v0.8.1-linux-x64.zip)
* [Windows](https://wallet.coffee/dist/coffee-v0.8.1-win32-x64.zip)

Desktop version is built using [Electron](https://electronjs.org/). Built binaries are large (~100MB), we are working on fixing this but this might be hard because of electron.js architecture limitations.

All your private keys are stored in default user data folders. You can use Coffee Wallet safely as long as those locations are secure (encrypted etc). Specific for your platforms are:

* Mac OS: ~/Library/Application Support/coffee-wallet
* Windows: C:\\Users\\<you>\\AppData\\Local\\coffee-wallet
* Linux: ~/.config/coffee-wallet

### Building from sources

For other architectures or to run newest version you can start electron app from sources:

```bash
git clone https://github.com/fsw/coffee.wallet.git
cd coffee.wallet/electron
npm install
npm start
```
