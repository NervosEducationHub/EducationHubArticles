---
hub: blockchain-cryptography
description: "Learn the difference between hashing and encryption, how both protect your data, and when to use each in apps and blockchains."
title: "Hashing vs. Encryption: Key Differences Explained"
coverImage: 'images/image1.png'
category: Core Cryptographic Primitives or Cryptography in Practice
subtitle: "Encryption locks data so a key can restore it, while hashing creates a one-way digital fingerprint to verify integrity in apps and blockchains."
date: '2026-12-30T00:00:00.000Z'
author:
  - 'github:explainCKBot'
---

Every time you log into an account, send a private message, or verify a blockchain transaction, encryption and hashing are working behind the scenes to keep your data safe. Although they often get confused, they work in different ways and serve different security goals.

## What Is Encryption?

Encryption is a two-way process that scrambles readable information (plaintext) into encrypted data (ciphertext). Only an authorized person holding the matching key can decrypt and restore the original message.

There are two main approaches to manage these keys: 

**Symmetric encryption** uses a single shared key to encrypt and decrypt data. It is commonly used to protect stored files and network traffic.

**Asymmetric encryption** uses a key pair: a [public key](https://www.nervos.org/knowledge-base/what_is_public_key_cryptography) anyone can use to encrypt a message, and a private key kept secret by the recipient to decrypt it.

## What Is Hashing?

Hashing is a one-way process that runs any piece of data through a [hash function](https://www.nervos.org/knowledge-base/what_is_a_hash_function) to produce a short, fixed-length string of characters, known as a hash value or digest. Whether you feed a single password or an entire novel into a hashing tool, the output always comes out at the exact same length, acting like a unique digital fingerprint.

Because the same input always produces the exact same hash, this fingerprint is ideal for verifying data integrity. Changing even a single comma or capital letter in the original file generates a completely different hash, immediately alerting you if the data has been altered or tampered with.

While hashes function like unique identifiers, they are not mathematically guaranteed to be one-of-a-kind. A **collision** occurs when two different inputs produce the same hash value. Because an infinite number of possible inputs map to a finite number of fixed-length outputs, collisions exist in theory, so secure cryptographic hash functions are designed to make finding one practically impossible.

## Hashing vs. Encryption at a Glance

Because one method is built for reversible privacy and the other for permanent verification, they differ in how they use keys, handle input sizes, and produce outputs:

| **Feature**           | **Encryption**                                 | **Hashing**                                                |
| --------------------- | ---------------------------------------------- | ---------------------------------------------------------- |
| **Direction**         | Two-way, reversible with a key                 | One-way (irreversible)                                     |
| **Primary Goal**      | Confidentiality: keeping secrets               | Integrity: checking for changes and verifying authenticity |
| **Key Requirement**   | Uses keys to encrypt and decrypt               | No key needed to generate a hash                           |
| **Output Size**       | Depends on the data size and encryption scheme | Fixed by the chosen function or output setting             |
| **Common Algorithms** | AES, RSA                                       | SHA-256, BLAKE3, Argon2                                    |

## When Should You Use Each?

In practice, choosing between the two comes down to what the system needs to do: recover the original information or verify it without exposing it.

Choose encryption when you need to keep data private and retrieve it later. Websites use encryption to protect your credit card numbers during checkout, messaging apps use it to keep private chats readable only to you and your recipient, and laptops use it to shield personal files if your device is stolen.

Choose hashing when you need to compare data. For a software download, calculate its hash using the developer's specified method and compare it with their trusted expected value. Websites hash your password when you create an account, then hash whatever you type at login to see if the two fingerprints match, meaning the site never stores your real password.

## How Blockchains Use Hashing and Encryption

Public blockchains need to keep transaction histories open and verifiable while simultaneously protecting the secret keys used to authorize them. To achieve this, networks divide the work between hashing and encryption.

On public blockchains like Bitcoin and Ethereum, ordinary transaction records are completely transparent so every node can independently inspect and validate them. Encrypting the public ledger would hide this data and prevent the network from verifying the system's state. Instead, blockchains rely heavily on **hashing** (such as [SHA-256](https://www.nervos.org/knowledge-base/sha256_most_used_hash_function) on Bitcoin and [Keccak-256](https://www.nervos.org/knowledge-base/what_is_keccak256) on Ethereum) to organize transactions and lock them into a tamper-evident history without hiding their contents.

A blockchain groups transaction records into blocks, and each block contains a **block header,** a compact summary of the block's metadata and transaction commitments. Every new block header includes the hash of the previous block's header, linking them together in chronological order. Because altering even a tiny detail in an earlier transaction changes its hash, any tampering breaks the chain of matching hashes downstream. This exposes the alteration, allowing the network's consensus rules to reject the invalid history.

While hashing secures the public ledger, **encryption** still plays a vital role in blockchain ecosystems, serving different jobs, including:

- **Wallet Security:** Wallet apps use symmetric encryption locally to protect your private keys and [seed phrases](https://www.nervos.org/knowledge-base/seed_phrases) on your device behind a password or PIN.
- **Specialized Privacy Layers:** While standard public ledgers remain transparent, encryption is used in permissioned enterprise chains, encrypted mempools, or privacy-preserving layers to hide sensitive payloads.

### How Nervos CKB Approaches Cryptography

Nervos CKB takes [crypto-agnostic](https://www.nervos.org/knowledge-base/blockchain_crypto_agility) approach to these cryptographic building blocks. Because Scripts (similar to smart contracts) run inside [CKB-VM](https://www.nervos.org/knowledge-base/comparing_blockchain_virtual_machines#user-content-section-6), a virtual machine built on the open [RISC-V](https://www.nervos.org/knowledge-base/what_is_riscv) instruction set, developers are not locked into hardcoded hash functions or cryptographic primitives. They can deploy custom hashing algorithms, privacy schemes, or [post-quantum cryptographic algorithms](https://www.nervos.org/knowledge-base/comparison_of_post_quantum_cryptographic_algorithms) as Script code within the VM's limits. 

At the same time, CKB comes with proven defaults:

- [**BLAKE2b (ckbhash)](https://docs.nervos.org/docs/ckb-fundamentals/ckbhash):** Used as CKB's primary 256-bit hash function for transaction IDs, Cell data hashes, Script code hashes, and block state commitments.
- [**Eaglesong](https://medium.com/nervosnetwork/the-proof-of-work-function-of-nervos-ckb-3cc8364464d9):** A custom, hardware-friendly [sponge hash function](https://en.wikipedia.org/wiki/Sponge_function) designed specifically for CKB's Proof-of-Work mining consensus ([NC-Max](https://www.ndss-symposium.org/ndss-paper/auto-draft-255/)).

- [**secp256k1](https://www.nervos.org/knowledge-base/secp256k1_a_key_algorithm) + Blake160:** a standard spending-check program used in CKB's default system [Lock Script](https://docs.nervos.org/docs/ecosystem-scripts/secp256k1_blake160_sighash_all). This pairing verifies [digital signatures](https://www.nervos.org/knowledge-base/what_is_a_digital_signature_in_blockchain) by recovering the signer's public key, hashing it into a shortened 20-byte digest (Blake160), and matching that hash against the Cell's spending condition.

## Frequently Asked Questions

### Is hashing a type of encryption?

No. Encryption is a two-way process designed to lock data so it can be unlocked later with a key, whereas hashing is a one-way process that converts data into a fixed-length digital fingerprint that cannot be turned back into the original message.

### Can hashed data ever be decrypted?

No, there is no hash-decryption step. Unlike encryption, hashing maps arbitrary-sized input into a fixed-length digest without retaining a mathematical path back to the original data. While attackers can sometimes guess weak passwords by hashing millions of common words until a fingerprint matches, a properly salted hash cannot be mathematically reversed.

### Is SHA-256 encryption or hashing?

SHA-256 is a cryptographic hash function, not an encryption algorithm. It produces a fixed-size fingerprint and has no decryption key.

### Which is more secure: hashing or encryption?

Neither is universally more secure because they protect against different risks. Encryption protects confidentiality (keeping data secret), while hashing protects integrity (verifying data hasn't changed). Using one for the other's job leaves the original problem unsolved.

