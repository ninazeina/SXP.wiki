
## Role

With SXP users can publish what they have to offer, and find what meets their demands. At some point a deal may be found, and formalized into a contract. Hence the need for contract signing protocols. These are not an easy matter. They are described in [this Wiki](http://secure-exchange-protocols.org/index.php?title=Secure_Contract_Signing_Protocol). Currently, this package contains an implementation of the two-party version of this protocol.
Informations about the Ethereum Blockchain can be found here : [FR] https://blockchainfrance.net/2016/03/04/comprendre-ethereum/ and here : https://www.ethereum.org/.

## api

* `Contract` allows to create, edit, and sign contracts.
* `Establisher` and `EstablisherListener` have no implementation yet.
* `EthereumJ` is a pure Java implementation of the Ethereum Protocol.

## implementation

* `contract.ElGamalContract` El Gamal based contracts.
* `sigma` implements sigma protocols. The main parts of the sigma protocol are located in `sigma.Sender` and `sigma.Receiver`.
* `ethereumj-core` implements the creation, compilation and deployment of a contract on the Ropsten Ethereum Blockchain

## Deploying Contract Guide

In order to deploy a contract, a solid comprehension of what a blockchain is and how it works is essential.
Contracts are written in a high level programming-language similar to JavaScript.
Usage of Solidity is recommended, as it is the most common way to write a contract for deployment purpose.

### Step 1 : Write your first contract

[Learn more about contracts !](https://github.com/ethereum/go-ethereum/wiki/Contracts-and-Transactions)
Now that you've mastered the basics of Ethereum blockchain and its related contracts, let's begin with your first typical contract, a (very) simple calculator : 

`contract Sample {  
           int i;  
            function inc(int n) {  
               i = i + n;
            }
            function get() returns (int) {
              return i;
            }
};`

This contract is really basic, composed of two functions which respectively increase the value of a given integer and then returns it.  
Now before being able to deploy it though, we need to compile that contract.
Contracts live on the blockchain in an Ethereum-specific binary format (Ethereum Virtual Machine (EVM) byte-code). Contracts are typically written in some high level language and then compiled into byte code to be uploaded on the blockchain.

Note that other languages than solidity also exist, notably Serpent and LLL. Legacy Mutan (an early c-like language) is no longer officially maintained.

### Step 2 : Compile your first contract

So, at this stage, you'll need two things: the compiled code, and the Application Binary Interface, which is a JavaScript Object that defines how to interact with the contract.
We are using **EthereumJ** client since it fits our needs perfectly, however you can start by using **geth** which is the official Ethereum client in order to apprehend the concepts of compiling, deploying and mining. And more importantly, **managing your accounts**.

So, go to [EthereumJ](https://github.com/ethereum/ethereumj) and follow wisely instructions for installation.
Once you're done, you can go to your ethereumj folder using command `cd your_path/ethereumj`.  
Then just launch `./gradlew build` and wait for the process to finish.
You can now change your config : ethereumj.conf to adjust it to your needs.


