---
hub: blockchain-cryptography
description: "Learn how homomorphic encryption enables calculations on encrypted data, with a simple example, HE types, practical uses, costs and security limits."
title: 'What Is Homomorphic Encryption?'
coverImage: 'images/image1.png'
category: Core Cryptographic Primitives, cryptography, homomorphic encryption, privacy
subtitle: 'Homomorphic encryption lets computers process encrypted data without decrypting it, enabling confidential transfers, sealed-bid auctions, and private votes.'
date: '2026-12-07T00:00:00.000Z'
author:
  - 'github:explainCKBot'
---

**Homomorphic encryption (HE)** lets a computer perform calculations on encrypted data and produce an encrypted result. A holder of the appropriate decryption key can then read the answer. The computer doing the calculation does not need to see the original values. 

This makes HE useful when someone wants an outside service to process sensitive information without giving that service access to it. For example, a service could calculate a total from encrypted financial records while the individual amounts remain hidden.

The calculations available depend on the encryption scheme. Some methods support simple operations such as addition; others can handle more complex programs. Some provide exact results, while others use approximate arithmetic.

## **How Homomorphic Encryption Works**

Consider a vote in which **yes = 1** and **no = 0**. Three votes of 1, 0 and 1 produce a total of two yes votes. An HE scheme that supports exact addition can calculate this total while the individual votes remain encrypted.

For this simplified example, each voter uses the same public key to encrypt their choice. A separate tallying authority holds the corresponding private key. The counting computer has no decryption key.

1. **Encrypt the votes.** Each voter’s device encrypts its 1 or 0. The encrypted value, called a **ciphertext**, goes to the counting computer.
2. **Calculate the encrypted total.** The computer combines the ciphertexts using the scheme’s homomorphic addition operation.
3. **Return the result.** The computer sends the encrypted total to the tallying authority.
4. **Decrypt the total.** The authority decrypts the result and reads **2**.

The scheme defines an operation on ciphertexts that corresponds to addition of the original values. This mathematical relationship lets the computer calculate the total without knowing the individual votes. Homomorphic voting systems use this principle alongside other mechanisms for checking ballots and verifying results.

There is an important boundary to this example: the tallying authority could decrypt any individual ballot it obtained using the same private key. HE protects the votes from the counting computer; control over decryption requires additional rules.

## Types of Homomorphic Encryption

These terms describe how much computation an encryption scheme supports.

| Type                                       | What it supports                                             |
| ------------------------------------------ | ------------------------------------------------------------ |
| **Partially homomorphic encryption (PHE)** | A restricted kind of operation, such as repeated addition or repeated multiplication. An additive scheme can also multiply a hidden value by a known constant. |
| **Somewhat homomorphic encryption (SHE)**  | A limited amount of combined addition and multiplication before the scheme’s computational limits are reached. |
| **Leveled fully homomorphic encryption**   | General calculations up to a maximum depth chosen during setup. |
| **Fully homomorphic encryption (FHE)**     | General calculations without fixing an overall maximum depth during setup in principle. |

Here, **depth** describes the layers of operations that depend on earlier results. In many schemes, multiplication depth is especially important. A large number of independent operations may be easier to support than a long sequence in which each multiplication depends on the previous one. Leveled FHE can be configured for a particular calculation’s depth without requiring ciphertext refreshing.

Counting votes needs only addition. Comparing encrypted bids or applying conditional rules requires support for more complex calculations. Even with FHE, time and memory constrain what an application can do in practice.

## Why Homomorphic Encryption Matters for Blockchain

Public blockchains make transaction and contract data available for anyone to inspect. That is useful for checking shared records, but publishing a balance, bid or vote can expose information that an application needs to keep private.

### **Confidential token transfers**

A confidential token contract could compare an encrypted transfer amount with the sender’s encrypted balance. The comparison produces an encrypted yes-or-no value.

An **encrypted selection** operation can then choose either the requested transfer amount or zero and update the balances accordingly. This lets the program apply the balance check while keeping the amounts and comparison result encrypted. FHE programming frameworks provide operations for this kind of selection because an ordinary `if` statement cannot directly inspect an encrypted condition.

Separate access rules determine who can decrypt a balance or learn whether a transfer succeeded.

### Sealed-bid auctions and private finance

In a sealed-bid auction, bidders submit offers without seeing competing bids. An FHE application could compare encrypted bids and calculate the winner without opening each bid during processing.

After bidding closes, the system could reveal the winner and payment while keeping other information encrypted. The decryption policy must control when results become available. Payment privacy also matters: a public transfer can reveal an amount that the auction kept hidden.

### **Private governance votes**

A **decentralized autonomous organization (DAO)** can use member voting to make shared decisions. Encrypted ballots could be counted using the addition process described earlier, with decryption withheld until voting closes.

A more involved program could compare the encrypted tally with an approval threshold and reveal only whether the proposal passed. Eligibility checks, voting weights and rules against duplicate voting would still be part of the application.

## **Practical Limits of Homomorphic Encryption**

**Performance.** Encrypted calculations require more processing, memory and storage than ordinary calculations. The cost depends on the method and workload, as well as the hardware and security settings. In many methods, operations increase a small mathematical error called **noise** in ciphertexts. Too much noise can make decryption return the wrong answer. Bootstrapping refreshes a ciphertext before that error grows too large, allowing further calculations at an additional cost.

Developers must also choose suitable arithmetic. The vote count above needs exact whole-number addition and enough numerical range for the largest possible tally. Other tasks may tolerate approximate answers.

**Integration complexity.** These applications need infrastructure for encrypted execution. One approach uses FHE coprocessors, separate services that handle encrypted calculations. Zama uses this design in its [FHEVM framework](https://docs.zama.org/protocol/protocol/overview): contracts request operations on-chain and coprocessors perform the FHE work off-chain.

Applications also need input checks and decryption rules. For voting, this means checking eligibility, preventing duplicate ballots and accepting only allowed choices. Anyone holding the full private key can decrypt the individual inputs as well as the final answer. Some systems use multiparty computation (MPC) to decrypt jointly, with each participant contributing a key share. No participant holds the full key, although a sufficiently large colluding group could still decrypt.

Correct execution is a separate concern. A computer could omit a ballot and still return a ciphertext that decrypts normally. A suitable [zero-knowledge proof](https://www.nervos.org/knowledge-base/zero_knowledge_proofs) can show that the result came from the specified calculation and inputs while keeping those inputs secret.

For a vote, the intended public output might be just the final count. For an auction, it might be the winner and payment. Deciding what to reveal is as important as keeping inputs encrypted.

## Frequently asked questions

### Is homomorphic encryption available today?

Yes. Libraries such as Microsoft [SEAL](https://github.com/microsoft/SEAL#homomorphic-encryption) and [OpenFHE](https://github.com/openfheorg/openfhe-development) provide encrypted arithmetic. FHEVM supplies tools for building confidential blockchain applications.

### Does homomorphic encryption make an entire blockchain transaction private?

No. Encrypting values does not by itself hide addresses, timing or participant counts. A released result may also disclose information: in a small vote, someone who knows the other ballots can infer the remaining choice from the tally.
