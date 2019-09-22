Coffee Wallet allows you to store assets with real value. Hence, it is extremely important for you to have a basic understanding of core concepts behind cryptocurrencies. Knowing how things work is the best way for you to stay secure. 

The crucial idea you need to understand is the public and private key cryptography. You don't need to understand the math behind it but you need to know that:

* **public key** is your wallet address that allows anyone to send funds to you.
* **private key** is your password that allows you to send money stored in your wallet.
* Public key can usually be generated out of the private one but not the other way around (hence sometimes those are refereed to as key-pair)
* Anyone knowing your private key might simply transfer all your funds to his own wallet, that's why securing it is so important.

Important implication of the above is: **You own your money as long as you own your keys**

Essential thing about Coffee Wallet is that your private keys are generated and stored only on your device. This makes you in total control of your wallets but also makes you the only one responsible for keeping them secure. We cannot restore your wallets if you lose your password. We don't even know which and how many coins you have.

## 12-word mnemonic password

Private keys are large numbers in different formats for different currencies (For example Bitcoin private key is a 256-bit number). However for your convenience Coffee Wallet generates one single random 12-word mnemonic passphrase. This passphrase is internally converted to different private keys for each currency. This concept is called BIP39 and often referred to as seed.

Storing this passphrase securely is the single most significant thing you have to do before using Coffee Wallet. That's why app will show you annoying popup until you write this phrase down.
 
Please see https://github.com/6102bitcoin/FAQ/blob/master/seed.md for detailed info on how to store your password safe.

## recovering wallets

In case you loose / break your device just install Coffee Wallet on the other device and select "recover wallet" instead of "create" in the welcome popup. BIP39 is standardized and used in many other software so this 12-word mnemonic should work in other wallets using this standard as well. However, there might be tiny differences in implementation or you might need to get the actual private keys to import to other wallets. Use this tool https://wallet.coffee/recover.html to generate your private/public keys for all supported wallets.


