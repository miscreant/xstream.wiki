**XSTREAM** is a public key encryption system combining X25519 Elliptic Curve Diffie-Hellman ([RFC 7748]) with the [STREAM] construction.

The implementations in this repository are built on top of the [Miscreant] misuse-resistant symmetric encryption library, which provides the [AES-SIV] and [AES-PMAC-SIV] algorithms.

[RFC 7748]: https://tools.ietf.org/html/rfc7748
[STREAM]: https://github.com/miscreant/miscreant/wiki/STREAM
[Miscreant]: https://miscreant.io
[AES-SIV]: https://github.com/miscreant/miscreant/wiki/AES-SIV
[AES-PMAC-SIV]: https://github.com/miscreant/miscreant/wiki/AES-PMAC-SIV

### Key Derivation Function

![XSTREAM KDF Diagram](https://miscreant.io/images/xstream-kdf.svg)

### [STREAM] Construction

![STREAM Diagram](https://miscreant.io/images/stream.svg)

NOTE: As **XSTREAM** derives a unique symmetric key every time the KDF is invoked, and also supports an optional salt value passed directly to HKDF, the `N` parameter passed to the underlying **STREAM** construction is fixed to all-zeroes.

The API is explicitly designed to prevent encrypting more than one message under the same ephemeral key.
