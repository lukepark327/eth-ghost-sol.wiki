# Create New Account
```bash
$ build/bin/geth --datadir ./mydata/ account new
account
INFO [04-26|12:15:48.597854] Maximum peer count                       ETH=25 LES=0 total=25
Your new account is locked with a password. Please give a password. Do not forget this password.
Passphrase:
Repeat passphrase:
Address: {5066f597d21f2ad5976f7bca1b89cdf74052a4cf}
```

# Check Creation of Account
```bash
$ build/bin/geth --datadir ./mydata/ account list
account
INFO [04-26|12:16:50.60931] Maximum peer count                       ETH=25 LES=0 total=25
Account #0: {5066f597d21f2ad5976f7bca1b89cdf74052a4cf} keystore:///Users/luke/Desktop/geth_breakdown/rawpow/mydata/keystore/UTC--2019-04-26T03-15-52.649319000Z--5066f597d21f2ad5976f7bca1b89cdf74052a4cf
```