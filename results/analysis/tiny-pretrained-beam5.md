# Analisis Kesalahan ASR (tiny-pretrained-beam5)

Dibuat otomatis oleh `src/analyze_errors.py` dari prediksi test. Referensi k11 masih draf ASR, jadi kedua korpus dipisahkan.

## 1. Komposisi kesalahan

| Korpus | WER | CER | Substitusi | Penghapusan | Penyisipan |
|---|---|---|---|---|---|
| k05 | 97.58 | 42.51 | 8363 (75%) | 1800 (16%) | 916 (8%) |
| k11 | 109.43 | 60.02 | 8799 (64%) | 2919 (21%) | 2126 (15%) |

## 2. Kata yang paling sering salah dikenali

### k05: substitusi tersering

| Referensi | Prediksi | Frekuensi |
|---|---|---|
| `aku` | `ako` | 25 |
| `ing` | `in` | 23 |
| `kanggo` | `kango` | 19 |
| `ning` | `neng` | 17 |
| `kuwi` | `kui` | 14 |
| `lan` | `lang` | 14 |
| `kuliah` | `kulia` | 9 |
| `sing` | `singh` | 9 |
| `aku` | `akku` | 9 |
| `dadi` | `da` | 7 |
| `bocah` | `poca` | 7 |
| `mlaku` | `naku` | 6 |
| `menyang` | `minyang` | 6 |
| `amin` | `amen` | 6 |
| `bocah` | `poya` | 6 |

### k05: penghapusan dan penyisipan tersering

| Dihapus | n | Disisipkan | n |
|---|---|---|---|
| `aku` | 121 | `i` | 29 |
| `nek` | 53 | `a` | 20 |
| `yo` | 42 | `so` | 19 |
| `ning` | 31 | `to` | 18 |
| `lan` | 30 | `but` | 17 |
| `eee` | 30 | `ni` | 12 |
| `sing` | 29 | `we` | 12 |
| `kuwi` | 27 | `the` | 12 |
| `ora` | 26 | `if` | 12 |
| `nah` | 26 | `this` | 10 |
| `dadi` | 21 | `you` | 10 |
| `ing` | 18 | `ka` | 9 |
| `ono` | 16 | `sa` | 8 |
| `ki` | 16 | `is` | 8 |
| `kadang` | 15 | `don't` | 8 |

### k05: kata (muncul ≥ 10 kali) dengan tingkat salah tertinggi

| Kata | Salah | Muncul | Tingkat salah (%) |
|---|---|---|---|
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
| `ana` | 36 | 36 | 100 |
| `e` | 34 | 34 | 100 |
| `esuk` | 34 | 34 | 100 |

### k11: substitusi tersering

| Referensi | Prediksi | Frekuensi |
|---|---|---|
| `aku` | `ako` | 15 |
| `ngono` | `no` | 10 |
| `seneng` | `nang` | 9 |
| `iki` | `ki` | 8 |
| `aku` | `the` | 8 |
| `seng` | `sing` | 7 |
| `aku` | `i` | 7 |
| `aku` | `you` | 7 |
| `seneng` | `sennang` | 7 |
| `enak` | `ena` | 6 |
| `lah` | `la` | 6 |
| `yo` | `you` | 6 |
| `aku` | `to` | 6 |
| `yow` | `yo` | 6 |
| `bareng` | `barang` | 5 |

### k11: penghapusan dan penyisipan tersering

| Dihapus | n | Disisipkan | n |
|---|---|---|---|
| `aku` | 189 | `you` | 117 |
| `terus` | 66 | `i` | 99 |
| `yo` | 46 | `see` | 83 |
| `neng` | 46 | `so` | 69 |
| `iku` | 45 | `a` | 53 |
| `nek` | 44 | `to` | 53 |
| `ya` | 44 | `thank` | 48 |
| `nah` | 40 | `the` | 44 |
| `jadi` | 37 | `let's` | 44 |
| `sing` | 36 | `we` | 40 |
| `tapi` | 33 | `in` | 39 |
| `seneng` | 31 | `going` | 36 |
| `sih` | 30 | `but` | 30 |
| `pas` | 28 | `next` | 25 |
| `paling` | 28 | `i'm` | 23 |

### k11: kata (muncul ≥ 10 kali) dengan tingkat salah tertinggi

| Kata | Salah | Muncul | Tingkat salah (%) |
|---|---|---|---|
| `sih` | 156 | 156 | 100 |
| `kuliah` | 94 | 94 | 100 |
| `gak` | 84 | 84 | 100 |
| `ngono` | 80 | 80 | 100 |
| `soalnya` | 68 | 68 | 100 |
| `yow` | 64 | 64 | 100 |
| `iki` | 56 | 56 | 100 |
| `ini` | 52 | 52 | 100 |
| `kayak` | 49 | 49 | 100 |
| `bareng` | 47 | 47 | 100 |
| `menurutku` | 44 | 44 | 100 |
| `lek` | 39 | 39 | 100 |
| `mergo` | 35 | 35 | 100 |
| `rasanya` | 31 | 31 | 100 |
| `naik` | 28 | 28 | 100 |

## 3. Perbedaan bahasa lisan dan bentuk tulis

Substitusi yang hanya berbeda ejaan (lafal sama atau hampir sama).

| Korpus | Aturan | Jumlah | % dari substitusi | Contoh (referensi→prediksi) |
|---|---|---|---|---|
| k05 | e/i | 67 | 0.8 | ning→neng (17), menyang→minyang (6), amin→amen (6), pengin→pengen (4) |
| k05 | huruf ganda | 53 | 0.6 | kanggo→kango (19), aku→akku (9), ana→anna (3), panggonan→pangonan (2) |
| k05 | o/u | 48 | 0.6 | aku→ako (25), soale→suale (2), nung→nong (2), kanggo→kanggu (1) |
| k05 | a/o | 26 | 0.3 | dina→dino (3), ana→ono (2), saka→soko (2), ngombe→ngambe (1) |
| k05 | dh/d | 10 | 0.1 | dhewe→dewe (5), kadhang→kadang (2), padha→pada (2), padhet→padet (1) |
| k05 | th/t | 3 | 0.0 | miturutku→mithurutku (1), mesthi→mesti (1), kanthi→kanti (1) |
| k05 | **total varian** | 207 | 2.5 |  |
| k11 | huruf ganda | 33 | 0.4 | aku→akku (5), iku→ikku (2), kanggo→kango (2), pas→pass (2) |
| k11 | e/i | 29 | 0.3 | seng→sing (7), ning→neng (2), ben→bin (1), pare→pari (1) |
| k11 | o/u | 28 | 0.3 | aku→ako (15), suroboyo→soroboyo (1), bioso→biosu (1), dolanan→dulanan (1) |
| k11 | a/o | 12 | 0.1 | ya→yo (3), koyo→kaya (3), moro→maro (2), nonton→nontan (1) |
| k11 | **total varian** | 102 | 1.2 |  |

## 4. Kata jarang

Tingkat salah kata referensi (substitusi + penghapusan) menurut frekuensinya pada data latih fold.

| Frekuensi di data latih | Kata k05 | Salah k05 (%) | Kata k11 | Salah k11 (%) |
|---|---|---|---|---|
| tidak ada di data latih (OOV) | 1790 | 92.9 | 2468 | 95.2 |
| 1-5 kali | 1902 | 90.3 | 2108 | 93.1 |
| 6-50 kali | 4019 | 89.3 | 3734 | 91.3 |
| > 50 kali | 3643 | 87.6 | 4341 | 92.1 |

## 5. Pengaruh penutur

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| S01 (k11, M, native) | 112 | 1261 | 95.08 | 40.55 |
| S02 (k11, M, native) | 214 | 1553 | 101.93 | 59.21 |
| S03 (k11, M, non-native) | 368 | 1346 | 123.92 | 67.04 |
| S04 (k11, M, native) | 301 | 1204 | 109.39 | 57.35 |
| S05 (k11, M, heritage) | 106 | 1180 | 96.61 | 43.85 |
| S06 (k11, F, native) | 69 | 1069 | 95.79 | 44.17 |
| S07 (k11, F, native) | 527 | 1200 | 157.83 | 115.28 |
| S08 (k11, F, native) | 77 | 1388 | 100.5 | 56.81 |
| S09 (k11, F, non-native) | 67 | 702 | 100.28 | 52.58 |
| S10 (k11, F, native) | 327 | 1748 | 109.84 | 65.79 |
| S11 (k05, M, non-native) | 99 | 1313 | 91.62 | 28.65 |
| S12 (k05, M, non-native) | 67 | 855 | 79.06 | 24.58 |
| S13 (k05, F, native) | 121 | 1212 | 101.16 | 47.61 |
| S14 (k05, M, native) | 88 | 1001 | 100.0 | 45.2 |
| S15 (k05, M, native) | 99 | 1334 | 95.95 | 43.95 |
| S16 (k05, M, native) | 117 | 1628 | 105.28 | 60.49 |
| S17 (k05, F, native) | 83 | 1114 | 106.37 | 46.16 |
| S18 (k05, F, native) | 67 | 636 | 100.0 | 40.49 |
| S19 (k05, F, native) | 81 | 1103 | 92.93 | 31.88 |
| S20 (k05, F, native) | 100 | 1158 | 97.84 | 46.96 |

## 6. Pengaruh dialek (tingkat penutur)

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: Solo-Jogja (Mataraman) | 668 | 8185 | 100.17 | 46.47 |
| k05: Tidak dirinci | 166 | 2168 | 86.67 | 27.1 |
| k05: Timuran | 88 | 1001 | 100.0 | 45.2 |
| k11: Campuran | 67 | 702 | 100.28 | 52.58 |
| k11: Semarangan | 283 | 2622 | 99.43 | 53.13 |
| k11: Solo-Jogja (Mataraman) | 775 | 3730 | 110.59 | 56.48 |
| k11: Timuran | 1043 | 5597 | 114.49 | 66.86 |

## 7. Pengaruh status penutur

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: native | 756 | 9186 | 100.15 | 46.33 |
| k05: non-native | 166 | 2168 | 86.67 | 27.1 |
| k11: heritage | 106 | 1180 | 96.61 | 43.85 |
| k11: native | 1627 | 9423 | 109.65 | 61.75 |
| k11: non-native | 435 | 2048 | 115.82 | 62.16 |

## 8. Pengaruh noise dan kejadian rekaman

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: kejadian lain | 1 | 11 | 81.82 | 42.37 |
| k05: napas/batuk/tawa | 13 | 196 | 92.35 | 47.88 |
| k05: noise latar/musik/hewan | 28 | 359 | 96.38 | 35.27 |
| k05: tanpa label kejadian | 847 | 10454 | 97.5 | 42.52 |
| k05: tidak jelas/terpotong | 36 | 369 | 103.79 | 47.08 |
| k11: catatan masalah ASR/hening | 22 | 296 | 100.68 | 61.02 |
| k11: disfluensi | 113 | 1431 | 101.47 | 52.79 |
| k11: membaca pertanyaan panduan | 12 | 68 | 95.59 | 41.43 |
| k11: napas/batuk/tawa | 71 | 647 | 103.09 | 54.65 |
| k11: noise latar/musik/hewan | 10 | 146 | 91.78 | 40.05 |
| k11: tanpa label kejadian | 1950 | 10340 | 111.06 | 61.32 |
| k11: tidak jelas/terpotong | 2 | 2 | 250.0 | 155.56 |

## 9. Pengaruh durasi ujaran

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: a. < 1 s | 6 | 10 | 100.0 | 69.23 |
| k05: b. 1-3 s | 102 | 577 | 108.84 | 55.47 |
| k05: c. 3-10 s | 686 | 8248 | 98.0 | 42.94 |
| k05: d. >= 10 s | 128 | 2519 | 93.61 | 38.3 |
| k11: a. < 1 s | 251 | 544 | 138.24 | 86.27 |
| k11: b. 1-3 s | 1429 | 5668 | 120.1 | 72.26 |
| k11: c. 3-10 s | 423 | 4851 | 97.03 | 47.05 |
| k11: d. >= 10 s | 65 | 1588 | 99.37 | 49.89 |

## 10. Pengaruh campur kode (label bahasa k11)

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| Campur (Jawa-Indonesia) | 86 | 1324 | 103.02 | 57.45 |
| Campur (Jawa-Indonesia-Inggris) | 5 | 134 | 82.09 | 36.12 |
| Campur (Jawa-Inggris) | 22 | 229 | 109.61 | 56.15 |
| Indonesia | 176 | 694 | 121.04 | 67.81 |
| Inggris | 9 | 34 | 132.35 | 70.33 |
| Jawa | 1870 | 10236 | 109.75 | 60.11 |

## 11. Kegagalan decoding

| Korpus | Prediksi kosong | Penyisipan > jumlah kata referensi | … di antaranya < 1 s | % seluruh penyisipan dari ujaran ini |
|---|---|---|---|---|
| k05 | 16 | 5 | 0 | 4 |
| k11 | 166 | 195 | 29 | 48 |

## 12. Ujaran dengan WER tertinggi (referensi ≥ 4 kata)

| utt_id | WER (%) | Durasi (s) | Referensi | Prediksi |
|---|---|---|---|---|
| S06_0070 | 633 | 27.84 | nah terus terus terus terus terus terus terus terus | i was like i don't want to go to school so i'm not going to school anymore anyway when i was a kid i was born in the middle of the year i grew up in the age of 20 when i was young i had a child and i  |
| S10_0038 | 325 | 1.3 | pengen jajal main kartu | in the next video i will show you how to do this video |
| S03_0044 | 300 | 1.96 | lan nyoba ngembangke kemampuan akademiku | no matter how much money you have i will not be able to do anything |
| S10_0028 | 300 | 2.26 | mungkin aku seneng jajal | so we are going to meet again in the next few days |
| S01_0096 | 283 | 7.27 | tapi nek mangan panganan tertentu kaya ayam goreng bebek goreng atau penyetan | but this is not the case but this is the case but i don't know if it's the case or not but i'm not sure whether it's going to be the same or not |
| S10_0137 | 280 | 2.17 | yo ngarap ta terus lek | here we go we are going to have to add a little bit more |
| S10_0168 | 275 | 1.52 | omah ngono terus yo | oh my god what else do you want me to do |
| S11_0001 | 267 | 6.076 | halo jenengku nanging biasane aku diparani | hello welcome to my channel today i am going to show you how to do this |
| S10_0052 | 250 | 2.35 | saiki seng ket bien | so we are going to do a lot of things |
| S04_0074 | 240 | 2.44 | adus aku bakal siap siap | i do this i hope that i will see up see up |
| S10_0092 | 240 | 1.6 | sajanya se sereng di kongkon | so this is the first time i am going to do this |
| S10_0138 | 240 | 2.25 | bosen aku ngelakoni hobi hobi | thank you very much for watching i hope you enjoyed this video |
| S01_0082 | 225 | 3.03 | kanggo nga ngayuh tujuan | khmiku penting banget kango ga ga yo tu juan |
| S02_0148 | 225 | 1.04 | lumayan orang seneng lah | tomorrow we will meet again in the next video |
| S03_0270 | 225 | 1.15 | aku isi gelom nyoba | i'm going to take a look at my dad |

## 13. Perubahan dibanding `tiny-pretrained`

| Korpus | Ujaran | WER pembanding | WER tiny-pretrained-beam5 | Membaik | Memburuk | Tetap |
|---|---|---|---|---|---|---|
| k05 | 922 | 98.72 | 97.58 | 293 | 248 | 381 |
| k11 | 2168 | 101.16 | 109.43 | 348 | 592 | 1228 |

### k05: kata paling membaik

| Kata | Salah (pembanding) | Salah (tiny-pretrained-beam5) | Muncul |
|---|---|---|---|
| `ono` | 65 | 53 | 81 |
| `ora` | 113 | 103 | 118 |
| `lan` | 230 | 223 | 276 |
| `lah` | 52 | 46 | 56 |
| `menyang` | 47 | 41 | 52 |
| `dadi` | 116 | 111 | 116 |
| `dolan` | 42 | 37 | 47 |
| `turu` | 26 | 21 | 31 |
| `awake` | 27 | 23 | 30 |
| `bisa` | 46 | 42 | 55 |
| `ing` | 130 | 126 | 137 |
| `iso` | 41 | 37 | 42 |
| `kadang` | 48 | 44 | 53 |
| `kira` | 6 | 2 | 8 |
| `bandung` | 18 | 15 | 25 |

### k05: kata paling memburuk

| Kata | Salah (pembanding) | Salah (tiny-pretrained-beam5) | Muncul |
|---|---|---|---|
| `tau` | 15 | 21 | 22 |
| `tak` | 40 | 43 | 46 |
| `soale` | 27 | 30 | 38 |
| `sinau` | 52 | 55 | 60 |
| `pas` | 19 | 22 | 26 |
| `kanca` | 25 | 28 | 28 |
| `untuk` | 0 | 2 | 2 |
| `siap` | 18 | 20 | 20 |
| `salah` | 12 | 14 | 14 |
| `ning` | 119 | 121 | 123 |
| `kuwi` | 162 | 164 | 166 |
| `kaya` | 11 | 13 | 15 |
| `foto` | 4 | 6 | 13 |
| `e` | 32 | 34 | 34 |
| `barang` | 8 | 10 | 14 |

### k11: kata paling membaik

| Kata | Salah (pembanding) | Salah (tiny-pretrained-beam5) | Muncul |
|---|---|---|---|
| `neng` | 136 | 128 | 151 |
| `aku` | 577 | 570 | 626 |
| `yo` | 175 | 169 | 192 |
| `dino` | 34 | 29 | 36 |
| `koyo` | 40 | 35 | 43 |
| `nang` | 75 | 70 | 87 |
| `panganan` | 46 | 41 | 56 |
| `iso` | 54 | 50 | 59 |
| `jakarta` | 15 | 11 | 20 |
| `kono` | 22 | 18 | 23 |
| `nah` | 69 | 65 | 69 |
| `penting` | 11 | 7 | 12 |
| `teknologi` | 11 | 7 | 14 |
| `wes` | 47 | 43 | 47 |
| `awan` | 5 | 2 | 5 |

### k11: kata paling memburuk

| Kata | Salah (pembanding) | Salah (tiny-pretrained-beam5) | Muncul |
|---|---|---|---|
| `dalan` | 9 | 13 | 13 |
| `masa` | 2 | 5 | 5 |
| `lah` | 109 | 112 | 127 |
| `dan` | 62 | 65 | 72 |
| `suka` | 2 | 4 | 4 |
| `sifat` | 7 | 9 | 9 |
| `sarapan` | 2 | 4 | 4 |
| `paling` | 85 | 87 | 101 |
| `organisasi` | 16 | 18 | 20 |
| `ne` | 56 | 58 | 62 |
| `mangan` | 38 | 40 | 49 |
| `jut` | 9 | 11 | 11 |
| `jajal` | 12 | 14 | 15 |
| `ikut` | 3 | 5 | 5 |
| `gak` | 82 | 84 | 84 |

