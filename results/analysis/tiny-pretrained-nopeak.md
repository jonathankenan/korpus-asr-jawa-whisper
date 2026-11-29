# Analisis Kesalahan ASR (tiny-pretrained-nopeak)

Dibuat otomatis oleh `src/analyze_errors.py` dari prediksi test. Referensi k11 masih draf ASR, jadi kedua korpus dipisahkan.

## 1. Komposisi kesalahan

| Korpus | WER | CER | Substitusi | Penghapusan | Penyisipan |
|---|---|---|---|---|---|
| k05 | 98.75 | 47.47 | 7952 (71%) | 2410 (21%) | 850 (8%) |
| k11 | 101.58 | 60.92 | 7678 (60%) | 4216 (33%) | 957 (7%) |

## 2. Kata yang paling sering salah dikenali

### k05: substitusi tersering

| Referensi | Prediksi | Frekuensi |
|---|---|---|
| `ing` | `in` | 20 |
| `aku` | `ako` | 15 |
| `kuwi` | `kui` | 14 |
| `kanggo` | `kango` | 11 |
| `lan` | `lang` | 11 |
| `kuliah` | `kulia` | 9 |
| `ning` | `neng` | 9 |
| `ora` | `orang` | 8 |
| `dadi` | `di` | 7 |
| `seneng` | `nang` | 7 |
| `sing` | `singh` | 6 |
| `menyang` | `minyang` | 5 |
| `bareng` | `barang` | 5 |
| `sing` | `se` | 5 |
| `sinau` | `nao` | 5 |

### k05: penghapusan dan penyisipan tersering

| Dihapus | n | Disisipkan | n |
|---|---|---|---|
| `aku` | 156 | `i` | 24 |
| `nek` | 54 | `ur` | 22 |
| `kuwi` | 46 | `yuh` | 19 |
| `yo` | 44 | `so` | 13 |
| `sing` | 40 | `a` | 13 |
| `ning` | 38 | `the` | 12 |
| `eee` | 30 | `nya` | 11 |
| `lan` | 29 | `si` | 10 |
| `dadi` | 29 | `da` | 9 |
| `ing` | 28 | `tu` | 9 |
| `ora` | 28 | `to` | 8 |
| `ki` | 27 | `di` | 8 |
| `nah` | 27 | `ka` | 7 |
| `wis` | 22 | `we` | 7 |
| `kuliah` | 19 | `la` | 7 |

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
| `ngono` | `no` | 12 |
| `aku` | `ako` | 10 |
| `yow` | `yo` | 10 |
| `aku` | `a` | 8 |
| `yo` | `bye` | 7 |
| `kuliah` | `kuliya` | 6 |
| `lah` | `la` | 6 |
| `aku` | `you` | 6 |
| `kono` | `no` | 6 |
| `iki` | `ki` | 6 |
| `bareng` | `barang` | 5 |
| `seng` | `sing` | 5 |
| `kuliah` | `kulia` | 5 |
| `enak` | `ena` | 5 |
| `soalnya` | `so` | 5 |

### k11: penghapusan dan penyisipan tersering

| Dihapus | n | Disisipkan | n |
|---|---|---|---|
| `aku` | 264 | `i` | 48 |
| `terus` | 83 | `so` | 40 |
| `yo` | 66 | `you` | 26 |
| `nek` | 64 | `see` | 23 |
| `neng` | 64 | `but` | 21 |
| `iku` | 63 | `we` | 16 |
| `ya` | 63 | `a` | 15 |
| `seneng` | 59 | `will` | 14 |
| `jadi` | 50 | `no` | 13 |
| `gak` | 49 | `to` | 12 |
| `tapi` | 48 | `oh` | 12 |
| `nah` | 48 | `thank` | 11 |
| `sih` | 47 | `and` | 11 |
| `sing` | 42 | `the` | 10 |
| `pas` | 39 | `bye` | 10 |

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
| `bareng` | 47 | 47 | 100 |
| `wes` | 47 | 47 | 100 |
| `menurutku` | 44 | 44 | 100 |
| `lek` | 39 | 39 | 100 |
| `mergo` | 35 | 35 | 100 |

## 3. Perbedaan bahasa lisan dan bentuk tulis

Substitusi yang hanya berbeda ejaan (lafal sama atau hampir sama).

| Korpus | Aturan | Jumlah | % dari substitusi | Contoh (referensi→prediksi) |
|---|---|---|---|---|
| k05 | e/i | 51 | 0.6 | ning→neng (9), menyang→minyang (5), ing→eng (3), pengin→pengen (3) |
| k05 | huruf ganda | 38 | 0.5 | kanggo→kango (11), ana→anna (3), sinau→sinnau (2), sore→sorre (2) |
| k05 | o/u | 37 | 0.5 | aku→ako (15), miturutku→mitorutku (2), panggonan→panggunan (1), rampung→rampong (1) |
| k05 | a/o | 21 | 0.3 | ana→ono (2), motor→motar (1), wolu→walu (1), ono→ana (1) |
| k05 | dh/d | 8 | 0.1 | kadhang→kadang (3), dhewe→dewe (2), padha→pada (2), adem→adhem (1) |
| k05 | th/t | 5 | 0.1 | kanthi→kanti (2), miturutku→mithurutku (1), mesthi→mesti (1), wit→with (1) |
| k05 | **total varian** | 160 | 2.0 |  |
| k11 | huruf ganda | 34 | 0.4 | aku→akku (4), kanggo→kango (2), minggu→mingu (2), pas→pass (2) |
| k11 | e/i | 28 | 0.4 | seng→sing (5), ne→ni (2), sore→sori (1), ben→bin (1) |
| k11 | o/u | 20 | 0.3 | aku→ako (10), yu→yo (2), lio→liu (1), sumu→sumo (1) |
| k11 | a/o | 15 | 0.2 | ya→yo (4), ona→ono (1), platform→plotform (1), karo→kara (1) |
| k11 | **total varian** | 97 | 1.3 |  |

## 4. Kata jarang

Tingkat salah kata referensi (substitusi + penghapusan) menurut frekuensinya pada data latih fold.

| Frekuensi di data latih | Kata k05 | Salah k05 (%) | Kata k11 | Salah k11 (%) |
|---|---|---|---|---|
| tidak ada di data latih (OOV) | 1790 | 93.9 | 2468 | 96.0 |
| 1-5 kali | 1902 | 92.7 | 2108 | 93.9 |
| 6-50 kali | 4019 | 91.2 | 3734 | 93.4 |
| > 50 kali | 3643 | 89.3 | 4341 | 93.4 |

## 5. Pengaruh penutur

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| S01 (k11, M, native) | 112 | 1261 | 93.97 | 44.81 |
| S02 (k11, M, native) | 214 | 1553 | 100.32 | 65.47 |
| S03 (k11, M, non-native) | 368 | 1346 | 108.99 | 65.25 |
| S04 (k11, M, native) | 301 | 1204 | 102.57 | 60.74 |
| S05 (k11, M, heritage) | 106 | 1180 | 95.59 | 49.11 |
| S06 (k11, F, native) | 69 | 1069 | 97.19 | 49.55 |
| S07 (k11, F, native) | 527 | 1200 | 119.08 | 89.04 |
| S08 (k11, F, native) | 77 | 1388 | 97.05 | 57.49 |
| S09 (k11, F, non-native) | 67 | 702 | 96.87 | 58.95 |
| S10 (k11, F, native) | 327 | 1748 | 102.0 | 68.39 |
| S11 (k05, M, non-native) | 99 | 1313 | 93.15 | 31.13 |
| S12 (k05, M, non-native) | 67 | 855 | 86.32 | 29.56 |
| S13 (k05, F, native) | 121 | 1212 | 107.18 | 56.56 |
| S14 (k05, M, native) | 88 | 1001 | 97.9 | 50.45 |
| S15 (k05, M, native) | 99 | 1334 | 96.48 | 52.2 |
| S16 (k05, M, native) | 117 | 1628 | 100.74 | 63.38 |
| S17 (k05, F, native) | 83 | 1114 | 104.76 | 50.19 |
| S18 (k05, F, native) | 67 | 636 | 103.77 | 47.15 |
| S19 (k05, F, native) | 81 | 1103 | 96.28 | 33.95 |
| S20 (k05, F, native) | 100 | 1158 | 99.83 | 53.2 |

## 6. Pengaruh dialek (tingkat penutur)

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: Solo-Jogja (Mataraman) | 668 | 8185 | 101.05 | 51.82 |
| k05: Tidak dirinci | 166 | 2168 | 90.45 | 30.53 |
| k05: Timuran | 88 | 1001 | 97.9 | 50.45 |
| k11: Campuran | 67 | 702 | 96.87 | 58.95 |
| k11: Semarangan | 283 | 2622 | 99.05 | 59.04 |
| k11: Solo-Jogja (Mataraman) | 775 | 3730 | 102.68 | 58.57 |
| k11: Timuran | 1043 | 5597 | 102.63 | 63.76 |

## 7. Pengaruh status penutur

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: native | 756 | 9186 | 100.71 | 51.67 |
| k05: non-native | 166 | 2168 | 90.45 | 30.53 |
| k11: heritage | 106 | 1180 | 95.59 | 49.11 |
| k11: native | 1627 | 9423 | 101.62 | 62.03 |
| k11: non-native | 435 | 2048 | 104.83 | 63.12 |

## 8. Pengaruh noise dan kejadian rekaman

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: kejadian lain | 1 | 11 | 100.0 | 52.54 |
| k05: napas/batuk/tawa | 13 | 196 | 129.08 | 67.82 |
| k05: noise latar/musik/hewan | 28 | 359 | 100.84 | 40.77 |
| k05: tanpa label kejadian | 847 | 10454 | 97.99 | 47.03 |
| k05: tidak jelas/terpotong | 36 | 369 | 105.15 | 59.58 |
| k11: catatan masalah ASR/hening | 22 | 296 | 100.0 | 71.99 |
| k11: disfluensi | 113 | 1431 | 98.88 | 56.05 |
| k11: membaca pertanyaan panduan | 12 | 68 | 91.18 | 47.66 |
| k11: napas/batuk/tawa | 71 | 647 | 100.15 | 54.91 |
| k11: noise latar/musik/hewan | 10 | 146 | 95.21 | 49.82 |
| k11: tanpa label kejadian | 1950 | 10340 | 102.12 | 61.54 |
| k11: tidak jelas/terpotong | 2 | 2 | 250.0 | 211.11 |

## 9. Pengaruh durasi ujaran

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: a. < 1 s | 6 | 10 | 100.0 | 71.79 |
| k05: b. 1-3 s | 102 | 577 | 106.93 | 61.63 |
| k05: c. 3-10 s | 686 | 8248 | 98.39 | 47.55 |
| k05: d. >= 10 s | 128 | 2519 | 98.05 | 44.14 |
| k11: a. < 1 s | 251 | 544 | 111.58 | 72.09 |
| k11: b. 1-3 s | 1429 | 5668 | 106.47 | 69.47 |
| k11: c. 3-10 s | 423 | 4851 | 96.39 | 53.74 |
| k11: d. >= 10 s | 65 | 1588 | 96.54 | 50.28 |

## 10. Pengaruh campur kode (label bahasa k11)

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| Campur (Jawa-Indonesia) | 86 | 1324 | 100.0 | 58.12 |
| Campur (Jawa-Indonesia-Inggris) | 5 | 134 | 88.81 | 39.3 |
| Campur (Jawa-Inggris) | 22 | 229 | 96.07 | 53.84 |
| Indonesia | 176 | 694 | 104.9 | 66.49 |
| Inggris | 9 | 34 | 105.88 | 61.72 |
| Jawa | 1870 | 10236 | 101.84 | 61.28 |

## 11. Kegagalan decoding

| Korpus | Prediksi kosong | Penyisipan > jumlah kata referensi | … di antaranya < 1 s | % seluruh penyisipan dari ujaran ini |
|---|---|---|---|---|
| k05 | 43 | 9 | 0 | 17 |
| k11 | 173 | 58 | 7 | 26 |

## 12. Ujaran dengan WER tertinggi (referensi ≥ 4 kata)

| utt_id | WER (%) | Durasi (s) | Referensi | Prediksi |
|---|---|---|---|---|
| S06_0070 | 589 | 27.84 | nah terus terus terus terus terus terus terus terus | i was thinking i don't go to school i'm not going to school i'm going to study i was born in the early 2000s i had a friend who was born with a friend i went to school and i was a school my friend was |
| S13_0113 | 337 | 14.17 | trus magang e ngopo magang e yo dadi backend nggawe aplikasi internal nggo perusahaan e yo perusahaan e start up dadi yo ora sek terkenal banget lah | plus maka nya nya nya maa nya nya maa maa kaya nya nya nya nya nd i aprikasin internal nya nya i aprika nya nya internal nya nd nd n e nya n nd e e i aprigasin nd internal nya n nd urrrr urr urrar ur  |
| S13_0110 | 287 | 9.29 | trus eee yo karna wes semester pitu mosok yo meh metu dadi yo dalani wae | yuh yuh yuh yuh yuh yuh yuh yuh yuh yuh yuh yuh yuh yuh yuh yuh yuh yuh yuh yuhhhh yu yu yu yu yu yuu yuu yu yuu yu yuu yu yuu yuuuu yuuuu yuuuu yuuuu yuuuu yuuuuuuu yuuu yuu uuuu yuuuuuu |
| S04_0112 | 275 | 3.14 | mono jadi aku lagi | one or two i will not be able to do it |
| S20_0047 | 236 | 4.8 | kadang ana pasien anyar sing kudu dipriksa kadang kondisi pasien owah | at the end the next day the day we will be able to do a single day and the day is still in the same day |
| S04_0231 | 233 | 2.52 | saja ne yo rasanya manis toh | so this is the first time i have been doing this for many years |
| S15_0074 | 233 | 2.9 | hawane soyo adem nanging suasanane tentrem | so i am not sure if you can see the difference between the two |
| S04_0132 | 225 | 1.34 | sok ndarap proyek liane | so on the right we'll see how it works |
| S18_0026 | 225 | 12.69 | sawise ibune kondur aku teros banjur bal banjur bali aku bali ngomah | we say if we make a door i'll go to the room i'll take a shower i'm going to the bathroom i will go to my room |
| S03_0196 | 200 | 1.65 | duwe hobi sing podo | we will be happy to see you again |
| S13_0013 | 200 | 3.42 | dadi mbiyen ki dikei kamera cilik | but he he said he was going to get me a treat |
| S12_0015 | 191 | 5.34 | dadi isih ana tugas tugas liyane ya wis dadi keteteran aku | da di i si anak tu gas tu gas lia ni ni ni yao i si da di kretetera na ko |
| S10_0136 | 186 | 1.44 | ya dolanan yo kono kono iku lah | y'e plodanan yo yo no ho ho ho no ho no no no ho |
| S13_0039 | 186 | 6.0 | lagi mumet mumet e nggarap ta skripsi | like if you want to make it you can subscribe to my channel |
| S08_0025 | 183 | 3.29 | smp soalnya kelasnya kaya cili ngono | smps are a little bit classic but it's not that easy |

## 13. Perubahan dibanding `tiny-pretrained`

| Korpus | Ujaran | WER pembanding | WER tiny-pretrained-nopeak | Membaik | Memburuk | Tetap |
|---|---|---|---|---|---|---|
| k05 | 922 | 98.72 | 98.75 | 104 | 112 | 706 |
| k11 | 2168 | 101.16 | 101.58 | 101 | 120 | 1947 |

### k05: kata paling membaik

| Kata | Salah (pembanding) | Salah (tiny-pretrained-nopeak) | Muncul |
|---|---|---|---|
| `ing` | 130 | 127 | 137 |
| `lan` | 230 | 227 | 276 |
| `bisa` | 46 | 44 | 55 |
| `gambar` | 3 | 1 | 4 |
| `hawa` | 4 | 2 | 6 |
| `kadang` | 48 | 46 | 53 |
| `mung` | 43 | 41 | 47 |
| `sing` | 197 | 195 | 254 |
| `adus` | 11 | 10 | 11 |
| `alasane` | 1 | 0 | 2 |
| `anak` | 4 | 3 | 6 |
| `anggota` | 3 | 2 | 3 |
| `awan` | 12 | 11 | 17 |
| `bali` | 13 | 12 | 17 |
| `bandung` | 18 | 17 | 25 |

### k05: kata paling memburuk

| Kata | Salah (pembanding) | Salah (tiny-pretrained-nopeak) | Muncul |
|---|---|---|---|
| `aku` | 397 | 403 | 498 |
| `karo` | 66 | 70 | 77 |
| `banget` | 30 | 34 | 39 |
| `pasien` | 9 | 12 | 12 |
| `kanca` | 25 | 28 | 28 |
| `sinau` | 52 | 54 | 60 |
| `sakit` | 10 | 12 | 12 |
| `paling` | 28 | 30 | 40 |
| `nganti` | 23 | 25 | 27 |
| `jam` | 11 | 13 | 14 |
| `yen` | 24 | 25 | 30 |
| `ya` | 44 | 45 | 49 |
| `waktu` | 2 | 3 | 3 |
| `up` | 0 | 1 | 1 |
| `turu` | 26 | 27 | 31 |

### k11: kata paling membaik

| Kata | Salah (pembanding) | Salah (tiny-pretrained-nopeak) | Muncul |
|---|---|---|---|
| `neng` | 136 | 133 | 151 |
| `dino` | 34 | 32 | 36 |
| `yo` | 175 | 173 | 192 |
| `akeh` | 49 | 48 | 49 |
| `bantu` | 3 | 2 | 3 |
| `dan` | 62 | 61 | 72 |
| `dari` | 9 | 8 | 13 |
| `durung` | 9 | 8 | 10 |
| `enang` | 1 | 0 | 1 |
| `kan` | 42 | 41 | 46 |
| `ke` | 34 | 33 | 35 |
| `kegiatan` | 27 | 26 | 29 |
| `kerja` | 31 | 30 | 31 |
| `kota` | 4 | 3 | 4 |
| `kui` | 19 | 18 | 23 |

### k11: kata paling memburuk

| Kata | Salah (pembanding) | Salah (tiny-pretrained-nopeak) | Muncul |
|---|---|---|---|
| `lah` | 109 | 115 | 127 |
| `aku` | 577 | 581 | 626 |
| `iku` | 197 | 200 | 202 |
| `sing` | 105 | 107 | 134 |
| `si` | 38 | 40 | 41 |
| `pas` | 80 | 82 | 89 |
| `mungkin` | 19 | 21 | 22 |
| `bandung` | 25 | 27 | 31 |
| `terus` | 165 | 166 | 172 |
| `tapi` | 92 | 93 | 116 |
| `tangi` | 10 | 11 | 12 |
| `sinau` | 14 | 15 | 17 |
| `sesuatu` | 5 | 6 | 7 |
| `sereng` | 1 | 2 | 2 |
| `proposal` | 0 | 1 | 1 |

