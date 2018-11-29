title: account
---


## Command list
***

* ### `createaccount`
    Generate a new account from this wallet.
    * Parameters (optional)
    1. `-l` or `[--language]` Options are 'en', 'es', 'ja', 'zh_Hans', 'zh_Hant' and 'any', defaults to 'en'.
    * Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    ```js
    params:[
        "ACCOUNTNAME", 
        "ACCOUNTAUTH"
    ]
     ```
    * Returns
    `Object` - 
    1. "addresses" - addresses of the account
    2. `mnemonic` - the mnemonic word of your account, please keep it in your mind!
    3. "name" - the account name you just created

    * Example
    ```sh
    $ ./bin/uc-cli createaccount tony4 123456
    {
    	"addresses" : 
    	[
    		"UVgjjVHYn9XF72dXW2mdYEFWHA1qNziyNb"
    	],
    	"mnemonic" : "replace loud gym claim final general emotion leisure kingdom solid essence wedding walnut old surge sell bachelor brother adult creek wine unfold arrow roof",
    	"name" : "tony4"
    }
    ```


***

* ### `checkaccountinfo`
    List a brief information of the account.
    * Parameters (positional)
    1. "ACCOUNTNAME" Account name.
    2. "ACCOUNTAUTH" Account password/authorization.
    3. "LASTWORD"  The last word of your mnemonic words. 

    * Returns
    `Object` - 
    1. "addresses" - addresses of the account
    2. `mnemonic` - the mnemonic word of your account, please keep it in your mind!
    3. "name" - the account name you just created

    * Example
    ./bin/uc-cli checkaccountinfo tony4 123456
    {
    	"address_count" : 1,
    	"mnemonic" : "replace loud gym claim final general emotion leisure kingdom solid essence wedding walnut old surge sell bachelor brother adult creek wine unfold arrow roof",
    	"name" : "tony4"
    }

* ### `deleteaccount`
    deleteaccount
    * Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    3. `LASTWORD` The last word of your private-key phrase.
    * Example
    ```sh
    $ ./bin/uc-cli deleteaccount tony4 123456 roof
    {
    	"name" : "tony4",
    	"status" : "removed successfully"
    }

    ```
***
* ### `importaccount`
    importaccount using mnemonic word
    * Parameters (optional)
    1. `-i` or `[--hd_index]` Teh HD index for the account.
    2. `-l` or `[--language]` The language identifier of the dictionary of the mnemonic. Options are 'en', 'es', 'ja', 'zh_Hans', 'zh_Hant' and 'any', defaults to 'any'.
    3. `-n` or `[--accountname]` Account name.
    4. `-p` or `[--password]` Account password.
    * Parameters (positional)
    1. `WORD` The set of words that that make up the mnemonic. If not specified the words are read from STDIN.
    * Example
    ```sh
    $ uc-cli importaccount -n tony4 -p 123456 -i 2 replace loud gym claim final general emotion leisure kingdom solid essence wedding walnut old surge sell bachelor brother adult creek wine unfold arrow roof 
    {
    	"addresses" : 
    	[
    		"UVgjjVHYn9XF72dXW2mdYEFWHA1qNziyNb",
    		"UfEUeYUPL8pNW7g8taDQKbHjuawSwFJXiX"
    	],
    	"mnemonic" : "replace loud gym claim final general emotion leisure kingdom solid essence wedding walnut old surge sell bachelor brother adult creek wine unfold arrow roof",
    	"name" : "tony4"
    }

    ```
***

* ### `changepass`
    change password of your specified account
    * Parameters (optional)
    1. `-p` or `[--password]` New password/authorization.
    * Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.

    * Example
    ```sh
    $ uc-cli changepass -p 456789 tony4 123456
    {
    	"name" : "tony4",
    	"status" : "changed successfully"
    }
    ```
***
* ### `addaddress`
    Generate new address for this account.
    * Parameters (optional)
    1. `-n` or `[--number]` The address count.
    * Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    * Example
    ```sh
    $ uc-cli addaddress tony4 456789
    [
    	"Ud9wuztAThNroNnTRR7TFR8AiEMbWcJM48"
    ]

    ```
***
* ### `validateaddress`
    validate address
    * Parameters (positional)
    1. `PAYMENT_ADDRESS` Valid payment address. If not specified the address is read from STDIN.
    * Example
    ```sh
    $ uc-cli validateaddress Ud9wuztAThNroNnTRR7TFR8AiEMbWcJM48
    {
    	"address_type" : "p2kh(main-net)",
    	"is_valid" : true,
    	"message" : "valid address",
    	"testnet" : false
    }
     ```
***
* ### `showaddresses`
    List available addresses of this account.
    * Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
    * Example
    ```sh
    uc-cli showaddresses tony4 456789
    [
    	"Ud9wuztAThNroNnTRR7TFR8AiEMbWcJM48",
    	"UVgjjVHYn9XF72dXW2mdYEFWHA1qNziyNb",
    	"UfEUeYUPL8pNW7g8taDQKbHjuawSwFJXiX"
    ]
    ```
***

* ### `exportkeyfile`
    export account as file
    * Parameters (optional)
    1. `-d` or `[--data]` If specified, the keyfile content will be append to the report, rather than to local file     specified by DESTINATION.
    * Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization. This is also used to encrypt the keyfile.
    3. `LASTWORD` The last word of your master private-key phrase.
    4. `DESTINATION` The keyfile storage path to.
    * Example
    ```sh
    $ uc-cli exportkeyfile tony4 456789 roof "/home/tony/tony4.json"
    /home/tony/tony4.json
    ```

***
* ### `importkeyfile`
    import account from file
    * Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization. This is also used to decrypt the keyfile.
    3. `FILE` key file path.
    4. `FILECONTENT` key file content. This will omit the `FILE` argument if specified.
    * Example
    ```sh
    $ uc-cli importkeyfile tony4 456789 /home/tony/tony4.json
    {
    	"addresses" : 
    	[
    		"Ud9wuztAThNroNnTRR7TFR8AiEMbWcJM48",
    		"UfEUeYUPL8pNW7g8taDQKbHjuawSwFJXiX",
    		"UVgjjVHYn9XF72dXW2mdYEFWHA1qNziyNb"
    	],
    	"name" : "tony4"
    }
    ```

***