# Ringkasan Hasil Eksperimen

Dibuat oleh `src/evaluate.py` pada 2026-11-29. Angka adalah **WER / CER (%)**, makin kecil makin baik.

> Transkripsi korpus kelompok ini (k11) masih **draf ASR yang belum dikoreksi manusia**, sehingga skor k11 tidak dapat dianggap akurasi sebenarnya. Pakai kolom k05 sebagai hasil utama (status review k05 juga tidak terdokumentasi).

## 1. Eksperimen lengkap (5 fold)

| Eksperimen | Beam | k05 | k11 (draf) | Gabungan | WER k05 rata-rata fold ± SD | WER gabungan rata-rata fold ± SD | RTF* |
|---|---|---|---|---|---|---|---|
| tiny-pretrained | 1 | 98.72 / 46.88 | 101.16 / 60.19 | 100.01 / 53.61 | 98.67 ± 2.72 | 100.06 ± 4.14 | 0.014 |
| small-pretrained | 1 | 93.97 / 49.28 | 98.59 / 67.7 | 96.4 / 58.6 | 93.93 ± 7.63 | 96.41 ± 5.86 | 0.165 |
| small-ft | 1 | 41.47 / 13.27 | 53.25 / 24.28 | 47.68 / 18.84 | 41.31 ± 3.48 | 47.74 ± 6.68 | 0.058 |

*RTF = waktu inferensi dibagi durasi audio; bergantung perangkat (lihat summary.json).

## 2. Subset bersih (pembanding)

Tanpa segmen: pertanyaan panduan, hening/halusinasi, berlabel bukan Jawa, referensi ber-tag atau berangka, durasi < 1 s, atau laju teks > 25 karakter/s.

| Eksperimen | Ujaran | k05 | k11 (draf) | Gabungan |
|---|---|---|---|---|
| tiny-pretrained | 2592 | 98.18 / 46.05 | 100.61 / 58.78 | 99.4 / 52.13 |
| small-pretrained | 2592 | 93.8 / 49.11 | 97.36 / 65.84 | 95.58 / 57.1 |
| small-ft | 2592 | 40.72 / 12.65 | 52.02 / 23.25 | 46.37 / 17.71 |

## 3. WER (%) per fold (gabungan)

| Eksperimen | Fold 1 | Fold 2 | Fold 3 | Fold 4 | Fold 5 |
|---|---|---|---|---|---|
| tiny-pretrained | 108.32 | 98.37 | 98.24 | 97.78 | 97.57 |
| small-pretrained | 107.47 | 96.08 | 93.88 | 90.18 | 94.46 |
| small-ft | 60.95 | 45.5 | 45.19 | 44.44 | 42.61 |

## 4. WER (%) per penutur

| Penutur | Ujaran | tiny-pretrained | small-pretrained | small-ft |
|---|---|---|---|---|
| S01 | 112 | 94.69 | 93.18 | 45.92 |
| S02 | 214 | 98.97 | 94.53 | 51.58 |
| S03 | 368 | 108.32 | 108.4 | 51.34 |
| S04 | 301 | 102.91 | 106.64 | 44.02 |
| S05 | 106 | 95.51 | 86.44 | 43.73 |
| S06 | 69 | 96.35 | 96.26 | 50.33 |
| S07 | 527 | 117.92 | 108.33 | 96.58 |
| S08 | 77 | 97.55 | 99.57 | 48.27 |
| S09 | 67 | 97.29 | 85.19 | 52.28 |
| S10 | 327 | 100.74 | 100.57 | 50.69 |
| S11 | 99 | 93.91 | 91.55 | 31.45 |
| S12 | 67 | 87.49 | 70.76 | 23.39 |
| S13 | 121 | 102.56 | 103.88 | 54.95 |
| S14 | 88 | 97.8 | 98.5 | 40.86 |
| S15 | 99 | 96.25 | 89.73 | 33.96 |
| S16 | 117 | 100.86 | 96.99 | 51.17 |
| S17 | 83 | 107.45 | 113.46 | 52.24 |
| S18 | 67 | 103.77 | 97.01 | 44.5 |
| S19 | 81 | 97.1 | 79.87 | 27.83 |
| S20 | 100 | 99.48 | 93.18 | 48.53 |

## 5. WER (%) per kelompok dialek

| Kelompok dialek | Ujaran | tiny-pretrained | small-pretrained | small-ft |
|---|---|---|---|---|
| Campuran | 67 | 97.29 | 85.19 | 52.28 |
| Semarangan | 283 | 97.9 | 95.23 | 51.07 |
| Solo-Jogja (Mataraman) | 1443 | 101.33 | 97.68 | 45.51 |
| Tidak dirinci | 166 | 91.37 | 83.35 | 28.27 |
| Timuran | 1131 | 101.59 | 100.05 | 56.12 |

## 6. WER (%) per status penutur

| Status penutur | Ujaran | tiny-pretrained | small-pretrained | small-ft |
|---|---|---|---|---|
| heritage | 106 | 95.51 | 86.44 | 43.73 |
| native | 2383 | 100.8 | 98.11 | 49.75 |
| non-native | 601 | 97.77 | 91.65 | 39.63 |

## 7. WER (%) per gender

| Gender | Ujaran | tiny-pretrained | small-pretrained | small-ft |
|---|---|---|---|---|
| F | 1519 | 102.08 | 98.56 | 53.13 |
| M | 1571 | 98.15 | 94.48 | 42.8 |

## 8. WER (%) per durasi ujaran

| Durasi ujaran | Ujaran | tiny-pretrained | small-pretrained | small-ft |
|---|---|---|---|---|
| a. < 1 s | 257 | 109.57 | 123.83 | 64.26 |
| b. 1-3 s | 1531 | 106.16 | 103.65 | 58.3 |
| c. 3-10 s | 1109 | 97.79 | 93.13 | 42.79 |
| d. >= 10 s | 193 | 96.42 | 92.14 | 44.87 |

## 9. Perbandingan pada fold 1 (termasuk pencarian learning rate)

Learning rate dipilih dari WER **validation**; kolom test hanya dilaporkan.

| Eksperimen | LR | WER val sebelum | WER val terbaik | Test k05 | Test gabungan |
|---|---|---|---|---|---|
| small-ft | 1e-05 | 94.86 | 49.46 | 46.86 / 14.57 | 60.95 / 27.25 |
| small-ft-lr1e-5 | 1e-05 | 94.86 | 49.46 | 46.86 / 14.57 | 60.95 / 27.25 |
| small-ft-lr3e-5 | 3e-05 | 94.86 | 50.17 | 40.14 / 12.21 | 56.64 / 25.98 |
| small-ft-lr5e-6 | 5e-06 | 94.86 | 51.0 | 48.94 / 15.0 | 61.19 / 27.26 |
| small-pretrained | - | - | - | 106.38 / 65.91 | 107.47 / 75.98 |
| tiny-pretrained | - | - | - | 102.88 / 49.17 | 108.32 / 62.6 |

## 10. Catatan pelatihan

| Eksperimen | Fold | Encoder | Parameter dilatih | LR | Epoch | Data latih | WER val sebelum → terbaik | Menit | Perangkat |
|---|---|---|---|---|---|---|---|---|---|
| small-ft | 1 | dilatih | 241.7M | 1e-05 | 5.0 | 1795 | 94.86 → 49.46 | 30 | Tesla T4 |
| small-ft | 2 | dilatih | 241.7M | 1e-05 | 5.0 | 2153 | 95.29 → 50.71 | 35 | Tesla T4 |
| small-ft | 3 | dilatih | 241.7M | 1e-05 | 5.0 | 2445 | 87.18 → 37.31 | 36 | Tesla T4 |
| small-ft | 4 | dilatih | 241.7M | 1e-05 | 5.0 | 2308 | 99.92 → 44.83 | 40 | Tesla T4 |
| small-ft | 5 | dilatih | 241.7M | 1e-05 | 5.0 | 2093 | 110.01 → 49.15 | 40 | Tesla T4 |
| small-ft-lr1e-5 | 1 | dilatih | 241.7M | 1e-05 | 5.0 | 1795 | 94.86 → 49.46 | 30 | Tesla T4 |
| small-ft-lr3e-5 | 1 | dilatih | 241.7M | 3e-05 | 5.0 | 1795 | 94.86 → 50.17 | 30 | Tesla T4 |
| small-ft-lr5e-6 | 1 | dilatih | 241.7M | 5e-06 | 5.0 | 1795 | 94.86 → 51.0 | 30 | Tesla T4 |

## 11. Contoh prediksi lintas model

**S11_0002** (kelompok 5)

| Sumber | Teks | WER (%) | CER (%) |
|---|---|---|---|
| Referensi | aku lair ing bandung tanggal rong puluh papat juni |  |  |
| tiny-pretrained | apollahiring bandung tanggal rumpul papat tuni | 66.67 | 24.0 |
| small-pretrained | (kosong) | 100.0 | 100.0 |
| small-ft | aku lahir ing bandung tanggal rong puluh papat juni | 11.11 | 2.0 |

**S13_0004** (kelompok 5)

| Sumber | Teks | WER (%) | CER (%) |
|---|---|---|---|
| Referensi | eee aku ket cilik uripe ning klaten |  |  |
| tiny-pretrained | ketilet uribineng latan | 100.0 | 51.43 |
| small-pretrained | (kosong) | 100.0 | 100.0 |
| small-ft | eee aku ket dile uripe ning klaten | 14.29 | 8.57 |

**S18_0003** (kelompok 5)

| Sumber | Teks | WER (%) | CER (%) |
|---|---|---|---|
| Referensi | omahku ono ing rt rol candran sidoarum godean sleman jogjakarta |  |  |
| tiny-pretrained | oma fuhono egnertero tandran si tuarum lutian sleman chupya kartan | 100.0 | 38.1 |
| small-pretrained | dteag kcf z o b t d | 100.0 | 87.3 |
| small-ft | omaku ono ing erti roh tantaran cidwarom ngudian cileman jogjakarta | 70.0 | 23.81 |

**S03_0002** (kelompok ini (draf ASR))

| Sumber | Teks | WER (%) | CER (%) |
|---|---|---|---|
| Referensi | aku asline teko bengkulu sumatera tapi pas sma aku merantau nang solo jawa tengah |  |  |
| tiny-pretrained | khoa sli nette koku ngu muu su matra tapi pas esempa agum rantau nang solo ce watenga | 92.86 | 33.33 |
| small-pretrained | (kosong) | 100.0 | 100.0 |
| small-ft | aku asline tego bungkulu sumatra tapi pas sma aku merantau nang solo jawab tengah | 28.57 | 4.94 |

**S07_0010** (kelompok ini (draf ASR))

| Sumber | Teks | WER (%) | CER (%) |
|---|---|---|---|
| Referensi | cedek lah ambik bantah bantah selatan |  |  |
| tiny-pretrained | (kosong) | 100.0 | 100.0 |
| small-pretrained | ne toeakgdb um tu p wu vir dc ee o oe | 183.33 | 83.78 |
| small-ft | jedek lah ame pantai pantai selatan | 66.67 | 21.62 |

**S10_0001** (kelompok ini (draf ASR))

| Sumber | Teks | WER (%) | CER (%) |
|---|---|---|---|
| Referensi | halo jenengku indahana aulia indah zulfa |  |  |
| tiny-pretrained | hala ndaqui demnaulay indaqufa | 100.0 | 50.0 |
| small-pretrained | (kosong) | 100.0 | 100.0 |
| small-ft | alam halo cenengkuwi dana awlia indah syulfa | 83.33 | 32.5 |

## 12. Eksperimen belum lengkap

| Eksperimen | Fold lengkap | Fold sebagian | WER / CER (yang sudah ada) |
|---|---|---|---|
| small-ft-lr1e-5 | [1] | - | 60.95 / 27.25 |
| small-ft-lr3e-5 | [1] | - | 56.64 / 25.98 |
| small-ft-lr5e-6 | [1] | - | 61.19 / 27.26 |

