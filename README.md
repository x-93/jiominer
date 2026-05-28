# Jio CPU Miner (Testnets)

## Installation

### From Binaries
The [release page](https://github.com/jionet/cpuminer/releases) includes precompiled binaries for Linux, macOS and Windows.

# Usage
To start mining you need to run [jiopad](https://github.com/jionet/rusty-jio) and have an address to send the rewards to.
See the Rusty Jio testnet docs for running a full node and generating addresses: https://github.com/jionet/rusty-jio/blob/master/docs/

### Help:
```
A Jio high performance CPU miner

Usage: jio-miner [OPTIONS] --mining-address <MINING_ADDRESS>

Options:
  -a, --mining-address <MINING_ADDRESS>
          The Jio address for the miner reward
  -s, --jiopad-address <JIOPAD_ADDRESS>
          The IP of the jiopad instance [default: 127.0.0.1]
  -p, --port <PORT>
          Jiopad port [default: Mainnet = 16110, Testnet = 16210]
  -d, --debug
          Enable debug logging level
      --testnet
          Use testnet instead of mainnet [default: false]
  -t, --threads <NUM_THREADS>
          Amount of miner threads to launch [default: number of logical cpus]
      --devfund <DEVFUND_ADDRESS>
          Mine a percentage of the blocks to the Jio devfund [default: Off]
      --devfund-percent <DEVFUND_PERCENT>
          The percentage of blocks to send to the devfund [default: 1]
      --mine-when-not-synced
          Mine even when jiopad says it is not synced, only useful when passing `--allow-submit-block-when-not-synced` to jiopad  [default: false]
      --throttle <THROTTLE>
          Throttle (milliseconds) between each pow hash generation (used for development testing)
      --altlogs
          Output logs in alternative format (same as jiopad)
  -h, --help
          Print help
  -V, --version
          Print version
```

### Running

`./jio-miner --testnet --mining-address jio:XXXXX`

This will run the miner on all the available CPU cores. Requires a testnet Jiopad on localhost.

### Docker

`docker run --rm jionet/cpuminer --testnet -s 123.123.123.123 -a jio:XXXXX`

Supply a valid testnet node with an open GRPC port to the -s parameter.

### Docker Compose

Create docker-compose.yaml:
```yaml
services:

  jio_miner_testnet_10:
    container_name: jio_miner_testnet_10
    image: jionet/cpuminer
    restart: unless-stopped
    cpus: 0.1 # Increase if necessary, remove to use all cores
    command: --testnet -s 123.123.123.123 -a jio:XXXXX

  jio_miner_testnet_12:
    container_name: jio_miner_testnet_12
    image: jionet/cpuminer
    restart: unless-stopped
    cpus: 0.1 # Increase if necessary, remove to use all cores
    command: --testnet -s 321.321.321.321 -a jio:XXXXX
```

Run in same directory:
`docker compose up -d`
