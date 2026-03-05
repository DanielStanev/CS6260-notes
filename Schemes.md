# Encryption Modes

## One-Time Pad

OneTimePad = $(\mathcal{K}, \mathcal{E}, \mathcal{D})$, $\mathcal{M}sgSp = \{0, 1\}^n$
- $\mathcal{K}$: return a random n-bit string, $\mathcal{K}eySp = \{0, 1\}^n$
- $\mathcal{E}(K, M)$: $C \leftarrow M \oplus K$ return $C$
- $\mathcal{D}(K, C)$: $M \leftarrow C \oplus K$ return $M$

**Example**
- $M = 011111111011101$
- $K = 110010011010100$
- $C = 101101100001001$


## ECB - Electronic Code Black

![ECB](../images/ECB.png)

## CBC$ - Cipher block chaining with random IV

![CBC](../images/CBC.png)

## CBCC - Cipher block chaining with counter IV

![CBC](../images/CBC_stateful.png)

## CTR$ - Randomized counter

![CTR$](../images/CTR.png)

## CTRC - Stateful counter

![CTRC](../images/CTRC.png)