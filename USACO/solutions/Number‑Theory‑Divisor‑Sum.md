# Problem Info
- Name: Sum of Divisors of A^B
- Source: Self‑practice number‑theory
- Difficulty (self‑rated): ____ (1–10)
- Date attempted: ____ (YYYY‑MM‑DD)
- Status: ____ (Not started / In progress / Solved / Stuck / Solved with help)
- Time spent: ____ min

## Step 1 — Read & Restate
Given integers A, B. Compute σ(A^B) mod 1e9+7, where σ(n) is sum‑of‑divisors function.

Number‑theory formula:
Factorize `A = p₁^e₁ * p₂^e₂ * … * p_k^e_k`.
Then `A^B = p₁^(e₁·B) * p₂^(e₂·B) … p_k^(e_k·B)`.
Sum‑of‑divisors is multiplicative:
$$\sigma(A^B)=\prod_{i}\left(1+p_i+p_i^2+\dots +p_i^{e_iB}\right)$$
Geometric series sum:
$$S(p, t)=1+p+p^2+\dots+p^{t}=
\begin{cases}
t+1 & p \equiv 1 \pmod{MOD}\\
\dfrac{p^{t+1}-1}{p-1} \pmod{MOD} & p\not\equiv 1\pmod{MOD}
\end{cases}$$

Here `t = e_i * B`. Use modular inverse for division under modulo prime MOD=1e9+7 (Fermat’s little theorem: $inv(x)=x^{MOD‑2}\bmod MOD$).

Special base‑cases:
- If `B == 0`: $A^0=1$, divisor‑sum = 1
- If `A == 1`: $1^B=1$, divisor‑sum = 1

| Item | Value |
|------|-------|
| Input | A, B (long long) |
| Output | σ(A^B) mod 1 000 000 007 |
| Constraints | Use fast powmod (binary exponentiation); Fermat inverse; handle p ≡ 1 mod MOD branch |
| Edge cases | B=0; A=1; leftover prime factor after trial division; p mod MOD equals 1 |

## Step 2 — Model
- Model type: Number theory, prime trial‑division factorization, multiplicative divisor‑sum function, geometric‑series modulo prime, Fermat modular inverse
- Explanation:
1. Factor base A by trial division up to sqrt(A).
2. For each prime factor p with exponent e in A: in A^B exponent becomes `e*B`.
3. Compute geometric‑series sum $1+p+\dots+p^{eB}$. Two branches for `p%MOD == 1`.
4. Multiply all series‑terms modulo MOD to get final σ(A^B).
5. If after loop A>1, it is a remaining large prime factor, process it.
6. Handle early returns for B=0 or A=1 (answer = 1).

## Step 3 — Algorithm
- Algorithm chosen: trial‑division factorization, binary exponentiation(powmod), Fermat inverse
- Time complexity: O(sqrt(A) + log MOD). Trial division limited by sqrt(A).
- Space complexity: O(1)
- Why it fits: Direct application of multiplicative divisor‑sum formula, modulo prime allows Fermat inverse. Special‑case for p ≡ 1 mod MOD avoids division‑by‑zero.

## Step 4 — Implementation Notes
- Data structures used: `powmod()` binary modular exponentiation; `inv(x)=powmod(x,MOD‑2)`; MOD=1e9+7; variables long long.
- Pitfalls / bugs I hit: ____
  1. Early return: `B==0` or `A==1` output 1.
  2. **Critical special‑case**: when `p % MOD == 1`, geometric sum = exponent+1 mod MOD, cannot use fraction formula (denominator p‑1 ≡ 0 mod MOD).
  3. `(powmod(p,exp)‑1)` can become negative; add MOD then mod MOD to keep non‑negative.
  4. After trial‑division loop, if remaining A>1, it is a prime factor and must be processed.
  5. All multiplication steps take modulo MOD to prevent overflow; use long long everywhere.

## Step 5 — Verification
- [ ] Pass sample A=1, any B
- [ ] Pass sample B=0, any A
- [ ] Test case p % MOD == 1 branch
- [ ] Test leftover prime after trial‑division

## Reflection (fill AFTER solving)
- What was the hardest part? ____
- Did I follow the workflow, or skip a step? ____
- If stuck: where did I get stuck and what unblocked me? ____
- One thing to improve next time: ____
