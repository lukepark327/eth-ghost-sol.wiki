# Set Genesis Block

```bash
$ touch ethereum/data/genesis/first.json
$ build/bin/geth --datadir ./ethereum/data/ init ./ethereum/data/genesis/first.json 
```

# Run Private Network

with a customized genesis block.

```bash
$ build/bin/geth --datadir ./ethereum/data/ --networkid 950327 --port 33333 [--rpc] [--rpcport 8123] [--nodiscover] console
```