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

Condition 1 is the requirement that the corpus and the timestamp files continue to exist. This is mostly outside Amber's scope, because ensuring that valuable data survives long into the future is a large and active area of research called [digital preservation](https://en.wikipedia.org/wiki/Digital_preservation).

TODO