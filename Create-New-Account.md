# Create New Account
```bash
$ build/bin/geth --datadir ./ethereum/data/ account new
INFO [03-08|15:09:43.379] Maximum peer count                       ETH=25 LES=0 total=25
Your new account is locked with a password. Please give a password. Do not forget this password.
Passphrase: 
Repeat passphrase: 
Address: {2f7829e932654d1d32ca10c6ab66350e92d21f89}
```

# Check Creation of Account
```bash
$ build/bin/geth --datadir ./ethereum/data/ account list
INFO [03-08|15:16:18.719] Maximum peer count                       ETH=25 LES=0 total=25
Account #0: {2f7829e932654d1d32ca10c6ab66350e92d21f89} keystore:///Users/luke/Desktop/go-ethereum-release-1.8/ethereum/data/keystore/UTC--2019-03-08T06-10-01.305315000Z--2f7829e932654d1d32ca10c6ab66350e92d21f89
```
