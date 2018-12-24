title: mine
---

## Command list
* ### `help`
    show command usage.
    * JS Parameters
    ```js
     { 
	   method: 'POST',  
	   url: 'http://127.0.0.1:8707/rpc/v3',  
	   headers:   
	   {  
	    'Content-Type': 'application/json'   
	   },  
	   body: 
	   { 
	     "jsonrpc": "3.0",  
	     "method": "{COMMAND}",  
	    "params": [ "test", "123456"],  
	     "id": 7    
	   },  
	   json: true   
	};
     ```

 * Response (Example for shutdown)
    ```json
	{
   "id": 7,
   "jsonrpc": "3.0",
   "result": "\nUsage: uc-cli shutdown [-h] [ADMINNAME] [ADMINAUTH]                      \n\n
   Info: stop ucd.                                                          \n\n
   Options (named):\n\n-h [--help]          Get a description and instructions for this command.\n\n
   Arguments (positional):\n\n
   ADMINNAME            admin name.                                         \n
   ADMINAUTH            admin password/authorization.                       \n"
}

***
* ### `startmining`
    start solo mining.
    * Parameters (named)
    1. `-n or `[--number]` The number of mining blocks, useful for testing. Defaults to 0, means no limit.
    * Parameters (positional)
    1. `WALLET_NAME` Wallet name.
    2. `WALLET_AUTH` Wallet password/authorization.
    3. `ADDRESS` The mining target address. Defaults to empty, means a new address will be generated.

    * Example
    ```sh
    $ ./bin/uc-cli startmining  tony4 123456 Ud9wuztAThNroNnTRR7TFR8AiEMbWcJM48
    solo mining started at Ud9wuztAThNroNnTRR7TFR8AiEMbWcJM48
    ```
    ***
* ### `stopmining`
    stop solo mining.
    * Parameters (positional)
    1. `WALLET_NAME`  Administrator required.(administrator_required is true) 
    2. `WALLET_AUTH` Wallet password/authorization.
    * Example
    ```sh
    ./bin/uc-cli stopmining tony4 123456
    signal STOP sent.
    
    ```

***

* ### `showminers`
    list miners .
 
    * Example
    ```sh
    $ uc-cli showminers
    [
    	"UXFQvGKWh8GzEtV1RNw2Vo1abnynPy58u1",
    	"UiyoSgUnCbfSFVKcufwMZALVMURmiEfswq"
    ]
    ```