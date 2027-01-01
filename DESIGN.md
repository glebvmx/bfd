# BFD design

## First boundary

Start with asynchronous, single-hop BFD over UDP, without authentication, Demand mode or Echo. Parse a control packet only after checking the enclosing lengths. Enforce the single-hop TTL or Hop Limit of 255 and the session discriminator rules before processing an event.

## Host interface

The host provides UDP metadata and a monotonic clock. Routing clients decide whether to withdraw or replace a route after a state change.

Represent each input explicitly and return a result or a classified error. Keep clocks, sockets and writes to the operating system outside the Qedran core. A malformed input must leave the caller's last accepted state intact.

## Integration

Model Down, Init, Up and AdminDown with explicit timestamps. Test negotiated receive intervals, overflow and expiry on both sides of a deadline. Specify how concurrent timeout and receive events are ordered.

The current Qedran NOS static router has no dependency on this proposal. Record replay results and live interoperability separately before considering integration. See the [standards matrix](docs/RFC.md).
