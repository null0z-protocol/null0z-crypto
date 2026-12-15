# null0z-crypto

The cryptography of Null0z, a private, post-quantum payment and routing protocol: its one hash, its keys, the
notes a payment carries and the commitment tree. No elliptic curves.

This repository is a published copy. Development happens in
[null0z-protocol/null0z](https://github.com/null0z-protocol/null0z), where issues and pull requests go; each
release of Null0z publishes this copy and its crates together.

It builds alone: `cargo build` at the top of a clone, where its four crates are one workspace.

## Crates

| Crate | What it is | Specification |
|---|---|---|
| `null0z-hash` | TupleHash256 (NIST SP 800-185) with a 512-bit output and a tag for every use, so no two uses can stand in for each other (tree nodes and nullifiers: cSHAKE256 under the tag, `pair`); BLAKE2b-512 (RFC 7693) as the second hash, under which every output carries a second commitment | "Cryptographic stack", "Changing a primitive quickly" |
| `null0z-keys` | A wallet's keys from one 256-bit seed: spend keys (ML-DSA-87, FIPS 204, with an SLH-DSA key, FIPS 205, as the fallback), `nk`, view keys (ML-KEM-1024, FIPS 203), addresses and their owner tags; transparent keys and addresses, an ML-DSA-87 and an SLH-DSA key pair for each; a node's identity key (ML-DSA-87) | "Keys and addresses", "Transparent pool" |
| `null0z-note` | Notes and how they are sealed to their recipient: ML-KEM-1024 encapsulation, then AES-256-GCM, a fresh key and nonce for every note; `cm`, `nf`, `rho`, the second commitment `cm2`; swap locks on a SHA-256 or Keccak-256 preimage | "Transaction and spend circuit", "Swaps" |
| `null0z-tree` | The commitment tree: binary, depth 40, append only, kept as its frontier; `holds`, the path check the proof makes | "Transaction and spend circuit" |

The specification is [`docs/spec.md`](https://github.com/null0z-protocol/null0z/blob/main/docs/spec.md) in
`null0z`.

## Usage

```toml
[dependencies]
hash = { package = "null0z-hash", version = "=0.1.0" }
keys = { package = "null0z-keys", version = "=0.1.0" }
```

Versions are pinned exactly: a change of version is a change of protocol.

## Tests

```
cargo test
```

- `null0z-hash` is checked against NIST SP 800-185's TupleHash256 samples (values from pycryptodome, which tests
  against them).
- `null0z-keys` is checked against a NIST ACVP key-generation vector each for ML-KEM-1024, ML-DSA-87 and
  SLH-DSA-SHAKE-256s.
- Every crate has `#![forbid(unsafe_code)]`; secrets are wiped after use and kept out of `Debug` output; untrusted
  input is parsed into types and never panics.

## Security

Report a vulnerability privately through `null0z`'s Security tab ("Report a vulnerability"), not in public.

## Audits

Reports of audits of these crates go in [`audits/`](audits/).

## Licence

MIT.
