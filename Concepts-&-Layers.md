
# Layers

GoShimmer abstracts node functionalities into different layers. Similar to other architectures, upper layers build on the provided functionality of the layers below them. A layer is merely the concept of creating a clear separation of concerns.

## Communication Layer

The communication layer is the most primitive layer, as its job is to simply form a graph made out of messages which contain Payloads. As the name implies, Messages are communicated/gossiped throughout the entire network. Think of it as the "physical layer" in the OSI-model. This layer forms a DAG made up from the Messages as a each Message references two previous Messages.

### Message

A message is a core data type which reflects a vertex in the communication layer DAG.

It contains following properties:
* References to two other messages
* A sequence number from the node which issued the message
* A payload/data which might be interpreted by upper layers
* The issuer's public key.
* A signature of the IDs of the references messages, the issuer's public key, the issuing time, the sequence number and the payload.

### Payload Types

## Value Layer

### Value Object

### Transaction

#### UTXO

### Parallel reality based ledger state

#### UTXO Graph

#### Value Object Graph

#### Branches 

##### Aggregated Branches

### Consensus/Conflict Resolution

#### FPC & FCoB