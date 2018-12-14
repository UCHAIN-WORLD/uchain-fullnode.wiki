
title: account api
---


## API List
***

* ### `createaccount`
    Generate a new account from this wallet.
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
                       "method": "createaccount",  
                       "params": ["test", "123456"],
                       "id":7
      
		   },  
		   json: true   
		};
     ```
	 * Response
    ```json
	{
	"id" : 7,
	"jsonrpc" : "2.0",
	"result" : 
	{
		"addresses" : 
		[
			"URe3qtpCyrp2192gVj5FVJ7wWrEC7uS2Ye"
		],
		"mnemonic" : "twice decrease couple boat sail diet banner friend person install hospital more load body sock bread embrace muffin man sauce build grunt embark mistake",
		"name" : "test"
	}
	}

    ```


***

* ### `checkaccountinfo`
    List a brief information of the account.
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
		     "method":"checkaccountinfo",
		     "params":["test", "123456", "mistake"],
		      "id": 7   
		   },  
		   json: true   
		};
     ```
	 * Response
    ```json
	{
	"id" : 7,
	"jsonrpc" : "2.0",
	"result" : 
	{
		"address_count" : 1,
		"mnemonic" : "twice decrease couple boat sail diet banner friend person install hospital more load body sock bread embrace muffin man sauce build grunt embark mistake",
		"name" : "test"
	}
	}


    ```
***
* ### `deleteaccount`
    deleteaccount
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
		     "method":"deleteaccount",
	             "params":["test", "123456", "mistake"],
		      "id": 7   
		   },  
		   json: true   
		};
     ```
	 * Response
    ```json
	{
	"id" : 7,
	"jsonrpc" : "2.0",
	"result" : 
	{
		"name" : "test",
		"status" : "removed successfully"
	}
	}


    ```
***
* ### `importaccount`
    importaccount using mnemonic word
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
		     "method":"importaccount",
		     "params":["replace loud gym claim final general emotion leisure kingdom solid essence wedding walnut old surge sell bachelor brother adult creek wine unfold arrow roof ",{"accountname":"test1","password":"123456"}],
		      "id": 7   
		   },  
		   json: true   
		};
     ```
	 * Response
    ```json
	{
	"id" : 7,
	"jsonrpc" : "2.0",
	"result" : 
	{
		"addresses" : 
		[
			"UVgjjVHYn9XF72dXW2mdYEFWHA1qNziyNb"
		],
		"mnemonic" : "replace loud gym claim final general emotion leisure kingdom solid essence wedding walnut old surge sell bachelor brother adult creek wine unfold arrow roof",
		"name" : "test1"
	}
	}


    ```
***

* ### `changepass`
    change password of your specified account
    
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
		     "method":"changepass",
		     "params":["test1","123456",{"password":"456789"}],
		      "id": 7   
		   },  
		   json: true   
		};
     ```
	 * Response
    ```json
	{
	"id" : 7,
	"jsonrpc" : "2.0",
	"result" : 
	{
		"name" : "test1",
		"status" : "changed successfully"
	}
	}



    ```
***
* ### `validateaddress`
    validate address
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
		     "method":"validateaddress",
		     "params":["Ud9wuztAThNroNnTRR7TFR8AiEMbWcJM48"],
		      "id": 7   
		   },  
		   json: true   
		};
     ```
	 * Response
    ```json
	{
	"id" : 7,
	"jsonrpc" : "2.0",
	"result" : 
	{
		"address_type" : "p2kh(main-net)",
		"is_valid" : true,
		"message" : "valid address",
		"testnet" : false
	}
	}


    ```
***
* ### `showaddresses`
    List available addresses of this account.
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
		     "method":"showaddresses",
		     "params":["test1", "456789"],
		      "id": 7   
		   },  
		   json: true   
		};
     ```
	 * Response
    ```json
	{
	"id" : 7,
	"jsonrpc" : "2.0",
	"result" : 
	[
		"UVgjjVHYn9XF72dXW2mdYEFWHA1qNziyNb"
	]
	}


    ```
***

* ### `exportkeyfile`
    export account as file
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
		     "method":"exportkeyfile",
		     "params":["test1", "456789", "roof","D:\\tmp\\"],
		      "id": 7   
		   },  
		   json: true   
		};
     ```
	 * Response
    ```json
	{
	"id" : 7,
	"jsonrpc" : "2.0",
	"result" : "D:\\tmp\\uc_keystore_test1.json"
	}



    ```

***
* ### `importkeyfile`
    import account from file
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
		     "method":"importkeyfile",
		      "params":["test1", "456789", "D:\\tmp\\uc_keystore_test1.json"],
		      "id": 7   
		   },  
		   json: true   
		};
     ```
	 * Response
    ```json
	{
	"id" : 7,
	"jsonrpc" : "2.0",
	"result" : 
	{
		"addresses" : 
		[
			"UVgjjVHYn9XF72dXW2mdYEFWHA1qNziyNb"
		],
		"name" : "test1"
	}
	}

    ```

***