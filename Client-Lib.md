> This guide is meant for developers familiar with the Go programming language.

GoShimmer ships with a client Go library which communicates with the HTTP API. Please refer to the [godoc.org docs](https://godoc.org/github.com/iotaledger/goshimmer/client) for function/struct documentation.

### Use the API

Simply `go get` the lib via:
```
go get github.com/iotaledger/goshimmer/client
```

Init the API by passing in the API URI of your GoShimmer node:
```
goshimAPI := client.NewGoShimmerAPI("http://mynode:8080")
```

Optionally, define your own `http.Client` to use, in order for example to define custom timeouts:
```
goshimAPI := client.NewGoShimmerAPI("http://mynode:8080", http.Client{Timeout: 30 * time.Second})
```

### Communication Layer APIs

The communication layer represents the base Tangle layer where so called `Messages` are gossiped around. A `Message` contains payloads and it is up to upper layers to interpret and derive functionality out of them.

The API provides two functions to interact with this primitive layer:
* `FindMessageByID(base58EncodedIDs []string) (*webapi_message.Response, error)`
* `Data(data []byte) (string, error)`

##### Issuing a data message
A data message is simply a `Message` containing some raw data (literally bytes). This type of message has therefore no real functionality other than that it is retrievable via `FindMessageByID`.

Example:
```
messageID, err := goshimAPI.Data([]byte("Hello GoShimmer World"))
```

Note that there is no need to do any additional work, since things like tip-selection and other tasks are done by the node itself.

##### Retrieve messages

Of course, the message can then be retrieved via `FindMessageByID()`
```
foundMsgs, err := goshimAPI.FindMessageByID([]string{messageID})
if err != nil {
    // return error
}

// this might be nil if the message wasn't available
message := foundMsgs[0]
if message == nil {
    // return error
}

// will print "Hello GoShimmer World"
fmt.Println(string(message.Payload))
```

Note that we're getting actual `Message` objects from this call which represent a vertex in the communication layer Tangle.

**TODO: Mention PoW**


### Value Layer APIs
