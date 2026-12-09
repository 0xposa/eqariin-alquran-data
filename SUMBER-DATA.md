# Catatan Sumber Data — EQariin

Semua dataset Al-Qur'an di repositori ini berasal dari **Tanzil** (tanzil.net) — teks dan terjemahan Al-Qur'an yang diterjemahkan oleh manusia, bukan mesin. File ini adalah catatan asal-usul (provenance) setiap bahasa yang sudah dirilis: file sumber Tanzil mana yang dipakai, dan terjemahan siapa. Isi setiap folder bahasa: 114 file JSON (satu per surah) di `json/` dan file XML sumber Tanzil di `xml/source.xml`.

| No | Bahasa | ID Tanzil | Penerjemah | Isi |
|---:|---|---|---|---|
| 1 | Arabic | — (teks asli Al-Qur'an, bukan terjemahan) | Tanzil Quran Text (Uthmani, Version 1.1) | 114 JSON + xml/source.xml |
| 2 | Bahasa Indonesia | id.indonesian | Indonesian Ministry of Religious Affairs | 114 JSON + xml/source.xml |
| 3 | English | en.sahih | Saheeh International | 114 JSON + xml/source.xml |
| 4 | Urdu | ur.jalandhry | Fateh Muhammad Jalandhry | 114 JSON + xml/source.xml |
| 5 | Bengali | bn.bengali | Muhiuddin Khan | 114 JSON + xml/source.xml |
| 6 | Turkish | tr.diyanet | Diyanet Isleri | 114 JSON + xml/source.xml |
| 7 | Persian | fa.makarem | Naser Makarem Shirazi | 114 JSON + xml/source.xml |
| 8 | French | fr.hamidullah | Muhammad Hamidullah | 114 JSON + xml/source.xml |
| 9 | Spanish | es.bornez | Raúl González Bórnez | 114 JSON + xml/source.xml |
| 10 | Russian | ru.kuliev | Elmir Kuliev | 114 JSON + xml/source.xml |
| 11 | German | de.bubenheim | A. S. F. Bubenheim and N. Elyas | 114 JSON + xml/source.xml |
| 12 | Chinese | zh.jian | Ma Jian | 114 JSON + xml/source.xml |
| 13 | Hausa | ha.gumi | Abubakar Mahmoud Gumi | 114 JSON + xml/source.xml |
| 14 | Azerbaijani | az.musayev | Alikhan Musayev | 114 JSON + xml/source.xml |
| 15 | Dutch | nl.leemhuis | Fred Leemhuis | 114 JSON + xml/source.xml |
| 16 | Bosnian | bs.korkut | Besim Korkut | 114 JSON + xml/source.xml |
| 17 | Hindi | hi.farooq | Muhammad Farooq Khan and Muhammad Ahmed | 114 JSON + xml/source.xml |
| 18 | Albanian | sq.ahmeti | Sherif Ahmeti | 114 JSON + xml/source.xml |
| 19 | Malayalam | ml.abdulhameed | Cheriyamundam Abdul Hameed and Kunhi Mohammed Parappoor | 114 JSON + xml/source.xml |
| 20 | Uzbek | uz.sodik | Muhammad Sodik Muhammad Yusuf | 114 JSON + xml/source.xml |
| 21 | Swahili | sw.barwani | Ali Muhsin Al-Barwani | 114 JSON + xml/source.xml |
| 22 | Tajik | tg.ayati | AbdolMohammad Ayati | 114 JSON + xml/source.xml |
| 23 | Portuguese | pt.elhayek | Samir El-Hayek | 114 JSON + xml/source.xml |
| 24 | Japanese | ja.japanese | Unknown | 114 JSON + xml/source.xml |
| 25 | Somali | so.abduh | Mahmud Muhammad Abduh | 114 JSON + xml/source.xml |
| 26 | Romanian | ro.grigore | George Grigore | 114 JSON + xml/source.xml |
| 27 | Bulgarian | bg.theophanov | Tzvetan Theophanov | 114 JSON + xml/source.xml |
| 28 | Norwegian | no.berg | Einar Berg | 114 JSON + xml/source.xml |
| 29 | Amazigh | ber.mensur | Ramdane At Mansour | 114 JSON + xml/source.xml |
| 30 | Sindhi | sd.amroti | Taj Mehmood Amroti | 114 JSON + xml/source.xml |
| 31 | Tamil | ta.tamil | Jan Turst Foundation | 114 JSON + xml/source.xml |
| 32 | Tatar | tt.nugman | Yakub Ibn Nugman | 114 JSON + xml/source.xml |
| 33 | Uyghur | ug.saleh | Muhammad Saleh | 114 JSON + xml/source.xml |

Catatan:

- ID Tanzil dan nama penerjemah di atas disalin persis dari header file `xml/source.xml` masing-masing bahasa.
- Khusus Arabic: file sumbernya adalah teks asli Al-Qur'an Tanzil (Uthmani, Version 1.1), sehingga tidak memiliki ID terjemahan maupun penerjemah.
- Setiap dataset diverifikasi ayat per ayat terhadap file sumbernya sebelum dirilis (114 surah, 6.236 ayat).
