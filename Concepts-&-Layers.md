
# Layers

GoShimmer abstracts node functionalities into different layers. Similar to other architectures, upper layers build on the provided functionality of the layers below them. A layer is merely the concept of creating a clear separation of concerns.

Layers operate on payloads and it is up to the layer to react to the wanted payload types.

## Communication Layer

The communication layer is the most primitive layer, as its job is to simply form a graph made out of messages which contain payloads. As the name implies, messages are communicated/gossiped throughout the entire network. Think of it as the "physical layer" in the OSI-model. This layer forms a DAG made up from messages as a each message references two previous messages.

### Message

A message is a core data type which reflects a vertex in the communication layer [DAG](https://en.wikipedia.org/wiki/Directed_acyclic_graph).

It contains following properties:
* References to two other messages
* Message sequence number from the node which issued the message
* Payload/data which might be interpreted by upper layers
* Issuer's public key
* Signature of the IDs of the referenced messages, the issuer's public key, the issuing time, the sequence number and the payload.

A message is gossiped when it becomes solid, meaning that its past history is known to the node. Messages currently must become solid within a 30 seconds time period, otherwise they are discarded.

### Payloads

As described above, a message contains a payload. In GoShimmer, there are 3 defined payload types, however, more such types can be defined by the users of the network.


| Type ID | Name | Purpose |
| -------- | -------- | -------- |
| 0     | Data     | Holds raw bytes without any further meaning     |
| 1     | Value Object     | Represents a value object for the value layer      |
| 111     | DRNG Object     | Represents a DRNG object for the DRNG layer     |

A payload's byte layout is defined as:
```
type<uint32-4bytes>
length<uint32-4bytes>
data<length bytes>
```

It is a upper layer's concern to listen for messages which hold specific payload types up on which the layer operates on.

### Tip-Selection

Since on the communication layer the payloads do not impose any restriction on the validity of a message, the tip-selection can simply operate on a pool of recent solid tips. However, in the future the tip-selector implementation might impose certain restrictions such as below-max-depth checks and so on.

## Value Layer

The value layer operates solely on payloads of type value object. This layer has multiple responsibilities:
* Forming the ledger state
* Processing, validating and issuing transactions
* Conflict detection
* Conflict resolution via FPC
* Forming a DAG made up from value objects
* Tip-selection (on value object tips)

### Value Object
A value object is an object derived from a message containing a value object payload. It references two other value objects and contains one transaction.

The two references express vouching for the referenced value objects, meaning that they are seen as valid from the PoV of the value object which references them.

A value object is solid when its past cone is known and the contained transaction's inputs are known.

A transaction can occur in multiple value objects. In that case we speak of reattachments.

A value object's byte layout is defined as:
```
type<uint32-4bytes>
length<uint32-4bytes>
parent_0<32bytes>
parent_1<32bytes>
transaction<variable size>
```

### Transaction

A transaction defines a transfer from unspent transaction outputs (UTXOs) to new outputs.

It contains following properties:
* Inputs
* Outputs
* Payload
* Signatures

These properties minus the signatures make up the "essence" bytes of the transactions. Each signature signs the essence data. Therefore, if a transaction contains multiple inputs consuming UTXOs from an address, only one signature for that address needs to be provided.

A transactions’s byte layout is defined as:

```
inputs_count<uint32-4bytes>
 (per input)->
     address<33bytes>
     utxo_id<32bytes>
     
outputs_count<uint32-4bytes>
 (per output)->
     address<33bytes>
     balances_count<uint32-4bytes>
      (per balance)->
          value<int64-8bytes>
          color<32bytes>
          
payload_length<int32-8bytes>
payload<payload_length bytes>

(signatures (multiple, occurrences in any order))->
    (ED25519)->
        signature_type(1 byte, value = 1)
        public_key<32bytes>
        signature<64bytes>
    (BLS)->
        signature_type(1byte, value = 2)
        public_key<128bytes>
        signature<64bytes>
signature_block_end<1byte, value 0>
```

The payload length inside the transaction can be max 65KBs.

#### UTXO

### Parallel reality based ledger state

#### Conflict detection

#### UTXO Graph

#### Value Object Graph

#### Branches 

##### Aggregated Branches

### Consensus/Conflict Resolution

#### FPC & FCoB