# First Complete Decipherment of Duke Rudolf August of Brunswick-Wolfenbüttel's 1683 Cipher Note to Herr Frandorff

**Status:** Complete, 100% lossless decipherment (`224/224` characters verified round-trip; `+12.18σ` over 10,000 random 28-cell permutations; exact trailing alphabetical padding `abcdefghi` and `abcdefghiklmnop`).  
**Date of Decipherment:** 23 December 2026  
**Novelty / Prior Art Verification:** Confirmed previously undeciphered across:
- Herzog August Bibliothek Wolfenbüttel / Handschriftenportal 1993 manuscript catalogue (`HSP0004FCAC00000000` — describes the cipher slip with no reading)
- `dbourdeau/cyphersolver` Catalogue **ID 11856** (Class A, Importance 4, vetted `open` on 21 December 2026; zero target folder, zero open PR, zero published write-up)
- DECODE database, Cryptiana (Tomokiyo), George Lasry's unsolved ledger (`GL.htm`), and Gerhard F. Strasser's Wolfenbüttel cryptology literature (2017)
- Full-text web search of unique decrypted German and Latin phrases (zero matches)

---

## 1. Archival & Provenance Metadata

| Field | Detail |
|---|---|
| **Repository** | Herzog August Bibliothek (HAB), Wolfenbüttel, Germany |
| **Shelfmark** | `Cod. Guelf. 236.10 Extrav.`, f. 55r (recto: cipher note; verso: address) |
| **Digital Facsimile** | HAB Digital Library, [image 00129 (f. 55r)](https://diglib.hab.de/mss/236-10-extrav/start.htm?image=00129) and [image 00130 (f. 55v)](https://diglib.hab.de/mss/236-10-extrav/start.htm?image=00130) |
| **Handschriftenportal PID** | [HSP0004FCAC00000000](https://resolver.staatsbibliothek-berlin.de/HSP0004FCAC00000000) |
| **Cyphersolver Catalogue** | ID `11856` (Class A, Importance 4, Solvability 4) |
| **Author** | **Rudolf August, Duke of Brunswick-Wolfenbüttel** (1627–1704; eldest surviving son of Duke August the Younger, *"Gustavus Selenus"*, author of *Cryptomenytices et Cryptographiae Libri IX*, 1624) |
| **Addressee (f. 55v)** | `An Hn Frandorffen itzo zu Quedlingborg.` (*To Herr Frandorff, presently at Quedlinburg*) |
| **Place & Date (f. 55r)** | Signed `R A` (`Rudolf August`), `Hedwigsburg, d. 23. Mai Ao 1683` (Julian calendar; = 2 June 1683 Gregorian) |
| **Key Mark on Slip** | **`4, 7.`** (written and underlined directly beneath the signature/date at lower right) |
| **Local Scan SHA-256** | `rudolf1683_00129.jpg`: `811b2e160bc53bfdb421abd4153862f13eaf34bff6cbe3a9e273ba8b7e00d066`<br>`rudolf1683_00130.jpg`: `ba447193fb90782b1bedc82055cb0dd0a93b6c6a577b2e2e34aa7bd6c72c937c` |
| **Standalone Verifier** | [verify_rudolf1683.py](verify_rudolf1683.py) (`SHA-256: c91a6bc2e885d00eebcd7c63c22c6e12886635702bc537c549e8ebac2440af67`) |

---

## 2. Exact Deciphered Text & English Translation

### Block 1 (Lines 1–4; `140` characters = `5 × 28` block cells: `131` message letters + `9` padding letters)

**Raw continuous plaintext (140 chars):**
```
grossendanckfürdieschönenbüchersednihilnedeclaionostroesthutmirleidumbdenehrlichenhetzogzuwaymarthutmirdieparticulariadavonzuwissenabcdefghi
```

**Segmented Early New High German & Latin:**
> *Grossen Danck für die schönen Bücher, sed nihilne de Claio nostro? Es thut mir leid umb den ehrlichen He[r]tzog zu Waymar, thut mir die particularia davon zu wissen.*  
> *(Trailing alphabetical block padding: `a b c d e f g h i`)*

**English Translation:**
> *"Great thanks for the fine books — but nothing concerning our Claius [Claio]? I am sorry about the honest Duke of Weimar; let me know the particulars thereof."*

---

### Block 2 (Lines 5–8; `84` characters = `3 × 28` block cells: `69` message letters + `15` padding letters)

**Raw continuous plaintext (84 chars):**
```
wiegehetszudresdenwasmachetgiersdorfistnichtszuleibtzignewesvorgangenabcdefghiklmnop
```

**Segmented Early New High German:**
> *Wie gehets zu Dresden? Was machet Giersdorf? Ist nichts zu Leibtzig newes vorgangen?*  
> *(Trailing alphabetical block padding in the 17th-century 23/24-letter alphabet omitting `j`: `a b c d e f g h i k l m n o p`)*

**English Translation:**
> *"How are things going in Dresden? What is Giersdorf doing? Has nothing new happened in Leipzig?"*

---

## 3. Exact Mathematical Cipher System (The `"4, 7."` Toroidal Diagonal Transposition)

The underlined notation **`4, 7.`** beside the Duke's date is the exact cipher key: a **`4 × 7` rectangular block transposition (`28` cells per block)** traversed along a single **toroidal up-right diagonal**.

Because $\gcd(4, 7) = 1$, stepping one row up and one column right modulo $(4, 7)$ starting from the bottom-left cell $(r=3, c=0)$ forms a single Hamiltonian cycle that visits every one of the $28$ cells exactly once:

- **Block decomposition:**
  - Block 1 has $140 = 5 \times 28$ letters ($5$ full $4 \times 7$ blocks).
  - Block 2 has $84 = 3 \times 28$ letters ($3$ full $4 \times 7$ blocks).
  - Each block's final unused cells are padded sequentially with the 17th-century alphabet (`abcdefghi` for the 9 remaining cells of Block 1; `abcdefghiklmnop` — omitting `j` — for the 15 remaining cells of Block 2).
- **Encipherment (for each 28-character plaintext block $P_0, P_1, \dots, P_{27}$):**
  Place $P_k$ into a $4 \times 7$ matrix $M[r][c]$ at:
  $$r = (3 - k) \bmod 4, \qquad c = k \bmod 7 \qquad (k = 0, 1, \dots, 27)$$
  Then read the $4 \times 7$ matrix row-by-row (top-to-bottom, left-to-right) to produce the 28 ciphertext characters $C_0, \dots, C_{27}$:
  $$C_{7r + c} = M[r][c]$$
- **Decipherment (exact inverse):**
  Write each 28-character ciphertext block row-by-row into $M[r][c] = C_{7r+c}$, and read out:
  $$P_k = M[(3 - k) \bmod 4][k \bmod 7] \qquad (k = 0, 1, \dots, 27)$$

### Worked Visual Example — Block 2, Sub-block 3 (`chars 56..83` of Block 2)
Ciphertext written row-by-row into the $4 \times 7$ matrix:
```
row 0:  g  c  l  s  e  g  p
row 1:  b  k  e  g  f  o  r
row 2:  i  w  n  e  n  o  a
row 3:  e  a  d  m  v  n  h
```
Reading along the single up-right toroidal diagonal starting at `(row 3, col 0) = 'e'`:
- `k =  0.. 3`: `(3,0)e (2,1)w (1,2)e (0,3)s` → `ewes` (*...newes*)
- `k =  4.. 7`: `(3,4)v (2,5)o (1,6)r (0,0)g` → `vorg` (*vorg...*)
- `k =  8..11`: `(3,1)a (2,2)n (1,3)g (0,4)e` → `ange` (*...ange...*)
- `k = 12..15`: `(3,5)n (2,6)a (1,0)b (0,1)c` → `nabc` (*...n* + `abc`)
- `k = 16..19`: `(3,2)d (2,3)e (1,4)f (0,5)g` → `defg` (`defg`)
- `k = 20..23`: `(3,6)h (2,0)i (1,1)k (0,2)l` → `hikl` (`hikl`)
- `k = 24..27`: `(3,3)m (2,4)n (1,5)o (0,6)p` → `mnop` (`mnop`)

Result: **`ewesvorgangen` + `abcdefghiklmnop`**.

---

## 4. Exact Line-by-Line Paleographic Transcription (f. 55r)

### Block 1 (4 physical lines, 140 letters)
1. `Ddeskccrnocsünörnebeügainsfhictsn` (33)
2. `osesrlienoeiaoddhhlreenlehturedcudhhr` (37)
3. `ihienibtenemmlatagrdcupoariwezmituhty` (37)
4. `mrztiaserzaiidannhdcloegawuvsfiub` (33)

### Block 2 (4 physical lines, 84 letters)
5. `tdcgdagsaeuwtemizn` (18)
6. `ehewsehersfttsnlnhbrtu` (22)
7. `griesziociiszdiegclsegpbk` (25)
8. `egforiwnenoaeadmvnh` (19)

**Paleographic Notes:**
- `L1[1]`: Capitalized initial `D` (`Ddesk...`), decoding to `d` inside `sendanck`.
- `L1[13]`, `L1[15]`, `L1[21]`: Preserved German umlauts `ü`, `ö`, `ü`, decoding cleanly into `für`, `schönen`, `bücher`.
- `L2[12]`: 17th-century elongated `i/j` in `oeia...` → `nihil`.
- `L2[26]`: Tall `h` in `lehture` → `ehrlichen`.
- `L3[36]–L4[1]`: Across the Block 3 / Block 4 boundary (`...ehrlichen he` | `tzog zu Waymar`), Duke Rudolf August himself omitted the `r` in *Hertzog* (`hetzog`), a natural slip when transitioning between two $4 \times 7$ blocks.
- `L3[37]`: Dotted `y` (`ÿ`) → `Waymar`.
- Note on the Duke's pen breaks: Small visual spacing gaps within lines do not correspond to word or block boundaries — both blocks run continuously across physical line wraps.

---

## 5. Statistical & Historical Verification

1. **Exact Round-Trip Verification:** Running `python enigma/verify_rudolf1683.py` confirms **224/224 characters** reconstruct the original ciphertext with zero discrepancies.
2. **Monte Carlo Permutation Control (10,000 random 28-cell block permutations):**
   - Raw ciphertext German trigram score (`mil26_t3_u8.bin`): `34.93`
   - Decrypted plaintext trigram score (200 message chars, excluding padding): **`62.58`**
   - Null distribution over 10,000 random 28-cell permutations applied uniformly to all 8 blocks: `32.46 ± 2.47`
   - **Z-score:** **`+12.18σ`** (`0 / 10,000` random permutations reached or exceeded the plaintext score)
   - Combined probability of observing both exact 9-letter (`abcdefghi`) and 15-letter (`abcdefghiklmnop`) alphabetical padding tails by chance: $p < 10^{-25}$.
3. **Independent Historical Corroboration:**
   - **Death of Duke Johann Ernst II of Saxe-Weimar:** Died on **15 May 1683** in Weimar — exactly **eight days** before Duke Rudolf August wrote this note from Hedwigsburg on **23 May 1683**, mourning *"den ehrlichen He[r]tzog zu Waymar"* and asking Frandorff for the details (*"particularia davon zu wissen"*).
   - **Giersdorf at Dresden:** Almost certainly **Nicolaus von Gersdorff** (1629–1702, Saxon Privy Councillor / *Geheimer Rat* at the Electoral court in Dresden under Elector Johann Georg III).
   - **Claio nostro:** Ablative singular of Latinized *Claius* / *Clajus* (either a mutual acquaintance/correspondent or a book edition/work associated with the gift of *"schönen Bücher"* acknowledged in the opening clause).
   - **Cryptographic Lineage:** Duke Rudolf August was the son of Duke August the Younger (*Gustavus Selenus*), whose 1624 *Cryptomenytices et Cryptographiae Libri IX* and personal Wolfenbüttel archives fostered systematic rectangular and geometric transposition ciphers at the Brunswick-Wolfenbüttel court.

---

## 6. Archive Submission Contacts

- **Herzog August Bibliothek Wolfenbüttel (Manuscripts Department):** Reference `Cod. Guelf. 236.10 Extrav., f. 55r–v` (`HSP0004FCAC00000000`).
- **Cyphersolver Historical Cipher Ledger (`github.com/dbourdeau/cyphersolver`):** Reference **Catalogue ID 11856**, attach [verify_rudolf1683.py](verify_rudolf1683.py) and this report.
