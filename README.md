# Convergence

Convergence is a research-stage concept for a browser-linked vault with a Collatz tree as its recovery interface. **The tree chooses the count. It never chooses the words.** The vault's security comes from independently generated secrets and standard cryptography, not from the Collatz conjecture.

## Proposed recovery flow

1. **Trace and cut.** Draw a number above 1,000,000 using visual-only randomness. Trace the ordinary Collatz rule (halve even numbers, triple odd numbers and add one) until it reaches 1, subject to a work limit. Pick a cut point in the finite trace. On timeout or an unexpected cycle, retry within a bounded budget or use a known working visual.
2. **Grow the tree.** Start a bounded reverse-Collatz tree from the cut, excluding the repeating 1–4–2 loop. Define one counted branch as one terminal leaf in the displayed tree. Grow or resample until the selected size is supported. The branch count sets the exact phrase length, **at least 15 words**. Larger layouts, such as 50 or 100, are design options, not security requirements.
3. **Disconnect the generator.** Pass only the count across the boundary. Use the operating system's cryptographic random generator to sample words independently and uniformly from a fixed, versioned list. Preserve order and allow repeats. Neither the Collatz seed, trace, cut position, nor tree selects a word or supplies key material.
4. **Recover without the tree.** The ordered words constitute a recovery secret, not an encryption algorithm. A reviewed vault design should protect data with authenticated encryption and a separately generated vault key. Recovery must not require the original tree, a network request, or retained visual state. Do not log or transmit the words; only reveal them in the recovery setup interface when explicitly requested.

For example, a tree with 20 counted branches requests 20 randomly drawn words. Knowing there are 20 branches reveals the length, not the words. This uses the same generation principle as wallet recovery phrases, not Bitcoin's phrase format, wallet compatibility, or money-handling logic. A strong phrase is designed to be infeasible to guess; it can still be stolen, copied, or lost.

## What the research showed

Collatz is useful for path geometry, not a source of secret entropy. For example, 24 reaches 16, and their paths are identical from that point. Our prior finite experiment over 90,000 five-digit inputs found one colliding pair for exact first-five variance, and 77,217 inputs whose step-20 value matched at least one other input. Neither apparent uniqueness nor a long path establishes cryptographic hardness. The conjecture is open; the design does not depend on proving or disproving it.

- [Lagarias: overview of the 3x + 1 problem](https://arxiv.org/abs/2111.02635) and [Tao: almost-all descent](https://arxiv.org/abs/1909.03562)
- [Laarhoven and de Weger: Collatz and De Bruijn graphs](https://arxiv.org/abs/1209.3495) and [Rozier: parity sequences](https://arxiv.org/abs/1805.00133)
- [Everett: dynamical systems in cryptography](https://arxiv.org/abs/2405.03038) and [Singh et al.: experimental Collatz hash](https://opencryptology.org/2025/1606)
- [BIP-39: encoding generated entropy as words](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki), [NIST authenticated encryption guidance](https://csrc.nist.gov/pubs/sp/800/38/d/final), and [WebAuthn](https://www.w3.org/TR/webauthn-3/)

## Status and next steps

**Design only.** No vault, browser extension, quantum-resistance claim, or audited implementation ships in this repository. Start with a synthetic-data visualization and tests that show the count is the only input from the tree. Then test phrase-only recovery and review the vault design. Explore platform passkeys and explicit, origin-aware autofill separately. A local browser companion cannot observe remote sign-ins to unrelated services.

Existing paper copies and working notes are not included in this repository.
