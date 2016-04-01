
### This page is under contract ......

Welcome to the NCCUCoin LAB on Ethereum network.

For develop the DApp on Ethereum, It needs to setup a private blockchain with multi-nodes, so that we can test smart contracts as per tutorials.

There are only 3 Steps for us to play:
* 	Step 1) Install **Ethereum client** and **Ethereum Wallet(Optional)**.
* 	Step 2) Create a new <datadir> folder in your system and deploy the [ncuinitGenesys.json] and [static-nodes.json] files.
* 	Step 3) Launch the geth client and mine some NCCUCoin.

### Step 1 Install
It needs to install the **Ethereum client** and **Ethereum Wallet**. You can find the install guide as [Ethereum docs](http://www.ethdocs.org/en/latest/ethereum-clients/choosing-a-client.html#installing-a-client). 
For the type of Ethereum client I select the go-ethereum client.

After install the Ethereum client, If you just want to launch your private chain as yourself and not to connect to other node. 
More information about as [Command Line Options](https://github.com/ethereum/go-ethereum/wiki/Command-Line-Options).
You can run the geth instance as the scipt below:

```
 geth --networkid <any number for your private network> --datadir "<your datadir folder>"
```

Or connect to real Ethereum network
```
 geth 
```

Or connect to test Ethereum network
```
 geth --testnet
```

After launch the first instance of geth, You can also launch the second or more geth instance as console mode. with this ocnsole mode you can trigger the mine process or creat new account.
```
 geth attach
```


### Step 2 Setup
Create a new <datadir> folder in your system and deploy the nccuinitGenesys.json(on the folder you launch geth) and static-nodes.json(on your datadir folder) files.

### Step 3 Launch
As the nccu-private-blockchain.sh

```
 geth --networkid <any number for your private network> --datadir <your datadir folder>
```

After launch the first geth, please launch the secend geth as console mode to create new account and mine some NCCUCoin.
```
 geth attach
```

Creates a new account and prints the address. [Manage your accounts](https://github.com/ethereum/go-ethereum/wiki/Managing-your-accounts)
On the console, use:
```
> personal.newAccount("passphrase")
```

Once your geth instance begin to 
```
I0809 03:34:56.919808 2868 chain_manager.go:662] imported 1 block(s) (0 queued 0 ignored) including 0 txs in 2.900846ms. #56239 [29ecd51d / 29ecd51d]
```

### Details for NCCUCoin private chain network

- Network Identity: **104971**
- All parameters same as Frontier except:
  - nccuinitGenesis.json (given below);
- Genesis block hash: `ee3898a932f04edff6de8b1b0eff3606b10f29e5bb2bb72a82e133b9fdae7194`
- Genesis head: `0x041eb9da8844a2d8b9b324d152d57cae91d15e907e1acab7d95d96414a64d50d`

### Seed Nodes
- `enode://61477080da895fb207556e60b24a8bb27adf22abd8dcaa4567f6bb395586e331fa6c43883d46ed4547e44f71bedb3b7d5974226b1ca9cb31982623336fe6ecfd@13.71.147.76:33333`

```nccuinitGenesys.json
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
```

```static-nodes.json
[
"enode://61477080da895fb207556e60b24a8bb27adf22abd8dcaa4567f6bb395586e331fa6c43883d46ed4547e44f71bedb3b7d5974226b1ca9cb31982623336fe6ecfd@13.71.147.76:33333"
,"enode://61477080da895fb207556e60b24a8bb27adf22abd8dcaa4567f6bb395586e331fa6c43883d46ed4547e44f71bedb3b7d5974226b1ca9cb31982623336fe6ecfd@13.71.147.76:33333"
,"enode://61477080da895fb207556e60b24a8bb27adf22abd8dcaa4567f6bb395586e331fa6c43883d46ed4547e44f71bedb3b7d5974226b1ca9cb31982623336fe6ecfd@13.71.147.76:33333"
]
```

### Getting NCCUCoin Ether
Start the miner you and while you [mined](https://github.com/ethereum/go-ethereum/wiki/Mining) some block, You can get some NCCUCoin Ether.

On the console, use:,
```
>miner.start(8)
```
And stop the miner
```
>miner.stop()
```

Enjoy and have fun.
Yogawa33