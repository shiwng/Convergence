# Convergence

Convergence is a planned downloadable desktop vault with a Collatz tree for recovery setup. The tree sets the number of words, at least 15. A separate cryptographic random generator picks every word. The tree supplies no key material.

**Status: design and research. No app, browser extension, or audited cryptographic implementation is available yet.**

## How recovery setup works

1. **Trace.** Pick a visual seed above 1,000,000. Iterate the ordinary Collatz map with a step budget. If the orbit hits 1, choose a random cut before that hit. On timeout or a detected cycle, retry within a fixed budget or use a known visual fixture. No claim that every orbit terminates.
2. **Branch.** Root a bounded reverse tree at the cut value. In the design, one counted branch means one displayed terminal leaf. Choose how to prune or expand the view so the final leaf count meets the 15-word minimum. Layouts with 50 or 100 leaves are possible design options. A tree with 20 counted leaves requests 20 words.
3. **Disconnect.** Send only the count to the recovery generator. Draw words independently and uniformly from a fixed, versioned list using the operating system's cryptographically secure random number generator. Keep order. Allow repeats. Do not seed this generator with the number, the cut, or the tree.
4. **Recover.** Restore with the ordered phrase alone. No original tree, timestamp, or network call required. Keep the words out of logs, analytics, and screenshots where the platform allows. The phrase recovers access to a vault key; a reviewed authenticated-encryption implementation encrypts the vault.

This uses the wallet mnemonic principle: start with secure randomness and represent it in words. It does not use Bitcoin's mnemonic format or require Bitcoin's word counts. More independently generated words increase the search space, but also make transcription and recovery harder.

## The Collatz math

### Map, orbit, stopping time

For a positive integer $n$, the ordinary map $C$ sends even $n$ to $n/2$ and odd $n$ to $3n+1$. The orbit is $x_i=C^i(n)$ with $x_0=n$. The total stopping time is $\tau(n)=\min\{i:x_i=1\}$ if such an index exists. The peak is the maximum value before and including that first hit. If iteration continues, $1\to4\to2\to1$. Positive integers do not reach zero.

The conjecture says every positive integer hits 1. [Lagarias](https://arxiv.org/abs/2111.02635) surveys the problem. [Tao](https://arxiv.org/abs/1909.03562) proves almost-all descent in logarithmic density with a bound that grows arbitrarily slowly. It does not settle universal convergence.

### Reverse tree, cuts, and merges

In the forward functional graph, every value has one successor. In the reverse graph, a positive node $y$ always has the predecessor $2y$. It also has the odd predecessor $(y-1)/3$ precisely when $y\equiv4\pmod6$. Grow the display from those edges and exclude revisits, including the $1$–$4$–$2$ cycle. This is a bounded tree view of the graph. Its leaf count describes the display, not an intrinsic property of an integer.

A width-$w$ cut at offset $k$ is $(x_k,\ldots,x_{k+w-1})$. For a full raw window at a fixed offset, two windows agree exactly when their first values agree: the first entry is included, and the map fixes the rest. For example, 24 reaches 16 after six steps and then shares 16's entire tail. More steps after a merge cannot recover the lost history. See [Applegate and Lagarias on reverse trees](https://websites.umich.edu/lagarias/doc/3x%2B1trees.pdf); they use a shortcut map, so their tree depths are not ordinary step counts.

### Parity words, residues, and graph labels

The shortcut map $T$ halves even inputs and sends odd inputs to $(3n+1)/2$. For this map, the first $j$ parity bits determine the starting residue modulo $2^j$ and vice versa. For a fixed parity word $b$ with $s$ odd steps, the iterate is affine: $T^j(n)=(3^s n+c_b)/2^j$, with $c_b$ fixed by the word. The result concerns a prefix starting at the seed. It does not make an arbitrary interior cut or summary uniquely reversible. [Rozier](https://arxiv.org/abs/1805.00133) covers the 2-adic parity encoding. [Laarhoven and de Weger](https://arxiv.org/abs/1209.3495) relate finite modular Collatz graphs to De Bruijn graphs. The main point for this app: the labeled graph and its shape are mathematical objects, not sources of secret randomness.

### Variance and collisions

For a width-$w$ window, population variance is $V=\frac1w\sum_i(x_i-\bar{x})^2$. The five-value windows $[16,8,4,2,1]$ and $[20,10,5,16,8]$ both have exact variance $744/25$. Different paths can share the same statistic.

Our finite experiment used all 90,000 starts from 10,000 through 99,999. A repeated bucket counts every start whose feature matched another start.

| Feature | Distinct values | Starts in repeated buckets |
| --- | ---: | ---: |
| Ordinary value after 20 transitions | 27,210 | 77,217 |
| Exact population variance of the first five values | 89,999 | 2 |
| Pair of stopping time and peak | 78,748 | 17,222 |
| First 16 accelerated parity bits | 65,536 | 48,928 |

The first-five statistic is almost unique in this range, yet it has infinitely many collisions. The local derivation splits the first four transitions into eight parity words. For each word, $6400V$ is a quadratic in the entry value. Strict monotonicity within each word and a congruence modulo 4 bound a variance bucket to at most six distinct positive entry values. Comparing two words produces a quadratic Diophantine equation. One pair of words yields the Pell-type equation $X^2-186Y^2=-455$ and an infinite family of solutions. The derivation gives $\Theta(\log N)$ equal-variance pairs up to $N$ for this exact, unhalted first-five statistic. It makes no claim about rounded or normalized variance, and says nothing about cryptographic hardness.

## Security boundary

A count of $k$ independent uniform draws from a list of $L$ words gives $L^k$ possible ordered phrases, or $k\log_2 L$ bits of entropy, conditioned on knowing the count. This expression assumes no checksum constraints, no leaked words, and a sound generator. For example, 15 independent draws from a list of 2,048 give 165 bits before any format constraints. That is a count of possible phrases, not an end-to-end vault security claim.

Use a separate, securely generated vault key and a reviewed way to wrap it for recovery. Authenticated encryption protects vault data. Theft of the phrase, compromised devices, bad backups, and unsafe autofill still matter. [BIP-39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) is a reference for mnemonic encoding, and [NIST SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final) covers GCM authenticated encryption. Collatz-based proposals such as [Collatz Hash/CWP-1](https://opencryptology.org/2025/1606) are research references, not primitives selected for this vault.

## App milestones

- Build the desktop tree view with keyboard navigation, a numbered list view, and a scrollable layout for large trees.
- Test cut bounds, cycle handling, count-only handoff, repeated words, and phrase-only restore with dummy data.
- Review vault storage and recovery before accepting real credentials. Explore passkeys and explicit, origin-aware autofill as separate work. A browser companion cannot see unrelated remote sign-ins.

The source papers and working notes remain local. This repository contains the design README.
