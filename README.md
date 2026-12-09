# EQariin — Al-Qur'an Data

Open Quran datasets from **EQariin**, a multilingual Quran ecosystem built on one principle:

> **The Quran is translated by humans, never by machines.**
> Human transmission has kept its verses unchanged for 1400 years — translation is an *amanah* guarded by people.

Every dataset here is a trusted **human** translation, converted to a clean JSON standard and **verified verse by verse** against its source before release. Anyone can download, check, and verify them — that is how these datasets stay trustworthy.

## Languages — 33 of 113 released

| # | Language | Folder | Translation |
|---|----------|--------|-------------|
| 1 | Arabic | `Arabic - Saudi Arabia/` | Madinah mushaf text (Uthmani) |
| 2 | Bahasa Indonesia | `Indonesian - Indonesia/` | Kementerian Agama RI |
| 3 | English | `English - United Kingdom/` | Saheeh International |
| 4 | Urdu | `Urdu - Pakistan/` | Fateh Muhammad Jalandhry |
| 5 | Bengali | `Bengali - Bangladesh/` | Muhiuddin Khan |
| 6 | Turkish | `Turkish - Türkiye/` | Diyanet İşleri Başkanlığı |
| 7 | Persian | `Persian - Iran/` | Naser Makarem Shirazi |
| 8 | French | `French - France/` | Muhammad Hamidullah |
| 9 | Spanish | `Spanish - Spain/` | Raúl González Bórnez |
| 10 | Russian | `Russian - Russia/` | Elmir Kuliev |
| 11 | German | `German - Germany/` | Frank Bubenheim & Nadeem Elyas |
| 12 | Chinese | `Chinese - China/` | Ma Jian (Simplified) |
| 13 | Hausa | `Hausa - Nigeria/` | Abubakar Mahmoud Gumi |
| 14 | Azerbaijani | `Azerbaijani - Azerbaijan/` | Alikhan Musayev |
| 15 | Dutch | `Dutch - Netherlands/` | Fred Leemhuis |
| 16 | Bosnian | `Bosnian - Bosnia and Herzegovina/` | Besim Korkut |
| 17 | Hindi | `Hindi - India/` | Muhammad Farooq Khan & Muhammad Ahmed |
| 18 | Albanian | `Albanian - Albania/` | Sherif Ahmeti |
| 19 | Malayalam | `Malayalam - India/` | Cheriyamundam Abdul Hameed & Kunhi Mohammed Parappoor |
| 20 | Uzbek | `Uzbek - Uzbekistan/` | Muhammad Sodik Muhammad Yusuf |
| 21 | Swahili | `Swahili - Tanzania/` | Ali Muhsin Al-Barwani |
| 22 | Tajik | `Tajik - Tajikistan/` | AbdolMohammad Ayati |
| 23 | Portuguese | `Portuguese - Portugal/` | Samir El-Hayek |
| 24 | Japanese | `Japanese - Japan/` | Unknown |
| 25 | Somali | `Somali - Somalia/` | Mahmud Muhammad Abduh |
| 26 | Romanian | `Romanian - Romania/` | George Grigore |
| 27 | Bulgarian | `Bulgarian - Bulgaria/` | Tzvetan Theophanov |
| 28 | Norwegian | `Norwegian - Norway/` | Einar Berg |
| 29 | Amazigh | `Amazigh - Morocco/` | Ramdane At Mansour |
| 30 | Sindhi | `Sindhi - Pakistan/` | Taj Mehmood Amroti |
| 31 | Tamil | `Tamil - India/` | Jan Turst Foundation |
| 32 | Tatar | `Tatar - Russia/` | Yakub Ibn Nugman |
| 33 | Uyghur | `Uyghur - China/` | Muhammad Saleh |

Each language: **114 surahs, 6,236 ayat**, released only after a double verification against the source editions showed **0 differences**.

More languages are coming — 80 to go.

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
