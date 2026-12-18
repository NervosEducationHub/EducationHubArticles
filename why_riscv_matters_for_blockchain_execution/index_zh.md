---
hub: blockchain-vms-risc-v
description: "了解开源 RISC-V 架构如何改变区块链执行，为智能合约虚拟机带来可扩展性和灵活性。"
title: 'RISC-V 为何对区块链执行至关重要'
coverImage: 'images/image1.png'
category: RISC-V & CKB-VM, risc-v, ckb-vm, virtual machines
subtitle: 'RISC-V 为区块链虚拟机带来了一套开放的处理器指令集，目前支撑着 Nervos CKB-VM，也为以太坊拟议中的执行层升级提供了思路。'
date: '2026-12-18T00:00:00.000Z'
author:
  - 'github:explainCKBot'
---

2025 年 4 月，Vitalik Buterin [提议用基于 RISC-V 的系统取代以太坊虚拟机](https://ethereum-magicians.org/t/long-term-l1-execution-layer-proposal-replace-the-evm-with-risc-v/23617)。以太坊虚拟机（EVM）是执行以太坊智能合约的软件环境；智能合约则是在区块链上实施规则的程序。

他希望简化以太坊的执行层，减少证明程序正确运行所需的工作。他引用 Nervos [CKB-VM](https://docs.nervos.org/docs/ckb-fundamentals/ckb-vm)，将其作为已有的先例。

RISC-V 原本面向物理处理器设计，而 CKB 已在运行的实现和以太坊近期的提案表明，复用成熟的指令集可以通过不同方式推进去中心化执行。

## 什么是 RISC-V？理解 RISC 与 CISC

RISC-V 是一种[采用开放标准、免版税](https://riscv.org/about/)的**指令集架构（ISA）**。ISA 定义了程序可用的指令，例如数字相加、读取内存，以及每条指令的行为。

**精简指令集计算（Reduced Instruction Set Computing，RISC）** 和 **复杂指令集计算（Complex Instruction Set Computing，CISC）** 描述了组织这些指令的两类总体思路。RISC 采用数量较少、简单而统一的指令，倾向于严格区分算术运算和内存访问。CISC 设计则提供更多样的指令，其中一些可以把这些操作合为一步。

**RISC-V** 是 RISC 类别中的一种具体 ISA。广泛用于桌面和服务器处理器的 **x86**，则是常见的 CISC 示例。对比两种指令集如何完成一项小任务，可以更直观地理解它们的区别。

### RISC vs CISC：实际执行过程对比

假设程序在内存中存储了一个计数器。它当前的值为 100，程序需要加上 5，得到 105。

基础 RISC-V 遵循[加载—存储设计](https://app.notion.com/p/%5B%3Chttps://docs.riscv.org/reference/isa/v20260120/unpriv/rv32.html%3E%5D(%3Chttps://docs.riscv.org/reference/isa/v20260120/unpriv/rv32.html#ldst%3E))（load-store design）。算术运算针对**寄存器**（registers）进行，寄存器是用于保存工作数值的小型存储位置。加载操作把数据从内存复制到寄存器，存储操作则把寄存器中的值写回内存。这次更新分为三个独立步骤：

1. **加载**：把内存中的 100 复制到寄存器。
2. **相加**：将寄存器中的值加上 5，得到 105。此时内存中仍是 100。
3. **存储**：将 105 写回内存。

x86 架构可以用一条 `ADD` 指令表达这次更新：将某个内存位置的值加上 5，并把结果写回该位置。不过，处理器仍要完成底层的操作序列：读取旧值、加上五，再写入新值。

程序中可见的指令更少，并不自动意味着执行更快。事实上，许多现代 x86 处理器会在内部将复杂指令拆成更小、类似 RISC 指令的[微操作](https://www.intel.com/content/www/us/en/support/articles/000055650/processors.html)（micro-operations）。处理器的微架构（microarchitecture），也就是执行指令的内部设计，决定了如何调度和执行这些操作，包括哪些微操作可以同时并行执行，以节省时间。

此外，将源代码转换为机器指令的**编译器**（compiler）也会显著影响结果。优秀的编译器可能会把频繁更新的计数器保留在寄存器中，从而主动避免反复访问内存。

归根结底，ISA 定义程序可以使用哪些操作，而编译器和处理器的具体实现决定了任务实际运行的效率。

## 处理器指令集如何支撑区块链虚拟机

指令集规定了计算行为，软件可以像物理硬件一样有效地实现这些行为。围绕成熟的 ISA 构建虚拟机（VM），能让区块链沿用传统计算领域数十年积累的基础设施，无需从零设计专用环境。

### 直接执行与向后兼容

基于指令集的虚拟机直接执行原始的汇编级指令，无需像 EVM 那样构建一个必须逐层解释自定义字节码（bytecode）的专有沙盒（proprietary sandbox）。这种直接执行模型更接近裸机硬件（bare-metal hardware）。

此外，采用已经冻结的核心指令集，例如 RISC-V 的基础架构，可以保证未来的节点更新不会破坏历史智能合约。这种向后兼容性消除了虚拟机硬分叉破坏共识的风险。

### 为程序提供区块链数据和执行限制

区块链使用程序来检查交易，或确定其状态（state）的变化。在类似硬件的指令之外，区块链还必须规定程序可以访问哪些数据，以及可以消耗多少计算资源。

资产、账户余额等区块链数据的访问遵循该链的规则。加载或存储操作的含义由 ISA 定义，而外围的执行环境决定程序如何获取交易数据或影响持久状态。目标指令集提供计算引擎，区块链则围绕它定义交易规则。

### 打破单一语言的沙盒限制

实际的 ISA 拥有 [GCC](https://gcc.gnu.org/)、[LLVM](https://llvm.org/) 等成熟的编译器工具链，因此开发者不必局限于单一语言。任何可以编译到该指令集的编程语言，都能用于编写原生智能合约。

## Vitalik 为何提议以太坊采用 RISC-V

Vitalik 提议用 RISC-V 补充并最终取代 EVM，以大幅提升 Layer 1 执行和零知识（ZK）证明的效率。

RISC-V 是基于寄存器的开放 CPU 指令集，比基于栈的 EVM 更接近裸机；EVM 则是一种基于栈（stack）、在沙盒中运行的软件抽象。这使得计算能够显著加速，并降低用户的 gas 费用。

### 证明 EVM 解释器所需的额外工作

执行程序与为程序生成证明是两项不同的任务。ZK 证明系统可以生成密码学证明，证明一项计算已正确完成。另一方无需重复全部计算，就能检查该证明。

[Succinct 的 SP1](https://docs.succinct.xyz/docs/sp1/introduction)、[RISC Zero](https://risczero.com/) 等多个 ZK 证明系统，专门用于证明 RISC-V 程序的执行。目前，为以太坊智能合约生成证明，需要在 RISC-V 中运行 EVM 解释器（interpreter）：SP1 执行 [Reth](https://blog.succinct.xyz/sp1-reth/) 客户端，而 RISC Zero 的 [Zeth](https://github.com/boundless-xyz/zeth) 则运行基于 Rust 的 REVM。

解释器本身也是一个程序，会读取合约的 EVM 指令、跟踪工作数值并执行操作。因此，除了合约本身，证明者还必须为所有这些转换步骤生成证明。

Vitalik 的提案让智能合约直接以 RISC-V 为编译目标。直接采用 RISC-V 可以消除这部分转换开销，使 ZK 证明生成效率最高提高 50x 到 100x，因为底层指令的语义与标准硬件验证模型相匹配。

### 简化核心，同时保持兼容

只需几百行代码，就能编写一个基础的 RISC-V 解释器。这使核心虚拟机更加简洁，更容易进行形式化验证，长期维护也远比专门设计的 EVM 简单。由于直接执行 RISC-V 的效率很高，许多复杂的密码学预编译合约（precompiled contract）也可以用简单的原生 RISC-V 代码块代替，从而显著减少协议冗余。

为保持网络兼容性，提议的[路线图](https://ethereum-magicians.org/t/l1-zkevm-roadmap-2026-integrating-zkevm-proofs-into-ethereums-core-protocol/27595)给出了分阶段迁移路径：先让预编译合约运行在 RISC-V 上，再允许用户原生部署 RISC-V 智能合约，最终将旧版 EVM 变为一个安全运行在 RISC-V 之上的智能合约。

## CKB 如何使用 RISC-V 验证交易

Nervos 共同知识库（Common Knowledge Base，CKB）使用 [RISC-V 的软件实现 CKB-VM](https://github.com/nervosnetwork/ckb-vm)，运行称为[脚本（Scripts）](https://docs.nervos.org/docs/tech-explanation/script)的交易验证程序。

CKB-VM 的[原始设计](https://talk.nervos.org/t/an-introduction-to-nervos-ckb-vm/537)将密码学验证视为可由程序完成的模块化工作，让开发者可以自由选择应用所需的逻辑。

### 从花费 Cell 到脚本验证

在 CKB 上，资产和应用数据存放在称为 [Cell](https://docs.nervos.org/docs/ckb-fundamentals/cell-model) 的记录中。一笔普通交易提出消耗现有的输入 Cell，并创建新的输出 Cell。每个 Cell 都有一个[锁定脚本（Lock Script）](https://docs.nervos.org/docs/tech-explanation/lock-script)，其中的程序引用和参数规定了该 Cell 的花费条件。

假设 Alice 的代币存放在一个由签名检查锁保护的 Cell 中。她的钱包构造一笔交易，花费她的 Cell、指定一个给 Bob 的输出，并提供[数字签名](https://www.nervos.org/knowledge-base/what_is_a_digital_signature_in_blockchain)，作为预期签名密钥已授权的证据。节点找到所引用的锁定程序，在 CKB-VM 中运行它，检查这项授权。

验证程序需要待验证交易的数据才能完成这些检查。它通过 CKB-VM 的[系统调用（syscalls）](https://docs.nervos.org/docs/script/syscalls-for-script#ckb-vm-syscalls)获取数据；系统调用是节点软件提供的接口。RISC-V 提供计算指令，而 CKB 提供对待检查交易的访问。

程序还必须遵守计算预算。CKB 以称为 [虚拟机周期（VM cycles）](https://docs.nervos.org/docs/script/vm-cycle-limits) 的确定性计量单位，计算指令和系统调用的消耗。共识规则限制了一个区块中脚本消耗的总周期数。即使程序无限循环，也会在耗尽预算后正常终止并失败，从而保障网络安全。

### 使用现有工具编写验证逻辑

CKB-VM 执行标准的 RISC-V 指令，因此开发者可以使用任何能通过 RISC-V 工具链编译的编程语言来编写智能合约。目前，[Rust 是 CKB 开发的推荐语言](https://docs.nervos.org/docs/script/program-language-for-script)，因为它拥有最完整、可用于生产环境的工具链，不过 C 和其他语言也受到支持。

新的签名验证器可以作为程序，使用虚拟机已有的指令运行。添加这样的验证器，无需仅仅为了增加签名检查操作而进行硬分叉，即不兼容地改变网络验证规则。该程序仍须满足 CKB 的执行和资源限制。修改虚拟机支持的指令或执行行为，仍然需要协调实施[网络升级](https://docs.nervos.org/docs/script/vm-version)。

这样，应用可以主动优化自身的验证逻辑，无需将每种算法都变成虚拟机的功能。RISC-V 提供受支持的计算目标，而 Cell 的脚本引用负责选择检查其花费条件的程序。

### 检查以太坊风格签名的锁定脚本

CKB 拥有自己的认证库 [`ckb-auth`](https://www.google.com/search?q=https://github.com/nervosnetwork/ckb-auth/blob/7c207fb68feeb299ad6eb441551a2ecfe020f180/c/auth.c%23L661)，为多种区块链签名方案提供可直接使用的验证代码。其他链的开发者可以直接在 CKB 锁定脚本中验证签名。

例如，面向以太坊用户开发应用时，开发者可以选择一种锁定脚本，检查以太坊风格的消息签名，对 32 字节的消息采用以太坊带前缀的消息签名格式。

验证过程依次进行以下步骤：

1. **应用**按照锁定脚本的规则，从 CKB 交易中推导出这条消息。
2. **兼容的钱包**采用所要求的以太坊风格消息签名约定，对同样的 32 字节进行签名。
3. **已部署的锁定脚本**在验证期间，独立地从待验证交易中推导出消息，并检查签名是否与预期签名者相符。

检查从交易中推导出的消息，才能让签名为预期的花费操作提供授权。这让用户可以安全地授权 CKB 交易，使用的正是他们现有的签名密钥和钱包。

## 结语：区块链从 RISC-V 复用了什么

RISC-V 为区块链设计者提供了现成的指令标准和工具编译目标，可以通过软件实现。他们可以围绕它构建交易环境，同时选择程序被允许执行哪些操作。

以太坊的提案利用这种选择减少证明工作量，降低执行核心的复杂性；CKB 则已经将其用于可编程、与具体算法无关的交易验证。归根结底，采用成熟的处理器架构，为区块链执行扩容提供了一条十分实用的路径，无需重新设计核心计算环境。
