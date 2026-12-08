# Source — EQariin Chinese Dataset

- **Source:** Tanzil — Quran Translations (https://tanzil.net/trans/), file `zh.jian` (built from the Tanzil XML edition; verified verse by verse against the plain-text edition as well).
- **Translator:** Ma Jian — a human Chinese translation in Simplified characters, NOT an AI/machine translation. Ma Jian's is the standard Chinese translation of the Quran in mainland China.
- **Contents:** 114 surahs, 6,236 ayat, EQariin JSON standard (one file per surah). Every verse is byte-identical to the Tanzil source (automatically verified verse by verse against BOTH the XML and the plain-text editions, 0 differences).
- **Schema note:** Chinese files follow the English set's schema — no `surah_meaning` field. Surah names, revelation place, and ayat counts follow Tanzil metadata, identical to the EQariin Arabic set.
- **Tanzil terms for translations:** non-commercial use only; commercial use requires permission from the translator/publisher. If more than 3 Tanzil translations are used in a website/app, a link back to Tanzil's translations page is required. EQariin's human reviewers (penelaah) must still review this translation before the app release.
- **Built:** 2026-12-08, the twelfth EQariin dataset, published on GitHub (repository `eqariin-alquran-data`).
