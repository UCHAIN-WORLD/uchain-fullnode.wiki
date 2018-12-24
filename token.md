title: token
---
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
* ### `sendtokento`
    send token to someone.
    * Parameters (named)
    1. `-c` or `[--change]` Change to this uid/address.
    2. `-f` or `[--fee]` Transaction fee. defaults to 10000 UCN bits.              
    3. `-i` or `[--memo]` Attached memo for this transaction.                         
    5. `-m` or `[--model]` The token offering model by block height. TYPE=1 -  fixed quantity model; TYPE=2 - specify parameters;  LQ - Locked Quantity each period; LP - Locked Period, numeber of how many blocks; UN - Unlock  Number, number of how many LPs; eg:  TYPE=1;LQ=9000;LP=60000;UN=3 TYPE=2;LQ=9000;LP=60000;UN=3;UC=20000,20000,20000;UQ=3000,3000,3000 defaults to disable.
    * Parameters (positional)
    1. `WALLET_NAME` Wallet name.
    2. `WALLET_AUTH` Wallet password/authorization. 
    3. `TO_` Asset receiver uid/address.                         
    4. `TOKEN` Asset token symbol.                
    5. `AMOUNT` Asset integer bits. see token <decimal_number>. 
    * Example
    ```sh
  $ uc-cli sendtokento yang 123456 USa9SKiMHZ3TRcodvJi6oGVgS65iy47Hh4 BLOCK 100
    {
    	"hash" : "2a8e2a4132f2519da3d6bb26a3833c2f6f081b5ddb18247c781d585b821b90a8",
    	"inputs" : 
    	[
    		{
    			"address" : "UiyoSgUnCbfSFVKcufwMZALVMURmiEfswq",
    			"previous_output" : 
    			{
    				"hash" : "d3708c58132c0627288bb4f94d7984b745b9cf00c00b7b8b92ab2792de7463c1",
    				"index" : 0
    			},
    			"script" : "[ 30450221009343f4f9ebe0c860f625bec0ad4044f79dc426cfb35fb36a7a17952b7bcfd8d20220021d41f64122825f1d2c92eb08866d99a46246155ea1072741b0783db03c86fd01 ] [ 03bec77692da62f861065c04d09de5b217c14be033453a9235a1c67853cccf3ea9 ]",
    			"sequence" : 4294967295
    		},
    		{
    			"address" : "UiyoSgUnCbfSFVKcufwMZALVMURmiEfswq",
    			"previous_output" : 
    			{
    				"hash" : "1d51c51c4b0ef79855b7aa0d79a8dfad2996b00c927a8ccc41d59e43c443c21f",
    				"index" : 1
    			},
    			"script" : "[ 30440220371062c0adad7a2a2a2059786b7629116f53a14cb34e97760e519dfa8ae3e9ae02204113fb77fafd36d2be2ea4769604ec1acc34dfbb1686838ba282fa0a4346819001 ] [ 03bec77692da62f861065c04d09de5b217c14be033453a9235a1c67853cccf3ea9 ]",
    			"sequence" : 4294967295
    		}
    	],
    	"lock_time" : "0",
    	"outputs" : 
    	[
    		{
    			"address" : "USa9SKiMHZ3TRcodvJi6oGVgS65iy47Hh4",
    			"asset" : 
    			{
    				"quantity" : 100,
    				"symbol" : "BLOCK",
    				"type" : "token-transfer"
    			},
    			"index" : 0,
    			"locked_height_range" : 0,
    			"script" : "dup hash160 [ 3254e428b11bf9c23a227c3148148fa868ff3e9d ] equalverify checksig",
    			"value" : 0
    		},
    		{
    			"address" : "UiyoSgUnCbfSFVKcufwMZALVMURmiEfswq",
    			"asset" : 
    			{
    				"type" : "ucn"
    			},
    			"index" : 1,
    			"locked_height_range" : 0,
    			"script" : "dup hash160 [ e65032659d90b0c770f649a385949001f6a4ddfd ] equalverify checksig",
    			"value" : 81999979998929990
    		},
    		{
    			"address" : "UiyoSgUnCbfSFVKcufwMZALVMURmiEfswq",
    			"asset" : 
    			{
    				"quantity" : 7539,
    				"symbol" : "BLOCK",
    				"type" : "token-transfer"
    			},
    			"index" : 2,
    			"locked_height_range" : 0,
    			"script" : "dup hash160 [ e65032659d90b0c770f649a385949001f6a4ddfd ] equalverify checksig",
    			"value" : 0
    		}
    	],
    	"version" : "4"
    }

    ```
    ***
* ### `sendtokenfrom`
    send token to someone from specific address.
    * Parameters (named)
    1. `-c` or `[--change]` Change to this uid/address.
    2. `-f` or `[--fee]` Transaction fee. defaults to 10000 UCN bits.              
    3. `-i` or `[--memo]` Attached memo for this transaction.                         
    5. `-m` or `[--model]` The token offering model by block height. TYPE=1 -  fixed quantity model; TYPE=2 - specify parameters;  LQ - Locked Quantity each period; LP - Locked Period, numeber of how many blocks; UN - Unlock  Number, number of how many LPs; eg:  TYPE=1;LQ=9000;LP=60000;UN=3 TYPE=2;LQ=9000;LP=60000;UN=3;UC=20000,20000,20000;UQ=3000,3000,3000 defaults to disable.
    * Parameters (positional)
    1. `WALLET_NAME` Wallet name.
    2. `WALLET_AUTH` Wallet password/authorization. 
    3. `FROM_` From uid/address                                    
    4. `TO_` Asset receiver uid/address.                         
    5. `SYMBOL` Asset symbol.                
    6. `AMOUNT` Asset integer bits. see token <decimal_number>. 
    * Example
    ```sh
    $ uc-cli sendtokenfrom yang 123456 UiyoSgUnCbfSFVKcufwMZALVMURmiEfswq USa9SKiMHZ3TRcodvJi6oGVgS65iy47Hh4 BLOCK 100
    {
    	"hash" : "fbc32557334266bf5fcfcb9a02b06487923a6791477803d8c3b3a0b8ac39bc18",
    	"inputs" : 
    	[
    		{
    			"address" : "UiyoSgUnCbfSFVKcufwMZALVMURmiEfswq",
    			"previous_output" : 
    			{
    				"hash" : "1362c7e68badbed8837d5ae6b9022c92df4ba50b06aae488582e0ca6475aad94",
    				"index" : 1
    			},
    			"script" : "[ 304402202b831fdf179125a934822eb83aad0485e6cb038941f76fe9a089c5488a5ae67f0220603620b84ccf4877c070ab527e7a092084b9693f4b1716a58cd3580ffc272a7c01 ] [ 03bec77692da62f861065c04d09de5b217c14be033453a9235a1c67853cccf3ea9 ]",
    			"sequence" : 4294967295
    		},
    		{
    			"address" : "UiyoSgUnCbfSFVKcufwMZALVMURmiEfswq",
    			"previous_output" : 
    			{
    				"hash" : "2a8e2a4132f2519da3d6bb26a3833c2f6f081b5ddb18247c781d585b821b90a8",
    				"index" : 2
    			},
    			"script" : "[ 3044022056062d1b0f6e5ea0c4e3edee90aa82c34024932afb8b84928fc86d1078cd1bdf022048ba36074dfe682a572084cd8c8cc0544bc3f7b1d9f2481c7669e88f174c743e01 ] [ 03bec77692da62f861065c04d09de5b217c14be033453a9235a1c67853cccf3ea9 ]",
    			"sequence" : 4294967295
    		}
    	],
    	"lock_time" : "0",
    	"outputs" : 
    	[
    		{
    			"address" : "USa9SKiMHZ3TRcodvJi6oGVgS65iy47Hh4",
    			"asset" : 
    			{
    				"quantity" : 100,
    				"symbol" : "BLOCK",
    				"type" : "token-transfer"
    			},
    			"index" : 0,
    			"locked_height_range" : 0,
    			"script" : "dup hash160 [ 3254e428b11bf9c23a227c3148148fa868ff3e9d ] equalverify checksig",
    			"value" : 0
    		},
    		{
    			"address" : "UiyoSgUnCbfSFVKcufwMZALVMURmiEfswq",
    			"asset" : 
    			{
    				"type" : "ucn"
    			},
    			"index" : 1,
    			"locked_height_range" : 0,
    			"script" : "dup hash160 [ e65032659d90b0c770f649a385949001f6a4ddfd ] equalverify checksig",
    			"value" : 19999920000
    		},
    		{
    			"address" : "UiyoSgUnCbfSFVKcufwMZALVMURmiEfswq",
    			"asset" : 
    			{
    				"quantity" : 7439,
    				"symbol" : "BLOCK",
    				"type" : "token-transfer"
    			},
    			"index" : 2,
    			"locked_height_range" : 0,
    			"script" : "dup hash160 [ e65032659d90b0c770f649a385949001f6a4ddfd ] equalverify checksig",
    			"value" : 0
    		}
    	],
    	"version" : "4"
    }
    ```
    ***
* ### `showtokens`
    list tokens details. 
    * Parameters (named)
    1. `-c` or `[--cert]`  If specified, then only get related cert. Default is not specified.
    * Parameters (positional)
    1. `WALLET_NAME` Wallet name.
    2. `WALLET_AUTH` Wallet password/authorization.    
    * Example
    ```sh
  $ uc-cli showtokens yang 123456
    [
    	{
    		"decimal_number" : 1,
    		"description" : "BLOCK token is issued by blackhole,just for name not to use",
    		"issuer" : "BLACKHOLE",
    		"locked_quantity" : 0,
    		"quantity" : 70522,
    		"secondaryissue_threshold" : 0,
    		"status" : "unspent",
    		"symbol" : "BLOCK"
    	}
    ]

    ```
    ***
* ### `showtoken`
    Show existed tokens details from UC blockchain.  
    * Parameters (named)
    1. `-c` or `[--cert]`  If specified, then only get related cert. Default is not specified.
    * Parameters (positional)
    1. `SYMBOL` Asset symbol. If not specified, will show whole network token symbols.
    * Example
    ```sh
  $ uc-cli showtoken BLOCK
    [
    	{
    		"address" : "1111111111111111111114oLvT2",
    		"decimal_number" : 1,
    		"description" : "BLOCK token is issued by blackhole,just for name not to use",
    		"is_secondaryissue" : false,
    		"issuer" : "BLACKHOLE",
    		"maximum_supply" : 1,
    		"secondaryissue_threshold" : 0,
    		"status" : "issued",
    		"symbol" : "BLOCK"
    	}
    ]
    ```
        ***
* ### `showwallettoken`
    show wallet token.  
    * Parameters (named)
    1. `-c` or `[--cert]`  If specified, then only get related cert. Default is not specified.
    2. `-d` or `[--deposited]` If specified, then only get deposited tokens. Default is not specified. 
    * Parameters (positional)
    1. `WALLET_NAME` Wallet name.
    2. `WALLET_AUTH` Wallet password/authorization.  
    3. `SYMBOL` Asset symbol. If not specified, will show whole network token symbols.
    * Example
    ```sh
  $ uc-cli showwallettoken yang 123456
    [
    	{
    		"address" : "UXFQvGKWh8GzEtV1RNw2Vo1abnynPy58u1",
    		"decimal_number" : 1,
    		"description" : "BLOCK token is issued by blackhole,just for name not to use",
    		"issuer" : "BLACKHOLE",
    		"locked_quantity" : 0,
    		"quantity" : 63022,
    		"secondaryissue_threshold" : 0,
    		"status" : "unspent",
    		"symbol" : "BLOCK"
    	},
    	{
    		"address" : "UiyoSgUnCbfSFVKcufwMZALVMURmiEfswq",
    		"decimal_number" : 1,
    		"description" : "BLOCK token is issued by blackhole,just for name not to use",
    		"issuer" : "BLACKHOLE",
    		"locked_quantity" : 0,
    		"quantity" : 7500,
    		"secondaryissue_threshold" : 0,
    		"status" : "unspent",
    		"symbol" : "BLOCK"
    	}
    ]

    ```

  ***
* ### `showaddresstoken`
    show address token.  
    * Parameters (named)
    1. `-c` or `[--cert]`  If specified, then only get related cert. Default is not specified.
    2. `-d` or `[--deposited]` If specified, then only get deposited tokens. Default is not specified. 
    3. `-s` or `[--symbol]` Asset symbol. 
    * Parameters (positional)
    1. `ADDRESS` address.
    * Example
    ```sh
  $ uc-cli showaddresstoken UiyoSgUnCbfSFVKcufwMZALVMURmiEfswq
    [
    	{
    		"address" : "UiyoSgUnCbfSFVKcufwMZALVMURmiEfswq",
    		"decimal_number" : 1,
    		"description" : "BLOCK token is issued by blackhole,just for name not to use",
    		"issuer" : "BLACKHOLE",
    		"locked_quantity" : 0,
    		"quantity" : 7500,
    		"secondaryissue_threshold" : 0,
    		"status" : "unspent",
    		"symbol" : "BLOCK"
    	}
    ]

    ```
    
      ***
* ### `destroy`
    destroy token to blackhole address 1111111111111111111114oLvT2.  
    * Parameters (named)
    1. `-c` or `[--cert]`  If specified, then only get related cert. Default is not specified.
    2. `-m` or `[--card]` If specified, then only destroy related card. Default is not specified. 
    * Parameters (positional)
    1. `WALLET_NAME`          Wallet name required.                              
    2. `WALLET_AUTH`          Wallet password(authorization) required.           
    3. `SYMBOL`               The token will be destroyed.                        
    4. `AMOUNT`               Asset integer bits. see token <decimal_number>. 
    * Example
    ```sh
  $ uc-cli destroy yang 123456 BLOCK 10
    {
    	"hash" : "dbb975bee40b42aa742fb1c06f30dab8fdbb1c1188a60306bf65c21fb0fd79eb",
    	"inputs" : 
    	[
    		{
    			"address" : "UiyoSgUnCbfSFVKcufwMZALVMURmiEfswq",
    			"previous_output" : 
    			{
    				"hash" : "131ce891d567498451d5b7446584f8813c1c907f9e531a85845d7a2d1893330d",
    				"index" : 0
    			},
    			"script" : "[ 30450221008861cdb0cdd734e13796355f84e4bb85b329bd1aadaf4d1ef48473431a90fb0102203e05c8bb4e2ecaf09516c34ebe0efc9fd997e6aebe80a6aee4067af61129999801 ] [ 03bec77692da62f861065c04d09de5b217c14be033453a9235a1c67853cccf3ea9 ]",
    			"sequence" : 4294967295
    		},
    		{
    			"address" : "UiyoSgUnCbfSFVKcufwMZALVMURmiEfswq",
    			"previous_output" : 
    			{
    				"hash" : "2a8e2a4132f2519da3d6bb26a3833c2f6f081b5ddb18247c781d585b821b90a8",
    				"index" : 1
    			},
    			"script" : "[ 304402203d6a07eb628b2aabeb317580aecd1b2d67718664af47e12080fc21f88df30b4002200999755460aff18ab35028b13b4ecbfa87557b781d2e62bc606f983e5abd168801 ] [ 03bec77692da62f861065c04d09de5b217c14be033453a9235a1c67853cccf3ea9 ]",
    			"sequence" : 4294967295
    		}
    	],
    	"lock_time" : "0",
    	"outputs" : 
    	[
    		{
    			"address" : "1111111111111111111114oLvT2",
    			"asset" : 
    			{
    				"from_uid" : "",
    				"quantity" : 10,
    				"symbol" : "BLOCK",
    				"to_uid" : "BLACKHOLE",
    				"type" : "token-transfer"
    			},
    			"index" : 0,
    			"locked_height_range" : 0,
    			"script" : "return",
    			"value" : 0
    		},
    		{
    			"address" : "UiyoSgUnCbfSFVKcufwMZALVMURmiEfswq",
    			"asset" : 
    			{
    				"type" : "ucn"
    			},
    			"index" : 1,
    			"locked_height_range" : 0,
    			"script" : "dup hash160 [ e65032659d90b0c770f649a385949001f6a4ddfd ] equalverify checksig",
    			"value" : 81999979998919990
    		},
    		{
    			"address" : "UiyoSgUnCbfSFVKcufwMZALVMURmiEfswq",
    			"asset" : 
    			{
    				"quantity" : 7490,
    				"symbol" : "BLOCK",
    				"type" : "token-transfer"
    			},
    			"index" : 2,
    			"locked_height_range" : 0,
    			"script" : "dup hash160 [ e65032659d90b0c770f649a385949001f6a4ddfd ] equalverify checksig",
    			"value" : 0
    		}
    	],
    	"version" : "4"
    }
    ```
      ***
* ### `vote`
    vote to a miner's addresss, then lock some ucn for about 48h.1 ucn can get 20 votes.  
    * Parameters (named)
    1. `-f` or `[--fee]`  Transaction fee. defaults to 10000 UCN bits.
    2. `-r` or `[--receivers]` vote to [uid/address:ucn_bits]. 
    * Parameters (positional)
    1. `WALLET_NAME`          Wallet name required.                              
    2. `WALLET_AUTH`          Wallet password(authorization) required. 
    2. `FROM_` The address to deposit some ucn for 48h. 
    * Example
    ```sh
    $ uc-cli vote  yang  123456 UiyoSgUnCbfSFVKcufwMZALVMURmiEfswq -r UbkBgDeQHHJyGBuT7txepqCiJbpJ3JSYZD:10000 -r USa9SKiMHZ3TRcodvJi6oGVgS65iy47Hh4:40000
    {
    	"hash" : "b5b02e50e8b444b4c7b23abd5868fa18124277d4c5c48db545d03dbe4930e5a6",
    	"inputs" : 
    	[
    		{
    			"address" : "UiyoSgUnCbfSFVKcufwMZALVMURmiEfswq",
    			"previous_output" : 
    			{
    				"hash" : "fbc32557334266bf5fcfcb9a02b06487923a6791477803d8c3b3a0b8ac39bc18",
    				"index" : 1
    			},
    			"script" : "[ 3045022100f30009a7f0784f471a6b65857df114f1c3fb09b26827eebe85b63546d01aff0b0220091615d70c6a4e98869fca68805c11eb67723c0f5bfcd42255751cb175573a0b01 ] [ 03bec77692da62f861065c04d09de5b217c14be033453a9235a1c67853cccf3ea9 ]",
    			"sequence" : 4294967295
    		},
    		{
    			"address" : "UiyoSgUnCbfSFVKcufwMZALVMURmiEfswq",
    			"previous_output" : 
    			{
    				"hash" : "dbb975bee40b42aa742fb1c06f30dab8fdbb1c1188a60306bf65c21fb0fd79eb",
    				"index" : 1
    			},
    			"script" : "[ 30440220504524c2dfd96186f03a9fc93ed963829bad2d73f1b094af73ebe11726b14cd902201b10e47fcd97345b144b8c8f2bcd649fca00b7ad30f777e50233804464f013d101 ] [ 03bec77692da62f861065c04d09de5b217c14be033453a9235a1c67853cccf3ea9 ]",
    			"sequence" : 4294967295
    		}
    	],
    	"lock_time" : "0",
    	"outputs" : 
    	[
    		{
    			"address" : "UbkBgDeQHHJyGBuT7txepqCiJbpJ3JSYZD",
    			"asset" : 
    			{
    				"quantity" : 10000,
    				"symbol" : "VOTE",
    				"type" : "token-transfer"
    			},
    			"index" : 0,
    			"locked_height_range" : 0,
    			"script" : "dup hash160 [ 96f40d6b7ae306763ac42788fee3cb4f2f598286 ] equalverify checksig",
    			"value" : 0
    		},
    		{
    			"address" : "USa9SKiMHZ3TRcodvJi6oGVgS65iy47Hh4",
    			"asset" : 
    			{
    				"quantity" : 40000,
    				"symbol" : "VOTE",
    				"type" : "token-transfer"
    			},
    			"index" : 1,
    			"locked_height_range" : 0,
    			"script" : "dup hash160 [ 3254e428b11bf9c23a227c3148148fa868ff3e9d ] equalverify checksig",
    			"value" : 0
    		},
    		{
    			"address" : "UiyoSgUnCbfSFVKcufwMZALVMURmiEfswq",
    			"asset" : 
    			{
    				"type" : "ucn"
    			},
    			"index" : 2,
    			"locked_height_range" : 345600,
    			"script" : "[ 004605 ] numequalverify dup hash160 [ e65032659d90b0c770f649a385949001f6a4ddfd ] equalverify checksig",
    			"value" : 250000000000
    		},
    		{
    			"address" : "UiyoSgUnCbfSFVKcufwMZALVMURmiEfswq",
    			"asset" : 
    			{
    				"type" : "ucn"
    			},
    			"index" : 3,
    			"locked_height_range" : 0,
    			"script" : "dup hash160 [ e65032659d90b0c770f649a385949001f6a4ddfd ] equalverify checksig",
    			"value" : 81999749998829990
    		}
    	],
    	"version" : "4"
    }

    ```
    