## **Introduction**

Before using our Establisher protocol, it is highly recommended to familiarize yourself with the Blockchain technology, SmartContracts, and mostly with [Ethereum](https://www.ethereum.org/), a decentralized application that runs smart contracts on its blockchain. Our whole deploying contract protocol relies on two modules: Establisher and EthereumJ, which is implemented by Establisher. The main goal of our protocol is to deploy a contract on a blockchain based on the wishes and the terms defined by two SXP users.

## api

* `Establisher` and `EstablisherListener`
* `EthereumJ` a pure Java implementation of the Ethereum Protocol, an Ethereum client.

## implementation

* `contract.ElGamalContract` El Gamal based contracts.
* `sigma` implements sigma protocols. The main parts of the sigma protocol are located in `sigma.Sender` and `sigma.Receiver`.
* `ethereumj-core` implements the creation, compilation and deployment of a contract on the Ropsten Ethereum Blockchain

## Module Establisher

Establisher is a protocol which connect two peers and allow them to communicate through jxta service, and that implements the Java implementation protocol of Ethereum, EthereumJ.
jxta is a service we implemented by ourselves.   
Usage is the following : connecting two peers and allowing them to exchange about whether they want to make a deal or not on the SXP free market. If they will to do so, Establisher creates a contract written in Solidity (high-level language similar to JavaScript, used to write SmartContracts), based on the terms defined by the user who firstly wanted to make a trade, then launch the EthereumJ client that will compile the corresponding contract and deploy it on the Ethereum blockchain, so it could be signed.  

### Authors : 
* [Benjamin Soriano](benjamin13127@gmail.com), [Nina Thiongane](ninazeina@gmail.com)  

## Installation


## Module EthereumJ

EthereumJ is an Ethereum client. It is a pure Java implementation of the Ethereum protocol.  
This client allows us to create or retrieve a SmartContract, compile it into bytecode, deploy it on the Ethereum blockchain, and call its inherent functions later. EthereumJ gets the contract from Establisher, then call the Solc compilator, which compiles contacts written in Solidity into bytecode. Once our contract is compiled, EthereumJ synchronizes with the Ethereum blockchain and deploy our contract on it via a specific transaction. Then we are able to call the functions inherent to our SmartContract, and "modify" its state, like signing a transaction, for exemple.  


### Authors : 
* [Alexis Mestrallet](alex6683@hotmail.fr), [Philippe Risch](philippe.risch@etu.univ-amu.fr)

## Installation

From command line (Linux users only, our protocol wasn't implemented for windaube) :  

<code> git clone https://github.com/ethereum/ethereumj     *In the repository of your choice* </code>  
<code> cd your_path/ethereumj </code>  
<code>./gradlew build </code> 

You can also change the configuration of ethereumj by editing the ethereumj.conf file (in ethereumj-core/src/main/resources/). Allows you to choose the blockchain you want to use for example (line 145), or the range of peers you want to connect to.. everything is customizable here to your needs.
for full installation options, see the official repository here : [EthereumJ](https://github.com/ethereum/ethereumj)

## Import EthereumJ in your Java project

<code> <repository>
    <id>jfrog-snapshots</id>
    <name>oss.jfrog.org</name>
    <url>https://oss.jfrog.org/libs-snapshot/</url>
    <snapshots><enabled>true</enabled></snapshots>
</repository>
<!-- ... -->
<dependency>
   <groupId>org.ethereum</groupId>
   <artifactId>ethereumj-core</artifactId>
   <version>0.8.1-SNAPSHOT</version>
</dependency> </code>

## Usage

 * Launch a sample : 

`./gradlew run [-PmainClass=<sample class>]`

* Launch a synch with a specific blockchain (Ropsten for example): 

`./gradlew run runRopsten`




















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


