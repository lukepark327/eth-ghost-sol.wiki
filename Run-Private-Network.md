# Set Genesis Block

```bash
$ touch mydata/genesis/first.json
$ build/bin/geth --datadir ./mydata/ init ./mydata/genesis/first.json 
```

# Run Private Network

with a customized genesis block.

```bash
$ build/bin/geth --datadir ./mydata/ --networkid 950327 --port 33333 [--rpc] [--rpcport 8123] [--nodiscover] console
```