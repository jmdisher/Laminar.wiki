Draft version 10.

Draft is considered complete and any further changes are likely to be made to adapt it for submission requirements.


***

# Title

Combining event stores and programmable blockchains to create high-performance, state-validated distributed systems

# Abstract

Laminar is an event store which allows input validation and state-holding programs to be embedded directly into its data processing pipeline.  This allows inline solutions to input validation problems such as balance transfers (where a balance cannot be negative) and enables features such as atomic counters and resource reservation, which are normally not directly solvable within event stores due to the asynchronous nature of read and write data paths.  At its lowest level, Laminar maintains a very simple and high-performance data store as a linear log and operates as a high-availability cluster via an implementation of Raft consensus.  Embedded programmatic functionality is supported via the Aion Virtual Machine (AVM), ensuring determinism and resource limiting.


# 1 Introduction

Event stores have been growing in popularity as a source of truth for many large-scale micro-service ecosystems for the past several years.  This is primarily due to their scalability and versatility.  These advantages primarily originate from a lack of formal schema and fundamentally from the decoupling of reading and writing operations.  The downside of these 2 considerations is that data relationship integrity and logical constraints, which have allowed application invariants and business logic rules to be enforced at the data storage level, must now be implemented by the applications.  Further, these problems must now be solved in this asynchronous environment where a writer hasn't read the most up-to-date state of the system, making this problem exceptionally difficult.

In order to create a more concrete understanding of the implications of solving these problems at an application level, we introduce some examples:

**Example 1**:  Assigning an incrementing counter to a new data element.  While a somewhat contrived example, it succinctly demonstrates the difficulty with the asynchronous nature of event stores.  A common idiom within traditional SQL stores is an autoincrementing counter.  Emulating this within an event store is exceptionally difficult since the agent writing a new event data element may not have yet observed all writes which have been made to the store.  There is no single point in the system which has a consistent view of the entire data store state.

**Example 2**:  Transfering a balance between 2 accounts subject to the constraint that no account balance can ever be negative.  This example is a simple, yet real-world challenge when using event stores as a source of truth.  Again, we see the problem associated with the asynchronous view of the system.  Here, no agent writing the action can prove that it is valid since another agent may have issued a similar action which hasn't yet been observed.

In this paper, we will describe event stores and programmable blockchains as they both demonstrate the ideas behind Laminar.  We will also discuss some common approaches used to address the problems highlighted by the examples in event stores, today.  We will then introduce Laminar, the novelty of its approach, and how it can be used to more directly address the difficulties raised in the examples.  Details of the Laminar design will be discussed as well as the approach and performance implications of the mechanism it uses.  Finally, details of Laminar's interpretation of Raft consensus, some capabilities of Raft and AVM which are not used, as well as future possibilities will be discussed.


# 2 Event stores

Event stores have become popular as message brokers but also "source of truth" data storage, in recent years.  These interests are due to the scalability and versatility of these systems.

In the simplest interpretation, an event store is effectively the same as the write-ahead-log used to simplify durability requirements in most modern databases and data storage systems.  The traditional SQL or NoSQL schema of such a database can be considered a "projection" (that is, an interpretation) of all of the mutative operations ever written to this write-ahead-log.  In a traditional database, these projections are considered the source of truth, hence the log can be ephemeral.

Figure 1 shows that the write-ahead-log has both an appending point and a pruning point, as the log is not long-lived.

![Traditional DB with write-ahead-log](https://raw.githubusercontent.com/wiki/jmdisher/Laminar/white-paper-images/DB_with_WAL.jpg "Traditional DB with write-ahead-log")

*Figure 1: Tranditional database with write-ahead-log*

In an event store, there is no explicit projection nor schema, meaning that the write-ahead-log is the source of truth, and must be long-lived.  Individual applications or business processes define their own projections and build them from the event store's log by consuming this stream of historical data.

Figure 2 demonstrates this capability.  The client writes into the event store as in-order operations while an SQL store and a search cache listen for writes to this log, independently populating their respective interpretations of this common data.

![Event store with 2 projections](https://raw.githubusercontent.com/wiki/jmdisher/Laminar/white-paper-images/event_store_with_2_projections.jpg "Event store with 2 projections")

*Figure 2: Event store with 2 projections*

Scalability is primarily due to the simplicity of the abstraction provided:  A linear log of messages.  The lack of needing to impose any constraints or ensure any complex relationships are maintained means that such a system is theoretically only limited by how quickly the hardware can write bytes in a straight line, which is the best-case scenario for any data storage system or medium.  This scalability is further enhanced by not providing any kind of interpretation of the data for reading.  The messages can only be written in-order and read in-order.

This is similarly where the versatility benefit arises:  The message stream must be read into a different kind of system in order to interpret it.  However, since the source of truth is the message stream, itself, there is no reason for all use-cases to use the same projection.  Therefore, different projections can be created for each purpose.  This allows high read performance for each specific use-case without impacting the performance of any other projection or the event store, itself.  A consequence of this is that adding or removing projections and applications as needs change doesn't run the risk of impacting unrelated processes or existing projections.


# 3 Programmable blockchains

When you strip away the cryptographic signatures, the transaction batching model (blocks), and the consensus model (often Nakamoto consensus [1]), the data structure of a blockchain is similar to that of an event store.  The chain is the source of truth and is purely a list of mutative operations.  In order to determine things like the balance of an account, a projection of the blockchain must be constructed by applying each transaction to a database designed to present that kind of information.  A clear example of this is BitCoin [1] which uses the chain to ultimately track the movement of banknotes between users while knowing the balance of an account requires a projection to track the banknotes they currently possess.

Figure 3 shows a heavily simplified diagram of the relationship between the BitCoin blockchain and the account balances projected by reading it.

![BitCoin projection](https://raw.githubusercontent.com/wiki/jmdisher/Laminar/white-paper-images/bitcoin.jpg "BitCoin projection")

*Figure 3: BitCoin projection*

Programmable blockchains (such as Ethereum [2] or Aion [3]) expand upon this by allowing a program (called a "smart contract" [4]) to be deployed as an account.  When a transaction transfers money or data to that account, the program is invoked to take further action.  This can involve reverting the transaction, changing program state, sending money or data to another account, or generating events which can be read by off-chain software observing the chain for use in its own high-level projections of the actions taken by the on-chain program.

Figure 4 shows the additional output of events, as well as the normal account balance projection, which can be produced by executing transactions on a programmable blockchain.  Off-chain software can listen to these events to derive their own projections of actions taken by such an on-chain program.

![Programmable blockchain projection](https://raw.githubusercontent.com/wiki/jmdisher/Laminar/white-paper-images/aion_program.jpg "Programmable blockchain projection")

*Figure 4: Programmable blockchain projection*

Due to the environment of public blockchains (that is, they can be used by anyone), the virtual machines running these programs can't assume that the user is well-behaved and they need to be protected against not just bugs, but also malicious transactions or denial of service attacks.  This means that they have strong requirements around determinism and deterministic execution limiting.  Not only does each node in the network need to agree on what a program did, but also on precisely what execution cost it incurred and whether this cost was over its limit.

Generally, the state of these programs is represented as entries in a key-value store.  There is no theoretical limit to its size so long as it doesn't grow too quickly in a single transaction.  In the specific case of the AVM, it exposes this traditional key-value store but also uses a size-limited object graph of the application's active state [5].  This is how it maps a graph of Java objects into a compact piece of data, as opposed to requiring many small read and write operations for each invocation.


# 4 Difficulty in parameter validation in event stores

The advantages of an event store's simplicity come with a downside, as well.  Since the event store has no schema, it can't impose any rules or validation, internally.  This means that the application must do this, itself.  However, since the point in the stream being written is always further ahead than where it is being read (arbitrarily far ahead, in fact), the application performing the write doesn't have enough information to know if the write will be valid when committed after any other in-flight messages.  There is no point in the system which both has the ability to make a decision and all the information required to make said decision.

This is exactly the situation described in example 2, above.  Figure 5 illustrates the problem:  Both clients try to send the remaining balance of account A to different accounts before either of them can observe the first transfer complete.  Only once their listen cursors advance and they can read the results of these operations do they realize the violation of such a "no negative balance" constraint.

![Double-spend appearing in event store stream](https://raw.githubusercontent.com/wiki/jmdisher/Laminar/white-paper-images/double-spend_event_store.jpg "Double-spend appearing in event store stream")

*Figure 5: Double-spend appearing in event store stream*

In this section, we will introduce some approaches which have been used or considered as solutions to this problem.


## 4.1 Add validation logic in all listeners

A simple answer to this problem would be to apply this parameter validation in all the listeners.  In the case of example 2, this would mean that both clients, and all other projections, would need to know that the `A->C(1)` transfer is invalid and should not be applied.

This approach would work and requires no change to the core system, nor any further impedance to the critical write path.  It does, however, add additional complexity to all listeners, potentially even those unrelated to the check being applied.  For example, if a new projection were created to collect analytics around the size of transfers, it would also need to build an account balance projection in order to apply this check.  This is further complicated by the data being long-lived.  Since the invalid message is now part of the source of truth, all future projections or applications which may read the stream need to add a similar check.

So, while simple, it has notable draw-backs.


## 4.2 Client use a validation database

Another possibility is to use a small database which stores only the information required to perform the validation and all the clients access that first.  While this sounds like it would solve the problem it introduces 2 big issues:

1. This creates a bottleneck at the point of input which the event store was intended to eliminate (albeit potentially a lighter-weight one).
1. This splits the activity into 2 operations against different systems, thus meaning they are not atomic.  It is possible to write the entire message into the database and have a different process listen for those updates and synthesize messages to an event store from those, but this does get back to the problem of creating a new bottleneck.  This approach is a better fit when using the event store as a message bus, as opposed to a source of truth.


## 4.3 Chaining event stores

A solution which seems to be gaining traction is to chain event stores together.  In this case, there is a pre-validation (input) event store and a post-validation (output) event store, with a validation agent between them.

This is actually a special-case of a broader event store concept called "stream processing" where the event store provides assistance in building software to process a stream for various kinds of analysis and projection building, potentially including writing to another stream (an example is Kafka streams [6])

Figure 6 shows what this would look like.  The stream processor performs this validation on the incoming streams but only the output stream is read by applications.

![Filtering the double-spend with event processing](https://raw.githubusercontent.com/wiki/jmdisher/Laminar/white-paper-images/stream_processing.jpg "Filtering the double-spend with event processing")

*Figure 6: Filtering the double-spend with event processing*

This solution does work reliably but has some draw-backs:

* The validated stream is now "special" in that only this agent can be allowed to write to it
* Depending on the complexity and cost of the validating agent, this may be reintroducing the original bottleneck
* Clients can't directly know whether their message was successful until they observe the validated stream to see if it has a copy there (since the input message always commits)
* This still requires the addition of more infrastructure to run this agent and potentially persist its projection
* If the state of the validating agent is ever lost, it will need to restart from scratch but not produce any events into the validated stream (as they would be duplicates), thus requiring modal behaviour

While these problems are solvable, it is still not a perfect solution.


# 5 Laminar programmable event store

We introduce Laminar as a self-contained solution to this problem.  It has the same simple data model of an event store while using the program embedding approach of a programmable blockchain to implement these checks, inline.

![Laminar programmable validator design](https://raw.githubusercontent.com/wiki/jmdisher/Laminar/white-paper-images/laminar_design.jpg "Laminar programmable validator design")

*Figure 7: Laminar programmable validator design*

Laminar is a distributed state machine, in order to maintain high-availbility.  It uses Raft consensus [7] to achieve this, where the messages passing through the event stream are first-class elements of maintaining consensus.  Raft is an algorithm which allows multiple servers in a distributed system to maintain a consistent state across all of them.  Laminar's interpretation of Raft is explained in greater detail in section (7).

The message dialect is restricted to only key-value PUT and DELETE messages, all organized by topic.  A topic is the logical container of a sequence of events.  Topics are explicitly created or destroyed by clients.  When creating a topic, an AVM program can be deployed to make the topic programmable.  Programmable topics are invoked when a message is marked that it can be committed, while non-programmable ones simply commit the messages.

Clients connecting to the cluster each have a specific usage:  Mutative clients send messages into the stream while read-only listeners listen to topics for committed messages.

![Message flow through Laminar cluster](https://raw.githubusercontent.com/wiki/jmdisher/Laminar/white-paper-images/laminar_cluster.jpg "Message flow through Laminar cluster")

*Figure 8: Message flow through Laminar cluster*

Nodes making up the server side of the cluster communicate with each other bidirectionally, with new data only flowing from the mutative clients, to the leader, to the followers, as Raft defines.  The reverse path is only used for acknowledgements or starting a new election to change the leader.

The reference implementation is freely available under MIT License [8].


## 5.1 Message dialect and topics

Clients send mutative messages to the leader.  These mutative operations are limited to:

* `CONFIG_UPDATE`
* `TOPIC_CREATE`
* `TOPIC_DESTROY`
* `KEY_PUT`
* `KEY_DELETE`

The client is able to find out if the message it sent was committed as being valid or invalid (an example of an invalid message is a KEY_PUT sent to a topic which doesn't exist).  There is also an error return state but that is only used in the case of programmable topics.

TOPIC_CREATE is of special importance as an AVM program and its deployment arguments can be sent as parameters to this message.  If the program is valid and its deployment routine ran successfully, then the topic is created as programmable.  If no such arguments are sent, the topic is created as non-programmable.

At a high-level, the topic can be considered the logical unit of order and concurrency, within the system.  That said, the current implementation maintains a global order, across all topics.

Given that topics are explicitly created and destroyed by clients, it is possible that a new topic will be created with an old name.  When this happens, the new TOPIC_CREATE is treated as the first consequence after the previous TOPIC_DESTROY within that same topic.  This means that the per-topic message ID assignments are not reset when a topic is destroyed.  This is done so that listeners don't need to have some other way of addressing which instance of the same named topic they wish to read, but instead see both of them as sequential lifetimes.


## 5.2 Intentions and consequences

In order to keep terms clear, Laminar breaks messages into 2 types.  When a message first arrives from a client, it is put into global order and given an offset as an **intention**.  After it has been executed, it is committed with a per-topic offset as a **consequence**.  Intentions are the only messages which are passed between nodes in the cluster.  Consequences are what read-only listeners receive.

Most messages have a direct mapping from intention to consequence:

* `TOPIC_CREATE`
* `TOPIC_DESTROY`
* `KEY_PUT`
* `KEY_DELETE`

Only `CONFIG_UPDATE` does not map to a consequence as it is more of a meta-message, dealing with the cluster and not its data.

Non-programmable topics always map any valid intention of this common set directly into the corresponding consequence (as shown in figure 9).  Programmable topics, however, can produce any number of consequences, when invoked to execute an intention (including zero).  The only consequence types which can be created by a programmable topic are KEY_PUT and KEY_DELETE.

![Non-programmable intention mappings](https://raw.githubusercontent.com/wiki/jmdisher/Laminar/white-paper-images/default_mappings.jpg "Non-programmable intention mappings")

*Figure 9: Non-programmable intention mappings*

Once a consequence has been committed to a topic, it can be read by a listener.  A listener will never receive a consequence which does not originate within an intention which committed as valid.
Intentions are always committed in the order they were received by the leader.  This means that the corresponding consequences are also committed in that order.


## 5.3 Mutative clients

Mutative clients are the origin of all intentions.  They can only connect to a leader and will be sent a redirect to the active leader if they attempt to connect to a follower or if the leader changes while they are connected.

The client cannot perform any read operations but is told the current cluster configuration, upon connection, and whenever it changes.  The client uses this to calibrate itself for reconnecting to the cluster in the case of disconnect.

The client can send messages and wait for the message to be received by the leader or committed on the cluster.  In the case of a commit, the client will also be told if the intention committed as valid, invalid, or error.

If the client is disconnected, it will attempt a reconnect to the cluster until it finds the leader.  It will then ask for the commit state of any messages it didn't see commit when previously connected.  To facilitate this, each message the client sends is given a per-client nonce so that it can be checked against the new leader's state, as to not re-send the same message.  Note that the server will consult its intention log for this information so there is no special client-tracking on the cluster and any client can reconnect after any amount of downtime.  This also means that messages are only received by the cluster once, no matter if there is a network interruption or a new leader, as the nonce check will avoid re-sending already-received messages.

Figure 10 demonstrates this reconnect logic.  In this case, the message with client nonce 3 did commit at offset 9 but the message with nonce 4 did not.  As a result, this client will re-send the message with nonce 4.

![Mutative client reconnect](https://raw.githubusercontent.com/wiki/jmdisher/Laminar/white-paper-images/reconnect_logic.jpg "Mutative client reconnect")

*Figure 10: Mutative client reconnect*


## 5.4 Read-only listeners

Listeners are the read-only analog to the mutative clients.  They can connect to any node in the cluster (not just the leader) and wait to be notified of new consequences being committed to a specific topic.

They can start listening to the topic at any topic offset and will reconnect to another node if they lose their connection.

The only information they receive are the consequences they have requested and cluster configuration changes, as this calibrates their reconnect logic.

While a listener connected to the leader will see a consequence commit before one listening to a follower node, the data will be the same and listening to a follower alleviates network load on the leader.


## 5.5 Embedded Aion Virtual Machine

The Aion Virtual Machine (AVM) [9] is normally used for executing programs on the Aion blockchain.  It allows standard Java programs to run on the blockchain by creating a deterministic and execution-bounded environment with a restricted class library.

In Laminar, it is used to execute AVM programs in response to intentions being sent to topics which were created with one of these programs.

A key goal of Laminar was to introduce the AVM with minimal changes.  As a result, the only change made was to change its Java version from JDK10 to JDK8, as that is the version Laminar uses.  This mostly just involved removing some class library routines.  Beyond this, nothing was changed to embed it in Laminar.

The embedding interface exposed by AVM is where the adaptation was applied in order to map their concepts to each other.  This means that the AVM API exposed to AVM programs was not changed, but has been re-interpreted.

Specifically, this means that `Blockchain.getData()` returns the key of the `KEY_PUT` or `KEY_DELETE` message being executed, `Blockchain.getStorage()` was changed to return the value provided in `KEY_PUT` operations (`null` on `KEY_DELETE`), and `Blockchain.putStorage()` now generates consequences (`KEY_DELETE` on a `null` value, otherwise `KEY_PUT`).  A key restriction imposed is that cross-topic or re-entrant calls have been completely disabled.  A program failing with an exception or calling revert will result in an intention committing with an error state while successful executions result in a valid state.

A `TOPIC_CREATE` message containing an AVM program will invoke the static initializer routine of the program, along with any additional initialization data sent.  If this invocation is successful, the `TOPIC_CREATE` consequence, followed by any other consequences generated by the initialization routine, will be committed to the topic's consequence stream.  If there is an error in the invocation, the `TOPIC_CREATE` will commit as error, resulting in no consequences being generated.  `TOPIC_DELETE` intentions do not invoke the AVM program.

Neither `KEY_PUT` nor `KEY_DELETE` intentions sent to a programmable topic implicitly create any consequences.  The consequences generated in response to these intentions are entirely decided by the program.  That said, the program could choose to explicitly generate the corresponding consequences (as shown in 6.1, below).

![Flow chart of intention to consequence](https://raw.githubusercontent.com/wiki/jmdisher/Laminar/white-paper-images/intention_lifecycle.jpg "Flow chart of intention to consequence")

*Figure 11: Flow chart of intention to consequence*

The invocation can also fail due to generating too many consequences, running for too long, or using too much memory.  All program state is maintained in the program's object graph.  That is, the set of classes defined by the contract, objects reachable from these classes, and any variables within these classes or objects.  As this counts as used memory, a contract will fail if it tries to keep too large an object graph alive and reachable.

Since the AVM has not been modified to implement the default intention to consequence mapping behaviour for non-programmable topics, only intentions to programmable topics are sent to the AVM, and only 1 at a time (hence, its thread count has been set to 1).


## 5.6 Basic operation performance

To get a basic sense of system write throughput, this graph was collected on version `95997eeef891490da4d754d9772af4278b802b5d` of Laminar, using the `PerfWriteDefault` benchmark.

Environment details:

* OpenJDK 1.8.0_252
* Ubuntu 19.10
* Linux x86-64 5.3.0-61
* 8 logical thread system:  i5-8300H CPU @ 2.30GHz
* 12 GiB RAM
* Default JVM and heap settings
* Storage on tmpfs
* All nodes run on the same machine, connected via loopback TCP device

This test was running 10,000 small PUT operations on each client, waiting until all were sent before waiting for any to commit.  The PUT operations were sent to a non-programmable (default) topic.

![Default PUT performance](https://raw.githubusercontent.com/wiki/jmdisher/Laminar/white-paper-images/perf_default.jpg "Default PUT performance")

*Figure 12: Default PUT performance*

The results are not surprising:

* More clients reduce the total per-message time as this adds more messages to the test and allows more to be considered independently
* More nodes in the cluster increase the total per-message time and more replications are required for every message
* Difference between 1 and 3 clients or nodes was greater than the difference between 3 and 5


# 6 Laminar solutions and performance

In order to illustrate the utility of Laminar's approach, and try to isolate its performance implications, we will use some examples to illustrate specific patterns.


## 6.1 Emulating default behaviour

The simplest AVM program which still results in all paths being hit is one which maps both input intentions directly to their consequence counterparts.  This isolates the pure cost of the added path length for the AVM invocation and some of its overhead without changing behaviour of the system.

Environment and version used to collect this data are the same as in (5.6).

This test (`PerfWriteEmulated`) is similar to (5.6), running 10,000 small PUT operations on each client, waiting until all were sent before waiting for any to commit.  The PUT operations were sent to a programmable topic deployed with the `EmulateNormal` validation program.

![Programmable PUT performance](https://raw.githubusercontent.com/wiki/jmdisher/Laminar/white-paper-images/perf_programmable.jpg "Programmable PUT performance")

*Figure 13: Programmable PUT performance*

This data has a very similar shape to the one seen in (5.6) but the per-message time is roughly 3 times what it was for the programmable case.

![Programmable versus default PUT comparison](https://raw.githubusercontent.com/wiki/jmdisher/Laminar/white-paper-images/perf_comparison.jpg "Programmable versus default PUT comparison")

*Figure 14: Programmable versus default PUT comparison*

This additional time can be accounted for by the added path length in calling in and out of the AVM for each invocation.  In a real-world deployment, this cost is likely to be further hidden by network latency, etc, so it might be within the realm of acceptability, given the benefit.  Additionally, there are no optimizations in this path so even a simple batching of the AVM invocations would likely show a substantial benefit.  This is discussed in greater detail in (8.2).


## 6.2 Parameter validation

Example 2, from the introduction, is important as it represents a real-world validation problem:  Balance transfers between accounts such that no balance ever goes negative.

This is a non-trivial example, as well, as it requires that the application be designed around this approach.  Normally, this would be accomplished with stream processing and an external database so this can be considered as a key example of Laminar's alternative approach.

The AVM program will use a fixed-sized cache of account balances from the most recent set of accounts it has observed.  Messages to the topic will include information about the client's own projection of the topic along with the transaction it wants to perform.  The program can check its cache and this extra information provided by the application.  If it has both accounts in its cache, it can directly check that to determine the validity of the transfer.  If not, it can check the additional data provided and accept it if it knows it is recent enough that it would have cached any more recent changes to those accounts.

This allows it to validate the transfer requests, inline, with constant memory cost.

This performance break-down uses a similar mechanism to (5.6) and (6.1) but uses the `AccountBalanceValidation` program deployed in the topic.  Details of the performance run can be found in `PerfBalanceValidation` but the short explanation is that the test is configured so that all messages will be a success so this just tests the overhead of doing actual work inside the validation program.

![Balance Validator success performance](https://raw.githubusercontent.com/wiki/jmdisher/Laminar/white-paper-images/perf_validator.jpg "Balance Validator success performance")

*Figure 15: Balance Validator success performance*

These numbers are very close to (6.1) despite doing substantially more work.  This supports the explanation that the cost of programmable topics is primarily due to the added path length to call into the AVM, as opposed to the actual execution of the program.

For completeness, some data was collected around the effectiveness of the `AccountBalanceValidation` cache, based on how many concurrent clients are writing to the topic.  This data was collected by modifying the `CLIENT_COUNT` and `CACHE_SIZE` constants in `TestAccountBalanceValidationCluster`.

![Account validation failure rates](https://raw.githubusercontent.com/wiki/jmdisher/Laminar/white-paper-images/validator_failure_rates.jpg "Account validation failure rates")

*Figure 16: Account validation failure rates*

The graph in figure 16 shows the best/worst/average number of failed attempts which 1 of the 7 clients experienced while it tried to perform 12 transfers.  This demonstrates that there is a high transfer retry rate when more clients than the cache can handle are aggressively trying to make transfers.  It implies that such an algorithm should be tuned to use a cache closely aligned with its expectation of concurrent access.

This approach, while similar to using an external projection database in stream processing (4.3), differs in 2 key ways:

1. The program's state data is required to remain small due to AVM object graph limitations, and is kept in memory when the topic is actively used.  This means that, even though all messages to the topic go through it, this bottleneck is far less of a concern than relying on an external database, incurring network and IO overhead on each action.
1. In stream processing, the client submitting the original message cannot know if the message was successfully validated until it reads the validated stream, as all messages to the input stream are committed without issue.  In Laminar's approach, this validation is performed as part of the commit action, meaning that the client will be told, as part of the commit confirmation, whether the message was considered valid or error.  This highlights the key design difference at play:  Stream processing is built on *top* of an event stream while programmable topics are *native* to Laminar's design.


# 7 Raft interpretations

Laminar uses Raft consensus to manage its distributed system state and ensure consistency across the cluster, making sure that no committed intention is ever reverted.

However, there are some details of Laminar's interpretation of Raft which were either glossed over in the original paper or seemed like reasonable generalizations of existing ideas.  These will be outlined here.


## 7.1 Cluster membership

The Raft paper defines how cluster membership changes are safely managed via joint consensus.  Laminar leverages this idea to avoid start-up configuration files, entirely.

A fresh Laminar server starts as a stand-alone node, leading its own cluster.  From here, another leader can contact it, thus putting it into a follower state in that cluster or a client can send it a new cluster configuration, in which case it becomes the leader of that cluster.  From there, the system works as a standard Raft cluster.

This is worth pointing out as it is how bootstrapping the configuration of a cluster via manual config file management is avoided by generalizing start-up into the common case of joint consensus.


## 7.2 Election challengers

The Raft paper doesn't explicitly state what a follower node should do when it receives a request for votes in the next term, but doesn't want to vote for this candidate.  It does imply, when discussing how to handle removed nodes, that the receiving node becomes a candidate and starts an election, as well.

Laminar takes this approach to the next step.  If a follower receives a request for votes from an inferior candidate (that is, the receiver believes it would be a better leader), then it becomes a candidate in the term *after* the request.  This means that a new election rarely elects a sub-optimal node as leader, avoiding the need to resend as many intentions.

Figure 17 illustrates this behaviour, showing what happens when the leader of term 2 goes offline after receiving 8 intentions.  The node at offset 5 decides to declare itself a candidate for term 3.  Rejecting this candidate since it is further behind, the node at offset 6 declares itself a candidate in term 4.  The node at offset 5 sees an election starting in a later term and joins that term as a follower, thus electing the candidate at offset 6 as the leader for term 4.

![Election challenger](https://raw.githubusercontent.com/wiki/jmdisher/Laminar/white-paper-images/election_challenger.jpg "Election challenger")

*Figure 17: Election challenger*

Note that the original reason for this was to make specific tests behave in more predictable ways, not directly to improve the leader.


# 8 Future considerations

The key goal of the Laminar project was only to demonstrate its core elements:  Event store, high-availability distributed system, and programmable topics.

As a result, many useful features and potential optimization opportunities have been skipped as being out of scope.  In this section, we point out some of this low-hanging fruit, as well as more exotic features, for possible future development or consideration.


## 8.1 Log compaction

The data stored within an event store is the list of mutative operations issued against it, during its lifetime, not a specific projection of these operations.  This means that its data requirements grow with each intention submitted.  As a consequence, over time, disk requirements and the time to synchronize a new node to the cluster will grow unbounded.

There are some common ways to address this problem, collectively referred to as log compaction.  These may be as heavy-weight as a periodic snapshot of the system's observable data (figure 18 left) or as subtle as incremental log segment compaction (figure 18 right).  In any case, the approach is the same:  Remove operations which have been shadowed by later operations.

![Snapshot versus compaction](https://raw.githubusercontent.com/wiki/jmdisher/Laminar/white-paper-images/snapshot_versus_compaction.jpg "Snapshot versus compaction")

*Figure 18: Snapshot versus compaction*

A general concern with log compaction is that it does slightly limit the interpretation options of the data.  For example, if there are 10 writes to the same key, a compactor will eliminate the first 9, since the 10th shadows their values.  This would invalidate a projection built on counting the number of times a value was changed.  Due to factors such as this, compaction is typically a highly configurable feature.

In Laminar, compaction is further complicated by the AVM object graph.  It is a partial projection of all intentions executed in a topic so any attempt to compact away those intentions could change the graph which would be built on a new node replaying only the compacted log.  In order for this to be safe, the object graph snapshot would need to be synchronized to new nodes in cases where prior intentions had been compacted.

When considering implementing such a feature in Laminar, the first point to realize is that there are 3 types of data which must be considered:

1. intention log
1. consequence logs
1. AVM object graph snapshots.

The easiest one of these is the consequence log.  It can be compacted by deleting shadowed values without any change to the rest of the system or any communication across the cluster.  It does, however, require configuration, potentially per-topic as to not restrict other kinds of interpretation of the data, if that is its intent (as described above).  Further, some consideration is required for the reality that different nodes will disagree on the compaction end-point.  All nodes will define the same key-value projection, but they may do it in a different number of steps.  Since Laminar can't know when this data loss is acceptable, it would need to be a configuration option (provided during topic creation).

AVM object graph snapshots are already fairly simple, since the AVM already produces them and Laminar stores them for restart.  The only special consideration required here is to ensure that intention compaction never ends after the last snapshot of an AVM program.  Additionally, a new message for the peer-to-peer communication would need to be added for synchronizing this state, since the compacted intention log would no longer be equivalent as it may delete shadowed intentions which made a meaningful state transition in the AVM program.

Figure 19 shows a simple example of this with a program whose object graph state is based on the number of times a key is written.  After compacting part of the log, the number of writes changes from 4 to 3.  This is why graph snapshots would need to be sent to new nodes.

![Compacted state impact on programs](https://raw.githubusercontent.com/wiki/jmdisher/Laminar/white-paper-images/compaction_state_impact.jpg "Compacted state impact on programs")

*Figure 19: Compacted state impact on programs*

The intention stream is the most difficult, only because it needs to take the other streams into consideration.  An intention cannot be deleted if the latest AVM graph snapshot for its topic predates it or if a topic generated from it has not been compacted.  These per-topic restrictions may still be ok as the compaction can proceed around these "pinned" intentions but it does still represent a restriction which must be honoured.

All of these are solvable problems, so long as the per-topic splitting exists as it does (where an intention can only change one topic, never more than one).  The only part of this which represents a new design concept is that AVM graph snapshots would need to be added to synchronization in cases where compaction may have impacted them.


## 8.2 Concurrent execution

AVM is normally capable of executing transactions concurrently.  It does this using "speculative concurrent execution", where data hazards are detected as it runs and any transactions which could observe them are re-run at the end of the concurrent batch.  Further, in order to increase the size of these concurrent batches, thus improving concurrency opportunities, the AVM has inline handling of non-programmable transactions.

Laminar currently executes each intention sequentially, so this capability of AVM cannot be used and its thread count is set to 1.  Enabling this would be possible, however, since the decision to execute an intention is not typically just for 1 at a time, but for all intentions prior to a certain intention offset.  This wasn't done as it would require modifying the AVM to implement Laminar's non-programmable topic intention execution logic.

Figure 20 shows how the commit offset decisions are typically updated:  1 follower node acknowledging that it has received a few new intentions immediately pushes the commit offset from 5 to 7, never being set to 6, as the majority of the cluster has now received up to 7.

![Commit offset changes](https://raw.githubusercontent.com/wiki/jmdisher/Laminar/white-paper-images/commit_offset_decision.jpg "Commit offset changes")

*Figure 20: Commit offset changes*

Enabling concurrent execution would require modifying the AVM to handle the non-programmable intention execution case, internally.  This change would not be too complicated.  However, the improvement which would be realized in doing this is likely not large since the restrictions on AVM execution already keep these individual calls very fast and its object graph is currently always in-memory.  The main benefit would be in amortizing the cost of calling into the AVM across the entire list of intentions, as opposed to incurring it for each one.


## 8.3 Unbounded programmable storage

AVM currently limits the size of the object graphs of its programs as part of its execution limiting mechanism (originally used for denial-of-service protection on a public blockchain).  Additionally, it does include some experimental support for loading the object graph lazily, not requiring the entire graph to be read or written at once for each invocation.

This restriction could theoretically be lifted, in Laminar, and the lazy graph loading functionality could be completed in order to allow unbounded object graphs to be used by these programs.  This would enable the creation of actual databases or other complex data management systems, directly on the execution layer of the distributed system.  This would make Laminar into more of a generalized runtime environment, as opposed to strictly an event store.

While this is an interesting possibility, it would require substantial changes to the AVM, Laminar's data model, and would further complicate the log compaction rules from (8.1) so it is unlikely to be worth exploring unless Laminar's target domain were greatly expanded.


## 8.4 Cross-topic invocations

AVM normally supports 1 program calling another or even calling itself through a re-entrant transaction, but Laminar disabled these features.

Enabling this functionality would be possible and would allow for some useful features, such as cross-topic atomic intentions.  However, this would change the per-topic level of decision-making used by most of the existing system and would heavily restrict log compaction decisions (see 8.1) as the entire system would need to be viewed as globally in-order and fully coherent whereas these rules are currently only applied per-topic.  It would potentially preclude (8.3) as allowing this kind of re-entrant transaction behaviour dramatically complicates object graph storage management.


## 8.5 Batching data transfer

Messages going between servers in Laminar's peer-to-peer layer are currently sent in a very lock-step fashion in order to make cluster state easier to verify and keep memory usage provably low.  Allowing greater buffering and out-of-order data transmission and acknowledgement would dramatically improve the throughput of the cluster.

This change could be implemented without much difficulty and would likely yield substantial performance gains for busy clusters on high-latency networks.


## 8.6 Background execution in AVM

Intention execution is currently done on the main thread, meaning that AVM invocation is also done on the main thread, blocking it for execution completion.

It would be possible to manage all of this execution on a background thread (or change the AVM's thread hand-off mechanism to interact with Laminar's model natively), allowing the main thread to be more responsive for scheduling network and disk operations while expensive executions run.  This is unlikely to provide a substantial benefit unless also combined with (8.2).


# 9 Conclusion

We have demonstrated that it is possible to solve common problems within event store parameter validation by embedding validation programs directly into the execution pipeline.  Further, we have shown that this can also open up other opportunities to solving new problems within this domain via the extensibility provided by such programs.

Additionally, we have shown that doing this does not require additional hardware, infrastructure management overhead, or the introduction of new database bottlenecks.

The performance cost in doing so was also discussed and some ideas have been proposed to further limit this overhead and improve scalability of the system.


# 10 Acknowledgements

Valuable feedback and suggestions surrounding overall structure, content, and approach was provided by Shidokht Hejazi, Alexandra Roatis, and Nick Nadeau.


# References

[1] S. Nakamoto.  Bitcoin: A Peer-to-Peer Electronic Cash System.  https://bitcoin.org/bitcoin.pdf

[2] V. Buterin.  A Next-Generation Smart Contract and Decentralized Application Platform.  https://ethereum.org/en/whitepaper/, 2013

[3] M. Spoke et al.  Aion:  The third-generation blockchain network.  https://whitepaperdatabase.com/aion-aion-whitepaper/, 2017

[4] Smart Contracts.  https://ethereum.org/en/learn/#smart-contracts

[5] Hybrid Storage.  https://developer.theoan.com/docs/custom-kits/fundamentals/writing-contracts/hybrid-storage

[6] Apache Kafka Streams documentation.  https://kafka.apache.org/documentation/streams/

[7] O. Ongaro and J. Ousterhout.  In Search of an Understandable Consensus Algorithm (Extended Version).  https://raft.github.io/raft.pdf

[8] Laminar source code.  https://github.com/jmdisher/Laminar/

[9] Aion Virtual Machine source code.  https://github.com/aionnetwork/AVM