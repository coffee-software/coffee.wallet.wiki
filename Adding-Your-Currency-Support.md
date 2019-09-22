## Requirements

Coffee Wallet aims to be an unbiased tool for interacting with blockchains. 
However to avoid garbage or obvious scam coins we will moderate what is being added.
We don't require your coin to have large market capitalization / user base but it would be nice if it is:

* **decentralized** and have an **Open Source** client
* **not** a "get rich quick" scheme, scam or a rip off other coin.
* in any way different from other currencies.

## Adding ERC20 token

Adding ERC20 token support is as simple as adding its definition to this file:

https://github.com/fsw/coffee.wallet/blob/develop/www/js/coin.apis.erc20.js

You code should be verified on etherscan.io. Create a pull request and it will be merged after verification.

## Adding other tokens / coins

* Pull requests are welcome.
* Publicly available and reliable provider needs to expose API that will be able to read wallet balance for your coin and broadcast a signed transaction.
* Transactions need to be signed on device using private key generated from BIP39 mnemonic. 
* Please try to re-use code whenever possible.
* Please see `BtcHandler` and `EthHandler` objects for inspiration.

## Your token Icon

Our build scripts are using icons from https://github.com/atomiclabs/cryptocurrency-icons project.

If you want a nice icon for your token, please do not commit it to this repository, instead request adding it to cryptocurrency-icons and let us now to update our data.

Otherwise your coin will have a default icon with its code in a circle.

## Hire me

If you would like the above to be done for you, please contact me at contact@software.coffee
