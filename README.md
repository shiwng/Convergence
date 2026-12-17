# Convergence
### Collatz path geometry and a recovery interface for a desktop vault

**Independent research by the repository owner · December 2026 · Design only**

**Abstract.** We compare four features of Collatz trajectories across 90,000 five-digit starts. Exact variance over five values has one collision in that range; the value at step 20 is shared by 77,217 starts. Convergence uses this geometry to draw a recovery tree. Its leaf count sets the number of words (at least 15). A separate cryptographic random number generator picks every word.

**Keywords:** Collatz map · reverse tree · parity word · stopping time · population variance · recovery phrase

---

## 1. Collatz map and stopping time

$$
C(n)=\begin{cases}
n/2 & n\ \mathrm{even},\\
3n+1 & n\ \mathrm{odd}.
\end{cases}\qquad x_i=C^i(n) \tag{1}
$$

At each step, halve an even value or triple an odd value and add one. Start with $x_0=n$. The **total stopping time** is the first step that reaches 1:

$$
\tau(n)=\inf\{i\ge 0:C^i(n)=1\},\qquad
P(n)=\max_{0\le i\le \tau(n)} C^i(n)
$$

Here $\inf\varnothing=+\infty$, and the peak $P(n)$ is defined for finite $\tau(n)$. The Collatz conjecture says $\tau(n)<\infty$ for every positive integer $n$. Positive paths never hit zero; beyond the first hit of 1, the orbit cycles $1\to4\to2\to1$.

## 2. Orbit cuts and reverse trees

$$
W_{k,w}(n)=\big(C^k(n),\,C^{k+1}(n),\,\ldots,\,C^{k+w-1}(n)\big)
$$

An orbit cut takes $w$ consecutive values at offset $k$. For example:

$$
24\to12\to6\to3\to10\to5\to\boxed{16}\to8\to4\to2\to1
$$

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#ffffff", "primaryTextColor": "#111111", "primaryBorderColor": "#111111", "lineColor": "#111111", "secondaryColor": "#f1f1f1", "tertiaryColor": "#ffffff", "mainBkg": "#ffffff", "textColor": "#111111", "clusterBkg": "#f5f5f5", "clusterBorder": "#555555", "edgeLabelBackground": "#ffffff", "background": "#ffffff", "xyChart": {"backgroundColor": "#ffffff", "titleColor": "#111111", "plotColorPalette": "#111111", "xAxisLabelColor": "#111111", "xAxisTitleColor": "#111111", "xAxisTickColor": "#111111", "xAxisLineColor": "#111111", "yAxisLabelColor": "#111111", "yAxisTitleColor": "#111111", "yAxisTickColor": "#111111", "yAxisLineColor": "#111111"}}, "themeCSS": "svg { background-color: #ffffff; }"}}%%
xychart-beta
    title "Orbit of 24: cut at steps 6–8"
    x-axis "Step i"
    y-axis "Orbit value x_i" 0 --> 24
    line
```

The cut $W_{6,3}(24)=(16,8,4)$ is the same as $W_{0,3}(16)$. Once two paths meet, their tails agree. A cut that includes its first value contains enough information to compute the rest of that cut.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#ffffff", "primaryTextColor": "#111111", "primaryBorderColor": "#111111", "lineColor": "#111111", "secondaryColor": "#f1f1f1", "tertiaryColor": "#ffffff", "mainBkg": "#ffffff", "textColor": "#111111", "clusterBkg": "#f5f5f5", "clusterBorder": "#555555", "edgeLabelBackground": "#ffffff", "background": "#ffffff"}, "themeCSS": "svg { background-color: #ffffff; }"}}%%
flowchart TD
    r["16 · cut root"]
    r -->|even predecessor| p["32"]
    r -->|odd predecessor| q["5"]
    p --> a["64 · leaf"]
    q --> b["10 · leaf"]
```

*Figure 2. Read arrows backward for the ordinary Collatz map. Two leaves are shown for illustration; a recovery layout requires at least 15.*

$$
C^{-1}(\{y\})=
\begin{cases}
\{2y,\,(y-1)/3\}, & y\equiv4\pmod6,\\
\{2y\}, & \text{otherwise}.
\end{cases}
$$

Bound expansion depth and exclude revisits. Count terminal leaves, not edges.

## 3. Orbit variance and collisions

$$
\bar{x}=\frac{1}{w}\sum_{i=0}^{w-1}x_i,\qquad
V=\frac{1}{w}\sum_{i=0}^{w-1}(x_i-\bar{x})^2 \tag{2}
$$

The population variance measures the spread of the values in a window. It does not retain their order or uniquely identify the window.

**Worked collision.** For $(16,8,4,2,1)$, the sum is 31 and the sum of squares is 341. For $(20,10,5,16,8)$, the corresponding totals are 59 and 845. The windows are different, but:

$$
\frac{341}{5}-\left(\frac{31}{5}\right)^2
=\frac{845}{5}-\left(\frac{59}{5}\right)^2
=\frac{744}{25}.
$$

**Five-digit sample.** The only first-five variance collision in this sample is between 10,378 and 12,176.

<details>
<summary>Sample method and full results</summary>

**Method.** Enumerate starts from 10,000 through 99,999. Use the ordinary map except for the parity row, which uses the shortcut map $T$: halve even inputs and send odd inputs to $(3n+1)/2$. For fixed-offset features, continue through the cycle if needed. A repeated bucket counts every seed with a feature shared by another seed.

| Feature | Distinct results | Seeds in repeated buckets |
| :--- | ---: | ---: |
| Ordinary value after 20 steps | 27,210 | 77,217 |
| Exact variance of the first five values | 89,999 | 2 |
| Pair: total stopping time and peak | 78,748 | 17,222 |
| First 16 shortcut parity bits | 65,536 | 48,928 |

</details>

<details>
<summary>Proof notes: parity, variance, and collision growth</summary>

For the shortcut map, a length-$j$ parity prefix determines the starting residue modulo $2^j$. If the prefix has $s$ odd steps, then $T^j(n)=(3^sn+c_b)/2^j$ for a constant $c_b$ fixed by the parity word $b$. This is a statement about prefixes, not arbitrary hidden parts of a path.

For exact first-five variance under the ordinary map, the first four parities give eight possible words. Each word makes $6400V$ a strictly increasing quadratic in the window's entry value. A congruence modulo 4 restricts how many words can yield the same $V$, giving at most six distinct positive entries per exact variance. This is a bound on entry values; many seeds can already have merged into those entries.

Comparing different words gives quadratic Diophantine equations. A spacing argument on dyadic bands bounds collisions by $O(\log N)$, and one Pell-type equation, $X^2-186Y^2=-455$, supplies $\Omega(\log N)$ via a fixed unit. Thus the local derivation yields $\Theta(\log N)$ unordered collision pairs among positive entries up to $N$ for this exact statistic. It does not cover rounded or normalized variance.

</details>

*Near-uniqueness in this finite sample is not evidence of secrecy.*

## 4. Recovery phrase entropy

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#ffffff", "primaryTextColor": "#111111", "primaryBorderColor": "#111111", "lineColor": "#111111", "secondaryColor": "#f1f1f1", "tertiaryColor": "#ffffff", "mainBkg": "#ffffff", "textColor": "#111111", "clusterBkg": "#f5f5f5", "clusterBorder": "#555555", "edgeLabelBackground": "#ffffff", "background": "#ffffff"}, "themeCSS": "svg { background-color: #ffffff; }"}}%%
flowchart TD
    subgraph visual["01 · Public visual pipeline"]
        n["Random visual seed n > 1,000,000"]
        o["Trace the orbit · stop at 1 or the step budget"]
        c["Choose a random cut · W(k,w)"]
        t["Reverse-expand from the first cut value"]
        l["Count terminal leaves · k ≥ 15"]
        n --> o --> c --> t --> l
    end
    subgraph secret["02 · Separate recovery pipeline"]
        g["OS cryptographic RNG · choose each word independently"]
        p["Ordered recovery phrase · k words"]
        g --> p
    end
    l -->|public word count only| g
```

*Figure 3. The tree chooses how many words, not which words. The visual seed, orbit, and cut never enter the word generator.*

$$
\text{ordered phrases}=L^k,\qquad H=k\log_2 L \tag{3}
$$

With uniform independent draws and no checksum, $L=2048$ and $k=15$ give 165 bits. This is not a BIP-39 phrase.

## 5. Proposed desktop app

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#ffffff", "primaryTextColor": "#111111", "primaryBorderColor": "#111111", "lineColor": "#111111", "secondaryColor": "#f1f1f1", "tertiaryColor": "#ffffff", "mainBkg": "#ffffff", "textColor": "#111111", "clusterBkg": "#f5f5f5", "clusterBorder": "#555555", "edgeLabelBackground": "#ffffff", "background": "#ffffff"}, "themeCSS": "svg { background-color: #ffffff; }"}}%%
flowchart LR
    a["Recovery phrase"] -->|restore access| b["Vault key"]
    b -->|authenticated encryption| d["Encrypted vault"]
    c["Vault data"] -->|plaintext input| d
```

*Figure 4. Recovery does not require the tree. The vault key, not the Collatz graph, protects the data.*

**Design only.** Prototype with dummy words. On a failed trace or insufficient leaves, retry within a fixed budget or use a known visual fixture. Do not block recovery on the trace.
