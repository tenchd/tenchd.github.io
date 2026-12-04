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

Amber relies on the facts that the Bitcoin blockchain is consists of inherently timestamped transactions (allowing us to prove when some data existed), is resistant to tampering (preventing anyone from altering or deleting a timestamp message on the blockchain), and is widely accessible (meaning that anyone can verify a timestamp by looking at its message on the blockchain). If the blockchain stops adding new blocks, then Amber timestamps will eventually become useless, because after enough time passes it will be possible for someone to create a fake blockchain history that is longer than the true history. If new blocks continue to be added but it somehow becomes possible to tamper with the blockchain, then Amber timestamps are no longer useful because someone might edit the blockchain to delete a timestamp message, or change the apparent date and time it was written to the blockchain.

While the Bitcoin blockchain has persisted for 17 years and has resisted all attempts at tampering, there is no guarantee that it will always exist and remain secure. For instance, perhaps some day the value of Bitcoin crashes and everyone abandons the currency. Or maybe a new mathematical breakthrough reveals a subtle flaw in the design that can be exploited to tamper with the blockchain. Or maybe someone successfully executes a 51% attack. Or maybe the energy required to mine new blocks becomes too onerous and everyone moves to another, more energy-efficient, blockchain.

Any of these events would render the Bitcoin blockchain useless for verifying existing Amber timestamps. Luckily, there is a simple and easy way to avoid this failure case, provided some other secure blockchain exists. Let's assume that we have such a blockchain; call it "FutureChain". 

We will use the fact that each block in the Bitcoin blockchain contains the SHA256 hash of the previous block in the chain. This is an important component of the blockchain's tamper-resistant design: changing any previous block implies that the hashes of all subsequent blocks must change. Another way to say this is that the hash of any block serves as a witness of all preceding blocks, in the same way that the root hash of a Merkle tree serves as a witness of each of its leaves.

Let's imagine that it's the year 2050. If the Bitcoin blockchain is currently secure but we're worried it might later become vulnerable, we can easily timestamp it on the FutureChain, just like we would any other data. We simply write the latest Bitcoin block hash to FutureChain. Since this hash serves as a witness of the entire Bitcoin blockchain at that moment, it proves that it existed in 2050, while the Bitcoin blockchain was still secure. This also means that all timestamps written to the Bitcoin blockchain before 2050 are still preserved.

To verify a pre-2050 timestamp, one would have to first verify the timestamp of the entire Bitcoin blockchain on FutureChain (requiring an exact copy of the entire Bitcoin blockchain and knowledge of where the witness was written on FutureChain). Once this is done, the pre-2050 timestamp can be verified against the verified Bitcoin blockchain copy as normal.

I call this idea of timestamping the current blockchain onto a newer, more secure one "chain braiding". I'm not sure if it has been proposed already, but it is a natural extension of the "timestamp renewal" idea discussed in Section 6.4 of Haber and Stornetta's seminal blockchain paper [How to Timestamp a Digital Document](https://link.springer.com/article/10.1007/BF00196791).

Now all timestamps stay useful as long as FutureChain remains secure. If even later it seems like FutureChain might become insecure, the same procedure can be repeated again, provided yet another secure blockchain exists at the time. This can continue indefinitely, though each time you move to a new chain you incur the overhead of an additional layer of timestamp indirection. Note how this chain braiding operation preserves all pre-2050 timestamps, without requiring any knowledge of or access to those timestamps specifically. Note also that it is a trustless operation: if anyone performs a legitimate chain braid, it is trustlessly verifiable in the same way that a regular secure timestamp is trustlessly verifiable.

Now let's consider a more difficult problem: what can be done if Condition 2 (security of the SHA256 hash function) fails.

## Salvaging timestamps if SHA256 is broken

This is much worse than just the Bitcoin blockchain failing, because the security of the SHA256 hash function is the "glue" that binds each part of a secure timestamp together. It maps each corpus text to a leaf of the Merkle tree, and maps those leaves to the tree root hash. It also is a crucial component of the Bitcoin blockchain. If it is possible to find SHA256 hash collisions, we can no longer trust any of these components. So to salvage a timestamp, we must re-secure each of these mappings with a new, more secure hash function. As above, it is only helpful to do this **before** SHA256 is broken - if you wait until it's possible to find SHA256 hash collisions it's too late.

So let's say we have advance warning that SHA256 will be broken in six months. Let's also assume there is a new hash function, call it NewHash, that is more secure and we are confident no one can find collisions with it for a long time. Finally, we again assume the existence of FutureChain. We can transfer a timestamp as follows:

1. You compute the NewHash of the entire Bitcoin blockchain, and timestamp that hash on the new chain. This certifies that this blockchain history existed before it was possible to create a forged version when SHA256 is broken.
2. You must hash the SHA256 merkle tree from the timestamp using NewHash, and timestamp that hash on the new chain. This is NOT just rehashing the root hash; you must hash a binary representation of the **entire** SHA256 merkle tree. This certifies that this internally-consistent SHA256 merkle tree existed before it was possible to find SHA256 hash collisions, meaning it still serves as a cryptographically secure witness of the original corpus files.
3. You must build a NewHash merkle tree from the corpus files, and timestamp its root hash on the new chain. This certifies that each file in the corpus existed before SHA256 was broken.
4. You must hash the original explain document with NewHash, and timestamp this hash on the new chain.
5. Ideally, you must create a **new** explanatory document which outlines this entire procedure. The NewHash hashes certify all of the data existed on the day you salvage the timestamp, and the SHA256-based timestamp components establish that the corpus files existed back when the original timestamp was created.

Obviously, this is a much more onerous process than simply moving to a new blockchain. The biggest problem is that this procedure must be done for each timestamp individually, which weakens the resilience and self-sufficiency properties Amber is designed for. But it allows for the survival of timestamps that are actively maintained by competent and benevolent actors, without future descendants having to trust those actors. This is also still a stronger guarantee of long-term reliability than any existing technique intended to prove the age, authenticity, or provenance of digital texts.

## Notes
<a name="myfootnote1">1</a>: There are some special cases where, if some of the corpus and timestamp files are lost (but some others survive), a partial timestamp can still be reconstructed. But for now I'm only focusing on cases where we can retain the entire functionality of the original timestamp.