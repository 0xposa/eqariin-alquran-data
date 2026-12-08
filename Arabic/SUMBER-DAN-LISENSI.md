# Sumber Data & Lisensi — EQariin Bahasa Arab (Tanzil)

- Teks: **Tanzil Quran Text (Uthmani, Version 1.1)** — Copyright (C) 2007-2026 Tanzil Project
- Lisensi teks: **Creative Commons Attribution 3.0** — https://tanzil.net
- Metadata surah (jumlah ayat, tempat turun): Tanzil Quran Metadata (quran-data.xml)
- File induk: `quran-uthmani.xml` (disimpan utuh, tidak diubah)
- 114 file JSON di folder `Arabic/` dibuat dari file induk tersebut mengikuti standar JSON EQariin
  (surah_number, surah_name, revelation_place, ayat_count, ayat[ayat_number, text]).
- **Isi ayat tidak diubah satu huruf pun** — yang berubah hanya format bungkusnya (XML ke JSON),
  dan sudah diverifikasi: 114 surah, 6.236 ayat, teks per ayat persis sama dengan file induk Tanzil.
- Syarat Tanzil: teks tidak boleh diubah; sumber (Tanzil Project) wajib dicantumkan dengan jelas
  dan diberi link ke https://tanzil.net di aplikasi.
- Nama surah latin mengikuti gaya transliterasi Indonesia yang sudah dipakai repo EQariin
  (16 nama pertama sama persis dengan file lama di repo).
- Bismillah: mengikuti standar EQariin — menjadi ayat 1 Al-Fatihah; di surah lain tidak digabung
  ke ayat 1 (di file induk Tanzil ia tersimpan sebagai atribut terpisah), kecuali At-Taubah yang memang tanpa bismillah.
