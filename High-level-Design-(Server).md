High-level design of the components of the Laminar server:

# Diagram
                               |-------------|
                               |  NodeState  |
                               |-------------|
                                      |
           -------------------------------------------------------
          \/                \/                 \/                \/ 
    |-------------|   |-------------|   |-------------|   |-------------| 
    |   Cluster   |   |    Disk     |   |    Client   |   |   Console   |
    |   Manager   |   |   Manager   |   |   Manager   |   |   Manager   |
    |-------------|   |-------------|   |-------------|   |-------------|
           |                                   |
           \/                                  \/
    /-------------\                     /-------------\
    |   Network   |                     |   Network   |
    |   Manager   |                     |   Manager   |
    \-------------/                     \-------------/

# Break-down

## NodeState

The central decision-maker in the server.

Creates an `UninterruptibleQueue` and does a blocking poll on it, executing every `Consumer` in it (note that the thread doing this is the _main thread_ within Laminar).  The other high-level managers create the `Consumer` instances which are put in here so that all coherent logic runs on 1 thread, even though each of the managers is performing its respective IO operation on a background thread.

This class manages most of the collections and state it needs to understand the other nodes in the cluster, its own consensus state, joint config state, and any in-flight messages waiting to commit.

It also notifies the other managers of important changes of state (such as consensus state or when messages committed, etc) or availability of data (new data from client, data fetched from disk, etc).

Each manager is given a specific callback interface which allows it to communicate with the `NodeState` in ways relevant for its purpose (notifying that a peer/client sent a message, that a peer/listener needs data fetched from disk, etc)

Only the "enqueue `Consumer`" callbacks into the `NodeState` run on background threads.  All other methods are called by the thread reading the `UninterruptibleQueue` (aka, the _main thread_).

## Cluster Manager

Responsible for tracking the state of all upstream and downstream peers and handling messages to/from them.

This involves tracking the lifecycle of those connections (handshakes, writable/readable state, etc), breaking-down incoming messages into high-level callbacks to `NodeState`, determining when to fetch data for a downstream peer, and packaging/sending those messages.

## Disk Manager

Currently just a stub implementation (just using an in-memory virtual disk) but responsible for reading/writing/caching mutations and events associated with the server.

## Client Manager

Responsible for tracking the state of connected clients (mutative) and listeners (read-only) and handling messages to/from them.

For the most part, this is analogous to `ClusterManager`, just for a different port and network dialect.

Of specific interest to `ClientManager`, however, is that it is responsible for client reconnect support, packaging changes in active config into the message stream dialects used by each client type, and sending redirects to mutative clients when the cluster is not the leader (or was demoted after being the leader).

## Console Manager

Just a wrapper over the stdio streams of the console where Laminar was started.

Currently, the only command it understands is `stop`.  When this message is found, a `Consumer` is given to `NodeState` which, when executed, will terminate the polling loop, allowing the main thread to exit `NodeState` and return to the launcher for shut-down.

## Network Manager

Not actually a high-level component of Laminar logic but worth pointing out since it is the high-level network abstraction used by both `ClusterManager` and `ClientManager`.

It runs in its own thread and its callbacks are what `ClusterManager` and `ClientManager` convert into the high-level `Consumer` instances which are run on the main thread.