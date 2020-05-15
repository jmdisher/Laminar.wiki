_(Some background on a key concept behind Laminar)_

# What is an "Event Store"?

Event stores have been a topic of interest in the micro-service space for several years, now.  They are essentially the front-end of a database (the _write-ahead log_) made into a **source of truth**.

An example of a popular event store (although it is often just used as a message broker) is [Apache Kafka](https://kafka.apache.org/).

**Advantages** of an event store, compared to a traditional SQL or NoSQL store as source of truth:

* Very high write performance
* No schema definition or schema upgrade required
* No requirement that new data from a different application properly fit within existing data model
* New interpretations of old data can be built without impact on existing applications
* Reliable
* Highly scalable

**Disadvantages**:

* Potentially unbounded storage space requirements (can be mitigated through compaction)
* Lack of intrinsic schema requires consistent diligence in message design
* Complexity of parameter validation and constraint verification
* Data cannot be read, directly - projections must be constructed from the stream history

Before we break these down, here are some **term definitions**:

* **throughput**:  How many write operations can be satisfied per unit time
* **producer**:  The piece of client software which writes into the event store
* **consumer**:  The piece of client software which reads from the event store
* **projection**:  A view of the data in the store constructed by a consumer

## Pro:  Very high write performance

Since there is no complex validation in the critical path and data is always written in a straight line (as a write-ahead-log), this allows for **very high performance**.

## Pro:  No schema definition or schema upgrade required

Since the data is just a list of mutative elements, which are largely uninterpreted, the event store has no notion of what relationships exist or must exist between data elements.

At most, event stores may expose events as describing key-value relationships, but often value-only events are used.

## Pro:  No requirement that new data from a different application properly fit within existing data model

Since there is no schema or data model in the event store, itself, events are mostly considered just opaque pieces of data.  Event stores often present a multi-level key-value abstraction in their message dialect but don't make any assumptions about what the values mean or what relationships exist between keys.

This means that new use-cases providing new kinds of data don't need to fit within an existing data constraint relationship.

## Pro:  New interpretations of old data can be built without impact on existing applications

Since the data in the store is essentially meaningless without per-application consumers interpreting it, new applications can always be created which put a new spin on the existing events.

This is common in cases where the events are meant to represent user actions on a website, for example.  The initial use-case may just be to understand entry/exit points of the site but the same data could later be interpreted to discover popular pages or common paths through the site.

## Pro:  Reliable

Since data is essentially just being written in a straight line, with no special relationships to maintain, it can be trivially replicated to other standby servers to ensure high uptime of the cluster.

## Pro:  Highly scalable

Since there are no special constraints to enforce and each path is strictly write-only (producer side) or read-only (consumer side), data throughput is limited mostly just by the network and the storage device of the servers.

This pushes the theoretical throughput of such a system above what can be accomplished with any other model.  Practical deployments can often reach this theoretical limit.

## Con:  Potentially unbounded storage space requirements

Since the data is being largely treated as opaque, the store doesn't know when data has been orphaned as no longer readable, thus being reclaimable.  This means that each event stored takes up new space, never reclaiming any existing space.  Even though a sequence of events may only have a constant-sized projection, for the application, the store must consume linear-sized space to persist it.

In practice, this is often mitigated by using a few strategies.  Some popular ones are compaction and expiration:

* **Compaction**:  Reclaim events to key X if a later event also writes to key X.  This is simple and works but does restrict what future interpretations of the data can be done since it is now making an assumption that all projections only want the _latest_ data.
* **Expiration**:  If the data is considered ephemeral (like user tracking, for example), it may only be held for a certain amount of real-world time and then purged.  This is highly effective but does require that all participants understand this constraint.

While these compromise the purity of the system, they do improve practical usability.  Additionally, they are all done outside of the critical path so they have minimal impact on throughput.

## Con:  Lack of intrinsic schema requires consistent diligence in message design

Given that data schemas make complex systems verifiable and understandable, removing them is not good for the actual applications which want to use the data.  Since the event store doesn't impose this requirement, application developers must do so manually.

This means that some degree of **data modelling** must be done for event stores, much as with a traditional database.

## Con:  Complexity of parameter validation and constraint verification

Since the producer and consumer activities are allowed to be arbitrarily out of sync and there is no data constraint imposed by the event store, itself, determining whether an event is valid is a very difficult problem.

There are a few approaches which have been used or could be used but they add substantial complexity to the entire system:

* **Solve the problem on the consumer**:  This avoids solving the problem in the write path and applies all of this validation in the consumer when observing the events.  This is relatively simple and imposes no write cost/complexity but means that **all** consumers need to duplicate this validation logic since invalid events are now in the system.
* **Use a different database to validate writes**:  This changes the source of truth back into a traditional database and only writes valid events to the store.  This is a bad solution since it changes the source of truth and introduces the invalid assumption that interactions with both systems can be done atomically.
* **Use multiple event stores** (input versus output):  This works but creates a new bottleneck in the system.  Additionally, it adds additional components to the system (now needing 2 stores instead of 1) and builds a strong assumption of behaviour between them.  That said, this does seem to be the most common approach and should work reliably.

## Con:  Data cannot be read, directly

Event stores have specific reading and writing operations, with no ability to use them together in a synchronous way (the disconnect between these is where the system gets its performance, after all).

This means that there is no real concept of a _transaction_ or the ability to read the _current value_ of a key from the system.

The only way to read the system is to read the entire history, meaning that it must be replayed into a data projection which can allow views into a coherent snapshot of current state.