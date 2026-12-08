# Source — EQariin French Dataset

- **Source:** Tanzil — Quran Translations (https://tanzil.net/trans/), file `fr.hamidullah` (built from the Tanzil XML edition; the plain-text edition `fr.hamidullah.txt` is included as well and matches verse by verse).
- **Translator:** Muhammad Hamidullah — a human French translation by the scholar Muhammad Hamidullah, NOT an AI/machine translation. It is the classic reference French translation of the Quran.
- **Contents:** 114 surahs, 6,236 ayat, EQariin JSON standard (one file per surah). Every verse is byte-identical to the Tanzil source (automatically verified verse by verse against BOTH the XML and the plain-text editions, 0 differences).
- **Schema note:** French files follow the English set's schema — no `surah_meaning` field. Surah names, revelation place, and ayat counts follow Tanzil metadata, identical to the EQariin Arabic set.
- **Tanzil terms for translations:** non-commercial use only; commercial use requires permission from the translator/publisher. If more than 3 Tanzil translations are used in a website/app, a link back to Tanzil's translations page is required. EQariin's human reviewers (penelaah) must still review this translation before the app release.
- **Built:** 2026-12-06, released 2026-12-07 — the eighth EQariin dataset after Arabic, Indonesian, English, Urdu, Bengali, Turkish, and Persian.
