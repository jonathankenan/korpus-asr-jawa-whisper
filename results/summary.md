# Ringkasan Hasil Eksperimen

Dibuat oleh `src/evaluate.py` pada 2026-11-29. Angka adalah **WER / CER (%)**, makin kecil makin baik.

> Transkripsi korpus kelompok ini (k11) masih **draf ASR yang belum dikoreksi manusia**, sehingga skor k11 tidak dapat dianggap akurasi sebenarnya. Pakai kolom k05 sebagai hasil utama (status review k05 juga tidak terdokumentasi).

## 1. Eksperimen lengkap (5 fold)

| Eksperimen | Beam | k05 | k11 (draf) | Gabungan | WER k05 rata-rata fold ± SD | WER gabungan rata-rata fold ± SD | RTF* |
|---|---|---|---|---|---|---|---|
| tiny-pretrained-beam5 | 5 | 97.58 / 42.51 | 109.43 / 60.02 | 103.82 / 51.37 | 97.4 ± 4.52 | 103.91 ± 9.74 | 0.041 |
| tiny-pretrained-nopeak | 1 | 98.75 / 47.47 | 101.58 / 60.92 | 100.24 / 54.27 | 98.65 ± 2.47 | 100.25 ± 4.08 | 0.014 |
| tiny-pretrained | 1 | 98.72 / 46.88 | 101.16 / 60.19 | 100.01 / 53.61 | 98.67 ± 2.72 | 100.06 ± 4.14 | 0.014 |
| small-pretrained | 1 | 93.97 / 49.28 | 98.59 / 67.7 | 96.4 / 58.6 | 93.93 ± 7.63 | 96.41 ± 5.86 | 0.165 |
| base-pretrained | 1 | 86.89 / 34.67 | 91.44 / 44.95 | 89.29 / 39.88 | 86.84 ± 3.57 | 89.31 ± 6.99 | 0.023 |
| tiny-ft | 1 | 58.64 / 23.17 | 71.5 / 34.92 | 65.42 / 29.11 | 58.18 ± 4.19 | 65.51 ± 4.94 | 0.012 |
| small-ft | 1 | 41.47 / 13.27 | 53.25 / 24.28 | 47.68 / 18.84 | 41.31 ± 3.48 | 47.74 ± 6.68 | 0.058 |

*RTF = waktu inferensi dibagi durasi audio; bergantung perangkat (lihat summary.json).

## 2. Subset bersih (pembanding)

Tanpa segmen: pertanyaan panduan, hening/halusinasi, berlabel bukan Jawa, referensi ber-tag atau berangka, durasi < 1 s, atau laju teks > 25 karakter/s.

| Eksperimen | Ujaran | k05 | k11 (draf) | Gabungan |
|---|---|---|---|---|
| tiny-pretrained-beam5 | 2592 | 96.92 / 41.77 | 107.56 / 58.02 | 102.24 / 49.53 |
| tiny-pretrained-nopeak | 2592 | 98.35 / 46.7 | 101.03 / 59.56 | 99.69 / 52.84 |
| tiny-pretrained | 2592 | 98.18 / 46.05 | 100.61 / 58.78 | 99.4 / 52.13 |
| small-pretrained | 2592 | 93.8 / 49.11 | 97.36 / 65.84 | 95.58 / 57.1 |
| base-pretrained | 2592 | 86.51 / 34.14 | 90.36 / 43.45 | 88.44 / 38.59 |
| tiny-ft | 2592 | 57.93 / 22.6 | 70.07 / 33.68 | 64.0 / 27.89 |
| small-ft | 2592 | 40.72 / 12.65 | 52.02 / 23.25 | 46.37 / 17.71 |

## 3. WER (%) per fold (gabungan)

| Eksperimen | Fold 1 | Fold 2 | Fold 3 | Fold 4 | Fold 5 |
|---|---|---|---|---|---|
| tiny-pretrained-beam5 | 123.32 | 100.66 | 98.5 | 98.89 | 98.18 |
| tiny-pretrained-nopeak | 108.2 | 99.63 | 98.95 | 97.29 | 97.2 |
| tiny-pretrained | 108.32 | 98.37 | 98.24 | 97.78 | 97.57 |
| small-pretrained | 107.47 | 96.08 | 93.88 | 90.18 | 94.46 |
| base-pretrained | 103.03 | 88.36 | 85.54 | 84.3 | 85.3 |
| tiny-ft | 75.28 | 62.44 | 63.07 | 64.36 | 62.39 |
| small-ft | 60.95 | 45.5 | 45.19 | 44.44 | 42.61 |

## 4. WER (%) per penutur

| Penutur | Ujaran | tiny-pretrained-beam5 | tiny-pretrained-nopeak | tiny-pretrained | small-pretrained | base-pretrained | tiny-ft | small-ft |
|---|---|---|---|---|---|---|---|---|
| S01 | 112 | 95.08 | 93.97 | 94.69 | 93.18 | 80.33 | 60.59 | 45.92 |
| S02 | 214 | 101.93 | 100.32 | 98.97 | 94.53 | 92.79 | 73.79 | 51.58 |
| S03 | 368 | 123.92 | 108.99 | 108.32 | 108.4 | 98.44 | 67.46 | 51.34 |
| S04 | 301 | 109.39 | 102.57 | 102.91 | 106.64 | 93.77 | 64.37 | 44.02 |
| S05 | 106 | 96.61 | 95.59 | 95.51 | 86.44 | 84.66 | 62.2 | 43.73 |
| S06 | 69 | 95.79 | 97.19 | 96.35 | 96.26 | 75.4 | 65.86 | 50.33 |
| S07 | 527 | 157.83 | 119.08 | 117.92 | 108.33 | 125.58 | 109.83 | 96.58 |
| S08 | 77 | 100.5 | 97.05 | 97.55 | 99.57 | 82.42 | 72.91 | 48.27 |
| S09 | 67 | 100.28 | 96.87 | 97.29 | 85.19 | 83.9 | 71.37 | 52.28 |
| S10 | 327 | 109.84 | 102.0 | 100.74 | 100.57 | 92.39 | 67.73 | 50.69 |
| S11 | 99 | 91.62 | 93.15 | 93.91 | 91.55 | 81.19 | 46.53 | 31.45 |
| S12 | 67 | 79.06 | 86.32 | 87.49 | 70.76 | 69.82 | 38.36 | 23.39 |
| S13 | 121 | 101.16 | 107.18 | 102.56 | 103.88 | 93.89 | 72.28 | 54.95 |
| S14 | 88 | 100.0 | 97.9 | 97.8 | 98.5 | 89.61 | 57.44 | 40.86 |
| S15 | 99 | 95.95 | 96.48 | 96.25 | 89.73 | 82.38 | 46.18 | 33.96 |
| S16 | 117 | 105.28 | 100.74 | 100.86 | 96.99 | 90.54 | 72.91 | 51.17 |
| S17 | 83 | 106.37 | 104.76 | 107.45 | 113.46 | 96.32 | 63.55 | 52.24 |
| S18 | 67 | 100.0 | 103.77 | 103.77 | 97.01 | 91.51 | 67.61 | 44.5 |
| S19 | 81 | 92.93 | 96.28 | 97.1 | 79.87 | 79.87 | 51.59 | 27.83 |
| S20 | 100 | 97.84 | 99.83 | 99.48 | 93.18 | 91.36 | 65.46 | 48.53 |

## 5. WER (%) per kelompok dialek

| Kelompok dialek | Ujaran | tiny-pretrained-beam5 | tiny-pretrained-nopeak | tiny-pretrained | small-pretrained | base-pretrained | tiny-ft | small-ft |
|---|---|---|---|---|---|---|---|---|
| Campuran | 67 | 100.28 | 96.87 | 97.29 | 85.19 | 83.9 | 71.37 | 52.28 |
| Semarangan | 283 | 99.43 | 99.05 | 97.9 | 95.23 | 85.7 | 70.56 | 51.07 |
| Solo-Jogja (Mataraman) | 1443 | 103.43 | 101.56 | 101.33 | 97.68 | 90.29 | 63.46 | 45.51 |
| Tidak dirinci | 166 | 86.67 | 90.45 | 91.37 | 83.35 | 76.71 | 43.31 | 28.27 |
| Timuran | 1131 | 112.29 | 101.91 | 101.59 | 100.05 | 93.6 | 73.55 | 56.12 |

## 6. WER (%) per status penutur

| Status penutur | Ujaran | tiny-pretrained-beam5 | tiny-pretrained-nopeak | tiny-pretrained | small-pretrained | base-pretrained | tiny-ft | small-ft |
|---|---|---|---|---|---|---|---|---|
| heritage | 106 | 96.61 | 95.59 | 95.51 | 86.44 | 84.66 | 62.2 | 43.73 |
| native | 2383 | 104.96 | 101.17 | 100.8 | 98.11 | 90.59 | 67.83 | 49.75 |
| non-native | 601 | 100.83 | 97.44 | 97.77 | 91.65 | 84.84 | 55.69 | 39.63 |

## 7. WER (%) per gender

| Gender | Ujaran | tiny-pretrained-beam5 | tiny-pretrained-nopeak | tiny-pretrained | small-pretrained | base-pretrained | tiny-ft | small-ft |
|---|---|---|---|---|---|---|---|---|
| F | 1519 | 107.17 | 102.58 | 102.08 | 98.56 | 91.73 | 71.14 | 53.13 |
| M | 1571 | 100.84 | 98.15 | 98.15 | 94.48 | 87.1 | 60.31 | 42.8 |

## 8. WER (%) per durasi ujaran

| Durasi ujaran | Ujaran | tiny-pretrained-beam5 | tiny-pretrained-nopeak | tiny-pretrained | small-pretrained | base-pretrained | tiny-ft | small-ft |
|---|---|---|---|---|---|---|---|---|
| a. < 1 s | 257 | 137.55 | 111.37 | 109.57 | 123.83 | 107.04 | 76.53 | 64.26 |
| b. 1-3 s | 1531 | 119.06 | 106.52 | 106.16 | 103.65 | 100.37 | 76.22 | 58.3 |
| c. 3-10 s | 1109 | 97.64 | 97.65 | 97.79 | 93.13 | 85.56 | 60.55 | 42.79 |
| d. >= 10 s | 193 | 95.84 | 97.47 | 96.42 | 92.14 | 81.93 | 63.04 | 44.87 |

## 9. Perbandingan pada fold 1 (termasuk pencarian learning rate)

Learning rate dipilih dari WER **validation**; kolom test hanya dilaporkan.

| Eksperimen | LR | WER val sebelum | WER val terbaik | Test k05 | Test gabungan |
|---|---|---|---|---|---|
| base-pretrained | - | - | - | 93.14 / 37.11 | 103.03 / 49.42 |
| small-ft | 1e-05 | 94.86 | 49.46 | 46.86 / 14.57 | 60.95 / 27.25 |
| small-ft-lr1e-5 | 1e-05 | 94.86 | 49.46 | 46.86 / 14.57 | 60.95 / 27.25 |
| small-ft-lr3e-5 | 3e-05 | 94.86 | 50.17 | 40.14 / 12.21 | 56.64 / 25.98 |
| small-ft-lr5e-6 | 5e-06 | 94.86 | 51.0 | 48.94 / 15.0 | 61.19 / 27.26 |
| small-pretrained | - | - | - | 106.38 / 65.91 | 107.47 / 75.98 |
| tiny-ft | 5e-05 | 99.08 | 68.65 | 60.66 / 24.64 | 75.28 / 37.5 |
| tiny-ft-lr1e-5 | 1e-05 | 99.08 | 75.13 | 74.42 / 29.44 | 84.72 / 41.07 |
| tiny-ft-lr5e-5 | 5e-05 | 99.08 | 68.65 | 60.66 / 24.64 | 75.28 / 37.5 |
| tiny-pretrained | - | - | - | 102.88 / 49.17 | 108.32 / 62.6 |
| tiny-pretrained-beam5 | - | - | - | 103.36 / 45.72 | 123.32 / 67.23 |
| tiny-pretrained-nopeak | - | - | - | 101.51 / 50.31 | 108.2 / 63.19 |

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
| tiny-ft | 1 | beku | 29.6M | 5e-05 | 2.0 | 1795 | 99.08 → 68.65 | 2 | cpu |
| tiny-ft | 2 | beku | 29.6M | 5e-05 | 2.0 | 2153 | 100.37 → 74.58 | 2 | cpu |
| tiny-ft | 3 | beku | 29.6M | 5e-05 | 2.0 | 2445 | 95.81 → 54.23 | 2 | cpu |
| tiny-ft | 4 | beku | 29.6M | 5e-05 | 2.0 | 2308 | 101.27 → 63.63 | 2 | cpu |
| tiny-ft | 5 | beku | 29.6M | 5e-05 | 2.0 | 2093 | 107.93 → 67.09 | 2 | cpu |
| tiny-ft-lr1e-5 | 1 | beku | 29.6M | 1e-05 | 2.0 | 1795 | 99.08 → 75.13 | 2 | cpu |
| tiny-ft-lr5e-5 | 1 | beku | 29.6M | 5e-05 | 2.0 | 1795 | 99.08 → 68.65 | 2 | cpu |

## 11. Contoh prediksi lintas model

**S11_0002** (kelompok 5)

| Sumber | Teks | WER (%) | CER (%) |
|---|---|---|---|
| Referensi | aku lair ing bandung tanggal rong puluh papat juni |  |  |
| tiny-pretrained-beam5 | apollahiring bandung tanggal rumpul papat tuni | 66.67 | 24.0 |
| tiny-pretrained-nopeak | apollahiring bandung tanggal rumpul papat tuni | 66.67 | 24.0 |
| tiny-pretrained | apollahiring bandung tanggal rumpul papat tuni | 66.67 | 24.0 |
| small-pretrained | (kosong) | 100.0 | 100.0 |
| base-pretrained | apulahirengbandung tanggal rumpulpapat tuni | 88.89 | 28.0 |
| tiny-ft | aku lahir ing bandung tanggal rong puluh babat june | 33.33 | 8.0 |
| small-ft | aku lahir ing bandung tanggal rong puluh papat juni | 11.11 | 2.0 |

**S13_0004** (kelompok 5)

| Sumber | Teks | WER (%) | CER (%) |
|---|---|---|---|
| Referensi | eee aku ket cilik uripe ning klaten |  |  |
| tiny-pretrained-beam5 | ketilet uri penning laten | 100.0 | 42.86 |
| tiny-pretrained-nopeak | ketilet uribineng latan | 100.0 | 51.43 |
| tiny-pretrained | ketilet uribineng latan | 100.0 | 51.43 |
| small-pretrained | (kosong) | 100.0 | 100.0 |
| base-pretrained | aku kait chile uripenin ke laten | 85.71 | 37.14 |
| tiny-ft | aku kacili uripening latan | 85.71 | 31.43 |
| small-ft | eee aku ket dile uripe ning klaten | 14.29 | 8.57 |

**S18_0003** (kelompok 5)

| Sumber | Teks | WER (%) | CER (%) |
|---|---|---|---|
| Referensi | omahku ono ing rt rol candran sidoarum godean sleman jogjakarta |  |  |
| tiny-pretrained-beam5 | o mahu o no en er terol tan draan si twa rom lutian sleman chuchya karta | 150.0 | 42.86 |
| tiny-pretrained-nopeak | oma fuhono egnertero tandran si tuarum lutian sleman chupya kartan | 100.0 | 38.1 |
| tiny-pretrained | oma fuhono egnertero tandran si tuarum lutian sleman chupya kartan | 100.0 | 38.1 |
| small-pretrained | dteag kcf z o b t d | 100.0 | 87.3 |
| base-pretrained | omaku o no engerterol tandran si tuarom utian seleman chufja karta | 110.0 | 31.75 |
| tiny-ft | omahku ono ing air terlalu tanuran siituarom ngutiyan seleman cuwi jakarta | 80.0 | 38.1 |
| small-ft | omaku ono ing erti roh tantaran cidwarom ngudian cileman jogjakarta | 70.0 | 23.81 |

**S03_0002** (kelompok ini (draf ASR))

| Sumber | Teks | WER (%) | CER (%) |
|---|---|---|---|
| Referensi | aku asline teko bengkulu sumatera tapi pas sma aku merantau nang solo jawa tengah |  |  |
| tiny-pretrained-beam5 | huas linet kekongkonglu somatra tapi pasesempa agum rantong nang solo ce watenga | 78.57 | 34.57 |
| tiny-pretrained-nopeak | khoa sli nette koku ngu ngu su matra tapi pas esem a agum rantau nang solo ce batenga | 100.0 | 34.57 |
| tiny-pretrained | khoa sli nette koku ngu muu su matra tapi pas esempa agum rantau nang solo ce watenga | 92.86 | 33.33 |
| small-pretrained | (kosong) | 100.0 | 100.0 |
| base-pretrained | aku aslinnya teko bungulu sumatra tapi pas sma aku merantau ng solo jawa tengah | 28.57 | 9.88 |
| tiny-ft | kuas li ne teko konggu sumatrat tapi pas sma aku merang tau nang solok jawa tengah | 57.14 | 17.28 |
| small-ft | aku asline tego bungkulu sumatra tapi pas sma aku merantau nang solo jawab tengah | 28.57 | 4.94 |

**S07_0010** (kelompok ini (draf ASR))

| Sumber | Teks | WER (%) | CER (%) |
|---|---|---|---|
| Referensi | cedek lah ambik bantah bantah selatan |  |  |
| tiny-pretrained-beam5 | 3 4 5 6 7 8 9 9 | 133.33 | 86.49 |
| tiny-pretrained-nopeak | (kosong) | 100.0 | 100.0 |
| tiny-pretrained | (kosong) | 100.0 | 100.0 |
| small-pretrained | ne toeakgdb um tu p wu vir dc ee o oe | 183.33 | 83.78 |
| base-pretrained | di da lahamek panta panta selatan | 83.33 | 32.43 |
| tiny-ft | jidik lah mep penting penting selatan | 66.67 | 45.95 |
| small-ft | jedek lah ame pantai pantai selatan | 66.67 | 21.62 |

**S10_0001** (kelompok ini (draf ASR))

| Sumber | Teks | WER (%) | CER (%) |
|---|---|---|---|
| Referensi | halo jenengku indahana aulia indah zulfa |  |  |
| tiny-pretrained-beam5 | halo | 83.33 | 90.0 |
| tiny-pretrained-nopeak | hala ndaqui demnaulayin | 100.0 | 62.5 |
| tiny-pretrained | hala ndaqui demnaulay indaqufa | 100.0 | 50.0 |
| small-pretrained | (kosong) | 100.0 | 100.0 |
| base-pretrained | 1 tb kumat 1 tp kumit 1 5 tp | 150.0 | 80.0 |
| tiny-ft | cengku iki dan awe ing daeru | 100.0 | 62.5 |
| small-ft | alam halo cenengkuwi dana awlia indah syulfa | 83.33 | 32.5 |

## 12. Eksperimen belum lengkap

| Eksperimen | Fold lengkap | Fold sebagian | WER / CER (yang sudah ada) |
|---|---|---|---|
| small-ft-lr1e-5 | [1] | - | 60.95 / 27.25 |
| small-ft-lr3e-5 | [1] | - | 56.64 / 25.98 |
| small-ft-lr5e-6 | [1] | - | 61.19 / 27.26 |
| tiny-ft-lr1e-5 | [1] | - | 84.72 / 41.07 |
| tiny-ft-lr5e-5 | [1] | - | 75.28 / 37.5 |

