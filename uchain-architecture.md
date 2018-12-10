
UCHAIN Architecture
=================
The UChain consists of 8 modules, include Wallet, Transaction(Txs), Consensus(Blocks), Network(P2P Network), API(RPC),  Smart Contract, Microservices and SDK.

  ## Architecture Overview
Describe the relationship between major functional modules (red squares) , some basic services (grey square black borders) and other services.
![enter image description here](https://raw.githubusercontent.com/wiki/yangguanglu/pics/uchainachitect.jpeg)
 
  
The system consists of three layers, namely UChainApp, UChainService and UChain. The white paper consists of four layers, which combine the API/SDK layer and the service layer into a service layer. In fact, there is also the bottom layer of the data layer, which is also combined with the core layer as the core layer.
## UChainApp

 1. UID<br>
 UCHAIN ​​digital identity, based on the UTXO model, can completely replace the role of the address (which can receive and send tokens), as well as verify special transactions (some advanced features such as applying to become a super node must have a digital identity). Generate credit and equity based on digital identity. It can represent individuals, organizations and support joint signatures as well.
 
 2. Token<br>
Credentials for some basic activities in the chain, such as voting requires a token named Vote, and a block reward requires a block token. Each sub-chain also needs its own token to record the transaction in blockchain.
 3. UPOS<br>
Proof of Byzantine fault-tolerant user rights. Super nodes are billed and they are selected by vote. Common user locks have rewards.
 4. Child Chain<br>
 The sub-chain interacts with the main chain through the microservice call. The sub-chain calls the main chain SDK to implement the transaction record in blockchan. The sub-chain can also provide services to the main chain by means of the microservice code hashing the main chain.
 
 5. APP<br>
 Third parties can call the main chain microservices SDK to implement richer feature applications, support all languages ​​and all platforms.
 
 6. DAPP<br>
Based on the distributed application of smart contracts, the main chain mainly implements deposit and token exchange, and the sub-chain implements a completed smart contract virtual machine.
 7. Lightwallet<br>
Light wallet, peer-to-peer unsynchronized block but with other full-featured wallets, support for the Web, Android and other mobile version.
 8. Other application<br>
Frontend, the wallet user interface, implement a front-end interface by calling the API and support tray in windows and mac system by calling the API.
Exchange, the exchange.
 ---------
## UChainService
 1. Wallet<br>
A tool for managing private keys, generating mnemonics, deriving addresses according to the HD wallet specification, starting with address U.
 2. Txs<br>
 The UTXO model, 5 kinds of transaction scripts, supports extensions to implement Token, UID and memory pool.
 3. Blocks<br>
Miners package transactions into blocks. we will have the support expansion to achieve smart contracts, fork processing and implementation of orphan pool.
4. P2P Network<br>
Implementation of PBFT between super nodes.
5. API(RPC)<br>
Implement the basic command call interface, http and json, the implementation of the Restful specification.
6. Smart Contract<br> 
The implementation of deposit and token exchange, virtual machine implementation, trigger rules, gas.
7. Microservices<br> 
Support private chain and SDK and implement some smart contracts.
8. SDK<br>
Full language support SDK, full platform support. The difference with the API is that it is more secure, and it is a connection, and it is more powerful.
## UChain
1. Encryption Algorithms And Coding<br>
Support wallet, the main encryption algorithm is secp256, other algorithms are AES256, SHA256, ripemd160, Base58 and so on.
2. Data transfer and connection management<br>
Bitcoin network protocol data management, involving node discovery, transaction data and block data transmission.
3. Memory Pool<br>
Maintain transactions that are not in the block.
4. Data Storage<br>
  In-memory database and persistence operations involving maintenance of blocks, transactions, accounts, UIDs, Tokens, and other data structures.
5. Verification engine<br>
Transaction verification, memory pool verification, package-in-block verification, orphan block pool verification, and verification of legality in the middle of the fork.
6. RPC<br>
implement with http and json.
7. Origin Transaction<br>
Bitcoin original transaction structure implementation, input, output, lock script, etc.
8. Origin Block<br>
The implementation of the original block of Bitcoin, the implementation of the Merkel tree.
9. Origin Miner<br>
 implement the logic of packing transaction into block.