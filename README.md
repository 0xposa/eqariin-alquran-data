# EQariin — Al-Qur'an Data

Open Quran datasets from **EQariin**, a multilingual Quran ecosystem built on one principle:

> **The Quran is translated by humans, never by machines.**
> Human transmission has kept its verses unchanged for 1400 years — translation is an *amanah* guarded by people.

Every dataset here is a trusted **human** translation, converted to a clean JSON standard and **verified verse by verse** against its source before release. Anyone can download, check, and verify them — that is how these datasets stay trustworthy.

## Languages — 22 of 113 released

| # | Language | Folder | Translation |
|---|----------|--------|-------------|
| 1 | Arabic | `Arabic/` | Madinah mushaf text (Uthmani) |
| 2 | Bahasa Indonesia | `Bahasa Indonesia/` | Kementerian Agama RI |
| 3 | English | `English/` | Saheeh International |
| 4 | Urdu | `Urdu/` | Fateh Muhammad Jalandhry |
| 5 | Bengali | `Bengali/` | Muhiuddin Khan |
| 6 | Turkish | `Turkish/` | Diyanet İşleri Başkanlığı |
| 7 | Persian | `Persian/` | Naser Makarem Shirazi |
| 8 | French | `French/` | Muhammad Hamidullah |
| 9 | Spanish | `Spanish/` | Raúl González Bórnez |
| 10 | Russian | `Russian/` | Elmir Kuliev |
| 11 | German | `German/` | Frank Bubenheim & Nadeem Elyas |
| 12 | Chinese | `Chinese/` | Ma Jian (Simplified) |
| 13 | Hausa | `Hausa/` | Abubakar Mahmoud Gumi |
| 14 | Azerbaijani | `Azerbaijani/` | Alikhan Musayev |
| 15 | Dutch | `Dutch/` | Fred Leemhuis |
| 16 | Bosnian | `Bosnian/` | Besim Korkut |
| 17 | Hindi | `Hindi/` | Muhammad Farooq Khan & Muhammad Ahmed |
| 18 | Albanian | `Albanian/` | Sherif Ahmeti |
| 19 | Malayalam | `Malayalam/` | Cheriyamundam Abdul Hameed & Kunhi Mohammed Parappoor |
| 20 | Uzbek | `Uzbek/` | Muhammad Sodik Muhammad Yusuf |
| 21 | Swahili | `Swahili/` | Ali Muhsin Al-Barwani |
| 22 | Tajik | `Tajik/` | AbdolMohammad Ayati |

Each language: **114 surahs, 6,236 ayat**, released only after a double verification against the source editions showed **0 differences**.

More languages are coming — 91 to go.

## Format

Each language folder has two subfolders: `json/` with one JSON file per surah, named after the surah (e.g. `Al-Fatihah.json`), and `xml/` with the complete source file `source.xml` (all 114 surahs in a single XML file) that the JSON files were built and verified from:

```json
{
  "surah_number": 1,
  "surah_name": "Al-Fatihah",
  "revelation_place": "Makkiyyah",
  "ayat_count": 7,
  "ayat": [
    { "ayat_number": 1, "text": "..." }
  ]
}
```

The Indonesian set additionally carries a `surah_meaning` field.

## Verification

Found an error? That is exactly what this repository is for. Open an issue with the surah and ayah number, what is wrong, and the suggested fix. Every valid finding is checked against the source and credited in the EQariin verifier system.

## License & sources

These datasets are shared for **non-commercial use**; each translation remains under its own translator's and publisher's terms. The EQariin JSON conversion and verification work is shared openly so anyone can re-verify every verse.
