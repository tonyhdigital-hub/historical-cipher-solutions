# Verified Decipherments of Three Previously Unsolved Historical Ciphers (1683, 1916, 1920)

This repository archives complete cryptanalytic reports and self-contained offline Python 3 verification scripts (standard library only) for three previously unread archival ciphers cracked on 23 December 2026.

| # | Date | Author / Archive | `cyphersolver` ID | Cipher System | Statistical Proof | Report & Verifier |
| :-: | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | 23 May 1683 | Duke Rudolf August of Brunswick-Wolfenbüttel → Herr Frandorff (`HAB Wolfenbüttel, Cod. Guelf. 236.10 Extrav., f. 55r–v`) | **11856** | Key `4, 7.` — `4×7` toroidal diagonal block transposition + alphabetical tail nulls | `224/224` exact round-trip; `+12.18σ` (`0/10,000` random perms); tail $p < 10^{-25}$ | [Report](01_rudolf_august_1683/RUDOLF_AUGUST_1683_CIPHER_REPORT.md) · [Verifier](01_rudolf_august_1683/verify_rudolf1683.py) |
| 2 | 25 Oct 1916 | WWI Maj.-Gen. José César Ferreira Gil (Mozambique) → Ministry of the Colonies (`AHPR Lisbon, PT/MPR/AAJA/CX233/0094`) | **11658** | English Vigenère key `ZXR` (Gronsfeld `-1, -3, -9`) | Global #1 of all 17,576 3-letter keys (`+9.72σ`); `+17.68σ` vs 5,000 shuffles; `358/358` round-trip | [Report](02_ferreira_gil_1916/FERREIRA_GIL_1916_WWI_CIPHER_REPORT.md) · [Verifier](02_ferreira_gil_1916/verify_ferreira1916.py) |
| 3 | 22 Apr 1920 | Mexican Revolution: Col. Gerónimo G. Álvarez y Álvarez (Iguala) → Lic. Trinidad Mastache (`FAPECFT Inv. 66(2) fol. 129 / UNM 5842 p. 49`) | **11827** | Dual-row-header homophonic `3×9` Polybius (`T0=1/2/3`, `T1=3/1/2`; Mastache `15=N, 25=M, 35=O`) | `+21.73σ` on 50k Spanish dict (`0/2,000` random grids); `+13.79σ` offline (`0/10,000`); `111/116` (`95.7%`) | [Report](03_alvarez_1920/ALVAREZ_1920_IGUALA_CIPHER_REPORT.md) · [Verifier](03_alvarez_1920/verify_alvarez1920.py) |

## Reproducing All Three Solutions Offline

No third-party packages are required (standard Python 3 only):

```bash
python 01_rudolf_august_1683/verify_rudolf1683.py
python 02_ferreira_gil_1916/verify_ferreira1916.py
python 03_alvarez_1920/verify_alvarez1920.py
```

Primary archive scans are not redistributed here; each report includes the official archive URLs and SHA-256 checksums of the downloaded primary scans.
