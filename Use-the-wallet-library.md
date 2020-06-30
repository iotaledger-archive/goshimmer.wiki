This page describes how to use the wallet library.

GoShimmer ships with a very basic wallet library so that developers and testers can use it to move tokens around.

To demonstrate its functionalities we have developed a simple command line interface (cli-wallet). 
You can have a look at its source code to have an idea about how the wallet library can be used. 

The cli-wallet supports the following commands:

![](https://puu.sh/G26Oo/07fd1ae32f.png)

* **init**: initialises the wallet by generating for you a seed (if not present already). It also creates a config.json file (if not present already) containing the web-API url of the GoShimmer node used to interact with the network.
* **balance**: shows your balance.
* **address**: manages your addresses (list all spent/unspent ones) and can be used to generate receive address.
* **send-funds**: allows to send funds to a given address.
* **create-asset**: allows to create a new asset given a name, symbol and the amount of tokens.
* **request-funds**: leverages on the faucet dApp to ask for funds.
* help 