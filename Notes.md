# Module 1

## Main Goals of Cryptography
- Data Privacy
- Data Authenticity
	- Message comes from where it claims it does
- Data Integrity
	- Message has not been modified while on the way

## How Good is a Scheme?
- "Trial-and-Error" approach
	1. Try to find an attack
	2. If an attack is found, then the scheme is insecure, fix the scheme and go back to step 1
	3. If no attack is found then... maybe its secure? (assumption)
- "Provable Security" approach 
	1. Define "secure"
	2. Show that if an attack is found, then one can break trusted assumptions (e.g. factoring)

## Syntax of Symmetric Encryption
A symmetric encryption scheme consists of descriptions of:
- The message space $\mathcal{MsgSp}$
- The key generation algorithm $\mathcal{K}$ (or the key space $\mathcal{KeySp}$)
- The encryption algorithm $\mathcal{E}$
- The decryption algorithm $\mathcal{D}$

## OneTimePad
OneTimePad = $(\mathcal{K}, \mathcal{E}, \mathcal{D})$, $\mathcal{M}sgSp = \{0, 1\}^n$
- $\mathcal{K}$: return a random n-bit string, $\mathcal{K}eySp = \{0, 1\}^n$
- $\mathcal{E}(K, M)$: $C \leftarrow M \oplus K$ return $C$
- $\mathcal{D}(K, C)$: $M \leftarrow C \oplus K$ return $M$

**Example**
- $M = 011111111011101$
- $K = 110010011010100$
- $C = 101101100001001$

## Perfect (Shannon) Security

**Definition**: An encryption scheme $\mathcal{S} = (\mathcal{K}, \mathcal{E}, \mathcal{D})$ is Shannon-secure if for every ciphertext $C$ and messages $M_1, M_2$:

$$
\Pr[\mathcal{E}(K, M_1) = C] = \Pr[\mathcal{E}(K, M_2) = C]
$$

### Theorem

OneTimePad is a perfect-secure encryption scheme.

### Proof

- Fix any ciphertext $C \in \{0,1\}^n$.
- For every $M$, $\Pr[\mathcal{E}(K, M) = C] = \Pr[K = M \oplus C] = 2^{-n}$.

### Theorem (Shannon’s theorem, optimality of OneTimePad)

If a scheme is Shannon-secure, then $|\mathcal{KeySp}|$ cannot be smaller than $|\mathcal{MsgSp}|$.

### Proof

- Fix a ciphertext $C$ (by picking $M_1$, $K$ and setting $C = \mathcal{E}(K, M_1)$).
- Thus $\Pr[\mathcal{E}(K, M_1) = C] > 0$.
  - Assume there exists $M_2$ such that $\Pr[\mathcal{D}(K, C) = M_2] = 0$.
  - By the correctness requirement $\Pr[\mathcal{E}(K, M_2) = C] = 0$.
  - Therefore $\Pr[\mathcal{E}(K, M_1) = C] \neq \Pr[\mathcal{E}(K, M_2) = C]$ which violates Shannon secrecy.
- Thus for every $M_2 \in \mathcal{MsgSp}$ there exists $K' \in \mathcal{KeySp}$ such that $\mathcal{D}(K', C) = M_2$ and $|\mathcal{KeySp}| \geq |\mathcal{MsgSp}|$.


<br><br>

# Module2

## What is a Secure Encryption Scheme?

- Recall, perfectly secure schemes are impractical.
- We assume that adversaries are computationally bounded.
- A scheme is secure when it is not insecure.
- Insecure = adversaries can do bad things.
- Bad things: An adversary, who sees ciphertexts:
    - Can compute the secret key.
    - Can compute some plaintexts.
    - Can compute the first bit of a plaintext.
    - Can compute the sum of the bits of a plaintext.
    - Can see when equal messages are encrypted.

## IND-CPA

- Indistinguishable under chosen plaintext attacks
- CBCC and ECB are not IND-CPA
- Any deterministic stateless scheme is not IND-CPA

<br><br>

# Module 3

## Blockciphers, the Main Tool of Symmetric Crypto

**Examples**: DES, 3DES, AES...

- A tool to encrypt short strings
- A block cipher is a function family $E : \{0,1\}^k \times \{0,1\}^n \to \{0,1\}^n$, where $k$ (key length), $n$ (input and output lengths) are the parameters

**Notation**: for every $K \in \{0,1\}^k$, $E_K : E(K, M)$

- For every $K \in \{0,1\}^k$, $E_K(\cdot)$ is a permutation (one-to-one and onto function) on $\{0,1\}^n$
  - For every $C \in \{0,1\}^n$ there is a single $M \in \{0,1\}^n$ s.t. $C = E_K(M)$
- Each blockcipher has an inverse denoted $E_K^{-1}(\cdot)$ s.t. $E_K(E_K^{-1}(C)) = C$, $E_K^{-1}(E_K(M)) = M$ for all $M, C \in \{0,1\}^n$

### DES

- Key length $k=56$, input and output length $n=64$
- **1973**: NBS (National Bureau of Standards) announced a search for a data protection algorithm to be standardized
- **1974**: IBM submits a design based on "Lucifer" algorithm
- **1975**: The proposed DES is published
- **1976**: DES approved as a federal standard
- DES is highly efficient: $\approx 2.5 \times 10^7$ DES computations per second

## Security of Blockciphers

Any blockcipher (and any symmetric encryption scheme) $E$ is subject to exhaustive key-search: given $(M_1, C_1 = E(\mathbf{K}, M_1)), \ldots, (M_q, C_q = E(\mathbf{K}, M_q))$ an adversary can recover $\mathbf{K}$ (or another key consistent with the given pairs) as follows:

$$
\begin{array}{l}
\text{EKS}_E((M_1, C_1), \ldots, (M_q, C_q)) \\
\quad\text{For } i = 1, \ldots, 2^k \text{ do} \\
\quad\quad \text{If } E(T_i, M_1) = C_1 \text{ then} \quad (T_i \text{ is } i\text{-th } k\text{-bit string}) \\
\quad\quad\quad \text{If } E(T_i, M_j) = C_j \text{ for all } 2 \leq j \leq q \text{ then return } T_i \\
\quad\quad \text{EndIf} \\
\quad\text{EndFor}
\end{array}
$$

- Key length $k=56$, input and output length $n=64$
- Exhaustive key search takes $2^k$ blockcipher computations in the worst case.
- On the average it takes approx. $2^{k-1}$ computations.
- DES has a property that $\overline{\text{DES}_K(x)} = \text{DES}_{\bar{K}}(\bar{x})$, this speeds up exhaustive search by a factor of 2.
- For DES ($k=56$), exhaustive search takes $2^{55}/2 \cdot 2.5 \times 10^7$ that is about 23 years.

## Security of DES

- Key length $k=56$, input and output length $n=64$
- There are more sophisticated attacks known:
  - differential cryptanalysis: finds the key given about $2^{47}$ chosen plaintexts and the corresponding ciphertexts
  - linear cryptanalysis: finds the key given about $2^{42}$ known plaintext and ciphertext pairs
- These attacks require too many data, hence exhaustive key search is the best known attack. And it can be mounted in parallel!
- A machine for DES exhaustive key search was built in 1998 for $250,000. It can find the key in about 56 hours on average. In 1999, the faster attack was mounted: 22 hours.
- A new block cipher was needed....
- Triple-DES: $3\text{DES}(K_1 \| K_2, M) = \text{DES}(K_1, \text{DES}^{-1}(K_2, \text{DES}(K_2, M)))$
  - 3DES's keys are 112-bit long. Good, but needs 3 DES computations

## Advanced Encryption Standard (AES)

- **1998**: NIST announced a search for a new block cipher
  - 15 algorithms from different countries were submitted
- **2001**: NIST announces the winner: an algorithm Rijndael, designed by Joan Daemen and Vincent Rijmen from Belgium
  - AES: block length $n=128$, key length $k$ is variable: 128, 192 or 256 bits
  - Exhaustive key search is believed infeasible

## Limitations of Key-recovery based Security

### Limitations
- A classical approach to blockcipher security: key recovery should be infeasible.
- But this is not good enough. Why?
- What property of a blockcipher as a building block would ensure various security properties of different constructions?

### Intuition
We want that (informally)
- key search is hard
- a ciphertext does not leak bits of the plaintext
- a ciphertext does not leak any function of a plaintexts
- There is a "master" property of a blockcipher as a building block that enables security analysis of protocols based on blockciphers

Idea: We will say that a blockcipher is good if ciphertexts "look" random

A bit more precisely: A blockcipher is good if no efficient attacker can't tell it apart from a random function

## Random Functions

$g(\cdot) \stackrel{\$}{\leftarrow} \text{Func}(l, L)$

We are interested in the input-output behavior of a random function. Let's imagine that we have access to a subroutine that implements such a function:

$$
\begin{array}{l}
g(X) \\
\quad \text{global array } T \\
\quad \text{If } T[X] \text{ is not defined then} \\
\quad\quad T[X] \stackrel{\$}{\leftarrow} \{0, 1\}^L \quad \text{EndIf} \\
\quad \text{Return } T[X]
\end{array}
$$

## Pseudorandom Functions (PRFs)

Informally, a function family F is a PRF if the input-output behavior (via "black-box" access) of its random instance is computationally indistinguishable from that of a random function.

### "Black Box" Access

The adversary has black-box access to a function $g(\cdot)$:

- Input: $X$ (sent to the black box)
- Black box operation:
  - global array $T$
  - If $T[X]$ is not defined then
    - $T[X] \stackrel{\$}{\leftarrow} \{0,1\}^L$ 
  - Return $T[X]$
- Output: $Y = g(X)$ (received from the black box)

## PRF Security for Blockciphers

**Definition**: Fix a blockcipher or function $E$. Consider the experiments:

**Experiment prf-1 ("real")**
- Pick a random key $K$ for $E$
- Adversary $\mathcal{A}$ has black-box access to $E_K$
- $\mathcal{A}$ outputs $b$

**Experiment prf-0 ("random")**
- Pick a random function $g$ from the set of all functions with the domain and range of $E$
- Adversary $\mathcal{A}$ has black-box access to $g$
- $\mathcal{A}$ outputs $b$

The PRF advantage of $\mathcal{A}$ (denoted as $\text{Adv}^{\text{prf}}(\mathcal{A})$) is:
$$\Pr[\mathcal{A} \Rightarrow 1 \text{ in Exp. prf-1}] - \Pr[\mathcal{A} \Rightarrow 1 \text{ in Exp. prf-0}]$$

$E$ is a secure PRF if for any adversary with "reasonable" resources its prf advantage is "small".

<br><br>

# Module 4

## How to Prove Security

To prove that scheme $S$ is $x$-secure assuming scheme $T$ is $y$-secure, use contraposition:

- scheme $T$ is $y$-secure $\Rightarrow$ scheme $S$ is $x$-secure (equivalent to)
- scheme $S$ is not $x$-secure $\Rightarrow$ scheme $T$ is not $y$-secure (equivalent to)
- there exists an efficient $x$-adversary $\mathcal{A}$ breaking $S$ $\Rightarrow$ there exists an efficient $y$-adversary $\mathcal{B}$ breaking $T$

To show this:

1. We assume $\mathcal{A}$ exists, and then construct $\mathcal{B}$, who can use $\mathcal{A}$.
2. We show that $\mathcal{B}$'s $y$-advantage is not too small when $\mathcal{A}$'s $x$-advantage is not too small.
3. We show that $\mathcal{B}$'s resources are reasonable when $\mathcal{A}$'s resources are reasonable.

## Security of CTRC

**Theorem**: For any efficient adversary $\mathcal{A}$ there exists an adversary $\mathcal{B}$ with similar resources such that
$$\text{Adv}^{\text{ind-cpa}}_{\text{CTRC}}(\mathcal{A}) \leq 2 \cdot \text{Adv}^{\text{prf}}_F(\mathcal{B})$$

**Proof idea**:

- One can present an adversary $\mathcal{B}$ who needs to distinguish whether it is given the oracle access to a truly random function or an instance of $F$.
- $\mathcal{B}$ will use $\mathcal{A}$'s ability to break the CTRC encryption scheme. $\mathcal{B}$ will run $\mathcal{A}$ as a subroutine, simulating the cpa-cg experiments for it. $\mathcal{B}$ will answer $\mathcal{A}$'s oracle queries using its own oracle. Finally, if $\mathcal{A}$ wins, $\mathcal{B}$ will win.
- The crucial point is that when inside of $\mathcal{B}$'s oracle there is a random function, $\mathcal{A}$ had no advantage, as it's basically given the OTP.

**Proof**:

Let $\mathcal{A}$ be any cpa-cg adversary attacking CTRC. We present a prf adversary $\mathcal{B}$:

$g$ is a random instance of $\text{Func}(l, L)$. $\mathcal{B}$ can simulate the CTRC encryption algorithm because it makes only "oracle" use of the underlying function $F$.

$\mathcal{B}$ can simulate the CTRC encryption algorithim because it makes only "oracle" use of the underlying function F

**Adversary $\mathcal{B}^f$**:
![CTRC_security](../images/CTRC_security.png)

- $b \stackrel{\$}{\leftarrow} \{0,1\}$
- Run adversary $\mathcal{A}$, replying to its oracle queries as follows:
  - When $\mathcal{A}$ makes an oracle query $(M_0, M_1)$ do
    - $C \stackrel{\$}{\leftarrow} E_f(M_b)$
    - Return $C$ to $\mathcal{A}$ as the answer
  - Until $\mathcal{A}$ stops and outputs a bit $b'$
    - If $b' = b$ then return 1 else return 0

Let us analyze $\mathcal{B}$. One can show that

$$
\text{Adv}^{\text{prf}}_F(\mathcal{B}) = \Pr[\mathcal{B} \Rightarrow 1 \text{ in Exp}^{\text{prf-1}}_F] - \Pr[\mathcal{B} \Rightarrow 1 \text{ in Exp}^{\text{prf-0}}_F]
$$

$$
= \Pr[\text{Exp}^{\text{cpa-cg}}_{\text{CTRC}[F]} \Rightarrow 1] - \Pr[\text{Exp}^{\text{cpa-cg}}_{\text{CTRC}[\text{Func}(l,L)]} \Rightarrow 1]
$$

$$
= \frac{1}{2} \cdot \text{Adv}^{\text{ind-cpa}}_{\text{CTRC}[F]}(\mathcal{A}) + \frac{1}{2} - \frac{1}{2} \cdot \text{Adv}^{\text{ind-cpa}}_{\text{CTRC}[\text{Func}(l,L)]}(\mathcal{A}) - \frac{1}{2}
$$

where:
- CTRC[F] is the standard CTRC mode
- CTRC[Func$(l, L)$] is the CTRC mode a random function is used.

We will show that $\text{Adv}^{\text{ind-cpa}}_{\text{CTRC}[\text{Func}(l,L)]}(\mathcal{A}) = 0$ and the statement of the theorem will follow after we justify the resources of $\mathcal{B}$:

$\mathcal{B}$ runs $\mathcal{A}$ and compares two bits. Its number of queries is equal or less than the number of blocks in all $\mathcal{A}$'s queries. The length of $\mathcal{B}$'s queries is the number of queries times $l$ (the length of the block). Clearly, if $\mathcal{A}$ has reasonable resources, then $\mathcal{B}$ does too.

## Summary of Results so far

- AES is believed to be a PRF
- ECB (and any deterministic stateless encryption scheme) is not IND-CPA
- CBCC is not IND-CPA
- CBC$, CTRC, CTR$ are IND-CPA when used with AES
- The security guarantees for CTRC are slightly better than for CBC$, CTR$

## Did We Get All We Wanted?

- Is IND-CPA security definition strong enough (does it take into account all the bad things that can happen?)
- An adversary wants to win: to get some partial information about the plaintext from a challenge ciphertext
- What if the adversary can make the receiver to decrypt other ciphertexts of the adversary's choice, learn the plaintexts and this helps it to win?
- Our definition didn't consider such "chosen-ciphertext" attacks

## IND-CCA

Fix $\mathcal{SE} = (\text{KeySp}, \mathcal{E}, \mathcal{D}), K \stackrel{\$}{\leftarrow} \text{KeySp}$

For an adversary $\mathcal{A}$ and a bit $b$ consider an experiment ind-cca-$b$, i.e., consider two experiments, ind-cca-0 ("left") and ind-cca-1 ("right").

In each experiment, $\mathcal{A}$ is given access to the "left-right" encryption oracle that takes two messages and returns encryption of $M_b$ under $K$, and decryption oracle. $\mathcal{A}$ cannot query the decryption oracle on ciphertexts from the "left-right" encryption oracle.

The IND-CCA advantage of $\mathcal{A}$ (denoted as $\text{Adv}^{\text{ind-cca}}(\mathcal{A})$) is:
$$\Pr[\mathcal{A} \Rightarrow 0 \text{ in ind-cca-0 exp.}] - \Pr[\mathcal{A} \Rightarrow 0 \text{ in ind-cca-1 exp.}]$$

A symmetric encryption scheme $\mathcal{SE}$ is indistinguishable under chosen-ciphertext attacks (IND-CCA secure) if for any adversary $\mathcal{A}$ with "reasonable" resources its ind-cca advantage is "small" (close to 0).

**IND-CCA implies IND-CPA**
  - i.e. IND-CCA is a stronger notion
  - i.e. Any scheme that is IND-CCA is also IND-CPA

**Are the modes we studied IND-CCA?**
  - ECB, CBCC, CBC$, CTRC, CTR$ are not IND-CCA

<br><br>

# Module 5

## Authenticity and Integrity
- Data privacy is not the only important cryptographic goal
- It is also important that a receiver is assured that the data it receives has come from the sender and has not been modified on the way (and detect if it is not the case)
- The goals are data **authenticity** and **integrity**

## Message Authentication Code (MAC)
- Is the primitive for the goal of data authenticity in the symmetric-key setting
- Is defined by:
  - Message space
  - Key generation algorithm (or key space)
  - MAC (tagging, signing) algorithm
  - Verification algorithm

## Security Definition for MACs

Fix $\Pi = (K, \mathcal{MAC}, \mathcal{VF})$

Run $K$ to get $K$

For an adversary $\mathcal{A}$ consider an experiment, called uf-cma (unforgeability under chosen message attack):

Adversary $\mathcal{A}$ has access to:
- $\mathcal{MAC}(K, \cdot)$ oracle
- $\mathcal{VF}(K, \cdot, \cdot)$ oracle

$\mathcal{A}$ outputs $(M, \text{Tag})$

The uf-cma advantage of $\mathcal{A}$, $\text{Adv}^{\text{uf-cma}}(\mathcal{A})$, is defined as:
$$\Pr[\mathcal{VF}(K, M, \text{Tag}) = 1 \text{ and } M \text{ was not queried to the } \mathcal{MAC} \text{ oracle}]$$

UF-CMA security is defined the usual way.

## More on MACs

**Replay Attacks**
- Does the UF-CMA notion capture replay attacks?
  - No. Why?
- It's better to add replay protection to UF-CMA schemes.
  - How?

**PRF as a MAC**
- Any PRF function yields a UF-CMA secure MAC (can be proven)
- But practical PRFs, blockciphers, are only for short inputs
- Can we build blockcipher modes of operation?

**Other MACs**
- CBC-MAC is not UF-CMA for messages or arbitrary (multiple of block length) length messages
- There are several UF-CMA secure blockcipher-based MACs
- Are there MACs based on other primitives, such as hash functions?
  - Yes
  - Let's study hash functions first