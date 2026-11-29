# Analisis Kesalahan ASR (small-ft)

Dibuat otomatis oleh `src/analyze_errors.py` dari prediksi test. Referensi k11 masih draf ASR, jadi kedua korpus dipisahkan.

## 1. Komposisi kesalahan

| Korpus | WER | CER | Substitusi | Penghapusan | Penyisipan |
|---|---|---|---|---|---|
| k05 | 41.47 | 13.27 | 3854 (82%) | 420 (9%) | 434 (9%) |
| k11 | 53.25 | 24.28 | 4752 (71%) | 1011 (15%) | 974 (14%) |

## 2. Kata yang paling sering salah dikenali

### k05: substitusi tersering

| Referensi | Prediksi | Frekuensi |
|---|---|---|
| `ning` | `neng` | 40 |
| `yo` | `ya` | 20 |
| `dhewe` | `dewe` | 18 |
| `wis` | `wes` | 17 |
| `dadi` | `jadi` | 16 |
| `trus` | `terus` | 14 |
| `eee` | `eh` | 13 |
| `sing` | `seng` | 13 |
| `bocah` | `puja` | 12 |
| `mlaku` | `melaku` | 11 |
| `ya` | `yo` | 11 |
| `dina` | `dino` | 11 |
| `kuwi` | `kui` | 10 |
| `ana` | `ono` | 10 |
| `pengin` | `pengen` | 9 |

### k05: penghapusan dan penyisipan tersering

| Dihapus | n | Disisipkan | n |
|---|---|---|---|
| `eee` | 15 | `neng` | 9 |
| `ra` | 13 | `ya` | 7 |
| `yo` | 12 | `di` | 7 |
| `nek` | 10 | `nah` | 6 |
| `ning` | 9 | `sak` | 6 |
| `nah` | 9 | `si` | 6 |
| `ora` | 7 | `ke` | 6 |
| `e` | 7 | `sa` | 5 |
| `aku` | 6 | `wis` | 5 |
| `trus` | 5 | `nge` | 4 |
| `njut` | 5 | `suasana` | 4 |
| `amin` | 5 | `yo` | 4 |
| `jam` | 4 | `ki` | 4 |
| `seko` | 4 | `sina` | 4 |
| `sing` | 4 | `ku` | 3 |

### k05: kata (muncul ≥ 10 kali) dengan tingkat salah tertinggi

| Kata | Salah | Muncul | Tingkat salah (%) |
|---|---|---|---|
| `trus` | 22 | 22 | 100 |
| `crita` | 16 | 16 | 100 |
| `paud` | 12 | 12 | 100 |
| `sipil` | 11 | 11 | 100 |
| `eem` | 10 | 10 | 100 |
| `nung` | 10 | 10 | 100 |
| `utowo` | 10 | 10 | 100 |
| `ngrungokke` | 11 | 12 | 92 |
| `njut` | 11 | 12 | 92 |
| `pengin` | 12 | 14 | 86 |
| `dina` | 34 | 40 | 85 |
| `koas` | 10 | 12 | 83 |
| `e` | 28 | 34 | 82 |
| `sak` | 8 | 10 | 80 |
| `ugo` | 8 | 10 | 80 |

### k11: substitusi tersering

| Referensi | Prediksi | Frekuensi |
|---|---|---|
| `ya` | `yo` | 67 |
| `yow` | `yo` | 48 |
| `seng` | `sing` | 29 |
| `soalnya` | `soale` | 27 |
| `ne` | `nek` | 23 |
| `yo` | `ya` | 19 |
| `wes` | `wis` | 19 |
| `neng` | `ning` | 19 |
| `lana` | `lan` | 16 |
| `neng` | `nek` | 16 |
| `kayak` | `kaya` | 15 |
| `jadi` | `dadi` | 13 |
| `sing` | `seng` | 13 |
| `ini` | `ki` | 13 |
| `kui` | `kuwi` | 13 |

### k11: penghapusan dan penyisipan tersering

| Dihapus | n | Disisipkan | n |
|---|---|---|---|
| `aku` | 38 | `aku` | 31 |
| `eh` | 34 | `yo` | 26 |
| `sa` | 16 | `eee` | 18 |
| `nang` | 15 | `nek` | 16 |
| `ya` | 15 | `iku` | 15 |
| `neng` | 15 | `neng` | 14 |
| `gak` | 14 | `ya` | 14 |
| `iku` | 13 | `ku` | 13 |
| `di` | 13 | `ini` | 11 |
| `kaya` | 13 | `kuwi` | 10 |
| `seng` | 12 | `sih` | 10 |
| `nah` | 11 | `eh` | 10 |
| `si` | 11 | `gak` | 9 |
| `sih` | 9 | `tapi` | 9 |
| `seneng` | 9 | `jadi` | 9 |

### k11: kata (muncul ≥ 10 kali) dengan tingkat salah tertinggi

| Kata | Salah | Muncul | Tingkat salah (%) |
|---|---|---|---|
| `yow` | 64 | 64 | 100 |
| `naik` | 28 | 28 | 100 |
| `sa` | 22 | 22 | 100 |
| `lak` | 18 | 18 | 100 |
| `lana` | 18 | 18 | 100 |
| `ni` | 15 | 15 | 100 |
| `gano` | 14 | 14 | 100 |
| `koncok` | 14 | 14 | 100 |
| `ga` | 13 | 13 | 100 |
| `liane` | 13 | 13 | 100 |
| `jut` | 11 | 11 | 100 |
| `kio` | 11 | 11 | 100 |
| `isi` | 10 | 10 | 100 |
| `kui` | 22 | 23 | 96 |
| `eh` | 64 | 67 | 96 |

## 3. Perbedaan bahasa lisan dan bentuk tulis

Substitusi yang hanya berbeda ejaan (lafal sama atau hampir sama).

| Korpus | Aturan | Jumlah | % dari substitusi | Contoh (referensi→prediksi) |
|---|---|---|---|---|
| k05 | a/o | 222 | 5.8 | yo→ya (20), ya→yo (11), dina→dino (11), ana→ono (10) |
| k05 | e/i | 171 | 4.4 | ning→neng (40), wis→wes (17), sing→seng (13), pengin→pengen (9) |
| k05 | o/u | 64 | 1.7 | teros→terus (8), mung→mong (5), esuk→esok (5), nung→nong (4) |
| k05 | dh/d | 55 | 1.4 | dhewe→dewe (18), kadhang→kadang (7), budal→budhal (5), dewe→dhewe (4) |
| k05 | huruf ganda | 33 | 0.9 | awake→awakke (4), eee→e (4), nggarap→ngarap (3), villa→vila (2) |
| k05 | th/t | 13 | 0.3 | mesthi→mesti (4), kanthi→kanti (2), nyathet→nyatet (2), kuthane→kutane (1) |
| k05 | **total varian** | 558 | 14.5 |  |
| k11 | a/o | 171 | 3.6 | ya→yo (67), yo→ya (19), kaya→koyo (11), apa→opo (8) |
| k11 | e/i | 126 | 2.7 | seng→sing (29), wes→wis (19), neng→ning (19), sing→seng (13) |
| k11 | o/u | 60 | 1.3 | kanggu→kanggo (8), yu→yo (6), mong→mung (3), rujak→rojak (2) |
| k11 | huruf ganda | 37 | 0.8 | ngarap→nggarap (3), programming→programing (3), anggel→angel (3), maari→mari (3) |
| k11 | dh/d | 7 | 0.1 | cedak→cedhak (4), dewe→dhewe (2), uduk→udhuk (1) |
| k11 | th/t | 1 | 0.0 | kantin→kanthin (1) |
| k11 | **total varian** | 402 | 8.5 |  |

## 4. Kata jarang

Tingkat salah kata referensi (substitusi + penghapusan) menurut frekuensinya pada data latih fold.

| Frekuensi di data latih | Kata k05 | Salah k05 (%) | Kata k11 | Salah k11 (%) |
|---|---|---|---|---|
| tidak ada di data latih (OOV) | 1790 | 66.3 | 2468 | 76.0 |
| 1-5 kali | 1902 | 46.5 | 2108 | 53.2 |
| 6-50 kali | 4019 | 34.9 | 3734 | 41.2 |
| > 50 kali | 3643 | 22.0 | 4341 | 28.3 |

## 5. Pengaruh penutur

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| S01 (k11, M, native) | 112 | 1261 | 45.92 | 19.22 |
| S02 (k11, M, native) | 214 | 1553 | 51.58 | 19.39 |
| S03 (k11, M, non-native) | 368 | 1346 | 51.34 | 18.87 |
| S04 (k11, M, native) | 301 | 1204 | 44.02 | 15.87 |
| S05 (k11, M, heritage) | 106 | 1180 | 43.73 | 14.4 |
| S06 (k11, F, native) | 69 | 1069 | 50.33 | 22.26 |
| S07 (k11, F, native) | 527 | 1200 | 96.58 | 66.7 |
| S08 (k11, F, native) | 77 | 1388 | 48.27 | 20.47 |
| S09 (k11, F, non-native) | 67 | 702 | 52.28 | 27.18 |
| S10 (k11, F, native) | 327 | 1748 | 50.69 | 27.16 |
| S11 (k05, M, non-native) | 99 | 1313 | 31.45 | 8.28 |
| S12 (k05, M, non-native) | 67 | 855 | 23.39 | 6.41 |
| S13 (k05, F, native) | 121 | 1212 | 54.95 | 18.4 |
| S14 (k05, M, native) | 88 | 1001 | 40.86 | 12.76 |
| S15 (k05, M, native) | 99 | 1334 | 33.96 | 11.7 |
| S16 (k05, M, native) | 117 | 1628 | 51.17 | 18.12 |
| S17 (k05, F, native) | 83 | 1114 | 52.24 | 16.09 |
| S18 (k05, F, native) | 67 | 636 | 44.5 | 13.56 |
| S19 (k05, F, native) | 81 | 1103 | 27.83 | 7.16 |
| S20 (k05, F, native) | 100 | 1158 | 48.53 | 18.1 |

## 6. Pengaruh dialek (tingkat penutur)

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: Solo-Jogja (Mataraman) | 668 | 8185 | 45.03 | 14.92 |
| k05: Tidak dirinci | 166 | 2168 | 28.27 | 7.57 |
| k05: Timuran | 88 | 1001 | 40.86 | 12.76 |
| k11: Campuran | 67 | 702 | 52.28 | 27.18 |
| k11: Semarangan | 283 | 2622 | 51.07 | 20.55 |
| k11: Solo-Jogja (Mataraman) | 775 | 3730 | 46.57 | 16.49 |
| k11: Timuran | 1043 | 5597 | 58.85 | 31.23 |

## 7. Pengaruh status penutur

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: native | 756 | 9186 | 44.58 | 14.68 |
| k05: non-native | 166 | 2168 | 28.27 | 7.57 |
| k11: heritage | 106 | 1180 | 43.73 | 14.4 |
| k11: native | 1627 | 9423 | 54.79 | 26.26 |
| k11: non-native | 435 | 2048 | 51.66 | 21.68 |

## 8. Pengaruh noise dan kejadian rekaman

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: kejadian lain | 1 | 11 | 27.27 | 11.86 |
| k05: napas/batuk/tawa | 13 | 196 | 59.69 | 20.93 |
| k05: noise latar/musik/hewan | 28 | 359 | 32.31 | 10.54 |
| k05: tanpa label kejadian | 847 | 10454 | 40.95 | 12.99 |
| k05: tidak jelas/terpotong | 36 | 369 | 55.83 | 21.56 |
| k11: catatan masalah ASR/hening | 22 | 296 | 62.16 | 40.06 |
| k11: disfluensi | 113 | 1431 | 52.41 | 23.35 |
| k11: membaca pertanyaan panduan | 12 | 68 | 33.82 | 18.49 |
| k11: napas/batuk/tawa | 71 | 647 | 50.54 | 21.65 |
| k11: noise latar/musik/hewan | 10 | 146 | 41.1 | 12.67 |
| k11: tanpa label kejadian | 1950 | 10340 | 53.4 | 24.18 |
| k11: tidak jelas/terpotong | 2 | 2 | 200.0 | 111.11 |

## 9. Pengaruh durasi ujaran

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: a. < 1 s | 6 | 10 | 90.0 | 33.33 |
| k05: b. 1-3 s | 102 | 577 | 53.73 | 20.56 |
| k05: c. 3-10 s | 686 | 8248 | 41.45 | 13.22 |
| k05: d. >= 10 s | 128 | 2519 | 38.51 | 11.83 |
| k11: a. < 1 s | 251 | 544 | 63.79 | 27.74 |
| k11: b. 1-3 s | 1429 | 5668 | 58.77 | 29.8 |
| k11: c. 3-10 s | 423 | 4851 | 45.06 | 16.78 |
| k11: d. >= 10 s | 65 | 1588 | 54.97 | 27.71 |

## 10. Pengaruh campur kode (label bahasa k11)

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| Campur (Jawa-Indonesia) | 86 | 1324 | 56.34 | 28.79 |
| Campur (Jawa-Indonesia-Inggris) | 5 | 134 | 48.51 | 18.97 |
| Campur (Jawa-Inggris) | 22 | 229 | 53.28 | 19.98 |
| Indonesia | 176 | 694 | 57.78 | 26.57 |
| Inggris | 9 | 34 | 61.76 | 36.84 |
| Jawa | 1870 | 10236 | 52.58 | 23.64 |

## 11. Kegagalan decoding

| Korpus | Prediksi kosong | Penyisipan > jumlah kata referensi | … di antaranya < 1 s | % seluruh penyisipan dari ujaran ini |
|---|---|---|---|---|
| k05 | 0 | 1 | 0 | 1 |
| k11 | 0 | 71 | 4 | 28 |

## 12. Ujaran dengan WER tertinggi (referensi ≥ 4 kata)

| utt_id | WER (%) | Durasi (s) | Referensi | Prediksi |
|---|---|---|---|---|
| S06_0070 | 556 | 27.84 | nah terus terus terus terus terus terus terus terus | yo ngono ngono sendok utawa garpu lah ya pokoknya tergantung lah panganan e opo ngono nah nek eee nek konco konco ngerti semarang kuwi duwe panganannya khas daerah ya iku eee bandeng presto kuwi wajib |
| S01_0060 | 175 | 2.0 | aku fokus nang pelajaran | huku senang pelajaran tapi yo aktif melu |
| S07_0008 | 175 | 2.66 | lek jember iki wadem | mana lah yo lah jomba lah kaya wadem |
| S04_0121 | 150 | 1.26 | pakeh kegiatan liane tau | kaya ya pikian dan liyane toh |
| S07_0031 | 150 | 2.02 | arulah yo tiktokan nari | roh lah ya tik tok kanari |
| S07_0060 | 150 | 1.3 | lian kusa iku kaya | hari kan kusak iki ku koyo |
| S10_0242 | 150 | 1.76 | belin kenlin ambe nava | beh lind ken lind ambik nafa |
| S01_0082 | 125 | 3.03 | kanggo nga ngayuh tujuan | simiku penting banget kanggo ngayuh jujuan |
| S07_0189 | 125 | 1.0 | eh basecamp apa yo | oh ya base game opo yo |
| S20_0067 | 125 | 1.46 | mbake sing ngladeni takon | bak eh sing ladi ini takut |
| S02_0083 | 120 | 1.18 | naik orang orang sencana ya | nek ora ono sen sana yo |
| S02_0085 | 120 | 1.48 | mong waktu luangnya weh loyake | mung wektu luang ewe lu ya |
| S03_0358 | 120 | 1.34 | kuweki ada diole ole khas | ku iki ya dadi olio lehas |
| S16_0117 | 120 | 3.2 | assalamualaikum warahmatullahi wabarakatuh matur nuwun | sula malekembera menun barat katur matur nungun |
| S04_0301 | 117 | 3.41 | pokoknya bisa ilak ya pokoknya rasanya | kuwe iso il ake lah poko ya rasanya |

## 13. Perubahan dibanding `small-pretrained`

| Korpus | Ujaran | WER pembanding | WER small-ft | Membaik | Memburuk | Tetap |
|---|---|---|---|---|---|---|
| k05 | 922 | 93.97 | 41.47 | 873 | 15 | 34 |
| k11 | 2168 | 98.59 | 53.25 | 1568 | 211 | 389 |

### k05: kata paling membaik

| Kata | Salah (pembanding) | Salah (small-ft) | Muncul |
|---|---|---|---|
| `aku` | 357 | 32 | 498 |
| `sing` | 219 | 54 | 254 |
| `lan` | 192 | 41 | 276 |
| `ing` | 129 | 12 | 137 |
| `kuwi` | 150 | 46 | 166 |
| `ora` | 107 | 26 | 118 |
| `nek` | 116 | 38 | 124 |
| `yo` | 136 | 66 | 150 |
| `kanggo` | 72 | 9 | 75 |
| `dadi` | 98 | 37 | 116 |
| `kuliah` | 65 | 8 | 67 |
| `seneng` | 63 | 8 | 75 |
| `sinau` | 55 | 7 | 60 |
| `ki` | 64 | 20 | 67 |
| `luwih` | 62 | 18 | 62 |

### k05: kata paling memburuk

| Kata | Salah (pembanding) | Salah (small-ft) | Muncul |
|---|---|---|---|
| `tugase` | 1 | 4 | 4 |
| `katrampilan` | 2 | 5 | 5 |
| `villa` | 4 | 6 | 7 |
| `reti` | 0 | 2 | 2 |
| `pengin` | 10 | 12 | 14 |
| `nompo` | 0 | 2 | 2 |
| `kaya` | 7 | 9 | 15 |
| `jik` | 1 | 3 | 3 |
| `hewan` | 1 | 3 | 3 |
| `duit` | 0 | 2 | 2 |
| `warahmatullahi` | 0 | 1 | 1 |
| `wabarakatuh` | 0 | 1 | 1 |
| `umume` | 0 | 1 | 1 |
| `trus` | 21 | 22 | 22 |
| `training` | 2 | 3 | 5 |

### k11: kata paling membaik

| Kata | Salah (pembanding) | Salah (small-ft) | Muncul |
|---|---|---|---|
| `aku` | 542 | 85 | 626 |
| `terus` | 164 | 21 | 172 |
| `iku` | 193 | 67 | 202 |
| `yo` | 183 | 63 | 192 |
| `sih` | 153 | 44 | 156 |
| `seneng` | 134 | 30 | 157 |
| `sing` | 117 | 26 | 134 |
| `tapi` | 109 | 19 | 116 |
| `kuliah` | 94 | 13 | 94 |
| `paling` | 93 | 13 | 101 |
| `lah` | 101 | 24 | 127 |
| `nek` | 99 | 26 | 103 |
| `konco` | 93 | 22 | 111 |
| `jadi` | 100 | 31 | 101 |
| `ngono` | 76 | 20 | 80 |

### k11: kata paling memburuk

| Kata | Salah (pembanding) | Salah (small-ft) | Muncul |
|---|---|---|---|
| `sa` | 16 | 22 | 22 |
| `mong` | 4 | 8 | 9 |
| `uto` | 0 | 3 | 3 |
| `programming` | 0 | 3 | 3 |
| `ne` | 53 | 56 | 62 |
| `isi` | 7 | 10 | 10 |
| `awa` | 4 | 7 | 7 |
| `so` | 6 | 8 | 9 |
| `ni` | 13 | 15 | 15 |
| `melayu` | 3 | 5 | 7 |
| `liane` | 11 | 13 | 13 |
| `lain` | 2 | 4 | 4 |
| `kui` | 20 | 22 | 23 |
| `guna` | 2 | 4 | 4 |
| `ena` | 0 | 2 | 2 |

