# cryptography-playground

Small, readable Python implementations I write while studying cryptography. Each folder is self-contained.

> Educational code: not optimized, not audited.

| Folder | Contents |
|---|---|
| `pazk/` | Interactive proofs following J. Thaler, *Proofs, Arguments, and Zero-Knowledge*: Reed–Solomon fingerprinting, low-degree and multilinear extensions, the **sum-check protocol**, **GKR**, matrix-multiplication checking, and notebooks for Chapter 4 |
| `hash-based/` | Hash-based signatures: Lamport–Diffie one-time signatures, Winternitz OTS, the Merkle signature scheme, and Merkle tree traversal (classic and fractal) |
| `symmetric/attacks/` | Linear cryptanalysis of toy SPN and Feistel ciphers (notebook + toy ciphers) |
| `zk-hash/` | The MiMC hash function |
| `pairing-based/` | Pairing experiments |
| `algorithm/` | Number-theoretic helpers (Tonelli–Shanks square roots) |
| `utils/`, `interactive.py` | A tiny framework for simulating multi-party protocols: each party is a Python generator that sends and receives messages |
