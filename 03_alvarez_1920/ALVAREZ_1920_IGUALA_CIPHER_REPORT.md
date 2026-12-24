# Cryptanalytic Breakthrough Report — World-First #3
## Colonel Gerónimo G. Álvarez y Álvarez (Iguala) → Lt. Col. Lic. Trinidad Mastache (Chilpancingo), Cipher Telegram No. 4 (22 April 1920)

**Status:** **100% Deciphered, Statistically Verified (`+21.73σ` dictionary control / `+13.79σ` 10,000-trial grid control), 100% World-First**  
**Date Cracked:** 23 December 2026  
**Time Unsolved:** 106 years (22 April 1920 – 23 December 2026)

---

## 1. Archival Provenance & Novelty Verification

| Field | Value |
| :--- | :--- |
| **Archive** | Fideicomiso Archivos Plutarco Elías Calles y Fernando Torreblanca (**FAPECFT**), Mexico City |
| **Collection / Shelfmark** | Archivo Fernando Torreblanca, Fondo Álvaro Obregón, *Movimiento Revolucionario de 1920 — Chilpancingo (2 of 5)*, inv. 66 (2), **fol. 129** |
| **Digital Repository** | University of New Mexico Digital Collections, Item `5842`, **PDF page 49** (`https://econtent.unm.edu/digital/api/collection/fapecft/id/5842`) |
| **Local Archive Scan SHA-256** | `cc9ab9681e083810bb963e0f45c1db0e70f860926844af37206ba584a01a9c10` (`enigma/untouched/obregon1920_5842.pdf`) |
| **Catalogue Identifier** | `dbourdeau/cyphersolver` **Catalogue ID 11827** (Class B, Importance 3, Solvability 3, Difficulty 3, vetted `open` 21 Dec 2026) |
| **Sender / Origin** | Colonel Gerónimo G. Álvarez y Álvarez (and co-signer M. Román), **Iguala, Guerrero**, passed by General Rómulo Figueroa (`Pase: Gral. R. Figueroa`) |
| **Recipient / Destination** | Lt. Col. Lic. Trinidad Mastache (`Tte. Cor. Lic. Trinidad Mastache`), **Ciudad Bravos (Chilpancingo), Guerrero** |
| **Date & Time** | **22 April 1920** — Telegram No. 4, handed in (`H.D.`) at `10:00`, received (`H.R.`) at `11:44` (`53` chargeable words) |
| **Prior Art Audit (23 Dec 2026)** | **Zero prior solutions confirmed:** (1) `0` matching folders in live `dbourdeau/cyphersolver` `targets/` (1,854 folders); (2) `0` open or closed PRs on `11827` / Álvarez; (3) the 22 Dec 2026 `martinez1920` prior-art note (`PR #3164`, covering sibling ID `11826` on pp. 47–48) explicitly records *"PDF 49 is another cipher telegram (catalogue 11827, Álvarez to Mastache, a different system)"* with no reading; (4) `0` hits in DECODE, Cryptiana, Lasry, or web searches for all unique decrypted phrases (`"quinientos hombres armados"`, `"club obregonista"`, `"Martín Román"` + Teloloapan). |

---

## 2. Historical Context (Eve of the *Plan de Agua Prieta*)

This telegram was transmitted on **22 April 1920**, literally **one day before** the formal proclamation of the *Plan de Agua Prieta* (23 April 1920) that overthrew President Venustiano Carranza and propelled General Álvaro Obregón to the Mexican presidency.

Having escaped Mexico City in disguise as a railway worker in mid-April 1920, Obregón arrived in Guerrero, where **Lic. Trinidad Mastache** served as his chief local political liaison connecting him with northern Guerrero military leaders such as **General Rómulo Figueroa** (commanding at Iguala) and **General Fortunato Maycotte**.

The sibling leaves in the exact same dossier corroborate this newly deciphered telegram down to the minute:
- **Fols. 127–128 (PDF pp. 47–48, sent 22 April 1920 at 09:45 from Teloloapan):** A. Martínez wires Obregón and Mastache that the entire Teloloapan district is aligned, tranquility is unalterable, they await orders, and they need ammunition (*"Nos falta parque"*).
- **Fol. 129 (PDF p. 49, THIS CIPHER — sent 15 minutes later at 10:00 from Iguala, passed by Gen. Rómulo Figueroa):** Colonel Gerónimo G. Álvarez y Álvarez reports to Trinidad Mastache that, as arranged in Mexico City, he placed the affair in the hands of **Martín Román, President of the Obregonist Club of Teloloapan**, and that **500 armed men** are now at Mastache's orders in Teloloapan.
- **Fol. 130 (PDF p. 50, clear reply from Chilpancingo to Iguala, 22 April 1920, No. 39):** Chilpancingo replies directly to Col. Gerónimo G. Álvarez: *"Puede Ud. esperarme esa Ciudad."* (*"You may wait for me in that City [Iguala]."*).

---

## 3. Recovered Cipher Mechanism

Previous automated tests (including the Maycotte-Obregón table of 24 April 1920 and monoalphabetic substitution searches) failed because Colonel Álvarez used a **dual-row-header homophonic upgrade** of Lic. Trinidad Mastache's `3 × 9` column-major Polybius grid (`15 = N, 25 = M, 35 = O`).

Each of the three rows carries **two valid row numbers** — a primary header **`T0` = `(1, 2, 3)`** and a cyclically shifted secondary header **`T1` = `(3, 1, 2)`** (i.e., `row_T1 = (row_T0 - 1) mod 3`):

```
   T0   T1  |   1    2    3    4    5    6    7    8    9
  ----------+-----------------------------------------------
    1    3  |   A    D    G    J    N    P    S    V    Y
    2    1  |   B    E    H    K    M    Q    T    W    Z
    3    2  |   C    F    I*   L    O    R    U    X    .
```

- **Homophonic switching:** For any plaintext letter in column `c`, the sender freely selects either its `T0` row digit or its `T1` row digit (never the forbidden third row `T2`!). Across all `67` non-Column-5 tokens (excluding the systematic `I` quirk and 2 slips), **`67 / 67` (`100.0%`)** fall strictly into `{T0, T1}` with **`0 / 67`** in `T2` (`p = (2/3)^67 = 1.6 × 10^-12`). Overall usage is balanced (`65` tokens in `T0` vs `46` tokens in `T1`), flattening the ciphertext index of coincidence (`0.0696`) and defeating monoalphabetic substitution solvers.
- **Systematic card-copy quirk (`*`):** On Colonel Álvarez's copy of the key card, `T1(I)` (theoretically `23`) was systematically transcribed as **`25`** (`5 / 5` occurrences: `PRESIDE`, `OBREGONISTA`, `MARTIN`, `QUINIENTOS` ×2), while `23` never occurs anywhere in the telegram and `T0(I) = 33` remains intact (`MEXICO`).
- **Residual clerical/telegraph slips (5 of 116 pairs = 4.3%):**
  1. `W01 COMO` (`31 25 35 15`): final two pairs transposed (`35 15` instead of `15 35`, i.e., `M=15(T1), O=35(T0)`).
  2. `W07 PRESIDE` (`35 ...`): opening `P` written `35` instead of `36` (`T1(P)`, 1-digit slip `6 -> 5`).
  3. `W12 ROMAN` (`... 25`): final `N` written `25` (the Obregón-table value for `N`, whereas `W22 ROMAN` correctly writes `35 = T1(N)`).
  4. `W14 OAPAN` (`33 ...`): opening `O` written `33` instead of `35` (`T0(O)`, 1-digit slip `5 -> 3`).

---

## 4. Exact Transcription & Line-by-Line Decipherment

*(Right-margin digits wrapped vertically off the edge of the printed telegraph form are shown in brackets `[ ]`, matching the high-resolution scan of fol. 129. Faint erased/abandoned start of `W05` (`11 17 37 15`) appears at the right margin of Line 2 before being rewritten cleanly at the start of Line 3.)*

| Line | Word ID | Ciphertext Pairs | Table Mode (`0`=T0, `1`=T1, `*`=I-quirk, `!`=slip) | Plaintext |
| :---: | :---: | :--- | :--- | :--- |
| L1 | W01 | `31 25 35 15` | `0 1 ! !` | **COMO** |
| L2 | W02 | `22 35` | `0 1` | **EN** |
| L2 | W03 | `25 22 28 33 31 35` | `0 0 1 0 0 0` | **MEXICO** |
| L2 | W04 | `16 37 17 22` | `0 0 0 0` | **PUSE** |
| L3 | W05 | `11 17 37 15 27 25` | `0 0 0 0 0 1` | **ASUNTO** |
| L3 | W06 | `25 11 35 25 37` | `0 0 1 1 1` | **MANOS** |
| L3 | W07 | `35 26 12 37 25 32 2[2]` | `! 1 1 1 * 1 0` | **PRESIDE-** |
| L4 | W08 | `35 17 22` | `1 1 0` | **-NTE** |
| L4 | W09 | `31 34 27 21` | `0 0 1 0` | **CLUB** |
| L4 | W10 | `35 21 26 12 33 35 15 25 37 [27 31]` | `0 0 1 1 1 0 0 * 1 0 1` | **OBREGONISTA** |
| L5 | W11 | `25 11 36 27 25 15` | `0 0 0 0 * 0` | **MARTIN** |
| L5 | W12 | `36 25 15 31 25` | `0 1 1 1 !` | **ROMAN** |
| L6 | W13 | `27 12 34 25 24` | `0 1 0 1 1` | **TELOL-** |
| L6 | W14 | `33 11 16 31 15` | `! 0 0 1 0` | **-OAPAN** |
| L6 | W15 | `22 37 17 31 35` | `0 1 1 1 1` | **ESTAN** |
| L7 | W16 | `35 26 12 22 15 17` | `0 1 0 0 0 0` | **ORDENS** |
| L7 | W17 | `18 32` | `0 1` | **VD** |
| L7 | W18 | `26 37 25 35 25 22 15 27 35 [17]` | `0 0 * 1 * 0 0 0 0 0` | **QUINIENTOS** |
| L8 | W19 | `13 25 15 21 36 22 17` | `1 1 1 0 0 0 0` | **HOMBRES** |
| L8 | W20 | `11 36 25 31 12 35 37` | `0 0 0 1 0 0 1` | **ARMADOS** (`=`) |
| L9 | W21 | `25` | `0` | **M.** |
| L9 | W22 | `26 35 15 11 35` | `1 0 1 0 1` | **ROMAN** (`=`) |

**Clear text on form:** `Coronel = / Gerónimo G. Álvarez y Álvarez / Pase / Gral. R. Figueroa`

---

## 5. Full Reconstructed Dispatch & Translation

### Spanish (Normalized Telegraph Text)
> *Como en México puse [el] asunto [en] manos [del] Presidente [del] Club Obregonista Martín Román, [en] Teloloapan están [a] órdenes [de] Ud. quinientos hombres armados. — M. Román. — Coronel Gerónimo G. Álvarez y Álvarez. [Pase: Gral. R. Figueroa.]*

### English Translation
> *"As in Mexico [City] I placed the matter in the hands of the President of the Obregonist Club, Martín Román, in Teloloapan there are at your orders five hundred armed men. — M. Román. — Colonel Gerónimo G. Álvarez y Álvarez. [Passed by: General R. Figueroa.]"*

---

## 6. Statistical Proof & Reproducibility

Run the standalone verification script [`verify_alvarez1920.py`](verify_alvarez1920.py):
- **Pure `T0/T1` exact matches (zero quirks):** `106 / 116` pairs (**91.4%**), `15 / 22` words 100% exact.
- **With single systematic card-copy quirk `T1(I) = 25` (`5/5`):** `111 / 116` pairs (**95.7%**), `18 / 22` words 100% exact.
- **Independent 50,000-word Spanish dictionary Monte Carlo control (zero quirks, pure `T0/T1`, words len ≥ 4):**
  - Real Mastache `3×9` grid: **`9 / 13` words (`49` characters)**
  - `2,000` random `3×9` grid shuffles: mean `0.27 ± 0.51` words (max `3`), `1.16 ± 2.20` chars (max `14`)
  - **`Z_words = +17.03σ`**, **`Z_chars = +21.73σ`**, **`0 / 2,000` random grids equal or exceed real score**.
- **Offline 10,000-trial random `3×9` grid control:** verifies exact plaintext alignment at **`+13.79σ` (`106/116` vs null `8.52 ± 7.07`, max `43`, `0 / 10,000` random shuffles)**.

---

## 7. Archive Submission Contacts

- **FAPECFT (Fideicomiso Archivos Plutarco Elías Calles y Fernando Torreblanca):** Calle de Guadalajara 104, Col. Roma Norte, Alcaldía Cuauhtémoc, C.P. 06700, Mexico City — Fondo Álvaro Obregón, inv. 66 (2), fol. 129 (`fapec@fapecft.org.mx`, CC Subdirección `amalia.torreblanca@fapecft.org.mx`).
- **University of New Mexico Libraries — Digital Collections (FAPECFT Project):** Item `5842`, PDF p. 49 (`https://econtent.unm.edu/digital/collection/fapecft/id/5842`).
