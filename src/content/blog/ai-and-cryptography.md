---
title: "AI found a quantum attack on post-quantum crypto. Don't panic yet."
description: "The new lattice result is real, and galactic. Nothing we actually use has been broken."
date: 2026-11-30
tags: ["ai", "cryptography"]
---

This week an AI model found a quantum algorithm that attacks the math behind the new post-quantum encryption standards, the same standards meant to protect us from quantum computers. The headlines wrote themselves. If you stopped at the first sentence, you could be forgiven for thinking the internet was about to fall over.

The rest of the story is quieter. [The Cryptography Incident Review Group](https://cirg.org/statements/1/) reviewed the results and published a statement on 30 November 2026. They call the scale of the attack galactic. As they put it, even (say) 2^1000 quantum operations would be far below the cost for the smallest parameter sets, ML-KEM-512 and ML-DSA-44, even under assumptions that favor the attacker. Their advice is to keep migrating.

What changed is not our security today. It is who, or what, is doing the math.

I have started to think of AI, in this corner of the field, as a very fast junior cryptanalyst. It reads a mountain of papers, tries a lot of combinations, and occasionally comes back with something real. It still needs a senior person, and preferably a proof assistant, to say whether that something is actually a problem.

The junior has been useful for a while on the messy side of cryptography: not the clean math of a cipher, but the chips and the code that implement it.

A scheme can be fine on paper and still leak through a chip's power draw or electromagnetic noise. Machine-learning models have gotten good at reading those signals. In 2025, researchers used a neural network to [recover a key from a shuffled implementation of Kyber](https://eprint.iacr.org/2025/1956), the scheme now standardized as ML-KEM. That does not break Kyber. It breaks a leaky implementation of Kyber.

The same thing is happening in source code. In 2024, [OSS-Fuzz-Gen](https://security.googleblog.com/2024/11/leveling-up-fuzzing-finding-more.html) used language models to write new fuzz tests and found a long-standing memory-safety bug in OpenSSL, CVE-2024-9143. [OpenSSL rated it Low](https://www.openssl-library.org/news/secadv/20241016.txt). In January 2026, OpenSSL patched a High-severity bug in its CMS parsing, [CVE-2025-15467](https://www.openssl-library.org/news/secadv/20260127.txt), which it credited to Aisle Research. That is useful work. It is also not a certificate that the rest of the library is clean. AI finds bugs. It does not prove their absence.

The new part is theory.

The result published this week is a quantum algorithm for certain problems that sit under ML-KEM and ML-DSA, two of the post-quantum standards finalized in 2024. On paper, as you grow a particular parameter, the attack gets relatively cheaper than the ones we already knew about. In the standards we actually ship, that parameter stays fixed, and higher security comes from adding more components, not stretching that one. The speedup that looks exciting in the limit does not show up at the sizes anyone uses. On those sizes, the new attack needs vastly more computation than the best previously known attacks, which were already far beyond practical reach.

Cryptographers have a word for a cost on that scale: galactic.

That is the opposite of the estimates I actually watch. A [2025 paper](https://arxiv.org/abs/2505.15917) estimated that a machine with fewer than a million noisy qubits might factor a 2048-bit RSA key in under a week. That is still an estimate, under a list of hardware assumptions, and today's quantum computers are nowhere near that scale. But it is the sort of number that makes a migration schedule feel real. An attack that still costs far more than 2^1000 quantum operations is not.

AI is also speeding up the work of proving that code matches a specification. This November, researchers using [AlphaProof Code](https://deepmind.google/blog/introducing-alphaproof-code/) produced Lean proofs that the compiled code of the Signal protocol has properties such as keeping messages protected before and after a device is temporarily compromised. Every proof is checked by the proof assistant. People still have to vet the specification itself. A tidy proof of the wrong property will miss a real bug. In October, researchers used AI agents to [build a new verified crypto library](https://risemsr.github.io/blog/2026-10-20-hacl-pulse/) from scratch in about six weeks, covering the algorithms in HACL*. The proofs are new. They are not a reuse of the old ones.

None of this has broken anything we rely on. RSA-2048, elliptic-curve cryptography, AES, ML-KEM, and ML-DSA are still standing. I haven't seen a machine-learning model recovering AES or RSA keys from ciphertext alone. When you see "AI broke encryption," it almost always means a leaky chip, a bug in a library, a weakened toy version of a cipher, or, this week, a theoretical attack too expensive to run.

The practical advice is straightforward. The first post-quantum standards came out in August 2024. NIST's transition report, [finalized in October 2026](https://csrc.nist.gov/pubs/ir/8547/final), says it will deprecate quantum-vulnerable public-key cryptography after 2030 and disallow its use under NIST standards and guidelines after 2035. Keep going. Prefer the highest security level a system can afford. Combine schemes that rest on different mathematics, so one surprise does not take down the session. And build the system so you can swap a scheme out quickly if you have to.

The reason I trust this week's result enough to write about it is not the headline. It is that the Cryptography Incident Review Group published an assessment of it, and the papers were released with machine-checked proofs.

The junior cryptanalyst now works all night. That is new. It is not a reason to panic, or to stop the migration, or to skip the part where a human reads the proof.
