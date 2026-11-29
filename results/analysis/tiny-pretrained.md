# Analisis Kesalahan ASR (tiny-pretrained)

Dibuat otomatis oleh `src/analyze_errors.py` dari prediksi test. Referensi k11 masih draf ASR, jadi kedua korpus dipisahkan.

## 1. Komposisi kesalahan

| Korpus | WER | CER | Substitusi | Penghapusan | Penyisipan |
|---|---|---|---|---|---|
| k05 | 98.72 | 46.88 | 7942 (71%) | 2405 (21%) | 862 (8%) |
| k11 | 101.16 | 60.19 | 7700 (60%) | 4182 (33%) | 916 (7%) |

## 2. Kata yang paling sering salah dikenali

### k05: substitusi tersering

| Referensi | Prediksi | Frekuensi |
|---|---|---|
| `ing` | `in` | 23 |
| `lan` | `lang` | 17 |
| `aku` | `ako` | 14 |
| `kuwi` | `kui` | 14 |
| `kanggo` | `kango` | 13 |
| `sing` | `singh` | 10 |
| `kuliah` | `kulia` | 8 |
| `ora` | `orang` | 8 |
| `dadi` | `di` | 7 |
| `bareng` | `barang` | 6 |
| `seneng` | `nang` | 6 |
| `ning` | `neng` | 6 |
| `kafe` | `cafe` | 5 |
| `aku` | `a` | 5 |
| `menyang` | `minyang` | 5 |

### k05: penghapusan dan penyisipan tersering

| Dihapus | n | Disisipkan | n |
|---|---|---|---|
| `aku` | 142 | `i` | 23 |
| `nek` | 53 | `yuh` | 20 |
| `kuwi` | 46 | `yul` | 15 |
| `yo` | 44 | `a` | 14 |
| `sing` | 39 | `so` | 12 |
| `ning` | 36 | `the` | 12 |
| `ora` | 32 | `di` | 11 |
| `ing` | 31 | `ni` | 11 |
| `lan` | 31 | `yule` | 10 |
| `dadi` | 31 | `da` | 9 |
| `eee` | 30 | `si` | 9 |
| `nah` | 27 | `ka` | 7 |
| `ki` | 24 | `tu` | 7 |
| `wis` | 23 | `ako` | 7 |
| `iki` | 19 | `we` | 6 |

### k05: kata (muncul ≥ 10 kali) dengan tingkat salah tertinggi

| Kata | Salah | Muncul | Tingkat salah (%) |
|---|---|---|---|
| `dadi` | 116 | 116 | 100 |
| `kanggo` | 75 | 75 | 100 |
| `wis` | 72 | 72 | 100 |
| `bocah` | 70 | 70 | 100 |
| `ngono` | 70 | 70 | 100 |
| `kuliah` | 67 | 67 | 100 |
| `eee` | 65 | 65 | 100 |
| `luwih` | 62 | 62 | 100 |
| `dhewe` | 56 | 56 | 100 |
| `biasane` | 51 | 51 | 100 |
| `konco` | 50 | 50 | 100 |
| `nggawe` | 50 | 50 | 100 |
| `bareng` | 42 | 42 | 100 |
| `ra` | 42 | 42 | 100 |
| `wektu` | 40 | 40 | 100 |

### k11: substitusi tersering

| Referensi | Prediksi | Frekuensi |
|---|---|---|
| `yow` | `yo` | 15 |
| `ngono` | `no` | 14 |
| `aku` | `ako` | 10 |
| `seng` | `sing` | 7 |
| `aku` | `a` | 7 |
| `yo` | `bye` | 7 |
| `konco` | `konjo` | 6 |
| `aku` | `i` | 6 |
| `iki` | `ki` | 6 |
| `kuliah` | `kulia` | 5 |
| `kuliah` | `kuliya` | 5 |
| `ya` | `yo` | 5 |
| `aku` | `you` | 5 |
| `lek` | `let` | 5 |
| `anyar` | `anar` | 4 |

### k11: penghapusan dan penyisipan tersering

| Dihapus | n | Disisipkan | n |
|---|---|---|---|
| `aku` | 259 | `i` | 47 |
| `terus` | 82 | `so` | 36 |
| `yo` | 64 | `see` | 26 |
| `ya` | 64 | `you` | 21 |
| `neng` | 62 | `but` | 16 |
| `iku` | 61 | `a` | 15 |
| `nek` | 59 | `we` | 14 |
| `tapi` | 49 | `and` | 12 |
| `seneng` | 48 | `to` | 12 |
| `jadi` | 48 | `di` | 11 |
| `nah` | 48 | `bye` | 11 |
| `gak` | 47 | `will` | 10 |
| `sing` | 44 | `oh` | 10 |
| `sih` | 44 | `no` | 9 |
| `nang` | 42 | `the` | 9 |

### k11: kata (muncul ≥ 10 kali) dengan tingkat salah tertinggi

| Kata | Salah | Muncul | Tingkat salah (%) |
|---|---|---|---|
| `seneng` | 157 | 157 | 100 |
| `sih` | 156 | 156 | 100 |
| `konco` | 111 | 111 | 100 |
| `ngono` | 80 | 80 | 100 |
| `nah` | 69 | 69 | 100 |
| `soalnya` | 68 | 68 | 100 |
| `eh` | 67 | 67 | 100 |
| `ku` | 67 | 67 | 100 |
| `yow` | 64 | 64 | 100 |
| `ini` | 52 | 52 | 100 |
| `akeh` | 49 | 49 | 100 |
| `bareng` | 47 | 47 | 100 |
| `wes` | 47 | 47 | 100 |
| `menurutku` | 44 | 44 | 100 |
| `lek` | 39 | 39 | 100 |

## 3. Perbedaan bahasa lisan dan bentuk tulis

Substitusi yang hanya berbeda ejaan (lafal sama atau hampir sama).

| Korpus | Aturan | Jumlah | % dari substitusi | Contoh (referensi→prediksi) |
|---|---|---|---|---|
| k05 | e/i | 42 | 0.5 | ning→neng (6), menyang→minyang (5), pengin→pengen (3), amin→amen (3) |
| k05 | huruf ganda | 41 | 0.5 | kanggo→kango (13), ana→anna (3), aku→akku (3), sore→sorre (2) |
| k05 | o/u | 33 | 0.4 | aku→ako (14), rampung→rampong (2), kanggo→kanggu (1), muput→mopot (1) |
| k05 | a/o | 21 | 0.3 | wolung→walung (1), ngombe→ngambe (1), wolu→walu (1), ono→ana (1) |
| k05 | dh/d | 8 | 0.1 | dhewe→dewe (2), kadhang→kadang (2), padha→pada (2), adus→adhus (1) |
| k05 | th/t | 4 | 0.1 | miturutku→mithurutku (1), mesthi→mesti (1), kanthi→kanti (1), wit→with (1) |
| k05 | **total varian** | 149 | 1.9 |  |
| k11 | e/i | 32 | 0.4 | seng→sing (7), ne→ni (3), sering→sereng (2), sore→sori (1) |
| k11 | huruf ganda | 29 | 0.4 | pas→pass (2), aku→akku (2), se→see (2), iku→ikku (1) |
| k11 | o/u | 19 | 0.2 | aku→ako (10), lio→liu (1), sumu→sumo (1), tau→tao (1) |
| k11 | a/o | 17 | 0.2 | ya→yo (5), go→ga (2), ona→ono (1), platform→plotform (1) |
| k11 | **total varian** | 97 | 1.3 |  |

## 4. Kata jarang

Tingkat salah kata referensi (substitusi + penghapusan) menurut frekuensinya pada data latih fold.

| Frekuensi di data latih | Kata k05 | Salah k05 (%) | Kata k11 | Salah k11 (%) |
|---|---|---|---|---|
| tidak ada di data latih (OOV) | 1790 | 93.6 | 2468 | 96.2 |
| 1-5 kali | 1902 | 92.6 | 2108 | 93.8 |
| 6-50 kali | 4019 | 91.2 | 3734 | 93.4 |
| > 50 kali | 3643 | 89.0 | 4341 | 93.2 |

## 5. Pengaruh penutur

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| S01 (k11, M, native) | 112 | 1261 | 94.69 | 44.72 |
| S02 (k11, M, native) | 214 | 1553 | 98.97 | 63.58 |
| S03 (k11, M, non-native) | 368 | 1346 | 108.32 | 65.95 |
| S04 (k11, M, native) | 301 | 1204 | 102.91 | 59.75 |
| S05 (k11, M, heritage) | 106 | 1180 | 95.51 | 49.21 |
| S06 (k11, F, native) | 69 | 1069 | 96.35 | 48.27 |
| S07 (k11, F, native) | 527 | 1200 | 117.92 | 87.96 |
| S08 (k11, F, native) | 77 | 1388 | 97.55 | 56.91 |
| S09 (k11, F, non-native) | 67 | 702 | 97.29 | 60.66 |
| S10 (k11, F, native) | 327 | 1748 | 100.74 | 65.9 |
| S11 (k05, M, non-native) | 99 | 1313 | 93.91 | 32.86 |
| S12 (k05, M, non-native) | 67 | 855 | 87.49 | 29.22 |
| S13 (k05, F, native) | 121 | 1212 | 102.56 | 53.12 |
| S14 (k05, M, native) | 88 | 1001 | 97.8 | 49.1 |
| S15 (k05, M, native) | 99 | 1334 | 96.25 | 51.61 |
| S16 (k05, M, native) | 117 | 1628 | 100.86 | 62.64 |
| S17 (k05, F, native) | 83 | 1114 | 107.45 | 49.24 |
| S18 (k05, F, native) | 67 | 636 | 103.77 | 46.17 |
| S19 (k05, F, native) | 81 | 1103 | 97.1 | 35.72 |
| S20 (k05, F, native) | 100 | 1158 | 99.48 | 51.27 |

## 6. Pengaruh dialek (tingkat penutur)

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: Solo-Jogja (Mataraman) | 668 | 8185 | 100.78 | 50.89 |
| k05: Tidak dirinci | 166 | 2168 | 91.37 | 31.48 |
| k05: Timuran | 88 | 1001 | 97.8 | 49.1 |
| k11: Campuran | 67 | 702 | 97.29 | 60.66 |
| k11: Semarangan | 283 | 2622 | 97.9 | 57.39 |
| k11: Solo-Jogja (Mataraman) | 775 | 3730 | 102.52 | 58.56 |
| k11: Timuran | 1043 | 5597 | 102.27 | 62.62 |

## 7. Pengaruh status penutur

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: native | 756 | 9186 | 100.46 | 50.7 |
| k05: non-native | 166 | 2168 | 91.37 | 31.48 |
| k11: heritage | 106 | 1180 | 95.51 | 49.21 |
| k11: native | 1627 | 9423 | 101.14 | 60.77 |
| k11: non-native | 435 | 2048 | 104.54 | 64.16 |

## 8. Pengaruh noise dan kejadian rekaman

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: kejadian lain | 1 | 11 | 100.0 | 52.54 |
| k05: napas/batuk/tawa | 13 | 196 | 90.82 | 46.2 |
| k05: noise latar/musik/hewan | 28 | 359 | 100.56 | 37.79 |
| k05: tanpa label kejadian | 847 | 10454 | 98.62 | 46.84 |
| k05: tidak jelas/terpotong | 36 | 369 | 106.78 | 59.48 |
| k11: catatan masalah ASR/hening | 22 | 296 | 99.66 | 72.05 |
| k11: disfluensi | 113 | 1431 | 98.11 | 54.53 |
| k11: membaca pertanyaan panduan | 12 | 68 | 89.71 | 49.22 |
| k11: napas/batuk/tawa | 71 | 647 | 100.77 | 55.57 |
| k11: noise latar/musik/hewan | 10 | 146 | 93.15 | 50.06 |
| k11: tanpa label kejadian | 1950 | 10340 | 101.71 | 60.8 |
| k11: tidak jelas/terpotong | 2 | 2 | 250.0 | 211.11 |

## 9. Pengaruh durasi ujaran

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: a. < 1 s | 6 | 10 | 100.0 | 69.23 |
| k05: b. 1-3 s | 102 | 577 | 108.32 | 62.77 |
| k05: c. 3-10 s | 686 | 8248 | 98.73 | 47.35 |
| k05: d. >= 10 s | 128 | 2519 | 96.51 | 41.89 |
| k11: a. < 1 s | 251 | 544 | 109.74 | 70.89 |
| k11: b. 1-3 s | 1429 | 5668 | 105.95 | 68.15 |
| k11: c. 3-10 s | 423 | 4851 | 96.21 | 53.43 |
| k11: d. >= 10 s | 65 | 1588 | 96.28 | 50.41 |

## 10. Pengaruh campur kode (label bahasa k11)

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| Campur (Jawa-Indonesia) | 86 | 1324 | 100.53 | 58.07 |
| Campur (Jawa-Indonesia-Inggris) | 5 | 134 | 88.81 | 39.3 |
| Campur (Jawa-Inggris) | 22 | 229 | 99.56 | 55.57 |
| Indonesia | 176 | 694 | 104.76 | 66.12 |
| Inggris | 9 | 34 | 105.88 | 59.33 |
| Jawa | 1870 | 10236 | 101.18 | 60.38 |

## 11. Kegagalan decoding

| Korpus | Prediksi kosong | Penyisipan > jumlah kata referensi | … di antaranya < 1 s | % seluruh penyisipan dari ujaran ini |
|---|---|---|---|---|
| k05 | 44 | 7 | 0 | 11 |
| k11 | 158 | 53 | 5 | 26 |

## 12. Ujaran dengan WER tertinggi (referensi ≥ 4 kata)

| utt_id | WER (%) | Durasi (s) | Referensi | Prediksi |
|---|---|---|---|---|
| S06_0070 | 589 | 27.84 | nah terus terus terus terus terus terus terus terus | i was thinking i don't go to school i'm not going to school i'm going to study i was born in the early 2000s i had a friend who was born with a friend i went to school and i was a school my friend was |
| S13_0110 | 473 | 9.29 | trus eee yo karna wes semester pitu mosok yo meh metu dadi yo dalani wae | yuh yuh yuh yuh yuh yuh yuh yuh yuh yuh yuh yuh yuh yuh yuh yuh yuh yuh yuh yuh yu yu yu yu yuu yuu yu yu yuuuu yuuuu yul yul yule yule y yul yul yul yul yul yul yul yul yul yul yul yul yule yule yule |
| S04_0112 | 275 | 3.14 | mono jadi aku lagi | one or two i will not be able to do it |
| S04_0231 | 233 | 2.52 | saja ne yo rasanya manis toh | so this is the first time i have been doing this for many years |
| S15_0074 | 233 | 2.9 | hawane soyo adem nanging suasanane tentrem | so i am not sure if you can see the difference between the two |
| S04_0132 | 225 | 1.34 | sok ndarap proyek liane | so on the right we'll see how it works |
| S07_0441 | 225 | 2.0 | seng menurutku wajib dicoba | see you in another quite a bit your butt |
| S17_0055 | 217 | 2.88 | ora kerasa dina wis soyo sore | now i will take a look at the other side of the screen |
| S18_0026 | 217 | 12.69 | sawise ibune kondur aku teros banjur bal banjur bali aku bali ngomah | we say if we make a door i'll go to the room i'll take a shower i will go to bed i'm going to bed mom |
| S03_0196 | 200 | 1.65 | duwe hobi sing podo | we will be happy to see you again |
| S05_0067 | 200 | 1.84 | kerja barang wong akeh | so we will start with the next step |
| S12_0048 | 192 | 12.54 | soale awake dhewe dituntut mikir abstraksi endi sing paling apik kanggo sawijining kasus | so today i will make a new video of the next video i will show you how to make a video of a new channel |
| S12_0015 | 191 | 5.34 | dadi isih ana tugas tugas liyane ya wis dadi keteteran aku | da di i si anak tu gas tu gas lia ni ni ni yao i si da di kretetera na ko |
| S03_0044 | 180 | 1.96 | lan nyoba ngembangke kemampuan akademiku | pongong bange ke ke mongpong poan naka du minku |
| S03_0054 | 180 | 1.56 | duke kegiatan sing rodok bedol | we can get a lot of information about this |

