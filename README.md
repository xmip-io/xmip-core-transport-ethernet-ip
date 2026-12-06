# xmip-core-transport-ethernet-ip

EtherNet/IP (Ethernet Industrial Protocol), CIP (Common Industrial Protocol) encapsulated on TCP (Transmission Control Protocol): one assembly instance's data attribute is one Stream. A Receive Location reads it with a `Get_Attribute_Single` and a Send Location writes it with a `Set_Attribute_Single`, each one explicit message in a `SendRRData` with common packet format items; both connect as a scanner to the adapter their address names. A technology of [xmip-core-transport](https://github.com/xmip-io/xmip-core-transport).

Both sides get and set on a session registered once per adapter and kept (`transport::Pool`); one the adapter closed is replaced. The carrier is the tcp technology's. A target is `enip://host:44818/<instance>` for another instance, read by `net::Target` in [xmip-core-library-net](https://github.com/xmip-io/xmip-core-library-net), or `host:port` for the Location's own `instance`. The origin URI names the adapter and the assembly: `enip://host:44818/assembly/100`.

One set carries at most 65,511 bytes (`CEILING`): the encapsulation's length is sixteen bits and the protocol has no segments, so a larger Stream is refused in words. `Adapter` is one session's worth of adapter holding assemblies as bytes, the far end of the tests and the loopback.

## Acknowledgement

A receive is a `Get_Attribute_Single` of the assembly's data, which consumes
nothing at the adapter. Its verdict therefore has nothing to tell the adapter,
whichever it is: a receive cycle that did not complete loses nothing, and the
next get reads the assembly again. The data arrives whole.

## Security

- **The wire.** In the clear both ways: each side connects to the adapter on plain TCP.
- **What it presents.** Nothing. A Location naming a `secret` is refused as the node starts.
- **Not spoken yet.** CIP Security, TLS (Transport Layer Security) under CIP's own profile; open problem 278.

## Not built yet

- Implicit I/O (input and output), the cyclic exchange over UDP (User Datagram Protocol): only explicit messages over TCP are spoken.

## The declaration

`src/declaration.rs` declares the settings below and the scheme `enip`, which `Configured` reads; the crate builds with its `declaration` feature alone, as the capability's guide says: [The declaration](https://github.com/xmip-io/xmip-core-transport/blob/main/doc/adding-a-transport.md#the-declaration). The default assembly instance, `DEFAULT_INSTANCE`, is declared there, and the code reads it from there.

| setting | side | default | what it sets |
| --- | --- | --- | --- |
| `instance` | both | `100` | the assembly instance read or written |
| `timeout` | both | optional | how long a peer stalled mid-message is waited on; unbounded if absent |

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
