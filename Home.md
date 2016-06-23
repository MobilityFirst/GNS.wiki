## Getting started

### Obtaining GNS
Download the latest, stable, binary-only package from the [GNS releases page](https://github.com/MobilityFirst/GNS/releases).

### Starting a single-node, local GNS server
The GNS is a gigapaxos application, which means that gigapaxos is the distributed engine responsible for replicating and reconfiguring GNS replica nodes as needed. The GNS uses mongodb as its underlying database by default, so it is necessary to have mongodb running (on localhost and its default port) before starting the GNS. If mongodb is not already running, refer to the [mongodb installation instructions page](https://docs.mongodb.com/manual/installation/) to set that up (recommended). If you prefer to not use mongodb for now, refer to the instructions further below to run the GNS in the in-memory database mode (not recommended for production use). 

Start a single-node, local GNS server as 

`bin/gpServer.sh restart all`

To connect to this GNS server using the command-line interface (CLI), refer to the [CLI introduction page](.).

To connect to this GNS server using a Java client, we will use a simple client [ClientExample](https://github.com/MobilityFirst/GNS/blob/master/src/edu/umass/cs/gnsclient/examples/ClientExample.java) [(doc)](http://mobilityfirst.github.io/GNS/doc/edu/umass/cs/gnsclient/examples/ClientExample.html) that creates a record keyed by a globally unique identifier (GUID), performs a few field reads and writes, and deletes the record. Run the example client as

`bin/gpClient.sh edu.umass.cs.gnsclient.examples.ClientExample`

TBD.