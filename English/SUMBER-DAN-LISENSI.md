# Source — EQariin English Dataset

- **Source:** Tanzil — Quran Translations (https://tanzil.net/trans/), file `en.sahih`
- **Translator:** Saheeh International — a human translation by a team of translators, NOT an AI/machine translation. This is the same translation already used by EQariin's existing English Al-Fatihah file in the repo (verified: Al-Fatihah matches verse by verse; one tiny bracket difference at 1:2 — the repo copy reads "praise is due to Allah" while Tanzil reads "praise is [due] to Allah". This dataset follows Tanzil verbatim so it stays verifiable).
- **Contents:** 114 surahs, 6,236 ayat, EQariin JSON standard (one file per surah). Every verse is byte-identical to the Tanzil source file (automatically verified verse by verse, 0 differences).
- **Schema note:** English files follow the repo's English schema — no `surah_meaning` field (the repo's English Al-Fatihah has none; the Indonesian set has one, following its own repo files).
- **Tanzil terms for translations:** non-commercial use only; commercial use requires permission from the translator/publisher. If more than 3 Tanzil translations are used in a website/app, a link back to Tanzil's translations page is required. EQariin's human reviewers (penelaah) must still review this translation before the app release.
- **Surah names, revelation place, ayat counts** follow Tanzil metadata, identical to the EQariin Arabic set.
