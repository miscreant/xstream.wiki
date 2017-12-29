**XSTREAM** is a public key encryption system combining X25519 Elliptic Curve Diffie-Hellman ([RFC 7748]) with the [STREAM] construction.

The implementations in this repository are built on top of the [Miscreant] misuse-resistant symmetric encryption library, which provides the [AES-SIV] and [AES-PMAC-SIV] algorithms.

[RFC 7748]: https://tools.ietf.org/html/rfc7748
[STREAM]: https://github.com/miscreant/miscreant/wiki/STREAM
[Miscreant]: https://miscreant.io
[AES-SIV]: https://github.com/miscreant/miscreant/wiki/AES-SIV
[AES-PMAC-SIV]: https://github.com/miscreant/miscreant/wiki/AES-PMAC-SIV

## Key Derivation Function

![XSTREAM KDF Diagram](https://miscreant.io/images/xstream-kdf.svg)

### Inputs

* Public Key (`P`): X25519 public key of the recipient
* Salt (optional): Additional domain separation string to pass to HKDF

### Outputs

* Ephemeral Public Key (`E`): Random X25519 public key used to decrypt message
* Derived Symmetric Key (`k`): Uniformly random symmetric key to be used in conjunction with [STREAM] (as E<sub>k</sub> in the STREAM diagram below)

## STREAM Construction

![STREAM Diagram](https://miscreant.io/images/stream.svg)

[STREAM] is a a construction which, when combined with **AES-SIV** or **AES-PMAC-SIV**, provides online/streaming [authenticated encryption] and defends against reordering and truncation attacks.

The algorithm was designed by cryptographer [Phil Rogaway] and is described in the paper [Online Authenticated-Encryption and its Nonce-Reuse Misuse-Resistance]  in which it is formally proven to have the properties of a nonce-based online authenticated encryption (nOAE) construction (see Section 7, p. 18).

For more information, please see the [STREAM page in the Miscreant Wiki][STREAM].

NOTE: As **XSTREAM** derives a unique symmetric key every time the KDF is invoked, and also supports an optional salt value passed directly to HKDF, the `N` parameter passed to the underlying **STREAM** construction is fixed to all-zeroes.

The XSTREAM API is explicitly designed to prevent encrypting more than one message under the same ephemeral key.

## Variants

There are two variants of **XSTREAM**, both providing a 128-bit security level:

| Identifier                                     | Key Agreement | KDF          | Symmetric Cipher |
|------------------------------------------------|---------------|--------------|------------------|
| **XSTREAM_X25519_HKDF_SHA256_AES128_SIV**      | X25519        | HMAC-SHA-256 | AES-128-SIV      |
| **XSTREAM_X25519_HKDF_SHA256_AES128_PMAC_SIV** | X25519        | HMAC-SHA-256 | AES-128-PMAC-SIV |

**XSTREAM** constructions providing security levels higher than 128-bit are not presently specified, however it would be possible using the X448 elliptic curve for key agreement along with HKDF-SHA-512 for key derivation and AES-SIV/AES-PMAC-SIV in conjunction with AES-256.

[authenticated encryption]: https://en.wikipedia.org/wiki/Authenticated_encryption
[Phil Rogaway]: http://web.cs.ucdavis.edu/~rogaway/
[Online Authenticated-Encryption and its Nonce-Reuse Misuse-Resistance]: https://eprint.iacr.org/2015/189.pdf