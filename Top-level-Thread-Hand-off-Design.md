While there are a few different kinds of thread hand-offs throughout Laminar, this is an illustration of the common one used at the top-level (for example, between `ClusterManager` and `NodeState`).

# Diagram

           Main                       Network
      (in blocking get)            (in `select()`)
             .                           .
             .                  (`select()` returns)
             .                           |
             .                 (add Consumer to queue)
    (Consumer returned)                  |
             |                    (call `select()`)
     (execute Consumer)                  .
             |                           .
     (call blocking get)                 .
             .                           .

# Explanation

The main thread blocks on the `UninterruptibleQueue` in `NodeState` and executes any `Consumer` it reads from the queue.  It does this in a loop until its running flag cleared (which is done by a `Consumer`).

The network thread spends most of its time blocked in an NIO `select()`.  Whenever that wakes and returns (either because of a change to a network descriptor or because an internal change requests that it wake up), it decodes the meaning of the change, sends the corresponding callback, updates its select keys, and returns to sleep in `select()`.

In the case of `ClusterManager`, it is this callback on the network thread which creates the `Consumer` which it enqueues in the `UninterruptibleQueue`.

The other managers use a similar mechanism to run logic on the main thread:  A background thread observes a change in its resource, interprets that to send a callback to the manager who owns it, then goes back to waiting on its resource to change.  The manager uses the context of the callback (what the callback means and its parameters) to construct the `Consumer` which is passes to the main thread for execution.

# Discussion

This kind of hand-off mechanism is fairly similar to what is provided in various other frameworks but is more generic and light-weight than those tend to be as the core of this requires very little context or machinery (just the blocking queue) and it is the `Consumer` which encapsulates the complexity.

A key element of the design is not to force any part of the system into an unnatural shape for their respective asynchronous resources.  Being able to enqueue a `Consumer` into a blocking queue is the only required agreement between all components.

The `UninterruptibleQueue` is currently not bounded, meaning there is no explicit throttling of the asynchronous resources under the managers.  In actual practice, however, the design of these asynchronous resources puts an upper bound on how many actions they can generate since most of them (all but `ConsoleManager`) require that the core of the system take some counter-action before they can observe the same change of state.

## Implicit Throttling Example

Consider the case of `NetworkManager` observing a message being available on the wire.  It will fill its bounded incoming buffer and enqueue a `Consumer` when it sees a completed message is now available.  The main thread **must** execute this `Consumer` in order to extract the message from the buffer so that the `NetworkManager` can resume filling the buffer.  Until it does, back-pressure is applied over the network and the number of messages available remains fixed.

## Future Possibilities

It would be trivial to impose an explicit bound on the size of the queue if such explicit bounding were ever required but the current design's implicit limit should suffice, going forward.