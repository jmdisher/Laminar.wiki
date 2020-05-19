All peers in Laminar open downstream connections to each peer it sees in the union of all active configurations.  There is no attempt to build an association between upstream/downstream connections on each peer.  Instead, these all act independently.  An upstream peer will always send _messages_ through its downstream (outgoing) connection a downstream peer will always send _responses_ through its upstream (incoming) connection.

Downstream messages are described in `DownstreamMessage`:

* `INVALID` - generic error case (not used)
* `IDENTITY` - sent when a peer first establishes an outgoing connection to another peer
* `APPEND_MUTATIONS` - sent by a leader when it is synchronizing data to followers.  This is also used as a heart-beat (just sending no `MutationRecord` instances)
* `REQUEST_VOTES` - sent when a node enters the CANDIDATE state

Upstream responses are described in `UpstreamResponse`:

* `INVALID` - generic error case (not used)
* `PEER_STATE` - sent in response to `IDENTITY` or a failed `APPEND_MUTATIONS`
* `RECEIVED_MUTATIONS` - sent in response to successful `APPEND_MUTATION` so the upstream knows that this peer received the message
* `CAST_VOTE` - sent in response to a `REQUEST_VOTES` when the peer decides that the request is valid (is in a later term number and has a greater received message offset)