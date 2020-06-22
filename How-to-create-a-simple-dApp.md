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
First, we need to decide what data our network delay object should contain and define the byte layout accordingly.
In our case we need an `ID` to identify a network delay message and the `sent time` of the initiator. 
Therefore, we can define the byte layout as follows:
```
type<uint32-4bytes> // every object has to have this
length<uint32-4bytes> // every object has to have this
id<32bytes>
sentTime<int64-8bytes>
```

Next, we need to fulfil the `Payload` interface and provide the functionality to read an object from bytes and to write it to bytes. The [`hive.go/marshalutil`](https://github.com/iotaledger/hive.go/tree/master/marshalutil) package can be a great help with that!
```Go
type Payload interface {
	// Type returns the type of the payload.
	Type() Type
	// Bytes returns the payload bytes.
	Bytes() []byte
	// Unmarshal unmarshals the payload from the given bytes.
	Unmarshal(bytes []byte) error
	// String returns a human-friendly representation of the payload.
	String() string
}
```

Finally, we need to register our network delay object type so that it can be properly unmarshalled. 
```Go
func init() {
	payload.RegisterType(Type, func(data []byte) (payload payload.Payload, err error) {
		payload = &Object{}
		err = payload.Unmarshal(data)

		return
	})
}
```

## Create web API

## Listen for network delay objects
