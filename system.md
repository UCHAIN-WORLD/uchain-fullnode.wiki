title: system
---


## Command list
***


* ### `shutdown`
    stop ucd.
    * Parameters (positional)
    1. `ADMINNAME` Account name.
    2. `ADMINAUTH` Account password/authorization.
    * Example
    ```sh
   $ uc-cli shutdown tony4 456789
    sending SIGTERM to ucd.
    ```
    *JS Parameter
    ```js
    { method: 'POST',
  url: 'http://127.0.0.1:8707/rpc/v3',
  headers: 
   { 'Postman-Token': 'd9196aae-ee58-4c75-b308-7480713cb86b',
     'cache-control': 'no-cache',
     'Content-Type': 'application/json' },
  body: 
   { jsonrpc: '3.0',
     method: 'shutdown',
     params: [ 'test', '123456' ],
     id: 7 },
   json: true };
 ```
***
* ### `showinfo`
    display infomation of the blockchain.
    * Parameters (positional)
    1. `ADMINNAME` Account name.
    2. `ADMINAUTH` Account password/authorization.
    * Example
    ```sh
   $ uc-cli showinfo tony4 456789
    {
    	"database_version" : "0.0.2",
    	"height" : 63516,
        "identifier" : 1234567891,
    	"is_mining" : false,
    	"miner-count" : 2,
    	"peers" : 2,
    	"protocol_version" : 70012,
    	"testnet" : false,
    	"token_count" : 2,
    	"wallet_account_count" : 3,
    	"wallet_version" : "0.0.2"
    }
    ```
    
    ***
* ### `addpeer`
    This command is used to add/remove p2p node.
    * Parameters (optional)
    1. `-o` or `[--operation]` The operation `add`/`ban` to the target node address. default: `add`.
    * Parameters (positional)
    1. `NODEADDRESS` The target node address, e.g: 10.10.10.1:5251.
    2. `ADMINNAME`  admin name.                                         
    3. `ADMINAUTH`  admin password/authorization. 
    * Example
    ```sh
    uc-cli addpeer 192.168.16.157
    success
    ```
***
* ### `showpeers`
    list peers already added

    * Example
    ```sh
    $ uc-cli showpeers
    [
    	"192.168.16.243:51457",
    	"192.168.16.243:5682"
    ]
    ```