---
hub: blockchain-cryptography
description: "了解哈希与加密的区别、两者如何保护数据，以及在应用和区块链中何时应使用哪一种。"
title: "哈希与加密：关键区别详解"
coverImage: 'images/image1.png'
category: Core Cryptographic Primitives or Cryptography in Practice
subtitle: "加密将数据锁定，持有密钥便可还原；哈希则生成单向的数字指纹，用于验证应用和区块链中的数据完整性。"
date: '2026-12-30T00:00:00.000Z'
author:
  - 'github:explainCKBot'
---

每当你登录账户、发送私密消息或验证区块链交易时，加密和哈希都在幕后保护你的数据安全。两者常被混淆，但工作方式不同，实现的安全目标也不同。

## 什么是加密？

加密是一个双向过程，将明文信息（plaintext）打乱，转换为密文信息（ciphertext）。只有持有匹配密钥的获授权者，才能解密并还原原始消息。

管理这些密钥主要有两种方式：

**对称加密（symmetric encryption）** 使用同一个共享密钥来加密和解密数据，常用于保护存储的文件和网络流量。

**非对称加密（asymmetric encryption）** 使用一对密钥：任何人都可以用[公钥](https://www.nervos.org/knowledge-base/what_is_public_key_cryptography)加密消息，而接收者将私钥保密，用它解密消息。

## 什么是哈希？

哈希是一个单向过程，将任意数据输入[哈希函数](https://www.nervos.org/knowledge-base/what_is_a_hash_function)，生成一串较短、长度固定的字符，称为哈希值或摘要（digest）。无论输入哈希工具的是一个密码还是一整部小说，输出的长度始终完全相同，就像独一无二的数字指纹。

相同输入总会生成完全相同的哈希值，因此这种指纹很适合用来验证数据完整性。即使只修改原始文件中的一个逗号或一个字母的大小写，也会生成完全不同的哈希值，让你立即发现数据是否遭到修改或篡改。

哈希值虽然起着唯一标识符的作用，但数学上并不保证每个值都独一无二。当两个不同输入生成相同哈希值时，就发生了**碰撞**（collision）。由于无限多种可能的输入映射到有限个固定长度的输出，碰撞在理论上必然存在。因此，安全的密码学哈希函数在设计上要让寻找碰撞在实践中几乎不可能。

## 哈希 vs 加密区别一览

一种方法旨在通过可逆过程保护隐私，另一种则用于持久的验证，因此它们在密钥使用、输入大小处理和输出生成方面有所不同：

| **特性**     | **加密**                   | **哈希**                     |
| ------------ | -------------------------- | ---------------------------- |
| **方向**     | 双向，持有密钥便可逆向还原 | 单向（不可逆）               |
| **主要目标** | 机密性：保守秘密           | 完整性：检查变化并验证真实性 |
| **密钥要求** | 使用密钥加密和解密         | 生成哈希值不需要密钥         |
| **输出大小** | 取决于数据大小和加密方案   | 由所选函数或输出设置固定     |
| **常见算法** | AES、RSA                   | SHA-256、BLAKE3、Argon2      |

## 什么时候该使用哪一种？

在实际应用中，选择哪一种取决于系统的需求：是需要恢复原始信息，还是在不暴露信息的情况下验证它。

需要让数据保持私密，并在之后取回时，应选择加密。网站用加密保护你在结账时输入的信用卡号，消息应用用它确保私密聊天只有你和接收者可读，笔记本电脑则用它在设备被盗时保护个人文件。

需要比较数据时，应选择哈希。下载软件时，按照开发者指定的方法计算哈希值，再与开发者提供的可信预期值进行比较。你创建账户时，网站会对密码进行哈希处理；登录时，再对你输入的内容计算哈希值，检查两个指纹是否匹配，这意味着网站从不存储你的真实密码。

## 区块链如何使用哈希与加密

公有区块链需要让交易历史公开、可验证，同时保护用于授权交易的秘密密钥。为此，网络在哈希和加密之间分配不同工作。

在比特币和以太坊等公有区块链上，普通交易记录完全透明，每个节点都能独立检查并验证它们。对公开账本加密会隐藏这些数据，使网络无法验证系统状态。因此，区块链大量依赖**哈希**，例如比特币的 [SHA-256](https://www.nervos.org/knowledge-base/sha256_most_used_hash_function) 和以太坊的 [Keccak-256](https://www.nervos.org/knowledge-base/what_is_keccak256)，来组织交易，将其固定在可显露篡改痕迹的历史记录中，同时不隐藏内容。

区块链将交易记录组成区块，每个区块都包含一个**区块头**（block header），它是对区块元数据和交易承诺的简要概括。每个新区块头都包含前一个区块头的哈希值，按时间顺序将它们连接起来。由于先前交易中哪怕一个微小细节的改变都会改变其哈希值，任何篡改都会破坏后续哈希值之间的匹配链条。这会暴露改动，使网络的共识规则能够拒绝无效历史。

哈希保护公开账本，**加密**也在区块链生态中发挥着重要作用，承担不同的工作，包括：

- **钱包安全：** 钱包应用在本地使用对称加密，通过密码或 PIN 保护设备上的私钥和[助记词](https://www.nervos.org/knowledge-base/seed_phrases)。
- **专用隐私层：** 标准公开账本保持透明，而许可制企业链、加密内存池（mempools）或隐私保护层会使用加密来隐藏敏感载荷。

### Nervos CKB 如何使用密码学

Nervos CKB 对这些密码学基础组件采用[不绑定特定密码算法（crypto-agnostic）](https://www.nervos.org/knowledge-base/blockchain_crypto_agility)的设计。脚本（Script，类似于智能合约）在 [CKB-VM](https://www.nervos.org/knowledge-base/comparing_blockchain_virtual_machines#user-content-section-6) 中运行；这是一个基于开放的 [RISC-V](https://www.nervos.org/knowledge-base/what_is_riscv) 指令集构建的虚拟机，因此开发者不受硬编码的哈希函数或密码学原语（cryptographic primitives）限制。他们可以在虚拟机的限制范围内，将自定义哈希算法、隐私方案或[后量子密码算法（post-quantum cryptographic algorithms）](https://www.nervos.org/knowledge-base/comparison_of_post_quantum_cryptographic_algorithms)部署为脚本代码。

同时，CKB 也提供了经过实践检验的默认方案：

- [**BLAKE2b (ckbhash)](https://docs.nervos.org/docs/ckb-fundamentals/ckbhash):** 作为 CKB 主要的 256 位哈希函数，用于交易 ID、Cell 数据哈希、脚本代码哈希以及区块状态承诺。
- [**Eaglesong](https://medium.com/nervosnetwork/the-proof-of-work-function-of-nervos-ckb-3cc8364464d9):** 一种定制、对硬件实现友好的[海绵哈希函数（sponge hash function）](https://en.wikipedia.org/wiki/Sponge_function)，专为 CKB 的工作量证明（Proof-of-Work）挖矿共识（[NC-Max](https://www.ndss-symposium.org/ndss-paper/auto-draft-255/)）设计。

- [**secp256k1](https://www.nervos.org/knowledge-base/secp256k1_a_key_algorithm) + Blake160:** CKB 默认系统[锁定脚本（Lock Script）](https://docs.nervos.org/docs/ecosystem-scripts/secp256k1_blake160_sighash_all)使用的标准花费检查程序。这一组合用于验证[数字签名](https://www.nervos.org/knowledge-base/what_is_a_digital_signature_in_blockchain)：先恢复签名者的公钥，将公钥哈希为缩短的 20 字节摘要（Blake160），再将该哈希值与 Cell 的花费条件进行匹配。

## 常见问题

### 哈希是一种加密吗？

不是。加密是一个双向过程，目的是锁定数据，以便之后用密钥解锁；哈希则是单向过程，将数据转换为固定长度的数字指纹，无法再将其转换回原始消息。

### 经过哈希处理的数据能被解密吗？

不能，哈希没有解密步骤。与加密不同，哈希将任意大小的输入映射为固定长度的摘要，不保留返回原始数据的数学路径。攻击者有时可以对数百万个常用词计算哈希值，直到找到匹配的指纹，从而猜出弱密码，但经过正确加盐（salting）处理的哈希值无法通过数学运算逆向还原。

### SHA-256 是加密还是哈希？

SHA-256 是密码学哈希函数，不是加密算法。它生成大小固定的指纹，没有解密密钥。

### 哈希和加密哪个更安全？

两者针对不同风险，因此没有哪一种在所有情况下都更安全。加密保护机密性，让数据保持秘密；哈希保护完整性，验证数据没有发生变化。让其中一种承担另一种的工作，原本的问题就仍然没有解决。
