To be ideologically compatible with Coffee Wallet, your currency need to:

* be **Decentralized**
* have an **Open Source** client
* **don't** be a "get rich quick" scheme.

This is important for us to protect our users from "scam coins". 

It would also be good if your coin is different somehow from other currencies.

If your currency meets those conditions, there are two ways your coin can be added to Coffee Wallet:

## 1. Create a Pull Request.

* Publicly available and reliable provider needs to expose API that will be able to read wallet balance for your coin and broadcast a signed transaction.
* Transactions need to be signed on device using private key generated from BIP39 mnemonic. 
* Please try to re-use code whenever possible.
* Please see `BtcHandler` and `EthHandler` objects for inspiration.
* Your work will be reviewed and pulled gladly even if your coin does not have large market capitalization yet.

## 2. Hire us.

We can implement this for you. Contact us using https://wallet.coffee/ and we will estimate costs of adding your coin support. We can get paid in cryptocurrency including `CFT` and your coin if we like it :smile: 

