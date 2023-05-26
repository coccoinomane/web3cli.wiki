`w3cli` supports the following chains out of the box:

- `eth`: Ethereum mainnet, the default one
- `bnb`: Binance chain
- `avax`: Avalanche C-Chain
- `matic`: Polygon chain
- `cro`: Cronos chain
- `arb`: Arbitrum One chain
- `era`: zkSync Era chain
- `gno`: Gnosis (xDAI) chain
- `local`: Chain for local development

Find the most updated list [here](https://github.com/coccoinomane/web3cli/blob/master/src/web3cli/core/seeds/chain_seeds.py).

## Add more chains

- To add an EVM-compatible chain with one or more RPCs, use `w3 chain add`
- To list available chains with `w3 chain list`
- Full command list: `w3 chain --help`

## Use a custom RPC

Use the `--rpc` flag, see README for more details.