# What is this?

Laminar is mostly just a playground to experiment with building a distributed and programmable event store from scratch.

One of the key goals (to avoid bloat, avoid dealing with poorly interoperable frameworks, and just have fun) is to avoid gratuitous dependencies on other projects.  To this end, the only planned upstream dependency is AVM, for programmability support (and even that will be heavily modified to fit an event store design, as opposed to a blockchain design).

Everything else, from the network abstraction, the network dialect, the threading design, the on-disk persistence layer, and the consensus implementation will be written from scratch to serve the needs of Laminar.  The eventual hope is that these components can be spun off as generally-useful upstream dependencies.

# What is an "Event Store"?

Event stores have been a topic of interest in the micro-service space for several years, now.  They are essentially the front-end of a database (the write-ahead log) made into a source of truth.

This means that they have very high performance since they are just writing data in a straight line.  The downside of this being that they require essentially infinite storage space (although there are ways to mitigate and often bound this).

This also means that they are highly versatile since they have no defined data relationship or schema.  The downside of this is that there is no notion of a "read query" which can be sent to one.  Instead, purpose-built databases must be populated by listening to the events which are written into them.  These read-only _projections_ of the event stream are then tailored to a specific use-case and they can be created/destroyed/duplicated without any impact on each other.

# What does "programmable" mean?

Typically, the simplicity of event stores does introduce some problems for which there are no simple solutions.  A good example of this is validating whether or not an event can be sent to the store if it is based on what events have come before it.

A simple example of this is a balance transfer where the program writing the transfer to the store can't know if the transfer is valid since that data only exists in its projection, which is always slightly out-of-date (since it is reading from the other end of the store).

There are various solutions to this but they are quite involved, typically requiring adding substantial complexity to the system (usually by creating a large pipeline of multiple event stores).  In many cases, this appears to be to allow some agent to exist between the "write" and the "read" of the stream of events.

Laminar proposes solving this problem in a novel way:  add this programmable element to the event store, itself, allowing it to be managed as part of the system.

# Is there precedent for this kind of programmability?

Yes, in the paradoxically opposite end of the data scalability spectrum:  programmable blockchains.

While working on the AVM (Aion Virtual Machine) and looking at how programmable blockchains are used, I started to notice that they were shaped much like event stores:  You submit a transaction, it is written into a block, you observe the result of the transaction in a confirmed block.  Of course, due to the programmable nature of blockchains like Aion and Ethereum, they can go one step further:  The transaction can invoke a program which generates higher-level events which are written as part of the result.  This got me thinking that such an idea may be applicable in the realm of high-performance event stores to solve issues like the aforementioned "event validity depends on events from before it".

Of course, most blockchain virtual machines are inappropriate for this use-case as they are highly specialed for the domain of blockchains and designed around all state being stored in a key-value store, between invocations.  AVM, however, is an unusually versatile blockchain virtual machine as its programs are just standard Java and its managed object graph makes highly efficient data management a possibility.

Therefore, Laminar seeks to combine this programmability aspect of some blockchains into the high-throughput domain of event stores to examine the feasibility of such a system.