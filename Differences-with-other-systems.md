This page describes the differences between icecap and other systems.

# With other capability systems

Most other capability systems are entire programming environments. By
contrast, icecap is a service. That has upsides and downsides.

Good:

- icecap is trivial to use from programming languages, putting the
  tools to work by the principle of least authority in everyone's
  hands.
- icecap provides cryptographic guarantees. Alternative systems
  typically provide guarantees from language or sandbox semantics. A
  compromised service on the same host can break a classic capability
  system; icecap maintains all its guarantees even when all servers
  are compromised.
- icecap can run as a service, taking operational complexity away from
  the user.

Bad:

- In icecap, capabilities are encrypted and written to durable
  storage. By contrast, most capability systems are in-memory. This
  means that exercising and creating icecap capabilities is much, much
  slower than classic in-memory capabilities; several milliseconds
  versus several CPU cycles. As a result, icecap is only applicable in
  circumstances where that is acceptable, such as network processes.
- Despite the cryptographic guarantees, if icecap is being hosted by a
  third-party hosting provider, you have to trust that they're
  actually hosting icecap, and not icecap with a back door.

To recap, icecap gives you a trade-off. It is an application of the
same ideas that make classic capability systems great. It is not in
competition with those systems, because it fills a specific niche of
coordinating processes over a network.

In icecap, revocation is a first-class feature. This is slightly
different from some other capability systems, where revocation is
typically achieved by composition with an intermediary revoking
object. In icecap, you can't mutate that intermediary object, because
it's immutable. This doesn't turn out to make much of a difference: in
both systems you compose capabilities in order to achieve confinement;
the only difference is if you revoke a capability directly (icecap) or
indirectly (other capability systems).

Because capabilities are URLs, they can be freely shared. This is a
material difference from most object-capability systems, where
capabilities themselves can only be shared through invocations, which
only travel over existing capabilities. For example, consider the
following classic Granovetter diagram, from
["Capability Myths Demolished"][CapMyths]:

![Gramovetter diagram](http://www.erights.org/elib/capability/duals/images/granovetter.gif)

In order for Alice to share her reference to Carol with Bob through
the "foo" message (the arrow), Alice must of course first have a
reference to Bob in the first place. Within the confines of an object
capability system, the only way that can happen is through a
capability. In icecap, by contrast, capabilities are typically
communicated through some unspecified side channel, such as a
configuration file.

This means that icecap does not (and can not) solve the confinement
problem: if you give someone a capability, you can't limit their
ability to share that capability. (Technically, you can't do that in
an object capability system either: instead, you limit the people that
someone you give a capability to can communicate with.)

[CapMyths]: http://www.erights.org/elib/capability/duals/myths.html