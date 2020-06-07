This is a VERY early draft of a white paper to describe Laminar.  It needs more work before it can seriously be considered for release:

* Update all links and references
* Add more diagrams to clarify each section
* Ensure no missing content or poorly worded sections
* Remove any extraneous or tangential points
* Verify structure/order is correct and clear
* Create more useful performance comparison
* Collect data for over-network performance tests and describe details of existing performance test apparatus and equipment


***

# Title
Combining event stores and programmable blockchains to create high-performance, state-validated distributed systems


# Abstract
Laminar is an event store which solves the problem of parameter and state change validation inherent in the asynchronous design of event stores by allowing a user to embed a validation program into the commit pipeline, much as they would in a programmable blockchain.  It functions as a fairly typical event store where data is submitted to specific "topics" where clients can observe the stream of events in building their own projections of what the stream of events mean, in order to implement the lgoic of specific business functions.  Further, it implements the Raft consensus protocol to maintain fault-tolerance as a distributed state machine.  Beyond a traditional event store, however, it embeds the Aion Virtual Machine (AVM) in order to allow for deterministic, general-purpose validation logic to be embedded into each topic.  This allows for the creation of internally-consistent event streams without the introduction of additional infrastructure or any mechanism to force synchronization between clients and servers.


# Introduction
Event stores allow for versatile and high-throughput data management systems, decoupling the interpretation of an activity from the final data model of a system.  This has resulted in them becoming very popular in modern micro-service architecture as the high-throughput allows for the ingestion of large amounts of data and the versatility allows for the creation of new business processes and data interpretations as the needs of the organization change in this dynamic space.  A popular example of such an event store is Apache Kafka (https://kafka.apache.org/).

The need to validate data within an event store often relies on "stream processing", moving commands from an "input" stream to an "output" stream via an external agent.

Programmable blockchains, on the other hand, allow for highly deterministic data processing as a sequence of input transactions and output log "events".  While both event stores and blockchains are fundamentally a growing list of in-order operations, the difference in a blockchain is that strict, on-chain determinism is the primary goal, as opposed to throughput and real-time processing.  Programmable blockchains use "smart contracts" much as event stores use stream processing.  However, because of their more paranoid nature and their strict determinism requirements, all of this processing is done on-chain, meaning no additional agent is required and there is no possibility of external side-effects.

Laminar seeks to apply the power and safety of these smart contracts to allow for addressing these issues within event stores without introducing the need for consistency with external state, nor requiring stream processing pipelines to be explicitly created or managed.


# Event Stores
In the simplest interpretation, an event store is effectively the same as the write-ahead-log used to simplify durability requirements in most modern databases and data storage systems.  The traditional SQL or NoSQL schema of such a database can be considered a "projection" (that is, an interpretation) of all of the mutative operations ever written to this write-ahead-log.  In a traditional database, these projections are considered the source of truth, hence the log can be ephemeral.

In an event store, there is no explicit projection or schema, meaning that the write-ahead-log is the source of truth, and must be long-lived.  Individual applications or business processes define their own projections and build them from the event store's log by consuming this stream of historical data.

Hence, high-performance is possible since a write operation is literally just appending a command to the end of a file and a read operation is literally just reading a continguous stream of bytes from a file.

Further, this allows for great versatility to be defined outside of the core system since these projections can be of any nature or technology and can be defined at any point in time, even long after many entries have been written to the log.


# Difficulties with Event Stores
There is, however, a cost to this versatility.  The event store knows nothing about the data it is given or any relationships or constraints defined on that data.  This means that the event store can perform no validation on its own.

Additionally, there is a cost to this throughput.  Operations against the event store are strictly writing or strictly reading and there is a deliberate disconnect between these operations, meaning that a client doesn't know which events have been written since the most recent event it read.  This also means that the client cannot perform data validation as its view is always out of date.

In the example of Kafka, the common solution to this consistency/validation problem is to use Kafka Streams (discussed here:  https://www.confluent.io/blog/introducing-kafka-streams-stream-processing-made-simple/).  This allows an external agent to validate data from an "input" topic to be checked against a projection of the data before being written to an "output" topic.  While this works, and the library handles much of the complexity of ensuring "exactly-once" semantics, it does have its drawbacks.

Using this kind of stream processing to split a topic into a topic pipeline increases latency between writing an intention and reading a consequence, introduces a new bottleneck in the stream processor, and requires care in not allowing external state to introduce side-effects into the output pipeline (while this will be consistent across the cluster, it is likely not intended).


# Programmable Blockchains
Blockchains (key example being BitCoin -- insert reference) are fundamentally quite simple in the data structure they build:  a distributed ledger of in-order operations.  Their complexity comes about in their consensus models (which is not a topic of this paper -- reference to Nakamoto consensus).

Programmable blockchains (such as Ethereum or Aion -- insert references) build on this concept by allowing programs (called "smart contracts") to be deployed into the ledger which can take deterministic action based on commands which arrive later.

This means that a program can be deployed to such a blockchain which will potentially change state and produce output events when it receives an appropriate transaction but not others.

Due to the nature of public blockchains, where no client can be trusted, safety and determinism are built in to every operation such a smart contract can perform.

Fundamentally, however, the data structure is a list of input transactions and corresponding side-effects of executing those transactions.


# Limits of Programmable Blockchains
The problem space of programmable blockchains is not sufficiently generalized.  They are often tightly-coupled to the use-case of currency exchange and most of them are public chains, meaning that they must assume an antagonistic client so their consensus models are not optimized for transaction throughput but legitimacy of the network.  Additionally, the number of participating nodes maintaining the network make large-scale data storage impractical.

This means that the core ideas of the blockchain are sound but consensus and data size realities are not appropriate for use in the back-end source of truth for micro-service environments where stronger assumptions are free to be made.


# Minimal AVM Changes
For the purposes of demonstrating Laminar without being mired in making too many changes to the AVM, its design and API were left unchanged.  This means that some data was plumbed through to the contract in non-obvious ways and none of the AVM's concurrent execution capabilities were exposed so every invocation is a single execution done synchronously relative to the rest of the events being processed.


# Laminar Event Store Design
Laminar's design is based on a few core ideas:

* Raft consensus:  This means that a Laminar cluster is a single-leader, in-order design
* topics:  Data is always written to or read from a single topic.  There is no relationship between topics.  Each topic must be explicitly created and destroyed, optionally being created as a programmable topic by submitting an AVM program
* intentions and consequences:  Data is submitted to a topic as an "intention".  When an intention is executed, any produced output is represented as a list of "consequences".  Non-programmable topics execute intentions by mapping them directly into their corresponding consequences.  Programmable topics can produce 0 or more consequences when invoking a single intention
* mutative clients:  These clients submit intentions to the leader of the cluster but can only observe their commit state, not read any other data
* read-only listeners:  These connect to any node in the cluster and can read from a single topic, receiving all consequences written to that topic, in-order, only once committed
* AVM smart contracts:  The user-defined logic deployed into a topic, when it is created, in order to interpret incoming intentions

At this time, there is no persistence layer implemented in Laminar so all storage is handled as an in-memory abstraction.


## Raft Consensus
Laminar's interpretation of Raft is along the lines of the original paper.  The only interesting note is that the intentions are ordered as a single stream (intentions include config changes, topic create/destroy calls, and key put/delete operations within a topic) so that they can be the first-class elements of Raft consensus.  This is as opposed to consequences which are ordered per-topic.

The only other point worth noting is that joint consensus is not considered a special-case, within Laminar.  A node cannot be told to start with a certain cluster configuration:  it always starts as the single node in a cluster until it receives a different configuration from a client or peer node.  The system always operates with the assumption that multiple configurations may be in-flight, meaning that single-consensus is treated as a degenerate case of this general design.


## Topics
Topics are treated as the logical unit of readable data ordering, within Laminar.  They must be explicitly created/destroyed by a client.  A programmable topic can be created by submitting an AVM contract, and its initialization arguments, as parameters to the topic creation.

Note that creating a new topic with the same name as a previously-deleted one cannot reset the local offset of the next consequence written to it, since the listeners would not be able to address these.


## Intentions and Consequences
Intentions account for all messages sent by a client, outside of the handshake and reconnect messages it sends to maintain its own connection.  These include:

* config change
* topic create
* topic destroy
* key put
* key delete

These intentions are then put into a global order by the leader node of the Laminar cluster, and replicated to all downstream peer nodes in the cluster.  Once a majority of the peers acknowledge that they have received the intention, it is executed and committed on the leader, after which time the leader instructs the downstream peers to execute and commit it, as well.  Once the leader has executed and committed the intention, its commit state and global intention offset are sent back to the originating client.

Execution of an intention typically generates consequences, if it was related to a topic.  If the topic was programmable, then the intention is passed to the embedded AVM smart contract which is free to produce consequences which will be committed or fail, producing no consequences.  Intentions sent to valid non-programmable topics always commit as valid.  If the AVM generates a failure on executing an intention, it will commit as error.

Once a consequence has been committed to a topic, it can be read by a listener.  I listener will never receive a consequence which does not originate within an intention which committed as valid.

Intentions are always committed in the order they were received by the leader.  This means that the corresponding consequences are also committed in that order.


## Mutative Clients
Clients connect to the cluster to submit intentions.  They are connected to any node and that node will send them a redirect to the leader if the node is a follower or becomes a follower.

The client then submits intentions to the cluster, can wait for them to be received by the leader or committed on the leader, or just proceed to send more intentions without blocking.

If the client loses its connection, it will attempt to reconnect to each of the nodes in the most recently-committed configuration until it finds the leader.  It sends information about the intentions it sent, but hadn't seen commit, so the leader can update it with their commit state or communicate that it never received some of the intentions.


## Read-only Listeners
Listeners connect to the cluster to read committed consequences.  They are always associated with a specific topic and will continue to block for newly-committed consequences after processing the previous.

The listener is simpler than the client in that it can connect to any node in the cluster (not just the leader), and requires no special reconnect operation.

If the listener loses its connection, it will attempt to reconnect to each of the nodes in the most recently-committed configuration until it finds one which is online.

Note that a listener connected to a topic will see its creation/destruction consequences, as well, and can continue reading after a topic is destroyed and later recreated.


## AVM Smart Contracts
Non-programmable topics handle the execution of any intention by converting it into its corresponding consequence.  These are the key put and key delete intentions and consequences.  Similarly, a topic create only results in creating the topic and a topic create consequence while topic destroy only results in marking the topic as invalid and creating a topic destroy consequence.

Programmable topics can be created by submitted an AVM smart contract, as well as optional intialization arguments, in a topic create intention.  When executed, this will generate a topic create consequence, but will also invoke the initializer on the given contract, potentially allowing it to create additional key put or key delete consequences.

When any key put or key delete intention is executed in a programmable topic, the smart contract is invoked.  The key is accessed via the Blockchain.getData() call and the value is accessed via Blockchain.getStorage() call for any key (key delete intention has null value).  The contract can create any number of consequences in response to this invocation, change its internal state, or fail.  On failure, no consequences are written, all contract state changes are reverted, and the client observes the intention commit as error.  On success, contract state changes are preserved, all consequences generated are committed, and the client observes the intention commit as valid.
The contract is not invoked on topic destroy, but merely marked as an invalid topic.

The contract can also fail due to generating too many consequences, running for too long, or using too much memory.  All contract state is maintained in the contract's object graph.  That is, the set of classes defined by the contract, objects reachable from these classes, and any variables within these classes or objects.  As this counts as used memory, a contract will fail if it tries to keep too large an object graph alive and reachable (insert reference to description of AVM object graph).


# Parameter Validation Example
As an example of what is possible with this approach, we will use a simple parameter validation problem as an example.

Accounts have associated balances.  Put intentions can be sent to the topic to describe a transfer from the account with the given key.  The value passed includes the destination account of the transfer, the transfer amount, and other information describing the knowledge of the sending client's state.

An AVM contract is deployed into this topic to validate the incoming put and decide if the transaction is valid, invalid, or unknown.  The intention will commit and generate consequences describing the balances of the accounts mentioned only if the contract decides that the intention is consistent.  Otherwise, the execution fails and the intention is returned as an error.

The sending client is responsible for also listening to the consequences on this topic.  When it wishes to send a transfer as an intention, it also sends the balance it most recently observed for the sender and destination accounts, as well as the intention offset it most recenlty read.  If its intention fails, it waits for more consequences to be observed before trying again.

The reason for this extra information is that the AVM contract must keep a constant-sized memory space, even though the entire set of accounts is unbounded.  This extra data allows the AVM contract to only keep a fixed-sized cache of accounts and accept any intentions which fall within the age of the cache.  This means that the contract is trusting the client to be correct.

This solution solves the problem and allows to initial deployment of the contract to determine how large a cache to use, allowing the user control over the likelihood of retrying versus general-case performance as a larger cache will be slightly slower to handle all transactions but allows the clients to be further out of sync with the server and still commit valid intentions.

Note that the cache also has a degenerate case where it will accept intentions from arbitrarily out of sync clients in the case where the intention only mentions accounts it has recently modified.


# Performance Discussion
Throughput of a non-programmable Laminar topic seems to range from 26 microseconds (average for 5 clients, 10,000 messages each, to a 1-node cluster) to 264 microseconds (average for 1 client, sending 10,000 messages, to a 7-node cluster) per message.  For a programmable topic which performs no action, these values shift to a range of 101 microseconds to 1054 microseconds per message.

This substantial overhead is due to the difference in what the nodes must do in these cases.  For a non-programmable topic, executing an intention only requires decoding it and allocating the new corresponding consequence.  For a programmable topic, this requires hand-off to an AVM thread, deserializing the object graph, invoking the code, serializing the object graph, and returning.  Given that this example isn't performing any serious logic in the contract, this additional cost is just capturing the overhead of the additional path length and serialization/deserialization.

This performance degradation could be offset by modifying the AVM to process multiple intentions concurrently.  While the AVM normally supports this when running in a blockchain environment, further modifications would be required to make this applicable to Laminar.

Additionally, the overall performance will be reduced when the real persistence layer is introduced.


# Consideration of Embeddable Virtual Machines
Compared to other virtual machines used in the Blockchain space, AVM was the most applicable example:

* compared to EVM:  The Ethereum Virtual Machine is specifically designed for use in a blockchain so most of the machine specification doesn't apply outside of that environment.  Further, it assumes that all state is captured in an underlying key-value store, whereas Laminar doesn't want to permit arbitrary read/write operations on an unbounded store.  While it would be possible to redefine its use of its memory space to permit long-lived data, this would be a non-trivial change and would invalidate assumptions made by tools associated with it.
* compared to WASM:  Web Assembly is more general-purpose than EVM, so it would be possible, but some modifications or special interpretations would still be needed in order to allow for its memory space to be considered long-lived.

In both of these cases, the main benefit of the AVM is its managed object heap.  While manual management of WASM's flat, linear heap would likely be possible, this gives the virtual machine fewer opportunities to further optimize IO.

Embedding other virtual machines from other environments (Lua, for example), was not explored as the AVM had everything which was required and benefits from Java's ability to be used for both high-level and low-level operations.  With the right high-level abstractions over common idioms (serializtaion/deserialization, for example), such options may become feasible.


# Conclusion
Event stores represent a great opportunity to improve the scalability and versatility of modern data processing systems.  However, they struggle with light-weight solutions to the problems they introduce around data consistency, as reading and writing operations are arbitrarily out of sync.

We believe that concise fragments of programmable logic embedded within them may provide a simple solution to this problem and have demonstrated that this approach can be used to solve real data consistency problems encountered by many such applications, as in the parameter validation example.  The cost of doing so is non-trivial but we believe that this is still a far lower cost, in many use-cases, than the alternatives of stream processing pipelines and additional validation agents.