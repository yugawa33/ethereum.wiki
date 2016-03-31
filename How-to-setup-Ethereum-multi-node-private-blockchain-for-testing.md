
### This page is under contract ......

For develop the Dapp, It needs to setup a private blockchain with multi-nodes, so that we can test smart contracts as per tutorials.
There is 2 way for setup, one for NCCU_CS which is only working in NCCU and the other one is the Azure node of NCCU_Azure for out of NCCU use.

### Install
It needs to install the **Ethereum client** and **Ethereum Wallet**. You can find the install guide as [Ethereum docs](http://www.ethdocs.org/en/latest/ethereum-clients/choosing-a-client.html#installing-a-client). 

### Usage

#### geth (Go client) for first process

```
> geth --testnet
```

#### geth (Go client) for secend or more process

```
> geth attach
```


### Details for NCCU_CS

- Network Identity: **971971**
- All parameters same as Frontier except:
  - nccugenesis.json (given below);
- Genesis block hash: `ee3898a932f04edff6de8b1b0eff3606b10f29e5bb2bb72a82e133b9fdae7194`
- Genesis head: `0x041eb9da8844a2d8b9b324d152d57cae91d15e907e1acab7d95d96414a64d50d`

### Seed Nodes
- `enode://61477080da895fb207556e60b24a8bb27adf22abd8dcaa4567f6bb395586e331fa6c43883d46ed4547e44f71bedb3b7d5974226b1ca9cb31982623336fe6ecfd@13.71.147.76:33333`

### Details for NCCU_Azure

- Network Identity: **104971**

### Seed Nodes
- 

### Chain Specification (ECS)

```json
{
	"name": "Morden",
	"engineName": "Ethash",
	"params": {
		"accountStartNonce": "0x0100000",
		"frontierCompatibilityModeLimit": "0x789b0",
		"maximumExtraDataSize": "0x20",
		"tieBreakingGas": false,
		"minGasLimit": "0x1388",
		"gasLimitBoundDivisor": "0x0400",
		"minimumDifficulty": "0x020000",
		"difficultyBoundDivisor": "0x0800",
		"durationLimit": "0x0d",
		"blockReward": "0x4563918244F40000",
		"registrar": "",
		"networkID" : "0x2"
	},
	"genesis": {
{
  "nonce": "0x0000000000000042",
  "difficulty": "0x020000",
  "mixhash": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "coinbase": "0x0000000000000000000000000000000000000000",
  "timestamp": "0x00",
  "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "extraData": "NCCU Private Ethereum Genesis Block",
  "gasLimit": "0x4c4b40"
}

	},
	"nodes": [
		"enode://b1217cbaa440e35ed471157123fe468e19e8b5ad5bedb4b1fdbcbdab6fb2f5ed3e95dd9c24a22a79fdb2352204cea207df27d92bfd21bfd41545e8b16f637499@104.44.138.37:30303"
	],
	"accounts": {
		"0000000000000000000000000000000000000001": { "balance": "1", "nonce": "1048576", "builtin": { "name": "ecrecover", "linear": { "base": 3000, "word": 0 } } },
		"0000000000000000000000000000000000000002": { "balance": "1", "nonce": "1048576", "builtin": { "name": "sha256", "linear": { "base": 60, "word": 12 } } },
		"0000000000000000000000000000000000000003": { "balance": "1", "nonce": "1048576", "builtin": { "name": "ripemd160", "linear": { "base": 600, "word": 120 } } },
		"0000000000000000000000000000000000000004": { "balance": "1", "nonce": "1048576", "builtin": { "name": "identity", "linear": { "base": 15, "word": 3 } } },
		"102e61f5d8f9bc71d0ad4a084df4e65e05ce0e1c": { "balance": "1606938044258990275541962092341162602522202993782792835301376", "nonce": "1048576" }
	}
}
```

### Getting Ether
One way to get Ether is by using the [Ethereum wei faucet](https://zerogox.com/ethereum/wei_faucet). Just type in your account address and enjoy some free ether.