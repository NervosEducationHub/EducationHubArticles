---
hub: blockchain-cryptography
description: "了解公钥和私钥如何用于加密、签名以及建立共享秘密值。"
title: "什么是公钥密码学？"
coverImage: 'images/image1.png'
category: Core Cryptographic Primitives, cryptography, public key cryptography, asymmetric cryptography
subtitle: '公钥密码学使用成对的公钥与私钥，在互联网和区块链系统中实现加密、数字签名以及密钥协商。'
date: '2026-12-01T00:00:00.000Z'
author:
  - 'github:explainCKBot'
---

**公钥密码学**（public key cryptography）也称**非对称密码学**（asymmetric cryptography），使用一对在数学上相互关联的密钥：可以公开的**公钥**和需要保密的**私钥**。不同的公钥方案使用这些密钥来加密数据、验证数字签名，或建立共享秘密值。

例如，他人可以用你的加密公钥向你发送机密消息，再由你用私钥解密。在签名方案中，你用签名私钥对数据签名，其他人则用对应的公钥检查签名。

一对密钥能做什么，取决于具体算法。用于签名的密钥并不一定适用于加密。

## **为什么要使用公钥和私钥？**

在对称加密（symmetric encryption）中，发送方和接收方使用同一个秘密密钥来加密和解密数据。如果双方已经共享密钥，这种方式很好用；但如果此前从未进行过安全通信，就会遇到如何建立安全连接的问题。

公钥方法让双方无需事先共享同一个秘密值，就能保护通信。它们还让其他人可以验证签名，而不必获得生成签名的能力。

只要方案及其参数是安全的，相关数学方法就能让软件生成匹配的密钥，同时使从公钥恢复私钥在计算上不可行。因此，公开公钥不会暴露只有对应私钥才能提供的能力。

## 公钥密码学有哪些用途？

以下三种用途赋予了密钥不同的角色。

| 用途                        | 公钥的作用                     | 私钥的作用                                                 |
| --------------------------- | ------------------------------ | ---------------------------------------------------------- |
| **公钥加密**                | 让他人可以为密钥所有者加密数据 | 让所有者可以解密数据                                       |
| **数字签名**                | 让他人可以验证签名             | 让所有者可以生成签名                                       |
| **Diffie–Hellman 密钥协商** | 双方各自向对方分享公开值       | 双方各自将自己的私有值与对方的公开值结合，计算出共享秘密值 |

### **加密：让消息保持机密**

假设 Alice 想给 Bob 发送一条私密消息。她采用合适的公钥加密方案，用 Bob 的公钥加密消息。Bob 再用自己的私钥解密得到的密文（ciphertext）。

Alice 无需知道 Bob 的私钥，也无需事先与他共享秘密值，就能为他加密消息。

不过，任何拥有 Bob 公钥的人都可以向他发送加密消息。单靠加密无法确定发送者是谁。要验证发送者身份，还需要数字签名等额外机制。

### **数字签名：检查已签名的数据**

[数字签名（digital signature）](https://www.nervos.org/knowledge-base/what_is_a_digital_signature_in_blockchain?utm_source=chatgpt.com)可以将数据与特定的签名密钥关联起来。签名者使用自己的私钥和待签名数据生成签名。

验证者使用三项输入来检查签名：数据、签名，以及对应的公钥。修改已签名数据，会使原签名无法通过验证。

例如，软件发布者可以对发布版本签名。拥有发布者可信公钥的用户，可以检查下载的文件是否与签名时的文件一致。

签名不会隐藏文件内容。它提供的是有关签名密钥和已签名数据完整性的证据。

### **密钥协商：建立共享秘密值**

**Diffie–Hellman** 等密钥协商（key-agreement）方法让双方能够计算出同一个秘密值，而不必通过网络传输这个秘密值。

Alice 和 Bob 各自生成一个私有值及其对应的公开值，然后交换公开值。Alice 将自己的私有值与 Bob 的公开值结合，Bob 则将自己的私有值与 Alice 的公开值结合。

双方通过计算得到相同的共享秘密值。在安全使用该方法的情况下，只能观察到公开值的窃听者无法在可行的计算成本内算出这个秘密值。

随后，双方的软件可以从这个秘密值派生出加密密钥。密钥协商提供秘密材料，再由独立的加密算法保护对话。

## 公钥密码学如何工作

公钥算法依赖数学上的单向函数：从私钥派生公钥很快，而逆向计算、从公钥恢复私钥在计算上不可行。

为了了解实际过程，假设 Alice 想在一条公有区块链上向 Bob 发送 10 个代币。网络中的每个节点都需要确认，这笔转账确实由 Alice 授权，而且金额在传输过程中没有被篡改，同时 Alice 始终无需透露私钥。

整个过程分为三个阶段：

**1. 密钥生成**

Alice 的钱包生成一个随机私钥，并运行单向算法，派生出与之匹配的公钥。她将私钥保密，公开公钥或由公钥派生的地址。

**2. 签名**

为了向 Bob 发送 10 个代币，Alice 的钱包将交易数据和她的私钥输入签名算法，生成一个唯一的数字签名。她将交易、签名和公钥广播到网络。

**3. 验证**

Bob 和网络中的其他节点使用交易数据、Alice 的签名和公钥，验证相关数学关系。如果签名匹配且数据未被修改，交易就会通过。

## 常见公钥算法

不同的公钥算法依赖不同的底层数学难题。

[**RSA（Rivest–Shamir–Adleman）**](https://en.wikipedia.org/wiki/RSA_cryptosystem) 支持加密和签名方案，两者采用不同的过程。其安全性取决于将一个巨大的合数分解为素因子的计算难度。

[**椭圆曲线密码学（ECC）**](https://en.wikipedia.org/wiki/Elliptic-curve_cryptography)是一类密码学方法，其中包括用于签名的[椭圆曲线数字签名算法（ECDSA）](https://www.nervos.org/knowledge-base/understanding_ECDSA)，以及用于密钥协商的[椭圆曲线 Diffie–Hellman（Elliptic-Curve Diffie–Hellman，ECDH）](https://en.wikipedia.org/wiki/Elliptic-curve_Diffie%E2%80%93Hellman)。ECC 用小得多的密钥就能达到与 RSA 相当的经典安全性，因此效率较高，广泛用于现代通信和区块链。

[**后量子密码学（Post-quantum cryptography，PQC）**](https://www.nervos.org/knowledge-base/comparison_of_post_quantum_cryptographic_algorithms)致力于开发能够抵御量子计算机（quantum computers）攻击的替代方案。这项工作有其必要性，因为能力足够强的量子计算机运行[肖尔算法（Shor's algorithm）](https://www.nervos.org/knowledge-base/shors_algorithm_explained)，就能破解传统的 RSA 和 ECC。这些后量子[替代方案](https://www.nervos.org/knowledge-base/comparison_of_post_quantum_cryptographic_algorithms)采用基于格、基于哈希、基于编码以及多变量等方法，各有不同的安全假设和实际取舍。

## 公钥密码学的实际应用

### 混合加密

与 [AES（高级加密标准）](https://www.nist.gov/publications/advanced-encryption-standard-aes)等对称加密算法相比，公钥运算的数学计算开销更大。对称加密算法使用同一个共享秘密密钥，可以高效加密大量数据。

为了兼得两者的优点，现代系统采用**混合加密（hybrid encryption）**：先依靠公钥密码学认证通信方身份并协商共享秘密值，再切换到对称加密，保护实际的数据载荷。

在通过证书认证的 [TLS（传输层安全）1.3 连接](https://www.rfc-editor.org/info/rfc8446/)中，公钥密钥协商用于建立共享材料，签名则用于认证服务器身份。连接建立后，由对称加密保护实际的网络流量。

### 区块链中的公钥密码学

公钥密码学在区块链中的一项核心用途，是让花费授权可以被公开验证。参与者用私钥对交易数据签名，节点或验证者再用对应的公钥检查签名。区块链的花费规则决定哪些密钥能够授权交易：来自无关密钥的有效签名，并不赋予花费资金的权利。

比特币在未花费交易输出（unspent transaction outputs，UTXO）中记录金额和花费条件。支付到公钥哈希（Pay-to-Public-Key-Hash，P2PKH）等常见格式，会记录一个 [RIPEMD-160](https://www.nervos.org/knowledge-base/what_is_ripemd160) 哈希值，其输入是公钥的 [SHA-256](https://www.nervos.org/knowledge-base/sha256_most_used_hash_function) 哈希值。花费时，[需要](https://developer.bitcoin.org/devguide/transactions.html#p2pkh-script-validation)公开与该哈希值匹配的公钥，以及由该密钥生成的有效签名。传统的比特币花费路径（传统格式和 SegWit v0）使用 [secp256k1](https://www.nervos.org/knowledge-base/secp256k1_a_key_algorithm) 曲线上的 ECDSA，而后来的 [Taproot（SegWit v1）密钥路径花费](https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki#taproot-key-path-spending-signature-validation)使用同一曲线上的 [Schnorr 签名（Schnorr signatures）](https://www.nervos.org/knowledge-base/schnorr_signatures)。

Nervos CKB 为称为 Cell 的数据记录附加花费条件，具体通过名为锁定脚本（lock scripts）的程序来实现。默认锁定脚本检查 [secp256k1](https://github.com/nervosnetwork/rfcs/blob/master/rfcs/0024-ckb-genesis-script-list/0024-ckb-genesis-script-list.md#secp256k1blake160) 曲线上的 ECDSA 签名，并确保签名密钥符合锁定脚本的要求。由于 [CKB 的虚拟机足够灵活](https://www.nervos.org/knowledge-base/comparing_blockchain_virtual_machines#user-content-section-6)，开发者可以部署自定义锁定脚本，实现完全不同的签名方案或多重签名配置。

## 结语

公钥密码学让人们无需透露私钥，就能保护消息、验证已签名数据，以及建立共享秘密值。安全的网络连接将这些能力与对称加密结合，而区块链则使用签名，让花费授权可以被公开验证。随着量子计算的发展，后量子方法尝试以不同的数学基础，保护这些能力免受新威胁。

## 常见问题

### 可以用公钥解密吗？

不可以。公钥只能加密数据或验证签名，不能解密密文。接收方需要使用对应的私钥来解密消息。一种常见误解是把验证数字签名称为“用公钥解密”，但密码学验证是独立的数学过程，用来检查数据完整性，而不是恢复隐藏的消息。

### AES 比 RSA 更好吗？

两者的作用不同，无法直接比较。AES 是对称算法，使用共享秘密值保护数据。RSA 是非对称算法，用于公钥加密和数字签名方案。现代系统使用混合加密，结合 RSA（或 ECC）来安全地建立连接，再用 AES 保护实际的数据载荷。

### 只有公钥就能加密吗？

可以。如果你拥有接收方适用于某种加密方案的公钥，就能加密发给对方的消息。加密软件还需要消息、方案参数，以及所需的随机性。不过，*仅*用于数字签名的公钥（例如 ECDSA 或 Ed25519 密钥）不能用来加密消息。

### 公钥密码学能抵抗量子攻击吗？

传统公钥算法（RSA 和 ECC）不具备量子抗性（quantum resistance）。不过，新一代后量子密码学（PQC）专门以抵御量子攻击为设计目标。对区块链而言，[密码敏捷性（crypto agility）](https://www.nervos.org/knowledge-base/blockchain_crypto_agility)关注系统如何采用替代方案。

### 钱包地址和公钥是一回事吗？

不是，两者的作用不同。公钥是从私钥经数学计算派生出的密码学编码，直接用于验证数字签名等运算。钱包地址通常包含公钥的哈希值，但其专门设计目的是便于分享以接收资金。[CKB 地址编码了锁定脚本](https://github.com/nervosnetwork/rfcs/blob/master/rfcs/0021-ckb-address-format/0021-ckb-address-format.md)，用于指定花费资金的条件。
