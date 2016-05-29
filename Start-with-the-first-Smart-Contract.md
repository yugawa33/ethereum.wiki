
Congratulations for you initial your private node of Ethereum network.
Now let's start with the first Smart Contract.

Before we start, there are many resources you can reference below:

* 	[Your first citizen: the greeter](https://github.com/ethereum/go-ethereum/wiki/Contract-Tutorial)
* 	[Writing a contract](https://ethereum.gitbooks.io/frontier-guide/content/writing_contract.html)
* 	[A 101 Noob Intro to Programming Smart Contracts on Ethereum](https://medium.com/@ConsenSys/a-101-noob-intro-to-programming-smart-contracts-on-ethereum-695d15c1dab4#.814nassq1)
* 	[Contracts and Transactions](https://github.com/ethereum/go-ethereum/wiki/Contracts-and-Transactions)
* 	[Oraclize’s documentation](https://docs.oraclize.it/#introduction)


There are only 3 Steps for us to play:

* 	Step 1) Install **Ethereum client** and **Ethereum Wallet**, Of course you need to start the node (run the geth and wallet).
* 	Step 2) Code the Smart Contract and Compile/Deploy to your network.
* 	Step 3) Interact with your Smart Contract.


### Step 1 Install
It needs to install the **Ethereum client** and **Ethereum Wallet**. You can find the install guide as [Ethereum docs](https://github.com/yugawa33/ethereum/wiki/How-to-setup-Ethereum-multi-node-private-blockchain-for-testing). 
For the type of Ethereum client I select the go-ethereum client. If you just want to learn how to coding Smart Contract, I suggest you run the **Ethereum client** on your private chain with the shorter response time. Remember to create new account with **Ethereum client** if there is no account.

### Step 2 Coding/Compile/Deploy
I just use **Sublime** to Coding (or any editor you like) and **Ethereum Wallet** to Compile/Deploy/Interact with my first Smart Contract. If you prefer to type script with console mode, there is the console mode to deploy your Smart Contract resources you can reference above.

Now there is the integration of Solidity and the Smart Contracts that work with Ethereum blockchains into Visual Studio 2015 Community, Professional, or Enterprise edition. This exists as an extension that is available [here](https://medium.com/@ConsenSys/solidity-integration-with-visual-studio-8bdab2ff8a74#.ko8g67ebl).

There is the sample code of Contract storage.
```
contract SimpleStorage {
	uint storedData;
	function set(uint newvalue) {
		storedData = newvalue;
		}
	function get() constant returns (uint retVal) {
		return storedData;
		}
	function kill()	{ 
                if (msg.sender == creator)
                suicide(creator);  // kills this contract and sends remaining funds back to creator
                }
}
```

You just start the **Ethereum Wallet** and execute the [Deploy New Contract] under the [Contracts] function, and copy SimpleStorage code above and past to [SOLIDITY CONTRACT SOURCE CODE] editor area. After past the code, pick up the contract under the [SELECT CONTRACT TO DEPLOY] function. Remember always add the function kill{} in your contract, it will allow only creator to kill this contract and sends remaining funds back to creator.

![image](https://github.com/yugawa33/ethereum/blob/master/Wallet_01.PNG)
![image](https://github.com/yugawa33/ethereum/blob/master/Wallet_02.PNG)
![image](https://github.com/yugawa33/ethereum/blob/master/Create_Contract.png)

Deploy

After pick up the contract you want to deploy, and select the [Deploy] button to deploy.
![image](https://github.com/yugawa33/ethereum/blob/master/Deploy_01.PNG)

You must key in the password of the account which you want to deploy.
![image](https://github.com/yugawa33/ethereum/blob/master/Deploy_02.PNG)

Great! In the [LATEST TRANSACTIONS] of **Ethereum Wallet**, You will see your new born Smart Contract is ready for someone to confirm it (miner/deploy). Since we run the **Ethereum client** on private chain, there is no one miner will confir the transactions on this chain. So please start your miner to confirm this transaction (deploy the contract).
![image](https://github.com/yugawa33/ethereum/blob/master/Deploy_03.PNG)

After launch the first geth, please launch the second geth as console mode to execute the miner function.
```
 geth attach
```
```
>miner.start(8);
```
And stop the miner when the miner deploy your new contract to blockchain.
```
>miner.stop();
```

### Step 3 Interact with your new Smart Contract

Now you can find the new Smart Contract display on the [Contracts] of the **Ethereum Wallet**. Open it and you will see the property of this Smart Contract will display in the left side and the right side with the function you can execute. With the SimpleStorage contract you can set a new value for this SimpleStorage can keep it. After set the new value and Execute it, you need provide the password with the execute account.
![image](https://github.com/yugawa33/ethereum/blob/master/Contract_Execute_01.PNG)
![image](https://github.com/yugawa33/ethereum/blob/master/Contract_Execute_02.PNG)

Because this transaction set a new value to the SimpleStorage Contract, it also need a miner to verify this transaction. After stop the miner, You can find the value of SimpleStorage contract is change as below. There is [copy address] can copy the account of this Smart Contract. And the 
![image](https://github.com/yugawa33/ethereum/blob/master/Contract_Execute_03.PNG)

Enjoy the code and have fun.
Yogawa33 2016/05/29