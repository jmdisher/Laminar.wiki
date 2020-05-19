Each node in the cluster needs to know whether it is part of the cluster and where to reach the other servers in it.  Joint consensus is when more than 1 such configuration is in use at a time.

# Configuration Data

A `ClusterConfig` contains all of `ConfigEntry` elements which make up a cluster.

Each `ConfigEntry` consists of 3 pieces of data:

1. A UUID identifying the node
1. The ip/port where the node is listening for P2P connections
1. The ip/port where the node is listening for client connections

# Representation

Note that the configuration has no specific on-disk representation and its only serialized form is the one used for sending it over a network.

This is done for 2 reasons:

1. This avoids the server needing to deal with things like parse errors and defining a human-editable schema or worrying about the differences in IPv4 versus IPv6 written formats
1. Avoids the server needing to do hostname resolution since the serialized form only includes the raw IP addresses