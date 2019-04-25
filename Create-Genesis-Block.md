```bash
$ mkdir ethereum/data/genesis
$ vi ethereum/data/genesis/first.json
```

first.json:
```JSON
{
    "config": {
        "chainId": 950327,
        "homesteadBlock": 0,
        "eip155Block": 0,
        "eip158Block": 0
    },
    "difficulty": "20",
    "gasLimit": "2100000",
    "alloc": {
        "2f7829e932654d1d32ca10c6ab66350e92d21f89": { "balance": "30000000000000" }
    }
}
```

