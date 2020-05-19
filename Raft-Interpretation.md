Laminar uses an implementation of the Raft consensus protocol to maintain consistency across the cluster.  The original paper describing Raft can be found here:  https://raft.github.io/raft.pdf

This page highlights some of the ways the paper has been interpreted in this implementation.

# General Thoughts

Raft is definitely a nice and straight-forward protocol.  The idea of a single writing leader and data flowing only in a single direction is highly elegant.

This page captures some details which are not explicitly spelled out in the paper (but seem to be required) and how special-cases are handled within Laminar.

# Clarity on Details

**Joint consensus** is generally well described within the paper but there are a few key things to realize within that mode:

1. The most recently committed cluster configuration and all which have been received but not yet committed are considered part of the joint consensus
1. The decision to commit a message is based on checking that it has been received by a majority of nodes in each configuration (but each configuration is still considered independently).  Once each configuration independently agrees that a message can be committed, it is marked as committed

A **request for votes** includes the sending node's (that is, the CANDIDATE) **RECEIVED** message offset, not the **COMMITTED** offset.  Because the leader only commits a message once a majority have received it, this heuristic will still avoid reverting to before this leader's commit point, even in a worst-case scenario.  The worst case would be the furthest-behind node which can still get a majority of votes becoming the leader.  In this case, it would still have received the message which the leader stated was committed.  Even if this new leader doesn't know it has committed, it will not revert it so it will eventually realize it is committed, thus being consistent with the message committed at this offset by the previous leader.

If a node receives a **request for votes** for a later term than its current term, it must decide to take some action.  It must either vote for the candidate or become a candidate, itself.  This isn't explicitly stated in the paper, although it is implied where they describe some corner cases, toward the end.  If the node does not do this, the node requesting votes may never be able to rejoin the cluster since it will continue to start elections, get no votes, timeout, and start another election.

# Special-cases within Laminar

Laminar handles the issue of bootstrapping the cluster as just being a generalization of joint consensus.  When a node starts up, it defaults to being a stand-alone node, in its own cluster.  When a client gives it a new configuration or a different peer tries to lead it, it will start acting as part of a cluster.  This means that the first action of a new node is typically to enter joint consensus (including its default configuration and the real configuration).

When a server connects to a new peer and sends the `IDENTITY` message, the downstream peer will respond with a `PEER_STATE` message.  This includes the peer's received message offset so the upstream will know where to start a sync operation, if required.

Further, if a peer ever receives a message it can't apply from an upstream peer, it will re-send this `PEER_STATE` so that the upstream can reset its understanding of the peer and retry.