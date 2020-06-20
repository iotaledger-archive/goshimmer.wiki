> This guide is meant for developers familiar with the Go programming language.

> **DISCLAIMER:** GoShimmer is a rapidly evolving prototype software. As such, the described steps here will likely change in the future. Specifically, we are envisioning to ease the process of dApp creation and installation for node owners. Furthermore, the current approach is in no way hardened and should be seen as purely experimental. 

# Network delay dApp
In this guide we're going to explain how to write a very simple dApp based on an actual dApp we're using in GoShimmer to help us measure the network delay, i.e., how long it takes for every active node in the network to receive a message. Gathering this data will enable us to set realistic parameters for FCOB. 

The complete source code of the application can be found [in the repository](https://github.com/iotaledger/goshimmer/tree/develop/dapps/networkdelay). 

## Overview
Our network delay dApp should help us to identify the time it takes for every active node to receive and process a message. That can be done in a few simple steps:
1. A (known) node sends a special message containing a network delay object.
2. Upon receipt, every other node in the network answers to this message by posting to our remote logger.
3. For simplicity we gather the information in an [ELK stack](https://www.elastic.co/what-is/elk-stack). This helps us to easily interpret and analyze the data.

Within GoShimmer we need 3 components to realize this undertaking. First, we need to **define and register a network delay object type**. Second, we need a way to **initiate a message** with a network delay object via web API. And lastly, we need to **listen** for network delay objects and take appropriate action.

If a node does not have our dApp installed and activated the message will be simply treated as a raw data message without any particular meaning. In general that means, that in order for a dApp to be useful node owners need to explicitly install it. In our case we simply ship it with GoShimmer :)  

## Define and register network delay object

## Create web API

## Listen for network delay objects
