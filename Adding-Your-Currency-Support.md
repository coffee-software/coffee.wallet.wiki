## Requirements

To be ideologically compatible with Coffee Wallet, your currency need to:

* be **Decentralized**
* have an **Open Source** client
* **don't** be a "get rich quick" scheme.

This is important for us to protect our users from "scam coins". 

It would also be good if your coin is different somehow from other currencies.

If your currency meets those conditions, there are two ways your coin can be added to Coffee Wallet:

## Adding ERC20 token

Adding ERC20 token support is as simple as adding its definition to this file:

https://github.com/fsw/coffee.wallet/blob/develop/www/js/coin.apis.erc20.js

You code should be verified on etherscan.io. Create a pull request and it will be merged after verification.

## Adding other tokens / coins

* Publicly available and reliable provider needs to expose API that will be able to read wallet balance for your coin and broadcast a signed transaction.
* Transactions need to be signed on device using private key generated from BIP39 mnemonic. 
* Please try to re-use code whenever possible.
* Please see `BtcHandler` and `EthHandler` objects for inspiration.
* Your work will be reviewed and pulled gladly even if your coin does not have large market capitalization yet.

## Your token Icon

Our build scripts are using icons from https://github.com/atomiclabs/cryptocurrency-icons

If you want a nice icon for your token, please do not commit it to this repository, instead request adding it to cryptocurrency-icons and let us now to update our data.

Otherwise your coin will have a default icon with its code in a circle.

## Hire me

If you would like the above to be done for you, please contact me at contact@software.coffee
