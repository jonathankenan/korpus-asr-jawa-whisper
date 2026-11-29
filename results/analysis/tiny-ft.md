# Analisis Kesalahan ASR (tiny-ft)

Dibuat otomatis oleh `src/analyze_errors.py` dari prediksi test. Referensi k11 masih draf ASR, jadi kedua korpus dipisahkan.

## 1. Komposisi kesalahan

| Korpus | WER | CER | Substitusi | Penghapusan | Penyisipan |
|---|---|---|---|---|---|
| k05 | 58.64 | 23.17 | 5427 (82%) | 524 (8%) | 707 (11%) |
| k11 | 71.5 | 34.92 | 6660 (74%) | 1130 (12%) | 1256 (14%) |

## 2. Kata yang paling sering salah dikenali

### k05: substitusi tersering

| Referensi | Prediksi | Frekuensi |
|---|---|---|
| `ning` | `neng` | 27 |
| `dhewe` | `dewe` | 15 |
| `dadi` | `jadi` | 15 |
| `yo` | `ya` | 15 |
| `sing` | `seng` | 14 |
| `trus` | `terus` | 14 |
| `eee` | `eh` | 13 |
| `dina` | `dino` | 13 |
| `barang` | `bareng` | 11 |
| `uga` | `ugo` | 11 |
| `pengin` | `pengen` | 10 |
| `wis` | `wes` | 10 |
| `wes` | `wis` | 9 |
| `ya` | `yo` | 9 |
| `nyiapake` | `nyapake` | 8 |

### k05: penghapusan dan penyisipan tersering

| Dihapus | n | Disisipkan | n |
|---|---|---|---|
| `eee` | 18 | `ya` | 11 |
| `yo` | 12 | `lan` | 10 |
| `ning` | 11 | `sak` | 9 |
| `nah` | 11 | `nek` | 9 |
| `nek` | 10 | `aku` | 8 |
| `ra` | 9 | `neng` | 8 |
| `aku` | 9 | `nang` | 7 |
| `e` | 7 | `iso` | 6 |
| `ing` | 6 | `di` | 5 |
| `ya` | 6 | `kan` | 5 |
| `ora` | 5 | `tak` | 5 |
| `trus` | 5 | `terus` | 5 |
| `sing` | 5 | `ngga` | 4 |
| `wong` | 5 | `kabeh` | 4 |
| `lan` | 5 | `ing` | 4 |

### k05: kata (muncul ≥ 10 kali) dengan tingkat salah tertinggi

| Kata | Salah | Muncul | Tingkat salah (%) |
|---|---|---|---|
| `trus` | 22 | 22 | 100 |
| `dewe` | 17 | 17 | 100 |
| `guru` | 13 | 13 | 100 |
| `ngrungokke` | 12 | 12 | 100 |
| `njut` | 12 | 12 | 100 |
| `pasien` | 12 | 12 | 100 |
| `paud` | 12 | 12 | 100 |
| `sipil` | 11 | 11 | 100 |
| `eem` | 10 | 10 | 100 |
| `nung` | 10 | 10 | 100 |
| `ugo` | 10 | 10 | 100 |
| `e` | 32 | 34 | 94 |
| `mlebu` | 15 | 16 | 94 |
| `pengin` | 13 | 14 | 93 |
| `seh` | 13 | 14 | 93 |

### k11: substitusi tersering

| Referensi | Prediksi | Frekuensi |
|---|---|---|
| `ya` | `yo` | 47 |
| `yow` | `yo` | 39 |
| `seng` | `sing` | 38 |
| `neng` | `ning` | 26 |
| `ne` | `nek` | 22 |
| `soalnya` | `soale` | 19 |
| `sing` | `seng` | 13 |
| `wes` | `wis` | 13 |
| `yo` | `ya` | 12 |
| `biasanya` | `biasane` | 12 |
| `yang` | `sing` | 11 |
| `neng` | `nek` | 11 |
| `eh` | `eee` | 11 |
| `lana` | `lan` | 10 |
| `kui` | `kuwi` | 10 |

### k11: penghapusan dan penyisipan tersering

| Dihapus | n | Disisipkan | n |
|---|---|---|---|
| `aku` | 35 | `aku` | 59 |
| `neng` | 27 | `nah` | 34 |
| `ya` | 18 | `yo` | 29 |
| `eh` | 18 | `nek` | 29 |
| `sih` | 16 | `eee` | 29 |
| `ku` | 14 | `ya` | 23 |
| `seng` | 14 | `kaya` | 20 |
| `iku` | 13 | `nang` | 18 |
| `gak` | 13 | `iku` | 18 |
| `sa` | 12 | `neng` | 17 |
| `seneng` | 12 | `gak` | 16 |
| `si` | 11 | `ku` | 13 |
| `yo` | 10 | `lan` | 12 |
| `yang` | 10 | `tapi` | 12 |
| `terus` | 10 | `lah` | 12 |

### k11: kata (muncul ≥ 10 kali) dengan tingkat salah tertinggi

| Kata | Salah | Muncul | Tingkat salah (%) |
|---|---|---|---|
| `yow` | 64 | 64 | 100 |
| `naik` | 28 | 28 | 100 |
| `kui` | 23 | 23 | 100 |
| `weh` | 19 | 19 | 100 |
| `lak` | 18 | 18 | 100 |
| `lana` | 18 | 18 | 100 |
| `ni` | 15 | 15 | 100 |
| `gano` | 14 | 14 | 100 |
| `koncok` | 14 | 14 | 100 |
| `nih` | 14 | 14 | 100 |
| `ga` | 13 | 13 | 100 |
| `saya` | 13 | 13 | 100 |
| `surabaya` | 12 | 12 | 100 |
| `kio` | 11 | 11 | 100 |
| `loh` | 11 | 11 | 100 |

## 3. Perbedaan bahasa lisan dan bentuk tulis

Substitusi yang hanya berbeda ejaan (lafal sama atau hampir sama).

| Korpus | Aturan | Jumlah | % dari substitusi | Contoh (referensi→prediksi) |
|---|---|---|---|---|
| k05 | a/o | 150 | 2.8 | yo→ya (15), dina→dino (13), uga→ugo (11), ya→yo (9) |
| k05 | e/i | 121 | 2.2 | ning→neng (27), sing→seng (14), pengin→pengen (10), wis→wes (10) |
| k05 | dh/d | 40 | 0.7 | dhewe→dewe (15), kadhang→kadang (6), budhal→budal (3), dewe→dhewe (3) |
| k05 | o/u | 29 | 0.5 | teros→terus (4), esuk→esok (4), yo→yu (2), nemokake→nemukake (1) |
| k05 | huruf ganda | 8 | 0.1 | nyiapake→nyiapakke (1), ngang→nggang (1), manggon→mangon (1), eee→ee (1) |
| k05 | th/t | 6 | 0.1 | mesthi→mesti (4), kuthane→kutane (1), kantin→kanthin (1) |
| k05 | **total varian** | 354 | 6.5 |  |
| k11 | e/i | 145 | 2.2 | seng→sing (38), neng→ning (26), sing→seng (13), wes→wis (13) |
| k11 | a/o | 128 | 1.9 | ya→yo (47), yo→ya (12), apa→opo (9), kaya→koyo (8) |
| k11 | o/u | 37 | 0.6 | kanggu→kanggo (4), yu→yo (4), mong→mung (3), esok→esuk (2) |
| k11 | huruf ganda | 16 | 0.2 | ngarap→nggarap (3), anggel→angel (3), ngo→nggo (2), ngawe→nggawe (1) |
| k11 | dh/d | 7 | 0.1 | dewe→dhewe (4), pada→padha (1), kudu→kudhu (1), de→dhe (1) |
| k11 | th/t | 1 | 0.0 | mesti→mesthi (1) |
| k11 | **total varian** | 334 | 5.0 |  |

## 4. Kata jarang

Tingkat salah kata referensi (substitusi + penghapusan) menurut frekuensinya pada data latih fold.

| Frekuensi di data latih | Kata k05 | Salah k05 (%) | Kata k11 | Salah k11 (%) |
|---|---|---|---|---|
| tidak ada di data latih (OOV) | 1790 | 91.3 | 2468 | 93.2 |
| 1-5 kali | 1902 | 71.3 | 2108 | 78.4 |
| 6-50 kali | 4019 | 46.1 | 3734 | 56.6 |
| > 50 kali | 3643 | 30.4 | 4341 | 39.8 |

## 5. Pengaruh penutur

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| S01 (k11, M, native) | 112 | 1261 | 60.59 | 26.38 |
| S02 (k11, M, native) | 214 | 1553 | 73.79 | 33.75 |
| S03 (k11, M, non-native) | 368 | 1346 | 67.46 | 29.63 |
| S04 (k11, M, native) | 301 | 1204 | 64.37 | 29.12 |
| S05 (k11, M, heritage) | 106 | 1180 | 62.2 | 23.85 |
| S06 (k11, F, native) | 69 | 1069 | 65.86 | 31.17 |
| S07 (k11, F, native) | 527 | 1200 | 109.83 | 76.67 |
| S08 (k11, F, native) | 77 | 1388 | 72.91 | 35.27 |
| S09 (k11, F, non-native) | 67 | 702 | 71.37 | 37.36 |
| S10 (k11, F, native) | 327 | 1748 | 67.73 | 34.49 |
| S11 (k05, M, non-native) | 99 | 1313 | 46.53 | 14.55 |
| S12 (k05, M, non-native) | 67 | 855 | 38.36 | 12.17 |
| S13 (k05, F, native) | 121 | 1212 | 72.28 | 30.62 |
| S14 (k05, M, native) | 88 | 1001 | 57.44 | 22.71 |
| S15 (k05, M, native) | 99 | 1334 | 46.18 | 18.98 |
| S16 (k05, M, native) | 117 | 1628 | 72.91 | 32.72 |
| S17 (k05, F, native) | 83 | 1114 | 63.55 | 26.27 |
| S18 (k05, F, native) | 67 | 636 | 67.61 | 26.88 |
| S19 (k05, F, native) | 81 | 1103 | 51.59 | 16.71 |
| S20 (k05, F, native) | 100 | 1158 | 65.46 | 27.87 |

## 6. Pengaruh dialek (tingkat penutur)

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: Solo-Jogja (Mataraman) | 668 | 8185 | 62.85 | 25.88 |
| k05: Tidak dirinci | 166 | 2168 | 43.31 | 13.65 |
| k05: Timuran | 88 | 1001 | 57.44 | 22.71 |
| k11: Campuran | 67 | 702 | 71.37 | 37.36 |
| k11: Semarangan | 283 | 2622 | 70.56 | 32.71 |
| k11: Solo-Jogja (Mataraman) | 775 | 3730 | 64.8 | 27.57 |
| k11: Timuran | 1043 | 5597 | 76.43 | 40.89 |

## 7. Pengaruh status penutur

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: native | 756 | 9186 | 62.26 | 25.53 |
| k05: non-native | 166 | 2168 | 43.31 | 13.65 |
| k11: heritage | 106 | 1180 | 62.2 | 23.85 |
| k11: native | 1627 | 9423 | 73.26 | 37.08 |
| k11: non-native | 435 | 2048 | 68.8 | 32.24 |

## 8. Pengaruh noise dan kejadian rekaman

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: kejadian lain | 1 | 11 | 100.0 | 32.2 |
| k05: napas/batuk/tawa | 13 | 196 | 69.39 | 32.97 |
| k05: noise latar/musik/hewan | 28 | 359 | 60.45 | 21.22 |
| k05: tanpa label kejadian | 847 | 10454 | 57.87 | 22.82 |
| k05: tidak jelas/terpotong | 36 | 369 | 74.8 | 32.8 |
| k11: catatan masalah ASR/hening | 22 | 296 | 74.32 | 46.93 |
| k11: disfluensi | 113 | 1431 | 68.13 | 32.42 |
| k11: membaca pertanyaan panduan | 12 | 68 | 72.06 | 27.62 |
| k11: napas/batuk/tawa | 71 | 647 | 64.3 | 28.93 |
| k11: noise latar/musik/hewan | 10 | 146 | 60.96 | 23.64 |
| k11: tanpa label kejadian | 1950 | 10340 | 72.22 | 35.28 |
| k11: tidak jelas/terpotong | 2 | 2 | 200.0 | 122.22 |

## 9. Pengaruh durasi ujaran

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: a. < 1 s | 6 | 10 | 90.0 | 53.85 |
| k05: b. 1-3 s | 102 | 577 | 71.23 | 32.5 |
| k05: c. 3-10 s | 686 | 8248 | 58.2 | 22.93 |
| k05: d. >= 10 s | 128 | 2519 | 57.09 | 21.88 |
| k11: a. < 1 s | 251 | 544 | 76.29 | 38.16 |
| k11: b. 1-3 s | 1429 | 5668 | 76.73 | 40.75 |
| k11: c. 3-10 s | 423 | 4851 | 64.54 | 27.45 |
| k11: d. >= 10 s | 65 | 1588 | 72.48 | 37.27 |

## 10. Pengaruh campur kode (label bahasa k11)

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| Campur (Jawa-Indonesia) | 86 | 1324 | 77.87 | 40.97 |
| Campur (Jawa-Indonesia-Inggris) | 5 | 134 | 70.15 | 29.14 |
| Campur (Jawa-Inggris) | 22 | 229 | 66.81 | 29.15 |
| Indonesia | 176 | 694 | 86.17 | 41.51 |
| Inggris | 9 | 34 | 105.88 | 51.67 |
| Jawa | 1870 | 10236 | 69.7 | 33.8 |

## 11. Kegagalan decoding

| Korpus | Prediksi kosong | Penyisipan > jumlah kata referensi | … di antaranya < 1 s | % seluruh penyisipan dari ujaran ini |
|---|---|---|---|---|
| k05 | 0 | 2 | 0 | 1 |
| k11 | 0 | 73 | 2 | 25 |

## 12. Ujaran dengan WER tertinggi (referensi ≥ 4 kata)

| utt_id | WER (%) | Durasi (s) | Referensi | Prediksi |
|---|---|---|---|---|
| S06_0070 | 544 | 27.84 | nah terus terus terus terus terus terus terus terus | mesti ki wong kono nggo sendok utawa karpu layah pokoknya tergantung lah panganannya opo ngono nah nek eee nek konco konco ngerti semarang kuwi nduwe panganan khas daerah ya iku eee bandeng prestok ku |
| S07_0031 | 500 | 2.02 | arulah yo tiktokan nari | terusnya terus aku neng soalnya aku nang terus aku seneng aku ngebu neng aku senang terus seneng terus aku ngono |
| S01_0082 | 175 | 3.03 | kanggo nga ngayuh tujuan | kaya iku penting banget kanggo ngaya jujuan |
| S17_0067 | 175 | 3.26 | sabanjure kegiatan sinau diwiwiti | sak banjur e kegiatan seng nau dhewe wekti |
| S09_0035 | 167 | 2.8 | mesti lor jadi rame tongkoronganku iku | tapi sti loh dadi ra meh tam kurangan kui ku |
| S16_0050 | 160 | 2.92 | kejadian kejadian mblukutuk ngono lah | lek becah ten becahat di an melu kotok ngono lah |
| S16_0117 | 160 | 3.2 | assalamualaikum warahmatullahi wabarakatuh matur nuwun | salah malik menang menang bar katu matu renuen |
| S16_0022 | 157 | 2.78 | utawa olahraga ngepit aku saiki ngepit ngepit | tawa lak nang tapi nang apa sanya nang pik nang pitu |
| S01_0060 | 150 | 2.0 | aku fokus nang pelajaran | aku seneng rajaran tapi yo aktif me |
| S07_0172 | 150 | 2.0 | aku nang surabaya yo | pas kuliah iku aku neng surup kuliah |
| S09_0023 | 150 | 1.94 | aku sekitar lima wong | iku uski tak hal halin awang |
| S10_0242 | 150 | 1.76 | belin kenlin ambe nava | pilih lini kan lini ambik naif |
| S18_0005 | 150 | 4.89 | ugo momong anakke tonggoku | aku ngomong ana e tonggo ku |
| S15_0065 | 143 | 3.36 | kancaku malah ngguyu soale lambeku abang kabeh | lanca aku malang kuwi wale lan beku apa nggap eh |
| S01_0038 | 140 | 1.52 | kuliah lana kegiatan lia ne | ku liya hal hal ini ket milihane |

## 13. Perubahan dibanding `tiny-pretrained`

| Korpus | Ujaran | WER pembanding | WER tiny-ft | Membaik | Memburuk | Tetap |
|---|---|---|---|---|---|---|
| k05 | 922 | 98.72 | 58.64 | 819 | 34 | 69 |
| k11 | 2168 | 101.16 | 71.5 | 1405 | 270 | 493 |

### k05: kata paling membaik

| Kata | Salah (pembanding) | Salah (tiny-ft) | Muncul |
|---|---|---|---|
| `aku` | 397 | 57 | 498 |
| `lan` | 230 | 64 | 276 |
| `sing` | 197 | 75 | 254 |
| `ing` | 130 | 30 | 137 |
| `kuwi` | 162 | 62 | 166 |
| `ora` | 113 | 26 | 118 |
| `dadi` | 116 | 41 | 116 |
| `nek` | 120 | 51 | 124 |
| `seneng` | 74 | 13 | 75 |
| `kanggo` | 75 | 15 | 75 |
| `karo` | 66 | 8 | 77 |
| `kuliah` | 67 | 15 | 67 |
| `yo` | 123 | 71 | 150 |
| `bocah` | 70 | 26 | 70 |
| `sinau` | 52 | 8 | 60 |

### k05: kata paling memburuk

| Kata | Salah (pembanding) | Salah (tiny-ft) | Muncul |
|---|---|---|---|
| `barang` | 8 | 12 | 14 |
| `pasien` | 9 | 12 | 12 |
| `gumantung` | 2 | 5 | 5 |
| `sanajan` | 4 | 6 | 6 |
| `objek` | 1 | 3 | 3 |
| `nung` | 8 | 10 | 10 |
| `karena` | 2 | 4 | 4 |
| `desain` | 0 | 2 | 2 |
| `yaroh` | 7 | 8 | 8 |
| `web` | 0 | 1 | 1 |
| `uts` | 1 | 2 | 2 |
| `up` | 0 | 1 | 1 |
| `uno` | 0 | 1 | 1 |
| `um` | 0 | 1 | 1 |
| `trayek` | 1 | 2 | 2 |

### k11: kata paling membaik

| Kata | Salah (pembanding) | Salah (tiny-ft) | Muncul |
|---|---|---|---|
| `aku` | 577 | 123 | 626 |
| `terus` | 165 | 41 | 172 |
| `seneng` | 157 | 52 | 157 |
| `iku` | 197 | 95 | 202 |
| `yo` | 175 | 91 | 192 |
| `konco` | 111 | 32 | 111 |
| `sih` | 156 | 87 | 156 |
| `jadi` | 100 | 35 | 101 |
| `kuliah` | 93 | 28 | 94 |
| `tapi` | 92 | 27 | 116 |
| `karo` | 75 | 12 | 79 |
| `nek` | 100 | 39 | 103 |
| `paling` | 85 | 24 | 101 |
| `sing` | 105 | 45 | 134 |
| `lah` | 109 | 54 | 127 |

### k11: kata paling memburuk

| Kata | Salah (pembanding) | Salah (tiny-ft) | Muncul |
|---|---|---|---|
| `so` | 4 | 9 | 9 |
| `no` | 29 | 33 | 38 |
| `kui` | 19 | 23 | 23 |
| `ne` | 56 | 59 | 62 |
| `masa` | 2 | 5 | 5 |
| `cabut` | 0 | 3 | 3 |
| `a` | 3 | 6 | 6 |
| `sendo` | 0 | 2 | 2 |
| `limo` | 3 | 5 | 5 |
| `ikut` | 3 | 5 | 5 |
| `up` | 0 | 1 | 1 |
| `tutor` | 0 | 1 | 1 |
| `tukar` | 0 | 1 | 1 |
| `tujuan` | 0 | 1 | 1 |
| `termasuk` | 2 | 3 | 3 |

