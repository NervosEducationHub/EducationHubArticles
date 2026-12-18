---
hub: nervos-ckb
description: "AI as a force multiplier for those building on CKB; written for fans who drifted away."
title: 'CKB Made a Contrarian Bet. AI Is Making It Pay Off'
coverImage: 'images/image1.png'
category: Nervos CKB, AI
subtitle: "AI has shaken the blockchain world this year. It has joined the hacker's toolkit, probing everything from smart contracts to the people and systems that hold the keys, and AI-assisted research is testing the mathematical assumptions much of today's cryptography rests on. But for those building on CKB, AI has been something else: a force multiplier. The design that made CKB a difficult chain to build on is suddenly far easier to learn, and builders are proving it."
date: '2026-12-18T00:00:00.000Z'
author:
  - 'Brian Naughton'
---

If you looked at CKB a few years ago and walked away, no one could blame you. Building on it was hard. The ideas were unfamiliar, the tutorials were thin, and while Ethereum cycled through DeFi, NFTs and restaking, not much seemed to be happening on CKB.

But as 2026 comes to a close, it might be time for a second look. In March, Claw & Order, an AI agent hackathon for CKB, drew 22 projects. Sixteen came from CKBuilders, a program for developers new to CKB, and CKBuilders took first and second place. "Almost every community builder uses AI in some capacity," says Neon, founder and director of the [Nervos Community Catalyst](https://nervoscatalyst.org/), which runs CKBuilders. "It's almost indispensable at this point."

The community is growing, too. Claw & Order had [25 participants](https://talk.nervos.org/t/claw-order-hackathon-roundup/10154). Gone in 60ms, a July hackathon for [Fiber Network](https://www.fiber.world/), a payment network built on CKB, drew [about 100](https://talk.nervos.org/t/gone-in-60ms-fiber-infrastructure-hackathon-roundup/10561). The Fiber hackathon running now has already passed 200 registrations, Neon says.

AI is changing the game for CKB in particular, and the reason goes back to what made CKB hard in the first place.

## A steep hill to climb

Most smart contract platforms, Ethereum included, [work like a bank's ledger](https://www.nervos.org/knowledge-base/utxo_vs_account_based). Each account has a balance, and a contract is a program that updates those balances when you call it.

Developers learn one mental model: send a transaction, the contract runs, the numbers change. CKB works differently. Its architecture is inspired by Bitcoin's. Bitcoin tracks funds as individual [unspent transaction outputs, or UTXOs](https://www.nervos.org/knowledge-base/utxo_model_explained), each with its own spending conditions.

![State Transition in the Account Model VS the Cell Model](images/image2.png "state_transition_in_the_account_model_vs_cell_model")

Alice sends Bob 8 ZEN. On an account-based chain, the transaction updates their balances. On CKB, it uses up two of Alice's cells and creates new ones for Bob and for Alice's change, and each cell's rules decide whether that's allowed. Account diagram: Nervos knowledge base.

[CKB's Cell model](https://docs.nervos.org/docs/ckb-fundamentals/cell-model) is a generalized version of that idea. Each cell holds value, and can also hold data and code, along with its own rules for how it can be used. A transaction doesn't ask a contract to update a balance. It uses up some cells and creates new ones, and the cells' own rules decide whether that's allowed. As WuodOdhis, a CKBuilder, put it in [an article for the Nervos Knowledge Base](https://www.nervos.org/knowledge-base/your_ethereum_account_doesnt_exist), "Ownership on CKB is not a database record. It's a program."

For developers raised on Ethereum, that takes some rewiring. Xiaomao, who built Noir-CKB, a toolkit for zero-knowledge proofs on CKB, went from expecting smart contracts to work "more or less the way they do on Ethereum" to "thinking in state transitions that have to be verified rather than executed."

On account-based chains like Ethereum, a transaction authorizes a set of steps for the chain to run, and the end result depends on what the chain finds when it runs them. On CKB, as on Bitcoin, [a transaction states the end result the user wants](https://www.nervos.org/knowledge-base/what_are_blockchain_intents), and it either settles exactly as written or not at all. For developers, that means designing the outcome up front, instead of writing a program and trusting it to get there. That shift, [from running code to checking it](https://www.nervos.org/knowledge-base/difference_blockchain_computation_verification), takes a different mindset, and with most developers working on Ethereum-style chains, few have made it.

"The cell model is the hard part for a newcomer," says Telmo, who built the publishing platform Scryve on CKB. There are "no accounts, no contract storage," and "you build the whole transaction yourself."

Some things are genuinely harder on CKB. When many users need to change the same cell at once, like the pool behind a busy decentralized exchange, only one of them can go first, and there's no magic fix. What CKB offers instead is room to try new designs. Ethereum builds in its own idea of what a transaction is. CKB doesn't, so builders can invent their own.

That freedom cuts both ways. CKB is more like Linux than macOS: it gives builders almost complete freedom and far fewer conveniences. On other chains, many of the basics come ready-made. On CKB, builders often decide the basics themselves, from how a token behaves to which cryptography protects it.

So the slow start was real, and parts of the climb are still steep. CKB asked developers to unlearn accounts, think in cells, make far more decisions for themselves, usually write in Rust or C rather than Solidity, and do all of it with a fraction of Ethereum's tutorials and tooling.

## The big payoff

But the same design that made CKB hard is what makes it unusually capable, in three ways.

First, it can adapt. Because the rules for spending funds are code, developers can deploy new ones like they would a smart contract on Ethereum, with no network-wide upgrade. That's how a CKB wallet can let users approve payments with a fingerprint or face scan, with no seed phrase to write down. It's also how [a post-quantum signature scheme went live on CKB's mainnet in January 2026](https://www.nervos.org/knowledge-base/changing_the_locks_cryptos_troubled_migration_to_a_post_quantum_world), with no fork, while other networks are still setting target dates. For a chain built this way, the quantum threat is the perfect opportunity to show what that flexibility is for.

Second, no one needs permission to extend CKB. New features arrive as code anyone can deploy, not as upgrades a small group has to agree on and ship. Over time, that lets the base layer settle into maintenance, so CKB doesn't depend on any one team to keep adding to it. That's exactly what a blockchain should be. Every change to a base layer is a chance for something to break, and a base that's left alone gets more battle-tested with every year that passes. Even Vitalik Buterin now wants Ethereum's blocks, receipts and state to "[harden and not change for a hundred years](https://x.com/VitalikButerin/status/2130830849767829834)," once one last big round of changes lands in 2027–28. CKB was designed with that goal from the start, when it launched in 2019. New ideas, post-quantum security included, can arrive on top, where a mistake affects only the people who opted in, rather than the whole chain.

Third, CKB is general-purpose in a way most blockchains aren't. [Its virtual machine](https://www.nervos.org/knowledge-base/comparing_blockchain_virtual_machines) is built on [RISC-V](https://www.nervos.org/knowledge-base/what_is_riscv), an open standard used in real-world chips, rather than a blockchain-specific design, so developers aren't limited to the cryptography or languages selected at the start. That brings the open-ended potential of computers and software to a blockchain. On CKB, what gets built depends on what builders can imagine, not on what the protocol's designers chose to allow.

The design still rewards close study. Ren Zhang, who leads CKBA's research team, is formalizing the Cell model in an academic paper and has been struck by "how much academic novelty remains in the design, even years after its introduction."

CKB was built as the tortoise, not the hare. The bet was that a more flexible design would win in the long run, if builders could get over the learning curve. And AI is the force multiplier getting them over it.

## How AI flattens the curve

For a newcomer, the hard part of CKB was knowing what code to write, and why. Oluwaseun Ajao, who had never built on CKB before Claw & Order, says: "For me, the greatest benefit of AI isn't simply generating code. It's reducing the barrier to understanding a complex technology."

AI gives every builder a personal tutor that never gets tired of questions. Developers ask how cells differ from accounts, why a transaction failed, what an error code means. They work through ideas at their own pace instead of wading through dense documentation alone. And once they understand the model, AI helps them write code, even in languages they've never used.

There's a catch. Ethereum dominates the smart contract code AI models were trained on. "Models know far more Ethereum than CKB, so left alone they answer in accounts and storage, or with outdated APIs," Telmo says. Neon, whose team runs CKBuilders, says the models answer CKB questions much better than they did six months ago. But the community didn't wait for them to catch up.

## Teaching AI about CKB

In a bid to fix that gap, the people who know CKB best have wired their knowledge straight into the tools builders already use.

Jordan Mack, a longtime CKB developer and former member of the Nervos Foundation, now at Sōnami, built [CKB AI](https://ckb-ai.ckbdev.com/). It's a free tool that gives an AI assistant nearly 100 CKB documents written for machines to read, a connection to CKB's testnet, and checks that dry-run a transaction before it's sent.

Alongside it, CKBA's developer relations team published [ckb-dev-skills](https://github.com/nervosnetwork/ckb-dev-skills), which teaches coding agents how to build, test and deploy on CKB. JR, who built the Pocket Node CKB wallet, uses it as a "source of truth" for CKB code.

Then there's [CellScript](https://github.com/CellScript-Labs/CellScript), a programming language for CKB built by Arthur Zhang. Its compiler catches whole classes of mistakes, such as an asset being created or spent the wrong way, whoever wrote the code, and it comes with a tool that lets AI assistants read the compiler's reports.

Put together, a newcomer today gets something CKB developers didn't have until very recently: an assistant that speaks CKB.

## From JavaScript to Rust in two weeks

If you've been tempted to give CKB another try, Tung Luong's story should encourage you. Tung is a JavaScript developer from Vietnam who had never written a line of Rust, one of the main languages for CKB code, before joining CKBuilders' 12-week track.

By week two, working with Claude Code as a pair programmer, Tung had his first Rust program running on CKB's testnet. It was a [lock script](https://docs.nervos.org/docs/tech-explanation/lock-script), the code that decides who can spend a set of funds. Tung's script lets an app make small payments on a user's behalf: the user signs once, and the app can then pay on its own, but only within limits the chain itself enforces, such as how much per payment, to whom and how often.

AI didn't just write code. It explained the Cell model as Tung went, down to details like why each session needs at least 121 CKB for on-chain storage. And when Tung set several AI agents to attack the script "like an attacker would," one found a flaw that could have frozen the funds it protected. Tung fixed it before anyone hit it on the testnet.

Then Tung started brainstorming with Claude Code "about what else the same lock could do," and added pay-per-minute billing in week three and subscriptions in week four, both running on the script already deployed. Within a month, Tung's question had changed from how to make it work to what else it could do.

## The builders

Tung isn't an outlier. Across CKBuilders, three kinds of stories keep coming up.

**The newcomer.** Oluwaseun Ajao came from traditional software development with no experience of the Cell model. Instead of trying to absorb the documentation in one go, he used AI to ask questions, compare CKB's ideas with what he already knew, and connect the theory to real code. On an unfamiliar system, he says, "even knowing what questions to ask can be challenging." From a first contract on the testnet, he built PactAgent, which holds a client's payment and releases it in stages as each agreed piece of work is approved. It won Claw & Order. He's now building Klaveroq, a marketplace on the same foundations.

**The convert.** Xiaomao, the Ethereum developer who had to relearn smart contracts as checks rather than programs, now treats AI "as a research and review partner, not as an autopilot," and built Noir-CKB, an experimental toolkit, still on CKB's testnet, that lets a zero-knowledge proof, rather than a signature, decide what can happen to a cell.

**The veteran.** Wilfrid Okorie came from Bitcoin and didn't need AI to understand cells, which are "like an extension of UTXOs." But AI "has definitely helped me do things that are only possible because of the Cell model." Wilfrid is building [CKB IDL](https://talk.nervos.org/t/ls-idl-a-lock-script-interface-description-language-for-ckb-derive-validate-commit/10596), which lets a script publish a machine-readable description of how to use it. A fingerprint of that description is stored on-chain alongside the script's code, so anyone can check the description really belongs to that script instead of trusting whoever published it.

Newcomer, convert or veteran, the pattern is the same. AI shortens the climb, and once builders reach the top, CKB's design leaves them free to build whatever they like. TEX Labs, a five-person team from Hanoi in CKBuilders, finds that product development is now "increasingly limited not by technical capabilities, but by the quality of ideas." And where better to build than on a chain where the limit is your imagination, not the protocol itself?

So, if you walked away when the climb was steep and the ecosystem was struggling, now is a good time to come back, because CKB is thriving.

---

**Builders in this piece:** Tung Luong ([ckb-session-kit](https://github.com/luongthanhtung03/ckb-session-kit), [ckb-cycle-tools](https://github.com/luongthanhtung03/ckb-cycle-tools); [github.com/luongthanhtung03](https://github.com/luongthanhtung03)) · Oluwaseun Ajao ([PactAgent](https://github.com/Ajayfrizzy/pactagent); [github.com/Ajayfrizzy](https://github.com/Ajayfrizzy)) · Xiaomao (Noir-CKB; [github.com/wamimi](https://github.com/wamimi)) · Wilfrid Okorie (CKB IDL; [github.com/OWK50GA](https://github.com/OWK50GA)) · Telmo (Scryve; [github.com/specmeup](https://github.com/specmeup)) · JR ([Pocket Node](https://github.com/RaheemJnr/pocket-node); [github.com/RaheemJnr](https://github.com/RaheemJnr)) · Arthur Zhang (CellScript; [github.com/a19q3](https://github.com/a19q3)) · WuodOdhis ([KeyME](https://github.com/WuodOdhis/keyme); [github.com/WuodOdhis](https://github.com/WuodOdhis)) · TEX Labs ([CKBolt](https://github.com/Tech-Expansion/CKBolt); [github.com/Tech-Expansion](https://github.com/Tech-Expansion))
