# Source — EQariin Russian Dataset

- **Source:** Tanzil — Quran Translations (https://tanzil.net/trans/), file `ru.kuliev` (built from the Tanzil XML edition; verified verse by verse against the plain-text edition as well).
- **Translator:** Elmir Kuliev — a human Russian translation, NOT an AI/machine translation. Kuliev's is the most widely used modern Russian translation of the Quran.
- **Contents:** 114 surahs, 6,236 ayat, EQariin JSON standard (one file per surah). Every verse is byte-identical to the Tanzil source (automatically verified verse by verse against BOTH the XML and the plain-text editions, 0 differences).
- **Schema note:** Russian files follow the English set's schema — no `surah_meaning` field. Surah names, revelation place, and ayat counts follow Tanzil metadata, identical to the EQariin Arabic set.
- **Tanzil terms for translations:** non-commercial use only; commercial use requires permission from the translator/publisher. If more than 3 Tanzil translations are used in a website/app, a link back to Tanzil's translations page is required. EQariin's human reviewers (penelaah) must still review this translation before the app release.
- **Built:** 2026-12-08, the tenth EQariin dataset. From this release on, EQariin datasets are published on GitHub (repository `eqariin-alquran-data`) instead of Google Drive.
