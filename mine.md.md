title: mine
---


## Command list
***
* ### `startmining`
    start solo mining.
    * Parameters (optional)
    1. `-n or `[--number]` The number of mining blocks, useful for testing. Defaults to 0, means no limit.
    * Parameters (positional)
    1. `ACCOUNTNAME` Account name.
    2. `ACCOUNTAUTH` Account password/authorization.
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
    1. `ACCOUNTNAME`  Administrator required.(administrator_required is true) 
    2. `ACCOUNTAUTH` Account password/authorization.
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