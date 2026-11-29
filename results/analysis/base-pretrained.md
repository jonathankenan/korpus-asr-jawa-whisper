# Analisis Kesalahan ASR (base-pretrained)

Dibuat otomatis oleh `src/analyze_errors.py` dari prediksi test. Referensi k11 masih draf ASR, jadi kedua korpus dipisahkan.

## 1. Komposisi kesalahan

| Korpus | WER | CER | Substitusi | Penghapusan | Penyisipan |
|---|---|---|---|---|---|
| k05 | 86.89 | 34.67 | 7509 (76%) | 1711 (17%) | 645 (7%) |
| k11 | 91.44 | 44.95 | 7734 (67%) | 2721 (24%) | 1113 (10%) |

## 2. Kata yang paling sering salah dikenali

### k05: substitusi tersering

| Referensi | Prediksi | Frekuensi |
|---|---|---|
| `ora` | `orang` | 14 |
| `nanging` | `nangin` | 14 |
| `ing` | `yang` | 14 |
| `dhewe` | `dewe` | 14 |
| `dadi` | `di` | 13 |
| `seneng` | `senang` | 12 |
| `ning` | `neng` | 12 |
| `lan` | `lang` | 11 |
| `kuliah` | `kulia` | 10 |
| `kuwi` | `kui` | 10 |
| `nggawe` | `gawe` | 10 |
| `aku` | `ako` | 9 |
| `bareng` | `barang` | 9 |
| `bocah` | `puja` | 9 |
| `biasane` | `biasa` | 8 |

### k05: penghapusan dan penyisipan tersering

| Dihapus | n | Disisipkan | n |
|---|---|---|---|
| `aku` | 68 | `ke` | 14 |
| `nek` | 40 | `di` | 11 |
| `yo` | 38 | `sa` | 11 |
| `sing` | 35 | `ni` | 10 |
| `lan` | 34 | `dan` | 10 |
| `kuwi` | 29 | `i` | 9 |
| `eee` | 27 | `biasa` | 7 |
| `dadi` | 26 | `si` | 7 |
| `ning` | 24 | `ku` | 6 |
| `nah` | 24 | `dia` | 6 |
| `ing` | 23 | `lang` | 6 |
| `ora` | 21 | `da` | 5 |
| `wis` | 19 | `nali` | 5 |
| `karo` | 19 | `se` | 5 |
| `ya` | 17 | `ko` | 5 |

### k05: kata (muncul ≥ 10 kali) dengan tingkat salah tertinggi

| Kata | Salah | Muncul | Tingkat salah (%) |
|---|---|---|---|
| `bocah` | 70 | 70 | 100 |
| `eee` | 65 | 65 | 100 |
| `luwih` | 62 | 62 | 100 |
| `dhewe` | 56 | 56 | 100 |
| `nggawe` | 50 | 50 | 100 |
| `ra` | 42 | 42 | 100 |
| `esuk` | 34 | 34 | 100 |
| `isih` | 28 | 28 | 100 |
| `kanca` | 28 | 28 | 100 |
| `opo` | 28 | 28 | 100 |
| `sakwise` | 28 | 28 | 100 |
| `mlaku` | 27 | 27 | 100 |
| `wes` | 27 | 27 | 100 |
| `arep` | 23 | 23 | 100 |
| `sawise` | 23 | 23 | 100 |

### k11: substitusi tersering

| Referensi | Prediksi | Frekuensi |
|---|---|---|
| `aku` | `ako` | 33 |
| `sih` | `si` | 16 |
| `bareng` | `barang` | 15 |
| `kuliah` | `kulia` | 15 |
| `seneng` | `senang` | 11 |
| `yo` | `jo` | 11 |
| `yow` | `yo` | 11 |
| `nah` | `na` | 10 |
| `neng` | `yang` | 9 |
| `jadi` | `di` | 8 |
| `ngono` | `no` | 8 |
| `akeh` | `ake` | 8 |
| `seng` | `sing` | 7 |
| `iku` | `ku` | 7 |
| `konco` | `konjo` | 7 |

### k11: penghapusan dan penyisipan tersering

| Dihapus | n | Disisipkan | n |
|---|---|---|---|
| `aku` | 138 | `x` | 34 |
| `terus` | 49 | `di` | 29 |
| `yo` | 44 | `cm` | 27 |
| `neng` | 44 | `i` | 25 |
| `jadi` | 40 | `a` | 23 |
| `iku` | 38 | `si` | 19 |
| `ya` | 37 | `dan` | 18 |
| `sing` | 34 | `so` | 16 |
| `nah` | 34 | `1` | 16 |
| `nek` | 33 | `no` | 14 |
| `eh` | 33 | `na` | 11 |
| `seneng` | 32 | `o` | 11 |
| `konco` | 25 | `sa` | 10 |
| `karo` | 25 | `nga` | 10 |
| `ngono` | 25 | `5` | 10 |

### k11: kata (muncul ≥ 10 kali) dengan tingkat salah tertinggi

| Kata | Salah | Muncul | Tingkat salah (%) |
|---|---|---|---|
| `yow` | 64 | 64 | 100 |
| `bareng` | 47 | 47 | 100 |
| `rasanya` | 31 | 31 | 100 |
| `naik` | 28 | 28 | 100 |
| `kuwi` | 27 | 27 | 100 |
| `anyar` | 24 | 24 | 100 |
| `wis` | 24 | 24 | 100 |
| `nyoba` | 23 | 23 | 100 |
| `gudeg` | 22 | 22 | 100 |
| `weh` | 19 | 19 | 100 |
| `lana` | 18 | 18 | 100 |
| `sendok` | 18 | 18 | 100 |
| `kanggo` | 16 | 16 | 100 |
| `milih` | 15 | 15 | 100 |
| `olahraga` | 15 | 15 | 100 |

## 3. Perbedaan bahasa lisan dan bentuk tulis

Substitusi yang hanya berbeda ejaan (lafal sama atau hampir sama).

| Korpus | Aturan | Jumlah | % dari substitusi | Contoh (referensi→prediksi) |
|---|---|---|---|---|
| k05 | e/i | 63 | 0.8 | ning→neng (12), sing→seng (7), ing→eng (4), akeh→akih (3) |
| k05 | o/u | 49 | 0.7 | aku→ako (9), esuk→esok (6), mung→mong (4), bolos→bolus (2) |
| k05 | a/o | 42 | 0.6 | wong→wang (5), dina→dino (4), ono→ano (2), ana→ono (2) |
| k05 | huruf ganda | 35 | 0.5 | kanggo→kango (6), ki→kii (4), ono→onno (3), kafe→kaffe (2) |
| k05 | dh/d | 24 | 0.3 | dhewe→dewe (14), kadhang→kadang (4), padha→pada (3), cedhak→cedak (1) |
| k05 | th/t | 7 | 0.1 | kanthi→kanti (3), miturutku→mithurutku (1), mesthi→mesti (1), kuthane→kutane (1) |
| k05 | **total varian** | 220 | 2.9 |  |
| k11 | o/u | 61 | 0.8 | aku→ako (33), iku→iko (3), ku→ko (3), mung→mong (2) |
| k11 | e/i | 46 | 0.6 | seng→sing (7), sing→seng (5), ne→ni (4), pare→pari (2) |
| k11 | a/o | 46 | 0.6 | ya→yo (6), koyo→kaya (5), yo→ya (4), wong→wang (3) |
| k11 | huruf ganda | 28 | 0.4 | yo→yoo (3), kanggo→kango (2), are→arre (2), minggu→mingu (1) |
| k11 | th/t | 1 | 0.0 | petes→pethes (1) |
| k11 | **total varian** | 182 | 2.4 |  |

## 4. Kata jarang

Tingkat salah kata referensi (substitusi + penghapusan) menurut frekuensinya pada data latih fold.

| Frekuensi di data latih | Kata k05 | Salah k05 (%) | Kata k11 | Salah k11 (%) |
|---|---|---|---|---|
| tidak ada di data latih (OOV) | 1790 | 87.0 | 2468 | 90.5 |
| 1-5 kali | 1902 | 83.9 | 2108 | 82.8 |
| 6-50 kali | 4019 | 81.8 | 3734 | 81.4 |
| > 50 kali | 3643 | 76.3 | 4341 | 79.2 |

## 5. Pengaruh penutur

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| S01 (k11, M, native) | 112 | 1261 | 80.33 | 30.62 |
| S02 (k11, M, native) | 214 | 1553 | 92.79 | 44.7 |
| S03 (k11, M, non-native) | 368 | 1346 | 98.44 | 45.39 |
| S04 (k11, M, native) | 301 | 1204 | 93.77 | 43.19 |
| S05 (k11, M, heritage) | 106 | 1180 | 84.66 | 34.04 |
| S06 (k11, F, native) | 69 | 1069 | 75.4 | 34.79 |
| S07 (k11, F, native) | 527 | 1200 | 125.58 | 82.2 |
| S08 (k11, F, native) | 77 | 1388 | 82.42 | 43.36 |
| S09 (k11, F, non-native) | 67 | 702 | 83.9 | 42.9 |
| S10 (k11, F, native) | 327 | 1748 | 92.39 | 51.2 |
| S11 (k05, M, non-native) | 99 | 1313 | 81.19 | 25.17 |
| S12 (k05, M, non-native) | 67 | 855 | 69.82 | 18.58 |
| S13 (k05, F, native) | 121 | 1212 | 93.89 | 42.17 |
| S14 (k05, M, native) | 88 | 1001 | 89.61 | 34.29 |
| S15 (k05, M, native) | 99 | 1334 | 82.38 | 33.45 |
| S16 (k05, M, native) | 117 | 1628 | 90.54 | 46.13 |
| S17 (k05, F, native) | 83 | 1114 | 96.32 | 39.49 |
| S18 (k05, F, native) | 67 | 636 | 91.51 | 33.1 |
| S19 (k05, F, native) | 81 | 1103 | 79.87 | 24.68 |
| S20 (k05, F, native) | 100 | 1158 | 91.36 | 42.76 |

## 6. Pengaruh dialek (tingkat penutur)

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: Solo-Jogja (Mataraman) | 668 | 8185 | 89.25 | 38.07 |
| k05: Tidak dirinci | 166 | 2168 | 76.71 | 22.67 |
| k05: Timuran | 88 | 1001 | 89.61 | 34.29 |
| k11: Campuran | 67 | 702 | 83.9 | 42.9 |
| k11: Semarangan | 283 | 2622 | 85.7 | 40.7 |
| k11: Solo-Jogja (Mataraman) | 775 | 3730 | 92.57 | 40.98 |
| k11: Timuran | 1043 | 5597 | 94.32 | 50.11 |

## 7. Pengaruh status penutur

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: native | 756 | 9186 | 89.29 | 37.65 |
| k05: non-native | 166 | 2168 | 76.71 | 22.67 |
| k11: heritage | 106 | 1180 | 84.66 | 34.04 |
| k11: native | 1627 | 9423 | 91.85 | 46.56 |
| k11: non-native | 435 | 2048 | 93.46 | 44.55 |

## 8. Pengaruh noise dan kejadian rekaman

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: kejadian lain | 1 | 11 | 45.45 | 22.03 |
| k05: napas/batuk/tawa | 13 | 196 | 91.84 | 42.74 |
| k05: noise latar/musik/hewan | 28 | 359 | 85.52 | 29.41 |
| k05: tanpa label kejadian | 847 | 10454 | 86.74 | 34.62 |
| k05: tidak jelas/terpotong | 36 | 369 | 93.77 | 42.21 |
| k11: catatan masalah ASR/hening | 22 | 296 | 87.84 | 54.04 |
| k11: disfluensi | 113 | 1431 | 82.74 | 42.11 |
| k11: membaca pertanyaan panduan | 12 | 68 | 72.06 | 41.87 |
| k11: napas/batuk/tawa | 71 | 647 | 87.33 | 40.76 |
| k11: noise latar/musik/hewan | 10 | 146 | 87.67 | 39.93 |
| k11: tanpa label kejadian | 1950 | 10340 | 92.87 | 45.29 |
| k11: tidak jelas/terpotong | 2 | 2 | 150.0 | 55.56 |

## 9. Pengaruh durasi ujaran

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: a. < 1 s | 6 | 10 | 100.0 | 58.97 |
| k05: b. 1-3 s | 102 | 577 | 95.15 | 43.82 |
| k05: c. 3-10 s | 686 | 8248 | 87.5 | 34.68 |
| k05: d. >= 10 s | 128 | 2519 | 82.93 | 32.63 |
| k11: a. < 1 s | 251 | 544 | 107.17 | 59.57 |
| k11: b. 1-3 s | 1429 | 5668 | 100.9 | 53.61 |
| k11: c. 3-10 s | 423 | 4851 | 82.25 | 34.78 |
| k11: d. >= 10 s | 65 | 1588 | 80.35 | 42.27 |

## 10. Pengaruh campur kode (label bahasa k11)

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| Campur (Jawa-Indonesia) | 86 | 1324 | 79.31 | 41.88 |
| Campur (Jawa-Indonesia-Inggris) | 5 | 134 | 86.57 | 46.43 |
| Campur (Jawa-Inggris) | 22 | 229 | 89.08 | 51.94 |
| Indonesia | 176 | 694 | 96.97 | 50.37 |
| Inggris | 9 | 34 | 94.12 | 44.98 |
| Jawa | 1870 | 10236 | 92.74 | 44.79 |

## 11. Kegagalan decoding

| Korpus | Prediksi kosong | Penyisipan > jumlah kata referensi | … di antaranya < 1 s | % seluruh penyisipan dari ujaran ini |
|---|---|---|---|---|
| k05 | 3 | 4 | 0 | 2 |
| k11 | 69 | 59 | 5 | 27 |

## 12. Ujaran dengan WER tertinggi (referensi ≥ 4 kata)

| utt_id | WER (%) | Durasi (s) | Referensi | Prediksi |
|---|---|---|---|---|
| S07_0022 | 650 | 2.22 | jadi ya opo yo | 1 5cm x 2 5 cm x 2cm x 3 5mm x 2mm x 3mm x 4 5 mm x 3cm x 4mm x 5 5 |
| S03_0106 | 250 | 1.36 | karo minat lan bakatku | todoh misi misis misu misus miso misas misa misan misakas |
| S07_0043 | 250 | 3.78 | gak cepet kan lho | 1 5cm x 2 5 cm x 2 5 cm |
| S03_0203 | 200 | 1.4 | soalnya pas dino pertama kuwi | saal e paas tiy no par tada mal kui da |
| S05_0073 | 200 | 7.47 | neng wono tugas besar diwe sering garap bareng begadang neng kos atau neng kafe garap nganti esok | tun itu tersebut di sini di beri beri di peri beri di perihat di belakang di atas di kata di kerja di kembali di temen di tepah di sehap di otak di to di |
| S10_0252 | 200 | 1.1 | iki jenengnya sepele banget | i kye chan ni sa bae le pang |
| S11_0001 | 200 | 6.076 | halo jenengku nanging biasane aku diparani | halu jenong kus tefah medisantok nangin biasa ney aku di parang ni tefahan |
| S17_0067 | 200 | 3.26 | sabanjure kegiatan sinau diwiwiti | sa panjure kekia tar si nao diwi witi |
| S20_0002 | 188 | 2.98 | aku asale saka jogja umurku telu likur taun | 1 tb kumar 1 tp kumara 1 tn kumari 1 tt kumala 1 tk kumal |
| S04_0301 | 183 | 3.41 | pokoknya bisa ilak ya pokoknya rasanya | i so i o akeh a a poko i arasa i |
| S13_0099 | 179 | 8.35 | trus ndelok eee sunset ning pinggir pantai wah tenan kuwi apik tenan sih kuwi | terus dia ngui dia tahan dia dung dia gila dia minggit dia kaya dia jahat dia atas dia aja dia anjata dia asa dia dia |
| S02_0031 | 175 | 1.0 | sinaunya ya cepet soalnya | si na one no jutsu put suali |
| S03_0113 | 175 | 2.02 | nek iso ngawis sesuatu | no it's on go with the swat |
| S04_0177 | 175 | 2.05 | ono kegiatan kegiatan liane | pun kaya da nga kaya dana ni |
| S13_0003 | 175 | 4.35 | sesuk november umurku selikur | se eso nofember umorku se di kor |

