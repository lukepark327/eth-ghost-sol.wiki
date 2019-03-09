# Set Genesis Block

```bash
$ touch genesis/first.json
$ build/bin/geth --datadir ./ethereum/data/ init ./ethereum/data/genesis/first.json 
```

# Run Private Network

with a customized genesis block.

```bash
$ build/bin/geth --identity 'PrivateNetwork' --datadir ./ethereum/data/ -port '33333' --rpc --rpcaddr 0.0.0.0 --rpcport '8123' --rpccorsdomain '*' --nodiscover --networkid 1900 --nat 'any' --rpcapi 'db,eth,net,web3,miner' console
```