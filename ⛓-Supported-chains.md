`w3cli` supports the following chains out of the box:

- `eth`: Ethereum mainnet, the default one
- `bnb`: Binance chain
- `avax`: Avalanche C-Chain
- `matic`: Polygon chain
- `cro`: Cronos chain
- `local`: Chain for local development

Find the most updated list [here](https://github.com/coccoinomane/web3cli/blob/master/src/web3cli/core/seeds/chain_seeds.py).

## Add more chains

- To add an EVM-compatible chain with one or more RPCs, use `w3 db chain add`
- To list available chains with `w3 db chain list`
- Full command list: `w3 db chain --help`

## Manage RPCs

```
w3 db rpc --help
```
