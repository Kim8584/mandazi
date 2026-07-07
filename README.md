# Mandazi

[Mandazi](https://github.com/Kim8584/mandazi/blob/main/paper/mandazi.pdf) ([Download Paper PDF](https://github.com/Kim8584/mandazi/raw/main/paper/mandazi.pdf)) is an atomic, dual-curve cryptographic framework designed to unlock private, per-query data settlement directly over existing Interledger Protocol (ILP) and Rafiki routing architectures. 

Mandazi resolves the cross-curve impedance bottleneck by isolating the Ed25519 financial routing layer out-of-circuit while binding the data validation and delivery mechanics within a monolithic Zero-Knowledge circuit.

## How it Works

The Mandazi circuit utilizes a PLONKish arithmetization optimized with custom gates and lookups to enforce:
1. **Merkle Inclusion Proofs** of authoritative data registry leaves.
2. **ElGamal Asymmetric Key Exchange** over an embedded curve to produce a pseudo-random keystream for encrypting the target payload.
3. **Witness Cell-Binding** between the authenticated state and the ciphertext generation layer to prevent malicious data substitution.
4. **Point-Lock Integration** by locking the ciphertext against a SHA256 commitment of the ephemeral key exchange point, connecting it directly to ILP's conditional routing rails.

## Current Status & Work in Progress

This repository contains a reference prototype implementation of the cryptographic components in Rust utilizing `halo2-lib` over the BN254 field.

The project is currently a **work in progress** with the following open challenges:
* **Embedded Curve Migration (Grumpkin to Baby Jubjub):** The prototype circuit in `circuits/src/mandazi/phase1.rs` currently utilizes the Grumpkin curve via Axiom's `halo2-ecc` native lane. This needs to be migrated to Baby Jubjub as specified in the paper.
* **Merkle Proof Integration:** The current circuit only hashes the message leaf directly; verifying the full Merkle membership path against a public root in-circuit needs to be integrated.
* **Interledger Point-Lock Implementation:** The bit-decomposition and SHA256-hashing of the ephemeral key point $C_1$ must be added to the circuit trace to produce the `H_lock` commitment.
