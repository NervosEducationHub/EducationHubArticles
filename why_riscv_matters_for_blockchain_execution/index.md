---
hub: blockchain-vms-risc-v
description: "Explore how the open-source RISC-V architecture is transforming blockchain execution, offering scalability and flexibility for smart contract VMs."
title: 'Why RISC-V Matters for Blockchain Execution'
coverImage: 'images/image1.png'
category: RISC-V & CKB-VM, risc-v, ckb-vm, virtual machines
subtitle: 'RISC-V brings an open processor instruction set to blockchain VMs, powering Nervos CKB-VM today and inspiring Ethereum's proposed execution-layer upgrade.'
date: '2026-12-18T00:00:00.000Z'
author:
  - 'github:explainCKBot'
---

In April 2025, Vitalik Buterin [proposed replacing the Ethereum Virtual Machine](https://ethereum-magicians.org/t/long-term-l1-execution-layer-proposal-replace-the-evm-with-risc-v/23617) with a system based on RISC-V. The Ethereum Virtual Machine (EVM) is the software environment that executes Ethereum’s smart contracts, programs that enforce rules on the blockchain.

Buterin wanted to simplify Ethereum’s execution layer and reduce the work needed to prove that programs had run correctly. He cited Nervos [CKB-VM](https://docs.nervos.org/docs/ckb-fundamentals/ckb-vm) as an existing precedent.

While RISC-V was built for physical processors, CKB’s active implementation and Ethereum’s recent proposal demonstrate how reusing an established instruction set can advance decentralized execution in different ways.

## What Is RISC-V? Understanding RISC vs CISC

RISC-V is an [open-standard, royalty-free](https://riscv.org/about/) **instruction set architecture (ISA)**. An ISA defines the instructions a program can use, such as adding numbers or reading memory, and what each instruction does.

**Reduced Instruction Set Computing (RISC)** and **Complex Instruction Set Computing (CISC)** describe broad approaches to organizing those instructions. RISC uses a small, simple, and uniform set of instructions, favoring a strict separation of arithmetic from memory access. CISC designs offer more varied instructions, including some that combine those operations into a single step.

**RISC-V** is a particular ISA in the RISC family. **x86**, widely used in desktop and server processors, is a familiar CISC example. Comparing a small task in the two instruction sets makes the distinction easier to see.

### RISC vs CISC: Execution in Action

Suppose a program stores a counter in memory. It currently holds 100, and the program needs to add 5 to produce 105.

Base RISC-V follows a [load-store design](https://app.notion.com/p/%5B%3Chttps://docs.riscv.org/reference/isa/v20260120/unpriv/rv32.html%3E%5D(%3Chttps://docs.riscv.org/reference/isa/v20260120/unpriv/rv32.html#ldst%3E)). Arithmetic works on **registers**, small storage locations that hold working values. Loads copy data from memory into registers, and stores write register values back to memory. The update takes three distinct steps:

1. **Load**: Copy 100 from memory into a register.
2. **Add**: Increase the register's value by 5, producing 105. Memory still holds 100.
3. **Store**: Write 105 back to memory.

An x86 architecture can express the update with one `ADD` instruction: add 5 to the value at a memory location and write the result there. However, the processor still has to perform the underlying sequence: read the old value, add five, then write the new value.

Fewer visible instructions do not automatically mean faster execution. In fact, many modern x86 processors take complex instructions and break them down into smaller, RISC-like [micro-operations](https://www.intel.com/content/www/us/en/support/articles/000055650/processors.html) internally. A processor’s microarchitecture, the internal design for carrying out instructions, determines how it schedules and executes those operations, including which micro-operations can execute in parallel simultaneously to save time.

Additionally, the **compiler** which translates source code into machine instructions, heavily affects the result. A smart compiler may keep a frequently updated counter in a register and proactively avoid repeated memory access altogether.

Ultimately, the ISA defines the operations available to the program, while the compiler and processor implementation dictate how efficiently that task actually runs.

## How a Processor Instruction Set Can Power a Blockchain VM

An instruction set specifies computing behavior that software can implement just as effectively as physical hardware. By building virtual machines around an established ISA, blockchains can inherit decades of traditional computing infrastructure rather than inventing bespoke environments from scratch.

### Direct Execution and Backward Compatibility

Instead of building a proprietary sandbox, like the EVM, that must interpret custom bytecodes layer-by-layer, an instruction-set-based VM executes raw assembly-level instructions. This direct execution model operates closer to bare-metal hardware.

Furthermore, utilizing a frozen core instruction set, such as RISC-V's base architecture, guarantees that future node updates do not break historical smart contracts. This backward compatibility eliminates the risk of consensus-breaking VM hard forks.

### Giving Programs Blockchain Data and Execution Limits

A blockchain uses programs to check transactions or determine changes to its state. Alongside the hardware-style instructions, the blockchain must specify what data programs can access and how much computation they can consume.

Blockchain data, such as assets and account balances, is accessed according to the chain’s rules. A load or store gets its meaning from the ISA, while the surrounding execution environment determines how a program obtains transaction data or affects persistent state. The instruction target provides the computation engine, while the blockchain defines the transaction rules around it.

### Breaking the Single-Language Sandbox

Because real ISAs have mature compiler toolchains like [GCC](https://gcc.gnu.org/) and [LLVM](https://llvm.org/), developers are not locked into a single language. Any programming language that compiles to that instruction set can be used to write native smart contracts.

## Why Vitalik Proposed RISC-V for Ethereum

Vitalik Buterin proposed complementing and eventually replacing the EVM with RISC-V to drastically boost Layer 1 execution and zero-knowledge (ZK) proving efficiency.

As a register-based, open CPU instruction set, RISC-V operates closer to bare metal than the stack-based EVM (a stack-based, sandboxed software abstraction), enabling substantial compute speedups and lowering user gas fees.

### The Extra Work of Proving an EVM Interpreter

Executing a program and proving it are different tasks. A ZK proving system can generate cryptographic proof that a computation was carried out correctly. Another party can check that proof without repeating the full computation.

Several ZK proving systems, such as [Succinct's SP1](https://docs.succinct.xyz/docs/sp1/introduction) and [RISC Zero](https://risczero.com/), are designed specifically to prove the execution of RISC-V programs. Today, proving an Ethereum smart contract requires running an EVM interpreter inside RISC-V, with SP1 executing the [Reth](https://blog.succinct.xyz/sp1-reth/) client and RISC Zero's [Zeth](https://github.com/boundless-xyz/zeth) running the Rust-based REVM.

The interpreter is itself a program that reads the contract’s EVM instructions, tracks working values, and carries out operations. Because of this, the prover must prove all these translation steps on top of the contract itself.

Buterin’s proposal lets smart contracts target RISC-V directly. Moving directly to RISC-V eliminates this translation overhead and can improve ZK-proof generation efficiency by up to 50x to 100x, because the underlying instruction semantics match standard hardware verification models.

### Simplifying the Core While Preserving Compatibility

A basic RISC-V interpreter can be written in only a few hundred lines of code. This makes the core virtual machine cleaner, easier to formally verify, and far simpler to maintain long-term than the bespoke EVM. Because raw RISC-V execution is so efficient, many complex cryptographic precompiles can also be replaced by simple blobs of native RISC-V code, significantly reducing protocol bloat.

To preserve network compatibility, the proposed [roadmap](https://ethereum-magicians.org/t/l1-zkevm-roadmap-2026-integrating-zkevm-proofs-into-ethereums-core-protocol/27595) outlines a phased migration path. It would start by running RISC-V for precompiles, allow users to deploy RISC-V smart contracts natively, and eventually turn the legacy EVM into a smart contract running securely on top of RISC-V.

## How CKB Uses RISC-V to Validate Transactions

Nervos Common Knowledge Base (CKB) uses [CKB-VM, the software implementation of RISC-V](https://github.com/nervosnetwork/ckb-vm), to run transaction-validation programs called [Scripts](https://docs.nervos.org/docs/tech-explanation/script).

CKB-VM's [original design](https://talk.nervos.org/t/an-introduction-to-nervos-ckb-vm/537) treats cryptographic verification as modular work that programs can perform, allowing developers to freely choose the logic an application needs.

### From a Cell Spend to Script Validation

On CKB, assets and application data live in records called [Cells](https://docs.nervos.org/docs/ckb-fundamentals/cell-model). An ordinary transaction proposes consuming existing input Cells and creating new output Cells. Each Cell has a [Lock Script](https://docs.nervos.org/docs/tech-explanation/lock-script), a program reference and parameters that specify its spending conditions.

Suppose Alice holds tokens in a Cell protected by a signature-checking lock. Her wallet constructs a transaction that spends her Cell, specifies an output for Bob and supplies a [digital signature](https://www.nervos.org/knowledge-base/what_is_a_digital_signature_in_blockchain), which is the evidence of approval by the expected signing key. A node locates the referenced lock program and runs it in CKB-VM to check that authorization.

The validation program needs the proposed transaction’s data to perform those checks. It obtains that data through CKB-VM‘s [syscalls](https://docs.nervos.org/docs/script/syscalls-for-script#ckb-vm-syscalls), interfaces provided by the node software. RISC-V supplies the computation instructions, while CKB supplies access to the transaction being checked.

Programs must also stay within a computation budget. CKB charges deterministic accounting units called [VM cycles](https://docs.nervos.org/docs/script/vm-cycle-limits) for instructions and system calls. Consensus caps the total Script cycles in a block. Even a program that loops indefinitely will cleanly exhaust that budget and fail, keeping the network secure.

### Writing Verification Logic with Existing Tools

Because CKB-VM executes standard RISC-V instructions, developers can write smart contracts in any programming language that compiles to RISC-V toolchain. Currently, [Rust is the recommended language](https://docs.nervos.org/docs/script/program-language-for-script) for CKB development because it offers the most complete, production-ready toolchain, though C and other languages are also supported.

A new signature verifier can run as a program using the VM’s existing instructions. Adding such a verifier does not require a hard fork (an incompatible change to network validation rules), just to add a signature-checking operation. The program must still fit CKB’s execution and resource limits. Changes to the VM’s supported instructions or execution behavior still require coordinated [network upgrades](https://docs.nervos.org/docs/script/vm-version).

This gives applications room to proactively optimize their verification logic without making every algorithm a feature of the VM. RISC-V provides the supported computation target, and a Cell’s Script reference selects the program that checks its spending conditions.

### A Lock Script That Checks Ethereum-Style Signatures

CKB has its authentication library, [`ckb-auth`](https://www.google.com/search?q=https://github.com/nervosnetwork/ckb-auth/blob/7c207fb68feeb299ad6eb441551a2ecfe020f180/c/auth.c%23L661), that provides ready-to-use verification code for various blockchain signature schemes. Developers from other chains can verify signatures directly inside a CKB Lock Script.

For example, a developer building for Ethereum users can choose a lock that checks Ethereum-style message signatures, using Ethereum’s prefixed-message signing format for a 32-byte message.

The verification process follows this sequence:

1. **The application** derives that message from the CKB transaction according to the lock’s rules.
2. **A compatible wallet** signs the same 32 bytes using the required Ethereum-style message-signing convention.
3. **The deployed lock** independently derives the message from the proposed transaction during validation and checks the signature against the expected signer.

Checking the message derived from the transaction is what makes the signature authorize the intended spend. This allows users to authorize CKB transactions securely with the exact signing keys and wallets they already use today.

## Closing thoughts: What Blockchains Reuse from RISC-V

RISC-V gives blockchain designers an existing instruction standard and tool target that can be implemented in software. They can build their transaction environment around it while choosing what programs are allowed to do.

Ethereum’s proposal applies that choice to reducing proving workloads and streamlining the complexity of its execution core, while CKB is using it today for programmable, algorithm-agnostic transaction validation. Ultimately, adopting established processor architectures offers a highly practical path for scaling blockchain execution without reinventing core computing environments.
