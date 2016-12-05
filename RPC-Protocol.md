# RPC Protocol

Drill protocols:

(TBD)

## Data Protocol

Sent over a "data tunnel". The data tunnel protocol is very basic: just connect and send batches. There is no handshake, no setup and very little flow control.

The data channel uses the protobuf definitions from `BitData.proto`. The mapping is:

| RPC Type Name | Number | Protobuf Message |
| ------------- | ------ | ---------------- |
| HANDSHAKE | 0 | BitClientHandshake, BitServerHandshake |
| ACK | 1 | N/A |
| GOODBYE | 2 | N/A |
| REQ_RECORD_BATCH | 3 | FragmentRecordBatch |

Basic protocol:

| Step | Upstream | Downstream |
| ---- | -------- | ---------- |
| Connect | Connect | Accept Connection |
| Send Batch | Send Batch 1 | Receive Batch 1 |
| | Send Batch 2 | Receive Batch 2 |
| | Send Batch 3 | Receive Batch 3 |
| Flow Control | Wait | |
| | Receive OK | Send OK |
| Send | ... | ... |

Key steps:

* Open the data tunnel using `DataConnectorCreator` which creates holds a connection `DataServer`, one for each destination endpoint.
* Batches are sent with ...
* `DataServer` handles incoming RPC messages using the `handle()` method. 
* The same `DataServer` processes incoming batches via the `submit()` and `
* REQ_RECORD_BATCH

A data message has three parts:

* Header (details...)
* A Protobuf ("pbody")
* Data as serialized value vectors ("dbody")

The `FragmentRecordBatch` message is the key to the protocol. It has three key parts:

* A source address (query id, major fragment id, minor fragment id)
* A destination address (query id, major fragment id, minor fragment id)
* The actual record batch
* Flag to indicate if the batch is the last batch.