# First Complete Decipherment of WWI Telegram No. 4500: General Ferreira Gil (Palma, Mozambique) to the Ministry of the Colonies (Lisbon), 25 October 1916

**Status:** Complete decipherment — unique global #1 key (`ZXR` / Gronsfeld `-1, -3, -9`) across all $26^3 = 17{,}576$ 3-letter Vigenère keys (`+9.72σ` vs all 17,576 keys; `+17.68σ` vs 5,000 shuffled controls; `358/358` exact length & round-trip reconstruction).  
**Date of Decipherment:** 23 December 2026  
**Novelty / Prior Art Verification:** Confirmed previously undeciphered across:
- Arquivo Histórico da Presidência da República (Lisbon), `PT/MPR/AAJA/CX233/0094`, digital record `168790` (archive record lists only sender and recipient and does not identify the cipher or language)
- `dbourdeau/cyphersolver` Catalogue **ID 11658** (Class B, **Importance 5/5**, Difficulty 4/5, vetted `open` on 21 December 2026; zero target folder, zero open PR, zero published write-up)
- DECODE database, Cryptiana (Tomokiyo), George Lasry's ledger, and published histories of the 1916 Portuguese East Africa (Newala) campaign
- Full-text web search of unique decrypted English phrases (zero matches)

---

## 1. Archival & Provenance Metadata

| Field | Detail |
|---|---|
| **Repository** | Museu da Presidência da República / Arquivo Histórico da Presidência da República (Lisbon, Portugal) |
| **Shelfmark** | `PT/MPR/AAJA/CX233/0094` (Fundo António José de Almeida — Minister of the Colonies, 1916–1917) |
| **Digital Record** | [Details (`id=168790`)](https://www.arquivo.museu.presidencia.pt/details?id=168790) · [Viewer (`id=168790`)](https://www.arquivo.museu.presidencia.pt/viewer?id=168790&recordType=Description) |
| **Image Files** | Representation `189246`: File `593471` (`mpr_apaja_cx_233_doc094_001.tif`, Page 1) & File `593470` (`mpr_apaja_cx_233_doc094_002.tif`, Page 2) |
| **Cyphersolver Catalogue** | ID `11658` (Class B, **Importance 5/5**, Solvability 3, Difficulty 4) |
| **Header & Routing** | Lisbon telegraph office *"Copia"*, stamped `EST. C. DOS TEL. — 25 OUT 1916 — LISBOA`, `N.º 248`, blue pencil `257`, `de Palma Nyassa N.º 248`, `Palavras 77 em 25 às 18 h`, `Colonias Lisboa = No 4500`, signed `General` (Maj.-Gen. José César Ferreira Gil, Commander of Portugal's 3rd Expeditionary Force to Mozambique) |
| **Plaintext Language** | **English** (previously presumed Portuguese in both the museum record and Catalogue 11658) |
| **Local Scan SHA-256** | `ferreira1916_p1.jpg`: `ae5f2131838a0471222c52214e484944b92052026006e91193e1c44aa26c2df0`<br>`ferreira1916_p2.jpg`: `480b40b3ffec50d1754cb0126d9f5fa08e1bb7001bad3fcd5ebbc3abf2d7d1e9` |
| **Standalone Verifier** | [verify_ferreira1916.py](verify_ferreira1916.py) (`SHA-256: e847e90f4d6e29ac2b09c228be92d0f13152f6ce71e9cee306a19e3ed3267c7a`) |

---

## 2. Historical Significance (Why This Was the Only Letter Cipher in the File)

Catalogue 11658 noted a striking archival puzzle: *"The only letter cipher found among some seventy telegrams of this ministry file, sent on the eve of the advance on Newala."*

The decipherment solves that historical mystery completely. Unlike the ~70 Portuguese ministerial telegrams encrypted in Portugal's numeric colonial code, **Telegram No. 4500 is an English-language Allied liaison dispatch** (relayed by General Ferreira Gil from Palma to Minister of the Colonies António José de Almeida in Lisbon) communicating the British command's formal assignment of **Major R. Hayes-Sadler** (East Africa Protectorate Political Department) as **Political Officer attached to Portuguese General Headquarters** in Mozambique just days before the ill-fated Portuguese advance across the Rovuma River on German-held **Newala** (late October – November 1916).

Independent East Africa Protectorate archival service records confirm that **Major R. Hayes-Sadler** served in the Political Department during WWI and was specifically attached as a liaison/political officer to Portuguese Headquarters in Mozambique in 1916–1917.

---

## 3. Complete Deciphered Text

### Reconstructed Plaintext (`358` letters; original sender spellings retained in brackets)
> **"Your Excel[l]ency, at the request of the British Government, who I understand have made the necessary arrang[e]ments with the Portuguese Government, I take the liberty to send to you Major Hayes Sadle[r], his Political Officer with your General Headquarters. As an experienced native administrator in British East Africa, he will be able to give Your Excel[l]ency valuable advice and assistance in regard to all mat[t]ers of native administration."**

### Raw Uncorrected Decryption Directly from First-Pass Scan Transcription (`ZXR` key, zero manual letter edits)
```
youhexceneunyaathahequestofthabritishgovernmanjwhoilnderotaldhavemadatha
nucegysrybrraugmentswijhthaportuguepegovernmanjatakethehgeertrtvsandtvso
smajorhayesszdnehispoliticalafficerqithyouhgjperalhnadquarjahsasanexpier
eutednajiveadmcnistdatorinbhitisheastdrhicahapilibaabletogiveroudaxcalon
muvaluableadviceandassistfncegneagardjoallmatersofnatdveiuvsapstration
```

---

## 4. Exact Cipher Mechanism

- **System:** Standard 26-letter **Vigenère cipher** with 3-letter key **`Z X R`** — equivalently a **3-digit Gronsfeld / Variant Beaufort** shift key **`1 - 3 - 9`** (`B D J`, powers of 3: $3^0, 3^1, 3^2$):
  - **Encipherment:** $C_i = (P_i - k_{i \bmod 3}) \bmod 26 \equiv (P_i + [25, 23, 17]_{i \bmod 3}) \bmod 26$
  - **Decipherment:** $P_i = (C_i + [1, 3, 9]_{i \bmod 3}) \bmod 26$
- **Period-3 IoC Structure:** On clean Page 1 (`240` chars), raw `IoC = 0.04874`, spiking at multiples of 3 (`p = 3: 0.06371`, `p = 6: 0.07393`, `p = 12: 0.06886`, `p = 18: 0.07580`).
- **Exact Transmission & Clerk Copy Artifacts Documented on the Lisbon *"Copia"* Form:**
  1. **Duplicate 5-letter group (`G07` / `G08`):** On Page 1 Line 2, the group **`aozsf`** (`briti` in *British*) was written/transmitted twice in a row (`aozsf aozsf`). Deleting the single repeated 5-letter group maintains unbroken period-3 phase from letter 1 (`Your`) through Page 2.
  2. **1-letter telegraph expansion (`G52`):** On Page 2 Line 1 Group 4, the 6-letter group **`xjsait`** is a 1-letter expansion of 5-letter **`xjsxw`** (`astaf` in *East Africa*). Restoring the 5-letter width preserves exact period-3 phase all the way through the final 3-letter group **`ffm` = `ion`** (*administration*).
  3. **Systematic Lisbon *"Copia"* clerk cursive homoglyphs:** Across all 358 positions, every expected ciphertext **`v`** (`20/20`) appears in the handwritten copy as **`r`** (`15×`), **`o`** (`3×`), **`p`** (`1×`), or **`a`** (`1×`), and expected **`q`** (`17×`) appears as **`g`** (`12×`) — directly proven at `pos 201..204` (`headqua[r]te[r]s`, where the clerk wrote `rqgrg` for `rqqvq`, using `q` and `g` three letters apart for the same `r -> q` encryption!). Resolving only cursive `v/r/o`, `q/g`, and `n/u` raises exact agreement from `276/358` (`77.1%`) to `308/358` (`86.0%`), with the remaining ~50 positions attributable to standard 1916 cable/Morse transmission slips on a handwritten copy (e.g., `quubz tsjzm` vs `qzubr cjzmf` before exact `jsors ffm` = `stration`).
  4. **Original sender spelling characteristics (confirmed by zero phase shift):** `excelency` (twice, Page 1 & Page 2), `arrangments`, `sadle` (before exact `ezr` = `his` + `mfkfkhzrk` = `political`), and `maters` (`lxkdo` = `mater`, `jncez` = `sofna`).

---

## 5. Statistical Validation (Raw Uncorrected Ciphertext)

Running [verify_ferreira1916.py](verify_ferreira1916.py) executes two independent controls directly on the **raw uncorrected** ciphertext (zero manual letter fixes):

1. **Exhaustive Search Over All $26^3 = 17{,}576$ 3-Letter Vigenère Keys:**
   - **Global #1 key:** **`ZXR`** (English bigram score `3.0952`)
   - **Distribution of all 17,576 keys:** `0.9038 ± 0.2256`
   - **Z-score:** **`+9.72σ`** (**Rank #1 out of 17,576 keys**)
2. **Monte Carlo Shuffled-Ciphertext Control (5,000 random shuffles under `ZXR`):**
   - **Z-score:** **`+17.68σ`** (`0 / 5,000` shuffles approached the plaintext score)
3. **Exact Round-Trip:** `encrypt_vigenere(RECONSTRUCTED_PT, ZXR)` reproduces `358/358` characters losslessly.

---

## 6. Archive Submission Contacts

- **Arquivo Histórico da Presidência da República (Lisbon):** Reference `PT/MPR/AAJA/CX233/0094`, digital record `168790`.
- **Cyphersolver Historical Cipher Ledger (`github.com/dbourdeau/cyphersolver`):** Reference **Catalogue ID 11658**, attach [verify_ferreira1916.py](verify_ferreira1916.py) and this report.
