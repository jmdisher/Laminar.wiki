# What is this?

Laminar is mostly just a playground to experiment with building a distributed and **programmable event store** from scratch.

One of the key goals (to avoid bloat, avoid dealing with poorly interoperable frameworks, and just have fun) is to avoid gratuitous dependencies on other projects.  To this end, the only planned upstream dependency is AVM, for programmability support (and even that will be heavily modified to fit an event store design, as opposed to a blockchain design).

Everything else, from the network abstraction, the network dialect, the threading design, the on-disk persistence layer, and the consensus implementation will be written from scratch to serve the needs of Laminar.  The eventual hope is that these components can be spun off as generally-useful upstream dependencies.

Background:  [What is an "Event Store"?](https://github.com/jmdisher/Laminar/wiki/What-is-an-%22Event-Store%22%3F)

# What does "programmable" mean?

In many areas of software, we have seen important and simple abstractions created to solve specific problems.  If such an abstraction gains traction, we see more features added to it, making the abstraction more complex.

Similarly, the implementations of these systems eventually go to a lot of effort to implement the specific (and growing) set of features, all while their core designs become increasingly generalized as the seek to improve their design and support more diverse operations.

This eventually leads to the decision to expose the core design for more generalized features and capabilities, leaving behind the specific features added over the course of initial development.  This exposure requires giving the user of the system a way of writing programs which they can embed in this core, directly utilizing its general capabilities.

A perfect example of this is the evolution of OpenGL.  What started as fixed-function rendering eventually gave way to shader programs which can more naturally leverage the capabilities of the GPUs in modern hardware and the designs of their drivers.

In effect, the programmability aspect of these systems allows for their core support feature set to become smaller and more manageable while what users do on top of them becomes broader.

Laminar seeks to do the same for event stores:  Allow embedding small programs into the critical path of the system to solve existing problems and expose possibilities for future models.

# What is the near-term benefit of embedding AVM programs into an event store?

The parameter validation problem mentioned in [What is an "Event Store"?](https://github.com/jmdisher/Laminar/wiki/What-is-an-%22Event-Store%22%3F) is the first target of Laminar.  While this problem is very common, traditional event stores don't provide elegant solutions.  If an AVM program can solve this problem, it would reduce the complexity normally introduced by one of these work-arounds.

The Laminar project is an experiment to see if such an approach would work and what other trade-offs it introduces.

# What are the long-term possibilities associated with adding programmability to event stores?

As the capabilities of what can be done within the embedded programs expands, it will eventually become possible to write new kinds of storage and management software within the core of the distributed system.  This means that it may become possible to write an actual database within such a program, such that deployment to a Laminar cluster is all that would be required to install a database with a more traditional model.

Further, even some amount of back-end software business logic, currently handled in micro-services, may eventually be able to move into a Laminar program.

Of course, these thoughts are all very pie-in-the-sky and would require several iterations of thinking through further leveraging this programmability before they could be possible (message dialect expansions, program storage rule expansions, etc).  However, they do demonstrate the possibilities currently in mind for where this could go.

# Is there precedent for this kind of programmability?

Yes, in the paradoxically opposite end of the data scalability spectrum:  programmable blockchains.

While working on the AVM (Aion Virtual Machine) and looking at how programmable blockchains are used, I started to notice that they were shaped much like event stores:  You submit a transaction, it is written into a block, you observe the result of the transaction in a confirmed block.  Of course, due to the programmable nature of blockchains like Aion and Ethereum, they can go one step further:  The transaction can invoke a program which generates higher-level events which are written as part of the result.  This got me thinking that such an idea may be applicable in the realm of high-performance event stores to solve issues like the parameter validation problem.

Of course, most blockchain virtual machines are inappropriate for this use-case as they are highly specialed for the domain of blockchains and designed around all state being stored in a key-value store, between invocations.  AVM, however, is an unusually versatile blockchain virtual machine as its programs are just standard Java and its managed object graph makes highly efficient data management a possibility.

Therefore, Laminar seeks to combine this programmability aspect of some blockchains into the high-throughput domain of event stores to examine the feasibility of such a system.