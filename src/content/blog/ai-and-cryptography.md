---
title: "AI found a quantum attack on post-quantum crypto. Don't panic yet."
description: "The new lattice result is real, and galactic. Nothing we actually use has been broken."
date: 2026-12-01
tags: ["ai", "cryptography"]
---

This week the headlines wrote themselves. An AI model had helped find a quantum algorithm that attacks the math behind the new post-quantum encryption standards, the same standards meant to protect us from quantum computers.

If you stopped at the first sentence, you could be forgiven for thinking the internet was about to fall over.

The rest of the story is quieter, and better. [A group of 21 cryptographers](https://cirg.org/statements/1/) who reviewed the work call the attack galactic. Even 2^1000 quantum operations would fall far short of what it would cost to run against the smallest keys in the standards. No machine we have, or are likely to have for a long time, can do that. Their advice is to keep migrating.

What changed is not our security today. It is who, or what, is doing the math.

I have started to think of AI, in this corner of the field, as a very fast junior cryptanalyst. It reads a mountain of papers, tries a lot of combinations, and occasionally comes back with something real. It still needs a senior person, and preferably a proof assistant, to say whether that something is actually a problem.

The junior has been useful for a while on the messy side of cryptography: not the clean math of a cipher, but the chips and the code that implement it.

A scheme can be fine on paper and still leak through a chip's power draw or electromagnetic noise. Machine-learning models have gotten good at reading those signals. In 2025, researchers used a neural network to [recover a key from a shuffled implementation of Kyber](https://eprint.iacr.org/2025/1956), the scheme now standardized as ML-KEM. That does not break Kyber. It breaks a leaky implementation of Kyber.

The same thing is happening in source code. In 2024, OSS-Fuzz-Gen used language models to write new fuzz tests and found a long-standing memory-safety bug in OpenSSL, [CVE-2024-9143](https://security.googleblog.com/2024/11/leveling-up-fuzzing-finding-more.html). OpenSSL rated it Low. This January, OpenSSL patched a High-severity bug in its CMS parsing, [CVE-2025-15467](https://www.openssl-library.org/news/secadv/20260127.txt), which it credited to Aisle Research. That is genuinely useful work. It is also not a certificate that the rest of the library is clean. AI finds bugs. It does not prove their absence.

The new part is theory.

The result published this week is a quantum algorithm for certain problems that sit under ML-KEM and ML-DSA, two of the post-quantum standards finalized in 2024. On paper, as you grow a particular parameter, the attack gets relatively cheaper than the ones we already knew about. In the standards we actually ship, that parameter stays fixed, and higher security comes from adding more components, not stretching that one. The speedup that looks exciting in the limit does not show up at the sizes anyone uses.

Cryptographers have a word for an algorithm like this: galactic. It is a faster route that only pays off once the problem is the size of a galaxy.

That is the opposite of the estimates I actually watch. A [2025 paper](https://arxiv.org/abs/2505.15917) guessed that a machine with fewer than a million imperfect qubits might factor a 2048-bit RSA key in under a week. That is still an estimate, under a list of hardware assumptions, and no such machine exists. But it is the sort of number that makes a migration schedule feel real. A 2^1000-operation attack is not.

AI is also speeding up the work of proving that code matches a specification. This November, researchers using [AlphaProof Code](https://deepmind.google/blog/introducing-alphaproof-code/) produced Lean proofs that Signal's compiled libsignal code has properties such as keeping messages safe if a device is later compromised. Every proof is checked by the proof assistant. People still have to vet the specification itself. A tidy proof of the wrong property will miss a real bug. The same season, researchers used AI agents to [build a new verified crypto library](https://risemsr.github.io/blog/2026-10-20-hacl-pulse/) from scratch in about six weeks, at feature parity with HACL*. The proofs are new. They are not a reuse of the old ones.

None of this has broken anything we rely on. RSA-2048, elliptic-curve cryptography, AES, ML-KEM, and ML-DSA are still standing. Nobody has shown a machine-learning model recovering AES or RSA keys from ciphertext alone. When you see "AI broke encryption," it almost always means a leaky chip, a bug in a library, a weakened toy version of a cipher, or, this week, a theoretical attack too expensive to run.

The practical advice is almost boring, which is how you know it is probably right. The first post-quantum standards came out in August 2024. NIST's transition report, [finalized in October](https://csrc.nist.gov/pubs/ir/8547/final), says it will deprecate quantum-vulnerable public-key cryptography after 2030 and disallow it after 2035. Keep going. Prefer the highest security level a system can afford. Combine schemes that rest on different mathematics, so one surprise does not take down the session. And build the system so you can swap a scheme out quickly if you have to.

The reason I trust this week's result enough to write about it is not the headline. It is that 21 cryptographers looked at it, and the accompanying proofs were checked by a machine.

The junior cryptanalyst now works all night. That is new. It is not a reason to panic, or to stop the migration, or to skip the part where a human reads the proof.
