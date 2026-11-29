# Analisis Kesalahan ASR (tiny-ft-lr1e-5)

Dibuat otomatis oleh `src/analyze_errors.py` dari prediksi test. Referensi k11 masih draf ASR, jadi kedua korpus dipisahkan.

## 1. Komposisi kesalahan

| Korpus | WER | CER | Substitusi | Penghapusan | Penyisipan |
|---|---|---|---|---|---|
| k05 | 74.42 | 29.44 | 1321 (84%) | 91 (6%) | 162 (10%) |
| k11 | 93.28 | 52.1 | 1645 (69%) | 219 (9%) | 511 (22%) |

## 2. Kata yang paling sering salah dikenali

### k05: substitusi tersering

| Referensi | Prediksi | Frekuensi |
|---|---|---|
| `bocah` | `poca` | 6 |
| `wektu` | `waktu` | 4 |
| `wis` | `wes` | 4 |
| `iki` | `ki` | 3 |
| `nek` | `nah` | 3 |
| `ora` | `orang` | 3 |
| `siji` | `sih` | 3 |
| `ana` | `ono` | 3 |
| `guru` | `kuru` | 3 |
| `bocah` | `kujak` | 3 |
| `saya` | `soya` | 3 |
| `bocah` | `pujah` | 3 |
| `bocah` | `puja` | 3 |
| `ning` | `neng` | 2 |
| `suroboyo` | `yo` | 2 |

### k05: penghapusan dan penyisipan tersering

| Dihapus | n | Disisipkan | n |
|---|---|---|---|
| `yo` | 5 | `lan` | 3 |
| `nek` | 4 | `ya` | 3 |
| `opo` | 3 | `sak` | 3 |
| `lan` | 2 | `no` | 2 |
| `eee` | 2 | `jadak` | 2 |
| `ono` | 2 | `ngrampung` | 2 |
| `bengi` | 2 | `saya` | 2 |
| `isih` | 2 | `ke` | 2 |
| `sing` | 2 | `nale` | 2 |
| `tapi` | 2 | `kuwi` | 2 |
| `kira` | 2 | `ku` | 2 |
| `ora` | 2 | `roh` | 2 |
| `ibu` | 2 | `amargo` | 2 |
| `dadi` | 2 | `kanal` | 1 |
| `saben` | 2 | `jeneng` | 1 |

### k05: kata (muncul ≥ 10 kali) dengan tingkat salah tertinggi

| Kata | Salah | Muncul | Tingkat salah (%) |
|---|---|---|---|
| `bocah` | 50 | 50 | 100 |
| `dina` | 13 | 13 | 100 |
| `guru` | 13 | 13 | 100 |
| `sakwise` | 13 | 13 | 100 |
| `paud` | 12 | 12 | 100 |
| `nalika` | 11 | 12 | 92 |
| `saben` | 10 | 11 | 91 |
| `amarga` | 9 | 11 | 82 |
| `uga` | 9 | 11 | 82 |
| `suwe` | 8 | 10 | 80 |
| `luwih` | 15 | 19 | 79 |
| `kegiatan` | 9 | 12 | 75 |
| `kadang` | 12 | 17 | 71 |
| `menyang` | 9 | 13 | 69 |
| `ing` | 13 | 19 | 68 |

### k11: substitusi tersering

| Referensi | Prediksi | Frekuensi |
|---|---|---|
| `iku` | `aku` | 9 |
| `yo` | `ya` | 6 |
| `nang` | `neng` | 5 |
| `iku` | `ku` | 4 |
| `dan` | `lan` | 3 |
| `opo'o` | `opo` | 3 |
| `luwi` | `luwih` | 3 |
| `ku` | `aku` | 3 |
| `magang` | `makan` | 3 |
| `sing` | `seng` | 3 |
| `surabaya` | `yo` | 3 |
| `ya` | `yo` | 3 |
| `yo` | `nah` | 3 |
| `soalnya` | `soale` | 2 |
| `juga` | `ya` | 2 |

### k11: penghapusan dan penyisipan tersering

| Dihapus | n | Disisipkan | n |
|---|---|---|---|
| `aku` | 13 | `aku` | 39 |
| `gano` | 8 | `nah` | 20 |
| `tak` | 4 | `neng` | 19 |
| `opo` | 4 | `ya` | 12 |
| `sih` | 4 | `yo` | 11 |
| `seng` | 4 | `nek` | 10 |
| `dan` | 3 | `no` | 10 |
| `main` | 3 | `sih` | 8 |
| `yang` | 3 | `kaya` | 6 |
| `terus` | 3 | `gak` | 6 |
| `iku` | 3 | `seneng` | 6 |
| `cuma` | 3 | `lah` | 5 |
| `si` | 3 | `sing` | 5 |
| `ya` | 3 | `go` | 5 |
| `ono` | 3 | `nang` | 4 |

### k11: kata (muncul ≥ 10 kali) dengan tingkat salah tertinggi

| Kata | Salah | Muncul | Tingkat salah (%) |
|---|---|---|---|
| `ono` | 16 | 16 | 100 |
| `gano` | 14 | 14 | 100 |
| `ake` | 11 | 11 | 100 |
| `apa` | 11 | 11 | 100 |
| `cuma` | 11 | 11 | 100 |
| `menurutku` | 16 | 17 | 94 |
| `opo` | 12 | 13 | 92 |
| `yang` | 12 | 14 | 86 |
| `lah` | 11 | 13 | 85 |
| `iku` | 48 | 59 | 81 |
| `waktu` | 8 | 10 | 80 |
| `nang` | 31 | 39 | 79 |
| `kaya` | 20 | 26 | 77 |
| `gak` | 19 | 25 | 76 |
| `dan` | 22 | 30 | 73 |

## 3. Perbedaan bahasa lisan dan bentuk tulis

Substitusi yang hanya berbeda ejaan (lafal sama atau hampir sama).

| Korpus | Aturan | Jumlah | % dari substitusi | Contoh (referensi→prediksi) |
|---|---|---|---|---|
| k05 | e/i | 22 | 1.7 | wis→wes (4), ning→neng (2), seh→sih (2), sing→seng (2) |
| k05 | a/o | 21 | 1.6 | ana→ono (3), saya→soya (3), yo→ya (2), uga→ugo (2) |
| k05 | o/u | 9 | 0.7 | esuk→esok (2), indo→indu (1), boso→bosu (1), catur→cator (1) |
| k05 | huruf ganda | 2 | 0.2 | manggon→mangon (1), angel→anggel (1) |
| k05 | dh/d | 2 | 0.2 | dewe→dhewe (2) |
| k05 | **total varian** | 56 | 4.2 |  |
| k11 | a/o | 14 | 0.9 | yo→ya (6), ya→yo (3), koyo→kaya (2), nang→nong (1) |
| k11 | e/i | 7 | 0.4 | sing→seng (3), ketinggalan→ketenggalan (1), duwi→duwe (1), lebaran→libaran (1) |
| k11 | o/u | 5 | 0.3 | kanggu→kanggo (2), jobo→jubu (1), ditakok→ditakuk (1), karu→karo (1) |
| k11 | huruf ganda | 2 | 0.1 | biasanya→biasannya (1), yooo→yo (1) |
| k11 | **total varian** | 28 | 1.7 |  |

## 4. Kata jarang

Tingkat salah kata referensi (substitusi + penghapusan) menurut frekuensinya pada data latih fold.

| Frekuensi di data latih | Kata k05 | Salah k05 (%) | Kata k11 | Salah k11 (%) |
|---|---|---|---|---|
| tidak ada di data latih (OOV) | 295 | 92.5 | 559 | 95.3 |
| 1-5 kali | 351 | 83.5 | 382 | 85.1 |
| 6-50 kali | 786 | 73.3 | 696 | 74.7 |
| > 50 kali | 683 | 39.5 | 909 | 53.5 |

## 5. Pengaruh penutur

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| S03 (k11, M, non-native) | 368 | 1346 | 75.63 | 33.0 |
| S07 (k11, F, native) | 527 | 1200 | 113.08 | 77.79 |
| S14 (k05, M, native) | 88 | 1001 | 66.23 | 26.24 |
| S17 (k05, F, native) | 83 | 1114 | 81.78 | 32.16 |

## 6. Pengaruh dialek (tingkat penutur)

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: Solo-Jogja (Mataraman) | 83 | 1114 | 81.78 | 32.16 |
| k05: Timuran | 88 | 1001 | 66.23 | 26.24 |
| k11: Solo-Jogja (Mataraman) | 368 | 1346 | 75.63 | 33.0 |
| k11: Timuran | 527 | 1200 | 113.08 | 77.79 |

## 7. Pengaruh status penutur

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: native | 171 | 2115 | 74.42 | 29.44 |
| k11: native | 527 | 1200 | 113.08 | 77.79 |
| k11: non-native | 368 | 1346 | 75.63 | 33.0 |

## 8. Pengaruh noise dan kejadian rekaman

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: napas/batuk/tawa | 1 | 8 | 12.5 | 2.44 |
| k05: noise latar/musik/hewan | 1 | 12 | 83.33 | 25.97 |
| k05: tanpa label kejadian | 169 | 2095 | 74.61 | 29.55 |
| k11: catatan masalah ASR/hening | 2 | 6 | 133.33 | 72.73 |
| k11: disfluensi | 7 | 18 | 105.56 | 97.01 |
| k11: napas/batuk/tawa | 29 | 77 | 94.81 | 56.99 |
| k11: noise latar/musik/hewan | 2 | 7 | 100.0 | 28.57 |
| k11: tanpa label kejadian | 855 | 2438 | 93.03 | 51.77 |

## 9. Pengaruh durasi ujaran

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| k05: b. 1-3 s | 12 | 65 | 84.62 | 32.4 |
| k05: c. 3-10 s | 136 | 1585 | 75.52 | 30.06 |
| k05: d. >= 10 s | 23 | 465 | 69.25 | 26.99 |
| k11: a. < 1 s | 193 | 410 | 82.2 | 39.4 |
| k11: b. 1-3 s | 665 | 1778 | 101.07 | 60.44 |
| k11: c. 3-10 s | 37 | 358 | 67.32 | 28.06 |

## 10. Pengaruh campur kode (label bahasa k11)

| Nilai | Ujaran | Kata | WER (%) | CER (%) |
|---|---|---|---|---|
| Campur (Jawa-Indonesia) | 14 | 85 | 67.06 | 37.96 |
| Campur (Jawa-Indonesia-Inggris) | 1 | 8 | 100.0 | 76.67 |
| Campur (Jawa-Inggris) | 2 | 8 | 75.0 | 55.81 |
| Indonesia | 77 | 157 | 117.2 | 71.53 |
| Inggris | 5 | 9 | 144.44 | 98.15 |
| Jawa | 796 | 2279 | 92.45 | 50.99 |

## 11. Kegagalan decoding

| Korpus | Prediksi kosong | Penyisipan > jumlah kata referensi | … di antaranya < 1 s | % seluruh penyisipan dari ujaran ini |
|---|---|---|---|---|
| k05 | 0 | 0 | 0 | 0 |
| k11 | 0 | 74 | 4 | 36 |

## 12. Ujaran dengan WER tertinggi (referensi ≥ 4 kata)

| utt_id | WER (%) | Durasi (s) | Referensi | Prediksi |
|---|---|---|---|---|
| S07_0172 | 175 | 2.0 | aku nang surabaya yo | mas kuliah iku aku neng suro pilih ya |
| S07_0043 | 150 | 3.78 | gak cepet kan lho | jah apa ya gak jepet ngono |
| S07_0120 | 150 | 2.0 | wih macet kabeh macet | uh mbak tapi ya mbak ya |
| S07_0177 | 150 | 2.0 | dan disitu iku kamarku kuwede banget | dan it di situ ku wamar ku ku werti pas |
| S17_0067 | 150 | 3.26 | sabanjure kegiatan sinau diwiwiti | sak banjur e kekekeh tangginau dhewewe |
| S17_0001 | 143 | 6.42 | kenalke jenengku umurku patang puluh loro tahun | kenake jenangku si dina alane wa umurku batang blolarota wong |
| S03_0038 | 133 | 1.84 | tapi wis luwi fokus nang akademik | tapi we still have to focus on kadang miku |
| S17_0021 | 131 | 8.8 | sanajan kadang ana bocah sing nangis utawa angel diatur aku tetep sabar lan ngadepi kanthi kebaha | sana jadak dan ngono kuwi jadah sik nang es utu anggad ya turga kuut utu sapar nggadapi kan dikebak dan senak |
| S17_0050 | 129 | 4.16 | kita podo crita crito lan guyu bebarengan | tapi tau apa turi turi tau lan kuwi jubapan nangnya |
| S03_0117 | 125 | 1.24 | aku iso ngabungke senengku | aku iseng gak pukes seneng ku |
| S03_0150 | 125 | 1.22 | dan ngatur acara acara | ngeng turajar aja raksa raksas |
| S03_0164 | 125 | 1.74 | kerja nang dunia nyata | nek kerja nenggut tunian ya tak |
| S03_0227 | 125 | 1.14 | toko macem macem daerah | tuk komo cemajim dhe era |
| S03_0295 | 125 | 1.2 | dan rasanya luwih enak | teng terus ini lu em |
| S03_0341 | 125 | 1.3 | jajanan khas daerah ku | nanti cijanya nesta air aku |

## 13. Perubahan dibanding `tiny-pretrained`

| Korpus | Ujaran | WER pembanding | WER tiny-ft-lr1e-5 | Membaik | Memburuk | Tetap |
|---|---|---|---|---|---|---|
| k05 | 171 | 102.88 | 74.42 | 146 | 11 | 14 |
| k11 | 895 | 112.84 | 93.28 | 375 | 187 | 333 |

### k05: kata paling membaik

| Kata | Salah (pembanding) | Salah (tiny-ft-lr1e-5) | Muncul |
|---|---|---|---|
| `aku` | 89 | 12 | 102 |
| `lan` | 61 | 17 | 67 |
| `sing` | 52 | 32 | 59 |
| `kanggo` | 25 | 6 | 25 |
| `ora` | 25 | 8 | 26 |
| `yo` | 29 | 15 | 33 |
| `seneng` | 17 | 6 | 17 |
| `karo` | 11 | 2 | 14 |
| `keluarga` | 15 | 6 | 15 |
| `dadi` | 18 | 10 | 18 |
| `iki` | 13 | 5 | 13 |
| `nek` | 23 | 15 | 24 |
| `tugas` | 11 | 3 | 11 |
| `bisa` | 15 | 8 | 15 |
| `terus` | 8 | 1 | 8 |

### k05: kata paling memburuk

| Kata | Salah (pembanding) | Salah (tiny-ft-lr1e-5) | Muncul |
|---|---|---|---|
| `kira` | 2 | 4 | 4 |
| `piranti` | 0 | 1 | 3 |
| `luang` | 0 | 1 | 1 |
| `guru` | 12 | 13 | 13 |
| `donga` | 0 | 1 | 1 |
| `cukup` | 0 | 1 | 1 |
| `contone` | 0 | 1 | 1 |
| `cara` | 2 | 3 | 5 |
| `biasa` | 3 | 4 | 4 |
| `alasane` | 1 | 2 | 2 |

### k11: kata paling membaik

| Kata | Salah (pembanding) | Salah (tiny-ft-lr1e-5) | Muncul |
|---|---|---|---|
| `aku` | 126 | 36 | 129 |
| `sing` | 37 | 11 | 41 |
| `yo` | 55 | 34 | 59 |
| `konco` | 27 | 7 | 27 |
| `nek` | 28 | 11 | 28 |
| `karo` | 20 | 5 | 20 |
| `pas` | 22 | 7 | 23 |
| `tapi` | 24 | 12 | 27 |
| `iku` | 59 | 48 | 59 |
| `seneng` | 21 | 10 | 21 |
| `sih` | 30 | 19 | 30 |
| `ya` | 31 | 20 | 31 |
| `iso` | 20 | 10 | 20 |
| `kuliah` | 20 | 10 | 20 |
| `banget` | 21 | 12 | 24 |

### k11: kata paling memburuk

| Kata | Salah (pembanding) | Salah (tiny-ft-lr1e-5) | Muncul |
|---|---|---|---|
| `termasuk` | 0 | 1 | 1 |
| `sambal` | 2 | 3 | 3 |
| `portofolio` | 0 | 1 | 1 |
| `peluang` | 0 | 1 | 1 |
| `organisasi` | 4 | 5 | 5 |
| `no` | 1 | 2 | 2 |
| `nari` | 1 | 2 | 2 |
| `mata` | 0 | 1 | 1 |
| `lo` | 0 | 1 | 1 |
| `kui` | 6 | 7 | 7 |
| `kuat` | 0 | 1 | 1 |
| `koko` | 0 | 1 | 1 |
| `harus` | 0 | 1 | 1 |
| `dalan` | 0 | 1 | 1 |
| `dalam` | 0 | 1 | 1 |

