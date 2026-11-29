# Analisis Kesalahan ASR (tiny-ft-lr5e-5)

Dibuat otomatis oleh `src/analyze_errors.py` dari prediksi test. Referensi k11 masih draf ASR, jadi kedua korpus dipisahkan.

## 1. Komposisi kesalahan

| Korpus | WER | CER | Substitusi | Penghapusan | Penyisipan |
|---|---|---|---|---|---|
| k05 | 60.66 | 24.64 | 1072 (84%) | 75 (6%) | 136 (11%) |
| k11 | 87.43 | 49.7 | 1498 (67%) | 188 (8%) | 540 (24%) |

## 2. Kata yang paling sering salah dikenali

### k05: substitusi tersering

| Referensi | Prediksi | Frekuensi |
|---|---|---|
| `sing` | `seng` | 6 |
| `wis` | `wes` | 5 |
| `seh` | `sih` | 4 |
| `sing` | `yang` | 4 |
| `dina` | `dino` | 4 |
| `nyiapake` | `nyapake` | 4 |
| `sakwise` | `sawise` | 4 |
| `ning` | `neng` | 3 |
| `nek` | `nah` | 3 |
| `yo` | `ya` | 3 |
| `biasane` | `biasanya` | 3 |
| `ono` | `ana` | 3 |
| `ana` | `ono` | 3 |
| `guru` | `kuru` | 3 |
| `salam` | `salah` | 3 |

### k05: penghapusan dan penyisipan tersering

| Dihapus | n | Disisipkan | n |
|---|---|---|---|
| `ibu` | 4 | `ya` | 3 |
| `guru` | 4 | `aku` | 3 |
| `yo` | 3 | `iso` | 3 |
| `tapi` | 3 | `lan` | 2 |
| `aku` | 2 | `ke` | 2 |
| `dewe` | 2 | `seng` | 2 |
| `langkah` | 2 | `kegiatan` | 2 |
| `cara` | 2 | `neng` | 2 |
| `sing` | 2 | `dosen` | 2 |
| `muga` | 2 | `nek` | 2 |
| `adoh` | 1 | `nyane` | 2 |
| `kegiatan` | 1 | `nah` | 2 |
| `sibuk` | 1 | `kenal` | 1 |
| `boso` | 1 | `yen` | 1 |
| `rasae` | 1 | `rei` | 1 |

### k05: kata (muncul ≥ 10 kali) dengan tingkat salah tertinggi

| Kata | Salah | Muncul | Tingkat salah (%) |
|---|---|---|---|
| `guru` | 13 | 13 | 100 |
| `paud` | 12 | 12 | 100 |
| `dina` | 11 | 13 | 85 |
| `wong` | 7 | 10 | 70 |
| `nalika` | 8 | 12 | 67 |
| `saben` | 7 | 11 | 64 |
| `sakwise` | 8 | 13 | 62 |
| `kadang` | 10 | 17 | 59 |
| `wis` | 11 | 20 | 55 |
| `ono` | 8 | 15 | 53 |
| `luwih` | 10 | 19 | 53 |
| `sing` | 30 | 59 | 51 |
| `nek` | 12 | 24 | 50 |
| `banget` | 5 | 10 | 50 |
| `suwe` | 5 | 10 | 50 |

### k11: substitusi tersering

| Referensi | Prediksi | Frekuensi |
|---|---|---|
| `nang` | `neng` | 7 |
| `sing` | `seng` | 6 |
| `ya` | `yo` | 6 |
| `luwi` | `luwih` | 5 |
| `sinaw` | `sinau` | 5 |
| `dati` | `dadi` | 4 |
| `ake` | `akeh` | 4 |
| `kuliah` | `liya` | 4 |
| `iku` | `aku` | 4 |
| `iku` | `ku` | 4 |
| `yo` | `ya` | 4 |
| `yo` | `nah` | 4 |
| `soalnya` | `soale` | 3 |
| `kui` | `kuwi` | 3 |
| `kanggu` | `kanggo` | 3 |

### k11: penghapusan dan penyisipan tersering

| Dihapus | n | Disisipkan | n |
|---|---|---|---|
| `aku` | 12 | `aku` | 42 |
| `gano` | 9 | `nah` | 22 |
| `temen` | 5 | `yo` | 16 |
| `dan` | 4 | `nek` | 13 |
| `yang` | 4 | `ya` | 12 |
| `sing` | 3 | `neng` | 12 |
| `neng` | 3 | `nang` | 10 |
| `nyoba` | 3 | `ku` | 9 |
| `pas` | 3 | `iku` | 9 |
| `sih` | 3 | `gak` | 8 |
| `gak` | 3 | `kaya` | 7 |
| `seng` | 3 | `seng` | 5 |
| `si` | 3 | `terus` | 5 |
| `ya` | 3 | `seneng` | 5 |
| `ono` | 3 | `so` | 5 |

### k11: kata (muncul ≥ 10 kali) dengan tingkat salah tertinggi

| Kata | Salah | Muncul | Tingkat salah (%) |
|---|---|---|---|
| `gano` | 14 | 14 | 100 |
| `apa` | 11 | 11 | 100 |
| `kaya` | 24 | 26 | 92 |
| `lah` | 12 | 13 | 92 |
| `ake` | 10 | 11 | 91 |
| `cuma` | 10 | 11 | 91 |
| `yang` | 12 | 14 | 86 |
| `nang` | 31 | 39 | 79 |
| `ono` | 12 | 16 | 75 |
| `gak` | 18 | 25 | 72 |
| `waktu` | 7 | 10 | 70 |
| `opo` | 9 | 13 | 69 |
| `dan` | 20 | 30 | 67 |
| `iku` | 37 | 59 | 63 |
| `sih` | 18 | 30 | 60 |

## 3. Perbedaan bahasa lisan dan bentuk tulis

Substitusi yang hanya berbeda ejaan (lafal sama atau hampir sama).

| Korpus | Aturan | Jumlah | % dari substitusi | Contoh (referensi→prediksi) |
|---|---|---|---|---|
| k05 | a/o | 31 | 2.9 | dina→dino (4), yo→ya (3), ono→ana (3), ana→ono (3) |
| k05 | e/i | 27 | 2.5 | sing→seng (6), wis→wes (5), seh→sih (4), ning→neng (3) |
| k05 | dh/d | 5 | 0.5 | dewe→dhewe (2), gedhe→gede (1), dadi→dadhi (1), budi→budhi (1) |
| k05 | o/u | 3 | 0.3 | catur→cator (1), omahku→umahku (1), manuk→manok (1) |
| k05 | huruf ganda | 1 | 0.1 | manggon→mangon (1) |
| k05 | **total varian** | 67 | 6.2 |  |
| k11 | e/i | 15 | 1.0 | sing→seng (6), duwi→duwe (1), minat→menat (1), lebaran→libaran (1) |
| k11 | a/o | 13 | 0.9 | ya→yo (6), yo→ya (4), nang→nong (1), kaya→koyo (1) |
| k11 | o/u | 8 | 0.5 | kanggu→kanggo (3), karu→karo (2), jobo→jubu (1), seso→sesu (1) |
| k11 | huruf ganda | 3 | 0.2 | ngawe→nggawe (1), rendang→renndang (1), yooo→yo (1) |
| k11 | th/t | 1 | 0.1 | mesti→mesthi (1) |
| k11 | **total varian** | 40 | 2.7 |  |

## 4. Kata jarang

Tingkat salah kata referensi (substitusi + penghapusan) menurut frekuensinya pada data latih fold.

| Frekuensi di data latih | Kata k05 | Salah k05 (%) | Kata k11 | Salah k11 (%) |
|---|---|---|---|---|
| tidak ada di data latih (OOV) | 295 | 94.2 | 559 | 95.0 |
| 1-5 kali | 351 | 73.8 | 382 | 81.7 |
| 6-50 kali | 786 | 49.7 | 696 | 61.1 |
| > 50 kali | 683 | 32.1 | 909 | 46.0 |

## 5. Pengaruh penutur

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| S03 (k11, M, non-native) | 368 | 1346 | 67.46 | 29.63 |
| S07 (k11, F, native) | 527 | 1200 | 109.83 | 76.67 |
| S14 (k05, M, native) | 88 | 1001 | 57.44 | 22.71 |
| S17 (k05, F, native) | 83 | 1114 | 63.55 | 26.27 |

## 6. Pengaruh dialek (tingkat penutur)

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: Solo-Jogja (Mataraman) | 83 | 1114 | 63.55 | 26.27 |
| k05: Timuran | 88 | 1001 | 57.44 | 22.71 |
| k11: Solo-Jogja (Mataraman) | 368 | 1346 | 67.46 | 29.63 |
| k11: Timuran | 527 | 1200 | 109.83 | 76.67 |

## 7. Pengaruh status penutur

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: native | 171 | 2115 | 60.66 | 24.64 |
| k11: native | 527 | 1200 | 109.83 | 76.67 |
| k11: non-native | 368 | 1346 | 67.46 | 29.63 |

## 8. Pengaruh noise dan kejadian rekaman

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: napas/batuk/tawa | 1 | 8 | 25.0 | 7.32 |
| k05: noise latar/musik/hewan | 1 | 12 | 50.0 | 19.48 |
| k05: tanpa label kejadian | 169 | 2095 | 60.86 | 24.72 |
| k11: catatan masalah ASR/hening | 2 | 6 | 100.0 | 63.64 |
| k11: disfluensi | 7 | 18 | 105.56 | 82.09 |
| k11: napas/batuk/tawa | 29 | 77 | 89.61 | 52.33 |
| k11: noise latar/musik/hewan | 2 | 7 | 71.43 | 26.53 |
| k11: tanpa label kejadian | 855 | 2438 | 87.24 | 49.51 |

## 9. Pengaruh durasi ujaran

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: b. 1-3 s | 12 | 65 | 67.69 | 26.82 |
| k05: c. 3-10 s | 136 | 1585 | 61.2 | 24.77 |
| k05: d. >= 10 s | 23 | 465 | 57.85 | 23.91 |
| k11: a. < 1 s | 193 | 410 | 74.88 | 35.41 |
| k11: b. 1-3 s | 665 | 1778 | 95.22 | 58.25 |
| k11: c. 3-10 s | 37 | 358 | 63.13 | 26.41 |

## 10. Pengaruh campur kode (label bahasa k11)

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| Campur (Jawa-Indonesia) | 14 | 85 | 64.71 | 35.57 |
| Campur (Jawa-Indonesia-Inggris) | 1 | 8 | 100.0 | 73.33 |
| Campur (Jawa-Inggris) | 2 | 8 | 100.0 | 67.44 |
| Indonesia | 77 | 157 | 114.01 | 70.13 |
| Inggris | 5 | 9 | 144.44 | 100.0 |
| Jawa | 796 | 2279 | 86.13 | 48.45 |

## 11. Kegagalan decoding

| Korpus | Prediksi kosong | Penyisipan > jumlah kata referensi | … di antaranya < 1 s | % seluruh penyisipan dari ujaran ini |
|---|---|---|---|---|
| k05 | 0 | 0 | 0 | 0 |
| k11 | 0 | 70 | 2 | 35 |

## 12. Ujaran dengan WER tertinggi (referensi ≥ 4 kata)

| utt_id | WER (%) | Durasi (s) | Referensi | Prediksi |
|---|---|---|---|---|
| S07_0031 | 500 | 2.02 | arulah yo tiktokan nari | terusnya terus aku neng soalnya aku nang terus aku seneng aku ngebu neng aku senang terus seneng terus aku ngono |
| S17_0067 | 175 | 3.26 | sabanjure kegiatan sinau diwiwiti | sak banjur e kegiatan seng nau dhewe wekti |
| S07_0172 | 150 | 2.0 | aku nang surabaya yo | pas kuliah iku aku neng surup kuliah |
| S03_0039 | 125 | 3.55 | kayok melu olimpia di matematika karo cerdas remat | ku yo melu olimpi adem adem ki ka para cerdek sermad |
| S03_0126 | 125 | 1.04 | yu ilmu sing takentuk | biasanya yang mau sing tak entuk |
| S03_0146 | 125 | 1.34 | ngerjaan nang tugas akademik | ngenek cerang nguduk sapan mi |
| S03_0164 | 125 | 1.74 | kerja nang dunia nyata | nek kerja neng butuh nyiap tak |
| S03_0204 | 125 | 1.18 | aku isi semangat banget | aku isih seneng nek tak nek |
| S07_0008 | 125 | 2.66 | lek jember iki wadem | lanan lah yo lak jumboake wadem |
| S07_0043 | 125 | 3.78 | gak cepet kan lho | jokboy yo gak jepet ngono |
| S07_0068 | 125 | 0.72 | tapi gak apa apa | nah pik lak wong wong |
| S07_0214 | 125 | 1.0 | temen temenku positif kabeh | teman deman ku pas it |
| S07_0461 | 125 | 1.0 | uenak banget tahu kocek | waktu itu yang bareng wak |
| S07_0028 | 120 | 2.24 | hobi iki aku iku senengin | hoh be ki aku ki seneng enak |
| S07_0097 | 120 | 2.28 | muacet jalanan yang apamana ikin | mua tetep telatannya aku meneh kenapa |

## 13. Perubahan dibanding `tiny-pretrained`

| Korpus | Ujaran | WER pembanding | WER tiny-ft-lr5e-5 | Membaik | Memburuk | Tetap |
|---|---|---|---|---|---|---|
| k05 | 171 | 102.88 | 60.66 | 156 | 6 | 9 |
| k11 | 895 | 112.84 | 87.43 | 420 | 194 | 281 |

### k05: kata paling membaik

| Kata | Salah (pembanding) | Salah (tiny-ft-lr5e-5) | Muncul |
|---|---|---|---|
| `aku` | 89 | 9 | 102 |
| `lan` | 61 | 17 | 67 |
| `bocah` | 50 | 21 | 50 |
| `sing` | 52 | 30 | 59 |
| `kanggo` | 25 | 4 | 25 |
| `ora` | 25 | 8 | 26 |
| `dadi` | 18 | 4 | 18 |
| `sinau` | 16 | 2 | 20 |
| `yo` | 29 | 16 | 33 |
| `bisa` | 15 | 3 | 15 |
| `ing` | 19 | 7 | 19 |
| `seneng` | 17 | 5 | 17 |
| `keluarga` | 15 | 4 | 15 |
| `nek` | 23 | 12 | 24 |
| `karo` | 11 | 1 | 14 |

### k05: kata paling memburuk

| Kata | Salah (pembanding) | Salah (tiny-ft-lr5e-5) | Muncul |
|---|---|---|---|
| `kira` | 2 | 4 | 4 |
| `video` | 0 | 1 | 2 |
| `jam` | 5 | 6 | 7 |
| `imam` | 0 | 1 | 1 |
| `guru` | 12 | 13 | 13 |
| `donga` | 0 | 1 | 1 |
| `contone` | 0 | 1 | 1 |
| `biasa` | 3 | 4 | 4 |
| `alasane` | 1 | 2 | 2 |

### k11: kata paling membaik

| Kata | Salah (pembanding) | Salah (tiny-ft-lr5e-5) | Muncul |
|---|---|---|---|
| `aku` | 126 | 33 | 129 |
| `yo` | 55 | 30 | 59 |
| `konco` | 27 | 3 | 27 |
| `iku` | 59 | 37 | 59 |
| `sing` | 37 | 19 | 41 |
| `karo` | 20 | 3 | 20 |
| `nek` | 28 | 11 | 28 |
| `pas` | 22 | 5 | 23 |
| `iso` | 20 | 5 | 20 |
| `kuliah` | 20 | 7 | 20 |
| `lek` | 20 | 7 | 20 |
| `tapi` | 24 | 11 | 27 |
| `ya` | 31 | 18 | 31 |
| `kuwi` | 21 | 9 | 21 |
| `seneng` | 21 | 9 | 21 |

### k11: kata paling memburuk

| Kata | Salah (pembanding) | Salah (tiny-ft-lr5e-5) | Muncul |
|---|---|---|---|
| `termasuk` | 0 | 1 | 1 |
| `solo` | 1 | 2 | 2 |
| `portofolio` | 0 | 1 | 1 |
| `organisasi` | 4 | 5 | 5 |
| `nari` | 1 | 2 | 2 |
| `na` | 1 | 2 | 2 |
| `mata` | 0 | 1 | 1 |
| `lo` | 0 | 1 | 1 |
| `kui` | 6 | 7 | 7 |
| `koko` | 0 | 1 | 1 |
| `kataku` | 0 | 1 | 1 |
| `harus` | 0 | 1 | 1 |
| `dalam` | 0 | 1 | 1 |
| `ben` | 0 | 1 | 2 |
| `alhamdulillah` | 0 | 1 | 1 |

