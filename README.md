# On sums of powered numbers

Yuchen Ding, Honghu Liu, and Jie Wang

[Download the latest preprint (PDF)](./powered_numbers_RG_11.pdf) · [ResearchGate publication page](https://www.researchgate.net/publication/417303404_On_sums_of_powered_numbers)

## Main results

For a positive integer $`m`$, let $`\operatorname{rad}(m)`$ denote the product of its distinct prime divisors. Brüdern and Robert proved that every integer $`n\geq4`$ can be written as $`n=m_1+m_2`$ with $`m_1,m_2\geq2`$ and $`\operatorname{rad}(m_i)\leq2\sqrt[4]{27}\sqrt{m_i}`$ for $`i=1,2`$. They conjectured that, for any fixed real number $`\gamma`$ and all sufficiently large $`n`$, one can require $`\operatorname{rad}(m_i)\leq\sqrt{m_i}(\log m_i)^\gamma`$ for $`i=1,2`$.

We prove that there exists an absolute constant $`c\gt 0`$ such that every sufficiently large integer $`n`$ has a representation $`n=m_1+m_2`$ with $`m_1,m_2\geq2`$ and

```math
\operatorname{rad}(m_i)\leq\sqrt{m_i}\exp\big(-c(\log\log\log n)^2\big)
\qquad(i=1,2).
```

In particular, this settles their conjecture for $`\gamma=0`$, with a saving exceeding any fixed power of $`\log\log n`$.

We also prove that every $`n\gt 9`$ with $`n\equiv9\pmod{16}`$ has a representation with $`\operatorname{rad}(m_i)\leq\sqrt{m_i}`$ for $`i=1,2`$. The integer $`9`$ has no such representation, and $`25`$ shows that the coefficient $`1`$ is best possible in this residue class.

For each integer $`k\geq3`$, every integer $`n\geq2k`$ can be written as $`n=m_1+\cdots+m_k`$ with $`m_i\geq2`$ and

```math
\operatorname{rad}(m_i)\leq12(9/32)^{1/k}m_i^{1/k}
\qquad(1\leq i\leq k).
```

Finally, fix an integer $`k\geq2`$ and a real number $`0\lt c\lt \sqrt{2}`$, and put

```math
h_k(t)=\sqrt{\frac{2\log t}{k\log\log t}}
\qquad(t\geq16).
```

For all sufficiently large $`X`$, all but

```math
O_{k,c}\big(X\exp\big(-\frac{\sqrt{2}-c}{2}h_k(X)\big)\big)
```

integers $`n`$ in $`[16k,X]`$ can be written as $`n=m_1+\cdots+m_k`$ with $`m_i\geq16`$ and

```math
\operatorname{rad}(m_i)\leq m_i^{1/k}\exp\big(-c h_k(m_i)\big)
\qquad(1\leq i\leq k).
```

In particular, when $`k=2`$ and $`c=1`$, this gives an almost-all version of the stronger bound suggested by Brüdern and Robert.
