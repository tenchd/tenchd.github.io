---
title: Amber long-term challenges
layout: page
hide: true
permalink: timestamp_longevity
---
# Technical Addendum: Extending the lifetime of secure timestamps

This page assumes the reader has strong technical knowledge and has read the Amber timestamping project [main page](timestamp_main) and [overview](timestamp_overview).

In the overview, I said: 

> Taken together, the Merkle tree file, the explanatory file, and the blockchain message comprise the secure timestamp of the corpus. That is to say, the inherently-timestamped, untamperable blockchain message certifies that the Merkle tree root and the explanatory file existed, and the Merkle tree certifies that each text existed. We can be sure of the timestamp as long as the following conditions hold:
1. The timestamped corpus, along with the Merkle tree and explanatory files, survives.
2. Finding a SHA256 hash collision remains computationally infeasible.
3. The blockchain message remains readable and provably unaltered (i.e., the blockchain is not edited in some kind of 51% attack).

Since the goal of secure timestamping is to preserve the digital historical record far into the future, you might naturally wonder how long these conditions will hold. 

Condition 1 is the requirement that the corpus and the timestamp files continue to exist. This is mostly outside Amber's scope, because ensuring that valuable data survives long into the future is a large and active area of research called [digital preservation](https://en.wikipedia.org/wiki/Digital_preservation). For the purposes of this discussion let's assume that this condition is met indefinitely<sup>[1](#myfootnote1)</sup>.

I'll explain to you how, under the right circumstances, we can actually retain a secure timestamp even after Condition 2 or Condition 3 no longer holds. We'll start with the simpler case, which is Condition 3.

## Preserving secure timestamps if the Bitcoin blockchain fails

Amber relies on the facts that the Bitcoin blockchain is consists of inherently timestamped transactions (allowing us to prove when some data existed), is resistant to tampering (preventing anyone from altering or deleting a timestamp message on the blockchain), and is widely accessible (meaning that anyone can verify a timestamp by looking at its message on the blockchain). If the blockchain ceases to exist for some reason, then Amber timestamps are no longer useful because you can't look up their blockchain messages to verify them. If it somehow becomes possible to tamper with the blockchain, then Amber timestamps are no longer useful because someone might edit the blockchain to delete a timestamp message, or change the apparent date and time it was written to the blockchain.

While the Bitcoin blockchain has persisted for 17 years and has resisted all attempts at tampering, there is no guarantee that it will always exist and remain secure. For instance, perhaps some day the value of Bitcoin crashes and everyone abandons the currency. Or maybe a new mathematical breakthrough reveals a subtle flaw in the design that can be exploited to tamper with the blockchain. Or maybe someone successfully executes a 51% attack. Or maybe the energy required to mine new blocks becomes too onerous and everyone moves to another, more energy-efficient, blockchain. There are lots of possibilities.

Any of these events would render the Bitcoin blockchain useless for verifying existing Amber timestamps. Luckily, there is a fairly simple and easy way to avoid this failure case. , provided some other suitably secure blockchain exists. Let's assume that such a 

We will use the fact that each block in the Bitcoin blockchain contains the SHA256 hash of the previous block in the chain. This is an important component of the blockchain's tamper-resistant design: changing any previous block implies that the hashes of all subsequent blocks must change. Another way to say this is that the hash of any block serves as a witness of all preceding blocks, in the same way that the root hash of a Merkle tree serves as a witness of each of its leaves.

This means that, if the Bitcoin blockchain is currently secure but we're worried it might later become vulnerable, we can easily timestamp it on the
TODO 

## Notes
<a name="myfootnote1">1</a>: There are some special cases where, if some of the corpus and timestamp files are lost (but some others survive), a partial timestamp can still be reconstructed. But for now I'm only focusing on cases where we can retain the entire functionality of the original timestamp.