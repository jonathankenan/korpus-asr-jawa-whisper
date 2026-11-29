# Laporan Tugas Besar 2
# IF4071 - Pemrosesan Ucapan
## Pembangunan Sistem Pengenal Ucapan Bahasa Daerah Indonesia (Bahasa Jawa dengan Whisper)

**Disusun Oleh:**
- Danendra Shafi Athallah (13523136)
- Jonathan Kenan Budianto (13523139)
- Jovandra Otniel Pangalambok Siregar (13523141)
- Muhammad Farrel Wibowo (13523153)
- Lukas Raja Agripa (13523158)

**SEKOLAH TEKNIK ELEKTRO DAN INFORMATIKA**  
**INSTITUT TEKNOLOGI BANDUNG**  
**2026**

---

## DAFTAR ISI

1. [Pendahuluan dan Tujuan](#1-pendahuluan-dan-tujuan)
   - 1.1. Latar Belakang dan Kontinuitas dari Fase 1
   - 1.2. Tujuan Pembangunan Sistem
   - 1.3. Ruang Lingkup dan Ketentuan Kelompok
2. [Deskripsi Korpus Bahasa Daerah](#2-deskripsi-korpus-bahasa-daerah)
   - 2.1. Penggabungan Korpus dan Karakteristik Umum
   - 2.2. Distribusi Penutur, Dialek, dan Status Penutur
   - 2.3. Kualitas Rekaman, Skema Manifest, dan Status Transkripsi
   - 2.4. Strategi Pembagian Data (*Speaker-Independent 5-Fold Split*) dan Keterbatasannya
3. [Teknik Pemodelan ASR yang Dipilih](#3-teknik-pemodelan-asr-yang-dipilih)
   - 3.1. Konsep Dasar *Large-Scale Weak Supervision* pada Whisper
   - 3.2. Alasan Pemilihan Teknik untuk Bahasa Jawa (*Low-Resource*)
   - 3.3. Perbandingan Konseptual dengan Pendekatan Lain
4. [Arsitektur dan Konfigurasi Model](#4-arsitektur-dan-konfigurasi-model)
   - 4.1. Arsitektur Transformer Encoder-Decoder Whisper
   - 4.2. Spesifikasi dan Versi Model Pretrained yang Digunakan
   - 4.3. Konfigurasi *Fine-Tuning* dan Penanganan Keterbatasan Komputasi
5. [Implementasi dan Preprocessing](#5-implementasi-dan-preprocessing)
   - 5.1. Struktur Modular Sistem, Library, dan Referensi Kode Eksternal
   - 5.2. Preprocessing Audio dan Ekstraksi Fitur Akustik
   - 5.3. Normalisasi Teks dan Tokenisasi Bahasa Jawa
   - 5.4. Implementasi Pelatihan, Strategi Decoding Inferensi, dan Aplikasi Demo
6. [Skenario Eksperimen](#6-skenario-eksperimen)
   - 6.1. Rancangan Variasi Eksperimen
   - 6.2. Protokol Pencarian *Learning Rate* dan Evaluasi Pendamping (*Subset Bersih*)
7. [Hasil dan Evaluasi](#7-hasil-dan-evaluasi)
   - 7.1. Metrik Evaluasi (WER, CER, dan RTF)
   - 7.2. Hasil Utama Seluruh Eksperimen (5-Fold *Cross-Validation*)
   - 7.3. Hasil Pencarian *Learning Rate* dan Dinamika Kurva Pelatihan
   - 7.4. Hasil pada Subset Bersih, Per Fold, dan Per Penutur
   - 7.5. Contoh Hasil Pengenalan Ucapan Lintas Model
8. [Analisis Kesalahan](#8-analisis-kesalahan)
   - 8.1. Komposisi Kesalahan dan Kata yang Sering Salah Dikenali
   - 8.2. Perbedaan Bahasa Lisan dan Bentuk Penulisan (Variasi Ortografi Jawa)
   - 8.3. Kesulitan Mengenali Kata Jarang (*Out-of-Vocabulary* / OOV)
   - 8.4. Pengaruh Variasi Dialek dan Ketidakseimbangan Distribusi Dialek
   - 8.5. Pengaruh Penutur, Status Penutur, dan Gender
   - 8.6. Pengaruh *Noise*, Kejadian Rekaman, Durasi Ujaran, Campur Kode, dan Halusinasi Decoding
9. [Kesimpulan dan Keterbatasan](#9-kesimpulan-dan-keterbatasan)
   - 9.1. Kesimpulan
   - 9.2. Keterbatasan Sistem dan Evaluasi
10. [Saran Perbaikan](#10-saran-perbaikan)
11. [Referensi](#11-referensi)
12. [Tautan Repositori, Penyimpanan Model, dan Pembagian Tugas](#12-tautan-repositori-penyimpanan-model-dan-pembagian-tugas)

---

## 1. Pendahuluan dan Tujuan

### 1.1. Latar Belakang dan Kontinuitas dari Fase 1

Pada Tugas Besar Fase 1 IF4071 Pemrosesan Ucapan, kelompok ini (Kelompok 11) telah merancang dan mengumpulkan korpus suara ucapan spontan Bahasa Jawa dari 10 penutur (5 laki-laki dan 5 perempuan) dengan total durasi berkas 108,61 menit dalam format WAV 16 kHz, 16-bit, mono. Dokumentasi Fase 1 mencatat bahwa korpus tersebut memuat keragaman dialek (Jawa Timuran, Jawa Tengahan/Semarangan, Mataraman/Solo-Jogja, dan campuran), fenomena campur kode (*code-switching*) dengan Bahasa Indonesia dan Inggris, serta status anotasi berupa draf transkripsi otomatis yang belum melalui tahap *human review* menyeluruh.

Memasuki Tugas Besar Fase 2, pekerjaan dilanjutkan dari pengumpulan data menuju pembangunan sistem *Automatic Speech Recognition* (ASR) utuh yang mampu memetakan sinyal ucapan Bahasa Jawa menjadi teks transkripsi. Tantangan utama pengembangan ASR Bahasa Jawa terletak pada sifatnya sebagai bahasa bersumber daya terbatas (*low-resource language*) yang memiliki variasi fonologis antardialek (seperti realisasi vokal `/a/` menjadi `[ɔ]` pada posisi terbuka di dialek Timuran dan Tengahan vs penulisan baku `a`), ketidakbakuan ejaan bahasa lisan sehari-hari, serta tingginya frekuensi partikel wacana pada tuturan spontan. Untuk memperkaya variasi akustik dan jumlah penutur dalam pelatihan maupun pengujian lintas penutur, korpus Fase 1 kelompok ini (`corpus_k11`) digabungkan dengan korpus Bahasa Jawa dari Kelompok 5 (`corpus_k05`) yang sama-sama memilih teknik pemodelan berbasis **Whisper**.

### 1.2. Tujuan Pembangunan Sistem

Selaras dengan spesifikasi Tugas Besar Fase 2 IF4071, tujuan pembangunan sistem dan eksperimen pada laporan ini meliputi lima poin utama:
1. Memahami penerapan pendekatan pemodelan *end-to-end* berbasis *Transformer encoder-decoder* (*Whisper*) untuk pengenalan ucapan.
2. Mengimplementasikan pipa pemrosesan data, model ASR, pelatihan (*fine-tuning*), inferensi, serta aplikasi demonstrasi menggunakan gabungan korpus suara Bahasa Jawa.
3. Melakukan serangkaian eksperimen terkontrol yang mencakup variasi ukuran model, *preprocessing* sinyal, strategi *decoding*, pencarian *learning rate*, serta perbandingan model *pretrained* terhadap model hasil *fine-tuning*.
4. Mengevaluasi kinerja sistem secara kuantitatif menggunakan metrik *Word Error Rate* (WER) dan *Character Error Rate* (CER) dengan skema *speaker-independent cross-validation*, sekaligus menyusun analisis kesalahan mendalam berdasarkan karakteristik linguistik dan akustik korpus.
5. Mengidentifikasi tantangan praktis pembangunan ASR untuk bahasa daerah *low-resource*, baik dari sisi keterbatasan anotasi korpus maupun keterbatasan perangkat komputasi.

### 1.3. Ruang Lingkup dan Ketentuan Kelompok

Pengerjaan Fase 2 dilakukan oleh anggota kelompok yang sama dengan Fase 1. Sesuai ketentuan koordinasi kelas bahwa setiap teknik pemodelan harus dipilih oleh minimal dua kelompok pada bahasa daerah yang sama, Kelompok 11 berkoordinasi dengan Kelompok 5 untuk menggunakan teknik pemodelan **Whisper** pada Bahasa Jawa. Seluruh data dari kedua kelompok disatukan dalam satu skema manifest tanpa mengubah berkas audio asli, dievaluasi dengan pemisahan penutur yang ketat (*speaker-independent*), serta dilaporkan baik secara gabungan maupun terpisah per korpus untuk menjaga validitas ilmiah mengingat perbedaan status verifikasi transkripsi antara kedua korpus.

---

## 2. Deskripsi Korpus Bahasa Daerah

### 2.1. Penggabungan Korpus dan Karakteristik Umum

Dataset yang digunakan pada Fase 2 menyatukan dua korpus ucapan spontan Bahasa Jawa yang dikunci pada revisi *commit* tertentu melalui skrip `scripts/fetch_data.sh` agar seluruh eksperimen bersifat *reproducible*:
1. **Korpus Kelompok 11 (`corpus_k11`)**: berasal dari repositori Fase 1 kelompok ini (`https://github.com/rlukassa/Korpus_Bahasa_Jawa`, *commit* `7f1c3ef`), mencakup 10 penutur dengan ID `S01` hingga `S10`. Setiap penutur memiliki 1 berkas WAV utuh (`Sxx_T01_001.wav`) yang memuat jawaban atas 15 pertanyaan panduan dalam empat topik (*Perkenalan*, *Aktivitas sehari-hari*, *Pendidikan*, dan *Makanan*).
2. **Korpus Kelompok 5 (`corpus_k05`)**: berasal dari repositori Kelompok 5 (`https://github.com/angelinaefrina/Korpus_Bahasa_Jawa`, rilis `v1.1-koreksi`, *commit* `20047ca`). Rilis koreksi tersebut telah memperbaiki nama berkas penutur asal S06, stempel waktu S03 dan S08, segmen tumpang tindih, serta transkripsi yang tertukar. Untuk menghindari benturan identitas pada dataset gabungan, penutur `S01`–`S10` milik Kelompok 5 dinomori ulang menjadi `S11`–`S20` sebagaimana dicatat dalam `data/id_mapping.csv`. Setiap penutur memiliki 4 berkas WAV terpisah per topik (termasuk topik *Perjalanan*).

Seluruh 50 berkas audio dari kedua korpus telah memenuhi spesifikasi teknis Fase 1 dan Fase 2, yakni berformat WAV PCM *signed* 16-bit *little-endian* (`pcm_s16le`), frekuensi cuplik (*sampling rate*) 16.000 Hz, dan kanal tunggal (*mono*). Tabel 2.1 merangkum statistik kuantitatif kedua korpus beserta gabungannya yang dihitung secara otomatis oleh `src/build_manifest.py`.

**Tabel 2.1. Ringkasan statistik dataset Bahasa Jawa gabungan**

| Aspek | Kelompok 11 (`k11`) | Kelompok 5 (`k05`) | Gabungan |
|---|---|---|---|
| Jumlah penutur | 10 (5 L, 5 P) | 10 (5 L, 5 P) | 20 (10 L, 10 P) |
| Jumlah berkas audio WAV (16 kHz, 16-bit, mono) | 10 (1 per penutur) | 40 (4 per penutur) | 50 berkas |
| Total durasi berkas audio | 108,6 menit | 115,5 menit | 224,1 menit (3,74 jam) |
| Total segmen anotasi | 2.188 baris | 922 baris | 3.110 baris |
| Segmen *usable* (berteks & waktu valid) | 2.168 segmen | 922 segmen | 3.090 segmen |
| Total durasi segmen bertranskripsi | 95,6 menit | 100,3 menit | 196,0 menit (3,27 jam) |
| Rata-rata durasi per segmen *usable* | ~2,65 detik | ~6,53 detik | ~3,81 detik |
| Status transkripsi | `draft_asr` (belum dikoreksi manusia) | `unverified` (konvensi tag manual) | Dipisahkan saat evaluasi |

Perbedaan struktural yang menonjol antara kedua korpus adalah granularitas segmentasinya: `corpus_k11` memiliki rata-rata panjang segmen jauh lebih pendek (~2,65 detik, dengan 252 segmen berdurasi `< 1` detik), sedangkan `corpus_k05` memotong ujaran dalam satuan kalimat yang lebih panjang (~6,53 detik, hanya 6 segmen `< 1` detik).

### 2.2. Distribusi Penutur, Dialek, dan Status Penutur

Kedua korpus memiliki komposisi gender yang seimbang sempurna (10 laki-laki dan 10 perempuan), namun memiliki distribusi dialek dan status penguasaan bahasa yang beragam. Karena konvensi penulisan label dialek antara `corpus_k11` dan `corpus_k05` berbeda, fungsi `dialect_family()` pada `src/data.py` mengelompokkan dialek tingkat penutur ke dalam lima keluarga dialek untuk keperluan analisis: **Solo-Jogja (Mataraman)**, **Timuran**, **Semarangan**, **Campuran**, dan **Tidak dirinci** (penutur `S11` dan `S12` dari `k05` hanya tercatat berlabel `"Jawa"`). Tabel 2.2 memuat profil lengkap ke-20 penutur sesuai `data/speakers.csv`.

**Tabel 2.2. Daftar penutur pada dataset gabungan (`data/speakers.csv`)**

| ID Baru | Korpus Asal (ID Asal) | Gender | Label Dialek Sumber | Keluarga Dialek | Status Penutur | Segmen *Usable* | Durasi Teks (detik) |
|---|---|---|---|---|---|---|---|
| S01 | k11 (S01) | L | Jawa Timuran (Suroboyoan) | Timuran | *native* | 112 | 592,95 |
| S02 | k11 (S02) | L | Jawa Tengahan (Semarangan) | Semarangan | *native* | 214 | 530,40 |
| S03 | k11 (S03) | L | Jawa Tengahan (Solo) | Solo-Jogja (Mataraman) | *non-native* | 368 | 509,34 |
| S04 | k11 (S04) | L | Jawa Mataraman (Jogja) | Solo-Jogja (Mataraman) | *native* | 301 | 575,83 |
| S05 | k11 (S05) | L | Jawa Tengahan/Mataraman (ngoko) | Solo-Jogja (Mataraman) | *heritage* | 106 | 566,44 |
| S06 | k11 (S06) | P | Jawa Tengahan (Semarangan) | Semarangan | *native* | 69 | 659,25 |
| S07 | k11 (S07) | P | Jawa Timuran (Suroboyoan) | Timuran | *native* | 527 | 649,84 |
| S08 | k11 (S08) | P | Jawa Timuran (Suroboyoan) | Timuran | *native* | 77 | 561,95 |
| S09 | k11 (S09) | P | Jawa campuran (Tengahan + Malangan) | Campuran | *non-native* | 67 | 508,23 |
| S10 | k11 (S10) | P | Jawa Timuran (Trenggalekan/Mataraman wetan) | Timuran | *native* | 327 | 584,09 |
| S11 | k05 (S01) | L | Jawa | Tidak dirinci | *non-native* | 99 | 629,70 |
| S12 | k05 (S02) | L | Jawa | Tidak dirinci | *non-native* | 67 | 462,21 |
| S13 | k05 (S03) | P | Jawa Solo | Solo-Jogja (Mataraman) | *native* | 121 | 624,99 |
| S14 | k05 (S04) | L | Jawa Timuran | Timuran | *native* | 88 | 602,91 |
| S15 | k05 (S05) | L | Jawa Jogja | Solo-Jogja (Mataraman) | *native* | 99 | 619,49 |
| S16 | k05 (S06) | L | Jawa Jogja | Solo-Jogja (Mataraman) | *native* | 117 | 618,22 |
| S17 | k05 (S07) | P | Jawa Jogja | Solo-Jogja (Mataraman) | *native* | 83 | 622,82 |
| S18 | k05 (S08) | P | Jawa Jogja | Solo-Jogja (Mataraman) | *native* | 67 | 560,72 |
| S19 | k05 (S09) | P | Jawa Jogja | Solo-Jogja (Mataraman) | *native* | 81 | 656,12 |
| S20 | k05 (S10) | P | Jawa Jogja | Solo-Jogja (Mataraman) | *native* | 100 | 619,43 |

Dari ke-20 penutur tersebut, 15 orang merupakan penutur asli (*native*), 4 orang penutur non-asli (*non-native*: `S03`, `S09`, `S11`, `S12`), dan 1 orang penutur warisan (*heritage*: `S05`). Distribusi dialek didominasi oleh **Solo-Jogja (Mataraman)** sebanyak 10 penutur (1.443 segmen *usable*), diikuti **Timuran** sebanyak 5 penutur (1.131 segmen), **Semarangan** 2 penutur (283 segmen), **Tidak dirinci** 2 penutur (166 segmen), dan **Campuran** 1 penutur (67 segmen).

### 2.3. Kualitas Rekaman, Skema Manifest, dan Status Transkripsi

Sebagaimana dilaporkan pada Fase 1, pemeriksaan *Quality Control* (QC) pada `corpus_k11` menghasilkan 8 berkas berlabel *Good* dan 2 berkas berlabel *Acceptable* (`S03` karena *background noise* yang masih dapat dipahami dan `S09` karena jeda hening digital berulang sepanjang ~28,4% durasi berkas), tanpa ada berkas *Reject*. Pada `corpus_k05`, seluruh rekaman juga telah melewati QC dan perbaikan stempel waktu pada rilis `v1.1-koreksi`.

Skrip `src/build_manifest.py` menyatukan seluruh baris anotasi kedua korpus ke dalam `data/manifest.csv` (3.110 baris) tanpa membuang satu baris pun agar keterlacakan indeks `utt_id` tetap terjaga. Anomali ditandai melalui kolom `flags` dan `usable`:
- **`no_text` (20 baris pada `k11`, 0 pada `k05`)**: baris jeda bertanda `-gap` tanpa teks transkripsi. Baris ini diberi nilai `usable = no` sehingga 3.090 baris lainnya bernilai `usable = yes`.
- **`short_lt1s` (252 baris pada `k11`, 6 pada `k05`)**: segmen sangat pendek di bawah 1 detik; tetap berstatus `usable = yes`.
- **`long_gt30s` (1 baris pada `k11`, 0 pada `k05`)**: segmen di atas batas jendela 30 detik Whisper; disaring saat pelatihan tetapi tetap dievaluasi utuh saat pengujian melalui pemotongan sekuensial (*chunking*).
- **`neg_duration`, `beyond_audio`, `audio_missing`, `filename_fixed`**: seluruhnya bernilai **0 baris** pada dataset gabungan berkat penggunaan rilis koreksi `k05`.

Selain itu, `src/build_manifest.py` menerapkan `LABEL_FIXES` pada 14 segmen `corpus_k11` yang sebelumnya salah dilabeli mengandung Bahasa Inggris padahal teksnya murni Bahasa Jawa, Indonesia, atau campuran Jawa–Indonesia (label asli tetap disimpan di kolom `language_label_src`). Setelah koreksi, distribusi bahasa pada 2.168 segmen berteks `k11` terdiri atas: **Jawa** (1.870 segmen / 77,1 menit), **Indonesia** (176 segmen / 5,1 menit), **Campur Jawa–Indonesia** (86 segmen / 10,7 menit), **Campur Jawa–Inggris** (22 segmen / 1,6 menit), **Campur Jawa–Indonesia–Inggris** (5 segmen / 0,9 menit), dan **Inggris** (9 segmen / 0,3 menit). Demi perlindungan privasi sesuai komitmen Fase 1, kolom `label_speaker` yang memuat nama panggilan penutur tidak disalin ke manifest.

Catatan krusial yang mendasari seluruh interpretasi evaluasi di laporan ini adalah perbedaan kualitas teks referensi: transkripsi `corpus_k11` masih berstatus **`draft_asr`** (hasil transkripsi otomatis yang belum dikoreksi manusia), sedangkan `corpus_k05` memakai transkripsi dengan penanda konvensi manual (seperti `[NAMA]`, `[TRUNCATED]`, `[UNCLEAR]`, `[NOISE]`, berstatus `unverified`). Oleh sebab itu, skor WER dan CER pada **`corpus_k05` dijadikan acuan utama** kinerja model, sementara skor `corpus_k11` dan skor gabungan tetap disajikan secara berdampingan secara transparan.

### 2.4. Strategi Pembagian Data (*Speaker-Independent 5-Fold Split*) dan Keterbatasannya

Spesifikasi Fase 2 Bagian 4.A mewajibkan pembagian data menjadi *training*, *validation*, dan *testing set* secara *speaker-independent* (penutur pada *testing set* tidak boleh muncul di *training* maupun *validation set*). Mengingat jumlah total penutur hanya 20 orang, pembagian statis tunggal (misalnya 70%/15%/15% atau 14/3/3 penutur) hanya akan menguji 3 penutur sehingga hasil evaluasi sangat rentan terhadap bias karakteristik individu (aksen, kecepatan bicara, atau kualitas mikrofon satu penutur).

Untuk mengatasi keterbatasan jumlah penutur tersebut, diimplementasikan skema **5-Fold Speaker-Independent Cross-Validation** pada `src/make_splits.py` dengan aturan ketat yang diverifikasi otomatis memakai `assert`:
1. Setiap penutur dari ke-20 penutur menjadi anggota **Test Set tepat satu kali** di salah satu fold, sehingga agregasi pengujian lintas 5 fold mencakup seluruh 20 penutur (3.090 segmen *usable*).
2. Pada setiap fold `k ∈ {1, 2, 3, 4, 5}`, komposisi penutur adalah:
   - **Testing set (4 penutur — 20%)**: tepat 2 laki-laki dan 2 perempuan, serta tepat 2 penutur dari `k11` dan 2 penutur dari `k05`.
   - **Validation set (2 penutur — 10%)**: tepat 1 laki-laki dari `k11` dan 1 perempuan dari `k05`, dipilih secara deterministik melalui rotasi dari penutur *test* fold berikutnya (`fold (k mod 5) + 1`), sehingga bebas dari pemilihan acak yang bias dan tidak beririsan dengan *test set* fold berjalan.
   - **Training set (14 penutur — 70%)**: 14 penutur sisanya yang tidak berada di *validation* maupun *testing set* pada fold tersebut.
3. Kelima penutur *non-native* dan *heritage* (`S03`, `S05`, `S09`, `S11`, `S12`) disebar merata satu orang per *test fold* agar tidak menumpuk pada satu fold tertentu.

Tabel 2.3 memperlihatkan pembagian penutur dan durasi bertranskripsi pada kelima fold (`data/splits/speaker_folds.csv` dan `fold1.csv`–`fold5.csv`).

**Tabel 2.3. Konfigurasi 5-fold *speaker-independent split* (`src/make_splits.py`)**

| Fold | Penutur *Test* (4) | Penutur *Validation* (2) | Penutur *Train* (14) | Durasi *Test* (menit) | Durasi *Val* (menit) | Durasi *Train* (menit) |
|---|---|---|---|---|---|---|
| **Fold 1** | S03, S07, S14, S17 | S05, S13 | 14 penutur lainnya | 38,9 | 21,4 | 135,6 |
| **Fold 2** | S05, S10, S11, S13 | S02, S18 | 14 penutur lainnya | 43,6 | 16,3 | 136,1 |
| **Fold 3** | S02, S06, S15, S18 | S01, S19 | 14 penutur lainnya | 37,8 | 19,0 | 139,2 |
| **Fold 4** | S01, S09, S16, S19 | S04, S20 | 14 penutur lainnya | 39,6 | 17,2 | 139,2 |
| **Fold 5** | S04, S08, S12, S20 | S03, S17 | 14 penutur lainnya | 36,1 | 19,2 | 140,7 |

**Keterbatasan strategi pembagian data:**
- Hanya terdapat **4 penutur *test* dan 2 penutur *validation* per fold**, sehingga varians metrik antar-fold tetap sensitif terhadap penutur ekstrem (contohnya Fold 1 memuat `S07` yang memiliki 527 segmen pendek draf ASR ber-WER tinggi). Oleh karena itu, laporan ini menyajikan baik WER agregat korpus, rata-rata ± simpangan baku (*standard deviation*) lintas fold, maupun rincian per penutur.
- Pemilihan *hyperparameter* (*learning rate*) dilakukan satu kali berdasarkan WER *validation* Fold 1 (`S05` dan `S13`), lalu nilai *learning rate* terpilih diterapkan untuk melatih kelima fold. Karena `S05` dan `S13` bertugas sebagai *test set* pada Fold 2, terdapat kebocoran informasi sangat ringan (*mild hyperparameter selection leakage*, hanya memilih 1 angka dari 2–3 kandidat LR) terhadap Fold 2, sementara Fold 1, 3, 4, dan 5 sepenuhnya bebas dari kebocoran tersebut. Pendekatan ini dipilih ketimbang *nested cross-validation* penuh (yang akan membutuhkan 5 × 3 = 15 proses pelatihan GPU penuh) demi efisiensi waktu komputasi.

---

## 3. Teknik Pemodelan ASR yang Dipilih

### 3.1. Konsep Dasar *Large-Scale Weak Supervision* pada Whisper

Teknik pemodelan utama yang dipilih kelompok adalah **Whisper** (*Web-scale Supervised Pretraining for Speech Recognition*), yang diperkenalkan oleh Radford et al. (2022) dari OpenAI. Berbeda dari paradigma *self-supervised learning* seperti wav2vec 2.0 atau HuBERT yang mempelajari representasi akustik tanpa label terlebih dahulu dan baru mempelajari pemetaan ke teks saat *fine-tuning* dengan fungsi kerugian *Connectionist Temporal Classification* (CTC), Whisper dilatih secara *weakly supervised* langsung pada tugas *sequence-to-sequence* multitugas menggunakan **680.000 jam** audio berpasangan teks dari internet, termasuk sekitar **117.000 jam** audio dalam 96 bahasa selain Bahasa Inggris.

Pendekatan *encoder-decoder* kondisional memungkinkan Whisper menyatukan pemodelan akustik (*acoustic modeling*) dan pemodelan bahasa implisit (*implicit language modeling*) di dalam satu jaringan *Transformer*. Decoder memprediksi token teks berikutnya secara autoregresif berdasarkan representasi akustik dari *encoder* dan seluruh riwayat token sebelumnya:

$$P(Y \mid X) = \prod_{t=1}^{T} P(y_t \mid y_{<t}, c, \text{Encoder}(X))$$

dengan $X$ menyatakan matriks fitur *log-Mel spectrogram*, $c$ menyatakan barisan token konteks pengarah tugas (*multitask prefix tokens*), dan $Y = (y_1, \dots, y_T)$ menyatakan urutan token *Byte-Pair Encoding* (BPE) transkripsi.

### 3.2. Alasan Pemilihan Teknik untuk Bahasa Jawa (*Low-Resource*)

Pemilihan Whisper untuk pengenalan ucapan spontan Bahasa Jawa didasarkan pada lima pertimbangan teknis:
1. **Dukungan eksplisit token Bahasa Jawa (`<|jw|>`) pada prapelatihan multibahasa**: Whisper telah mengenal kode bahasa Jawa (`javanese` / `<|jw|>`) serta bahasa serumpun Austronesia (khususnya Bahasa Indonesia dan Melayu) selama prapelatihan. Pengetahuan lintas bahasa (*cross-lingual transfer*) ini sangat krusial mengingat korpus bertranskripsi kita hanya berdurasi ~136 menit pada set latih per fold.
2. **Ketahanan terhadap *code-switching* dan kata serapan**: Korpus ucapan spontan mahasiswa memuat campur kode Jawa–Indonesia dan Jawa–Inggris (sekitar 19,6% durasi `k11`). Tokenizer BPE multibahasa Whisper mampu merepresentasikan kosakata Jawa, Indonesia, dan Inggris secara mulus dalam ruang token yang sama tanpa masalah *out-of-alphabet*.
3. **Kemampuan pemodelan konteks urutan oleh Decoder Autoregresif**: Berbeda dengan CTC murni yang mengasumsikan independensi kondisional antartoken keluaran pada tiap langkah waktu kecuali digabung dengan *language model* eksternal (seperti KenLM), *decoder* Whisper memiliki mekanisme *causal self-attention* yang secara alami mempelajari struktur urutan kata dan ejaan Bahasa Jawa selama *fine-tuning*.
4. **Tidak memerlukan kamus pelafalan (*pronunciation lexicon*) atau penyelarasan paksa (*forced alignment*)**: Pendekatan klasik GMM-HMM / Hybrid HMM-DNN menuntut kamus fonem Bahasa Jawa yang sulit disusun untuk korpus multidialek penuh variasi ejaan lisan (`ning`/`neng`, `ora`/`ra`, `dhewe`/`dewe`).
5. **Memungkinkan perbandingan langsung *zero-shot pretrained* vs *fine-tuned***: Sesuai catatan Spesifikasi Fase 2 Bagian 3, Whisper memungkinkan evaluasi langsung model *pretrained* berbagai ukuran (`tiny`, `base`, `small`) sebagai pembanding *baseline* terhadap model yang telah diadaptasi (*fine-tuned*) ke domain korpus lokal.

### 3.3. Perbandingan Konseptual dengan Pendekatan Lain

Dibandingkan dengan **wav2vec 2.0 / HuBERT + CTC**, keunggulan utama Whisper adalah hadirnya *decoder* berbahasa kuat yang menekan kesalahan ejaan sub-kata tanpa bantuan *beam search language model* eksternal, serta waktu inferensi segmen pendek yang efisien karena fitur audio diringkas oleh konvolusi ber-*stride* 2 sebelum *attention*. Sebaliknya, kelemahan khas arsitektur *encoder-decoder* autoregresif seperti Whisper dibandingkan CTC adalah kerentanan terhadap **halusinasi perulangan token (*looping hallucination*)** atau **prediksi kosong** apabila distribusi akustik masukan jauh dari data prapelatihan atau durasi segmen terlalu pendek (`< 1` detik)—suatu fenomena yang secara empiris ditemukan pada model *pretrained* kita dan diatasi melalui kendala `no_repeat_ngram_size=3` serta *fine-tuning*.

---

## 4. Arsitektur dan Konfigurasi Model

### 4.1. Arsitektur Transformer Encoder-Decoder Whisper

Alur pemrosesan sinyal hingga teks pada sistem ASR Bahasa Jawa yang diimplementasikan ditunjukkan secara menyeluruh pada **Gambar 4.1** (`report/figures/fig3_1_arsitektur_whisper.png`).

![Gambar 4.1. Alur kerja sistem ASR Bahasa Jawa berbasis arsitektur Whisper](../report/figures/fig3_1_arsitektur_whisper.png)

Secara arsitektural, pemrosesan di dalam model `WhisperForConditionalGeneration` terbagi menjadi empat komponen berurutan:
1. **Representasi Masukan Log-Mel Spectrogram**: Sinyal gelombang waktu 16 kHz dinormalisasi dan dipad/dipotong ke panjang tetap **30 detik** (480.000 sampel), kemudian diubah menjadi matriks *log-Mel spectrogram* **80 kanal** menggunakan transformasi Fourier waktu pendek (STFT) berjendela Hann **25 ms** (400 sampel) dan langkah geser (*hop length*) **10 ms** (160 sampel), menghasilkan dimensi masukan $(80 \times 3000)$ *frame*.
2. **Audio Encoder**: Matriks $(80 \times 3000)$ dilewatkan ke **2 lapisan konvolusi 1D** dengan lebar kernel 3 dan fungsi aktivasi **GELU**, di mana konvolusi kedua menggunakan *stride* 2 sehingga panjang urutan waktu menyusut dua kali lipat menjadi $1500$ vektor fitur berdimensi $d_{\text{model}}$. Vektor ini ditambahkan dengan *sinusoidal positional embeddings*, lalu diproses melalui $N$ blok *Transformer encoder* (masing-masing terdiri atas *pre-norm multi-head self-attention* dan *feed-forward network* / MLP) untuk menghasilkan representasi akustik kontekstual $\mathbf{H}_{\text{enc}} \in \mathbb{R}^{1500 \times d_{\text{model}}}$.
3. **Token Konteks Pengarah (*Decoder Prompt*)**: Sebelum menghasilkan kata pertama, *decoder* diinisialisasi dengan empat token khusus penentu bahasa dan tugas:
   `⟨|startoftranscript|⟩ ⟨|jw|⟩ ⟨|transcribe|⟩ ⟨|notimestamps|⟩`
   Token `⟨|jw|⟩` menginstruksikan model mengaktifkan ruang bahasa Jawa (bukan menerjemahkan ke Bahasa Inggris, yang dikendalikan oleh `⟨|transcribe|⟩`), sedangkan `⟨|notimestamps|⟩` mengarahkan prediksi murni pada teks ujaran tanpa token waktu.
4. **Text Decoder Autoregresif**: Terdiri atas *learned positional embeddings* (maksimum 448 posisi token) dan $N$ blok *Transformer decoder*. Setiap blok memiliki *masked multi-head self-attention* (menjaga sifat kausal agar posisi ke-$t$ hanya melihat token $< t$), *multi-head cross-attention* yang membaca keluaran encoder $\mathbf{H}_{\text{enc}}$, dan jaringan MLP. Proyeksi linear akhir (berbagi bobot / *weight-tied* dengan matriks *token embedding*) menghasilkan distribusi probabilitas (*logits*) di atas 51.865 kosakata token BPE multibahasa hingga token akhir `⟨|endoftext|⟩` tercapai.

### 4.2. Spesifikasi dan Versi Model Pretrained yang Digunakan

Sesuai ketentuan penggunaan *library* dan *pretrained model* pada Spesifikasi Fase 2 Bagian 5.A, seluruh model diunduh dari repositori resmi OpenAI di Hugging Face Hub (berlisensi **Apache-2.0**) dengan revisi *commit* yang dikunci secara eksplisit di `configs/models.yaml` dan diunduh menggunakan `scripts/download_models.py`. Tabel 4.1 merinci dimensi arsitektur, jumlah parameter, revisi *commit*, dan sumber unduhan ketiga varian ukuran yang dieksplorasi.

**Tabel 4.1. Spesifikasi model pretrained Whisper yang digunakan (`configs/models.yaml`)**

| Nama Model | Lapisan ($N$ Enc / Dec) | Dimensi ($d_{\text{model}}$) | *Attention Heads* | Parameter Total | Revisi *Commit* (Hugging Face) | Sumber Unduhan |
|---|---|---|---|---|---|---|
| `openai/whisper-tiny` | 4 / 4 | 384 | 6 | 39M (37,8M *weights*) | `169d4a4341b33bc18d8881c4b69c2e104e1cc0af` | `https://huggingface.co/openai/whisper-tiny` |
| `openai/whisper-base` | 6 / 6 | 512 | 8 | 74M | `e37978b90ca9030d5170a5c07aadb050351a65bb` | `https://huggingface.co/openai/whisper-base` |
| `openai/whisper-small` *(utama)* | 12 / 12 | 768 | 12 | 244M (241,7M *trainable*) | `973afd24965f72e36ca33b3055d56a652f456b4d` | `https://huggingface.co/openai/whisper-small` |

Model `openai/whisper-small` (244M parameter) dipilih sebagai **model utama** karena memberikan keseimbangan terbaik antara kapasitas representasi multibahasa dan kebutuhan memori VRAM sehingga masih dapat di-*fine-tune* secara penuh pada satu GPU kelas menengah (NVIDIA Tesla T4 16 GB).

### 4.3. Konfigurasi *Fine-Tuning* dan Penanganan Keterbatasan Komputasi

Spesifikasi Bagian 3 mencatat bahwa apabila terdapat keterbatasan teknis dalam implementasi, kelompok wajib menjelaskan kendala dan alternatif eksperimen yang dilakukan. Dalam pengerjaan tugas ini, laptop lokal anggota kelompok hanya memiliki perangkat **CPU** tanpa GPU diskrit berkapasitas besar, sedangkan pelatihan penuh `whisper-small` 5 epoch × 5 fold pada CPU membutuhkan waktu puluhan jam dan memori yang besar.

Oleh karena itu, dirancang strategi hibrida dua tingkat yang tercantum pada Tabel 4.2:
1. **Lingkungan Lokal CPU (`tiny-ft`) — *Decoder-Only Fine-Tuning***: Pada model `openai/whisper-tiny`, seluruh lapisan *audio encoder* dibekukan (`model.freeze_encoder()`, `freeze_encoder: true`) sehingga gradien tidak perlu disimpan pada aktivasi konvolusi dan *encoder self-attention* yang panjang (1.500 *frame*). Hanya **29,6 juta parameter** pada *text decoder* yang dilatih selama 2 epoch dengan *batch size* 8. Strategi ini memangkas waktu pelatihan menjadi hanya **~2 menit per fold di CPU**, membuktikan kelayakan adaptasi cepat pada perangkat terbatas.
2. **Lingkungan Cloud GPU (`small-ft`) — *Full Fine-Tuning***: Menggunakan *notebook* `notebooks/finetune_gpu.ipynb` pada akselerator **NVIDIA Tesla T4 (16 GB VRAM)**, seluruh **241,7 juta parameter** (baik *encoder* maupun *decoder*) pada `openai/whisper-small` dilatih secara penuh selama 5 epoch menggunakan presisi campuran **FP16** (`fp16: true`), *gradient checkpointing* (`gradient_checkpointing: true`), dan *effective batch size* 16 (`batch_size: 8 × gradient_accumulation_steps: 2`), dengan durasi rata-rata **30–40 menit per fold**.

**Tabel 4.2. Perbandingan konfigurasi pelatihan (`configs/train.yaml` & `configs/experiments.yaml`)**

| Parameter Pelatihan | Default (`train.yaml`) | `tiny-ft` (Lokal CPU) | `small-ft` (Cloud GPU T4) |
|---|---|---|---|
| Model dasar | `openai/whisper-small` | `openai/whisper-tiny` | `openai/whisper-small` |
| Bagian jaringan yang dilatih | Seluruh model | **Decoder saja** (*encoder* beku) | **Seluruh model** (*encoder* + *decoder*) |
| Jumlah parameter dilatih | 241,7 juta | 29,6 juta | 241,7 juta |
| Jumlah epoch | 5 | 2 | 5 |
| *Batch size* × akumulasi gradien | 8 × 2 (efektif 16) | 8 × 1 (efektif 8) | 8 × 2 (efektif 16) |
| Kandidat *learning rate* (Fold 1) | `1e-5` | `{1e-5, 5e-5}` → terpilih **`5e-5`** | `{5e-6, 1e-5, 3e-5}` → terpilih **`1e-5`** |
| *Optimizer* & jadwal *learning rate* | AdamW (`weight_decay=0.01`), linear | AdamW (`weight_decay=0.01`), linear | AdamW (`weight_decay=0.01`), linear |
| Langkah *warmup* (*warmup steps*) | 100 | 50 | 100 |
| *Mixed precision* & *grad checkpointing* | `fp16=True`, `grad_ckpt=True` | Nonaktif (CPU) | Aktif (`fp16=True`, `grad_ckpt=True`) |
| Fungsi objektif (*loss*) | *Cross-Entropy Loss* (pad = `-100`) | *Cross-Entropy Loss* (pad = `-100`) | *Cross-Entropy Loss* (pad = `-100`) |
| Kriteria seleksi *checkpoint* terbaik | WER *validation* terendah tiap epoch | WER *validation* terendah tiap epoch | WER *validation* terendah tiap epoch |
| Rentang durasi segmen *train*/*val* | 0,3 s – 30,0 s | 0,3 s – 30,0 s | 0,3 s – 30,0 s |
| *Random seed* | 42 | 42 | 42 |

---

## 5. Implementasi dan Preprocessing

### 5.1. Struktur Modular Sistem, Library, dan Referensi Kode Eksternal

Seluruh kode sumber dibangun secara modular di dalam direktori `src/`, dikendalikan melalui berkas konfigurasi deklaratif YAML di `configs/`, serta dilengkapi skrip otomasi di `scripts/` dan antarmuka pengguna di `demo/`. Tabel 5.1 memetakan peran setiap berkas kode dalam repositori terhadap ketentuan spesifikasi Fase 2 Bagian 6.1.

**Tabel 5.1. Arsitektur berkas kode sumber pada repositori**

| Komponen Spesifikasi | Berkas Kode Sumber | Deskripsi Fungsional |
|---|---|---|
| Persiapan Data & Split | `src/build_manifest.py`, `src/make_splits.py`, `src/data.py` | Penyatuan korpus `k11` + `k05`, penandaan kualitas `flags`/`usable`, koreksi label bahasa, dan pembuatan *5-fold speaker-independent split*. |
| Kode Preprocessing | `src/audio.py`, `src/preprocess_audio.py`, `src/normalize_text.py` | Pemotongan segmen WAV 16 kHz di memori maupun ke berkas, *peak normalization* −3 dBFS, opsi VAD energi RMS, dan normalisasi teks/karakter. |
| Utilitas Model | `src/model.py` | Resolusi revisi model Hugging Face, inisialisasi `WhisperProcessor` & `WhisperForConditionalGeneration` berbahasa Jawa, dan *data collator*. |
| Kode Training / Fine-Tuning | `src/train.py`, `notebooks/finetune_gpu.ipynb` | Pelatihan dengan `Seq2SeqTrainer`, pembekuan *encoder* opsional, evaluasi WER *validation* per epoch, dan pencatatan riwayat latih JSON. |
| Kode Inferensi / Decoding | `src/infer.py` | Decoding *greedy* / *beam search* ber-*batch*, pemotongan audio `> 30` detik secara berurutan, dan mekanisme *resume* otomatis per segmen. |
| Kode Evaluasi & Analisis | `src/evaluate.py`, `src/analyze_errors.py` | Implementasi mandiri Levenshtein DP untuk WER/CER, pengujian mandiri (`--self-test`), agregasi lintas atribut, dan analisis kesalahan mendalam. |
| Orkestrasi & Demo | `src/run_experiments.py`, `scripts/run_all.sh`, `demo/app.py` | *Runner* eksperimen terpadu anti-terputus serta aplikasi demonstrasi transkripsi interaktif berbasis Web (Gradio) dan CLI. |

Tabel 5.2 mencantumkan seluruh *library*, *framework*, beserta versinya sesuai ketentuan Spesifikasi Bagian 5.A. Selain pustaka standar Python (`wave`, `struct`, `unicodedata`, `csv`, `re`), perhitungan metrik WER, CER, serta penjajaran kata (*word alignment*) pada `src/evaluate.py` dan `src/analyze_errors.py` diimplementasikan sendiri dari nol menggunakan pemrograman dinamis Levenshtein dan telah terverifikasi melalui mode `--self-test`.

**Tabel 5.2. Daftar *library*, *framework*, dan sumber kode eksternal**

| Library / Sumber | Versi Diuji (CPU / GPU) | Peran dalam Sistem | Referensi / URL |
|---|---|---|---|
| **PyTorch** (`torch`) | 2.12.0 (CPU) / 2.14.1+cu130 (GPU) | Komputasi tensor, autograd, dan akselerasi CUDA FP16 | Paszke et al. (2019); `https://pytorch.org` |
| **Hugging Face Transformers** | 5.8.1 (CPU) / 5.22.1 (GPU) (min ≥ 4.46) | `WhisperProcessor`, `WhisperForConditionalGeneration`, `Seq2SeqTrainer` | Wolf et al. (2020); `https://huggingface.co/docs/transformers/model_doc/whisper` |
| **Accelerate** | 1.13.0 | Backend distribusi dan *mixed precision* untuk `Seq2SeqTrainer` | Gugger et al. (2022); `https://huggingface.co/docs/accelerate` |
| **huggingface_hub** | ≥ 0.24 | Pengunduhan deterministik bobot model pada revisi *commit* terkunci | `https://github.com/huggingface/huggingface_hub` |
| **NumPy** | 2.3.4 | Operasi numerik matriks sinyal PCM dan normalisasi puncak | Harris et al. (2020); `https://numpy.org` |
| **PyYAML** | 6.0.3 | Pembacaan berkas konfigurasi eksperimen, model, latih, dan inferensi | `https://pyyaml.org` |
| **Gradio** | ≥ 4.0 | Antarmuka web interaktif untuk demonstrasi sistem (`demo/app.py`) | Abid et al. (2019); `https://www.gradio.app` |
| **Kode Adaptasi Eksternal** | Blog resmi Hugging Face (2022) | Kelas `DataCollatorSpeechSeq2SeqWithPadding` (`src/model.py` baris 71–92) dan pola konfigurasi `Seq2SeqTrainer` (`src/train.py`) | Sanchit Gandhi (2022), `https://huggingface.co/blog/fine-tune-whisper` |

### 5.2. Preprocessing Audio dan Ekstraksi Fitur Akustik

Tahapan *preprocessing* audio dirancang agar **tidak memodifikasi berkas WAV sumber** pada korpus, melainkan bekerja langsung di memori melalui `src/audio.py` saat pelatihan dan inferensi (serta tersedia dalam bentuk ekspor berkas fisik ke `processed_audio/` melalui `src/preprocess_audio.py` dengan konfigurasi `configs/preprocess.yaml`):
1. **Pemotongan Segmen Presisi (`load_wav`)**: Berkas WAV 16 kHz dibaca langsung pada posisi byte `start_sec × sr` hingga `end_sec × sr` memakai penunjuk `wave.setpos()`, lalu dikonversi dari integer 16-bit (`[-32768, 32767]`) menjadi *floating-point* 32-bit terstandar pada rentang `[-1.0, 1.0]`. Apabila diberikan masukan selain mono atau selain 16 kHz (misalnya dari berkas eksternal pada aplikasi demo), fungsi secara otomatis mencampur kanal menjadi mono dan melakukan *linear resampling* ke 16.000 Hz.
2. **Normalisasi Amplitudo Puncak (*Peak Normalization* ke −3,0 dBFS)**: Hasil pemeriksaan teknis Fase 1 menunjukkan variasi level rekaman antarpenutur (misalnya `S03` memiliki *peak* −4,2 dBFS sedangkan `S01` mencapai 0,0 dBFS). Fungsi `peak_normalize()` menskalakan setiap potongan segmen non-hening agar amplitudo absolut tertingginya tepat berada pada **−3,0 dBFS** ($\approx 0{,}7079$ skala linear):
   $$x_{\text{norm}}[n] = x[n] \cdot \frac{10^{-3.0 / 20}}{\max_k |x[k]|}$$
   Pengaruh tahapan ini diuji secara khusus melalui eksperimen ablasi `tiny-pretrained-nopeak`.
3. **Voice Activity Detection (VAD) Opsional**: Pada `src/preprocess_audio.py` disediakan fungsi `trim_silence()` berbasis energi *Root Mean Square* (RMS) per *frame* 25 ms (geser 10 ms, ambang `top_db = 30 dB` di bawah puncak). Dalam eksperimen utama, VAD **dinonaktifkan** (`enabled: false`) karena batas waktu mulai dan selesai tiap ujaran sudah ditentukan oleh segmentasi anotasi korpus, sehingga pemangkasan agresif berisiko memotong konsonan letup lemah atau vokal akhir kata.
4. **Ekstraksi Fitur Log-Mel Spectrogram**: Dilakukan oleh `WhisperFeatureExtractor` yang menghasilkan 80 kanal filterbank Mel pada skala logaritmik dengan jendela 25 ms dan geser 10 ms, dinormalisasi ke kisaran $[-1, 1]$ dan diberi *zero-padding* hingga panjang 30 detik (3.000 *frame*).

### 5.3. Normalisasi Teks dan Tokenisasi Bahasa Jawa

Karena kedua korpus memiliki konvensi penulisan yang berbeda (`corpus_k05` memakai tag kurung siku seperti `[NAMA]`, `[TRUNCATED]`, `[UNCLEAR]`, `[NOISE]`, sedangkan `corpus_k11` berupa draf ASR dengan tanda baca bervariasi), skrip `src/normalize_text.py` (`configs/normalize.yaml`) menyeragamkan teks melalui enam tahap berurutan pada fungsi `normalize()`:
1. **Normalisasi Unicode & Penghapusan Diakritik**: Dekomposisi `NFKD`, penghapusan karakter tanda diakritik (*non-spacing mark* `Mn`, sehingga huruf seperti `é` atau `è` yang kadang dipakai untuk membedakan *pepet* dan *taling* diseragamkan menjadi `e`), diikuti rekomposisi `NFC` dan penyeragaman apostrof tipografis menjadi `'`.
2. **Penghapusan Tag Anotasi (`[...]`)**: Seluruh ekspresi reguler `\[[^\]]*\]` dihapus menjadi spasi karena tag non-ucapan atau sensor privasi (`[NAMA]`) bukan bagian dari kata leksikal yang harus diucapkan atau ditebak model.
3. **Konversi Huruf Kecil (*Lowercase*)**: Mengubah seluruh alfabet ke huruf kecil.
4. **Penghapusan Tanda Baca dan Tanda Hubung**: Tanda titik, koma, tanya, seru, petik, kurung, serta tanda hubung (`keep_hyphen: false`, mengubah bentuk reduplikasi seperti `mlaku-mlaku` menjadi `mlaku mlaku`) diganti spasi agar penilaian WER tidak menghukum perbedaan pemakaian tanda hubung antara referensi dan keluaran model.
5. **Penyaringan Karakter Non-Latin & Pemadatan Spasi**: Menyisakan hanya karakter `[a-z0-9' ]` dan merapikan spasi ganda. Angka yang muncul pada 8 segmen dipertahankan apa adanya di evaluasi utama (dan disisihkan pada evaluasi pendamping *subset bersih*) karena konvensi pembacaan angka Jawa krama vs ngoko tidak tunggal.
6. **Tokenisasi**: Hasil eksekusi `python src/normalize_text.py --tokenize` pada 3.110 baris manifest menghasilkan **3.090 baris *usable* berteks valid (`text_norm`)** dengan **0 baris menjadi kosong setelah normalisasi** (`results/normalize_text_summary.txt`), sekaligus menghasilkan kolom `text_chars` (tokenisasi karakter dipisah `|`). Untuk masukan ke model Whisper, digunakan `WhisperTokenizer` bawaan (Byte-Level BPE multibahasa) **tanpa menambah atau memodifikasi *vocabulary***, sebab ortografi Latin Bahasa Jawa sepenuhnya tercakup oleh sub-kata tokenizer bawaan dan perubahan ukuran matriks *embedding* pada data kecil (~2,3 jam latih) justru akan merusak bobot prapelatihan decoder. Fungsi `normalize()` yang persis sama diterapkan baik pada referensi (`text_raw`) maupun hipotesis prediksi (`pred_raw`) sebelum perhitungan WER dan CER.

### 5.4. Implementasi Pelatihan, Strategi Decoding Inferensi, dan Aplikasi Demo

- **Pelatihan (`src/train.py`)**: Kelas `JavaneseSpeechDataset` memotong segmen dan mengekstrak *log-Mel* secara *on-the-fly*. Segmen *train* dan *validation* disaring pada rentang durasi `[0,3 s, 30,0 s]` (menghasilkan 1.795–2.445 segmen latih per fold), sedangkan *test set* tidak disaring sama sekali. `DataCollatorSpeechSeq2SeqWithPadding` melakukan *padding* fitur audio dan mengganti token *padding* label dengan `-100` agar diabaikan oleh *Cross-Entropy Loss*. Sebelum epoch pertama dimulai (`val_before`) dan pada akhir setiap epoch, `Seq2SeqTrainer` menjalankan *autoregressive generation* pada *validation set* untuk menghitung WER aktual; *checkpoint* dengan **WER *validation* terkecil** otomatis dimuat kembali (`load_best_model_at_end=True`, `metric_for_best_model="wer"`) dan disimpan ke `models/<exp>/fold<k>/`.
- **Strategi Decoding dan Inferensi (`src/infer.py` & `configs/inference.yaml`)**: Konfigurasi baku memakai **Greedy Decoding** (`num_beams=1`, `do_sample=False`), batas panjang `max_new_tokens=225`, dan kendala **`no_repeat_ngram_size=3`** untuk mencegah perulangan frasa tak berujung (*hallucination loops*) yang lazim terjadi pada Whisper ketika memproses jeda atau segmen pendek. Segmen diurutkan berdasarkan durasi untuk meminimalkan *padding* dalam *batch* berukuran 8, dan segmen berdurasi `> 30` detik dipotong berurutan tiap 30 detik lalu hasil transkripsinya digabung. Setiap prediksi langsung di-*flush* ke CSV disertai tanda tangan konfigurasi JSON sehingga proses yang terputus dapat dilanjutkan kapan saja tanpa mengulang dari awal.
- **Aplikasi Demonstrasi (`demo/app.py`)**: Memenuhi Spesifikasi Bagian 8, dibangun antarmuka `WhisperJavaneseDemo` yang menggunakan fungsi pemuatan model, *peak normalization* −3 dBFS, *decoding*, dan normalisasi teks yang identik dengan pipa evaluasi. Aplikasi mendukung dua mode: (1) **Antarmuka Web Interaktif (Gradio)** di `http://127.0.0.1:7860` yang menerima unggahan berkas WAV maupun rekaman langsung mikrofon serta menampilkan *Transkripsi Model (Mentah)* dan *Transkripsi Ternormalisasi* secara berdampingan, serta (2) **Mode CLI** (`--audio sample.wav` atau interaktif di terminal) apabila dijalankan tanpa antarmuka grafis.

> **[PANDUAN LAMPIRAN GAMBAR 5.1 — SCREENSHOT DEMO WEB GRADIO]**  
> *Silakan tempelkan screenshot tampilan aplikasi Web Gradio (`demo/app.py`) saat mentranskripsi salah satu berkas WAV Bahasa Jawa di sini (petunjuk cara menjalankan dan mengambil screenshot ada pada pesan panduan).*

---

## 6. Skenario Eksperimen

### 6.1. Rancangan Variasi Eksperimen

Seluruh skenario eksperimen didefinisikan secara terpusat di dalam `configs/experiments.yaml` dan dieksekusi secara otomatis oleh `src/run_experiments.py`. Secara keseluruhan terdapat **12 konfigurasi eksperimen** (7 eksperimen evaluasi penuh 5-fold yang menguji seluruh 3.090 segmen *usable* + 5 eksperimen pencarian *learning rate* pada Fold 1) yang dirancang untuk menguji **lima faktor variasi utama** sesuai Spesifikasi Bagian 5.B:

1. **Variasi Ukuran Model Pretrained (*Zero-Shot Baseline*)**: Membandingkan kinerja langsung tanpa pelatihan tambahan antara `tiny-pretrained` (39M), `base-pretrained` (74M), dan `small-pretrained` (244M) pada kelima fold.
2. **Variasi Preprocessing Audio (Sebelum vs Sesudah Normalisasi Amplitudo)**: Membandingkan `tiny-pretrained` (dengan *peak normalization* ke −3,0 dBFS) terhadap `tiny-pretrained-nopeak` (`peak_dbfs: none`, sinyal amplitudo asli tanpa penskalaan).
3. **Variasi Strategi Decoding (Greedy vs Beam Search)**: Membandingkan `tiny-pretrained` (*greedy search*, `num_beams=1`) terhadap `tiny-pretrained-beam5` (*beam search* lebar 5, `num_beams=5`).
4. **Variasi *Learning Rate* (Pencarian Hyperparameter pada Fold 1)**:
   - Untuk *decoder-only fine-tuning* `whisper-tiny` di CPU (2 epoch): menguji `tiny-ft-lr1e-5` ($\text{LR} = 1 \times 10^{-5}$) vs `tiny-ft-lr5e-5` ($\text{LR} = 5 \times 10^{-5}$).
   - Untuk *full fine-tuning* `whisper-small` di GPU Tesla T4 (5 epoch): menguji tiga orde *learning rate*, yaitu `small-ft-lr5e-6` ($5 \times 10^{-6}$), `small-ft-lr1e-5` ($1 \times 10^{-5}$), dan `small-ft-lr3e-5` ($3 \times 10^{-5}$).
5. **Perbandingan Pretrained vs Hasil Fine-Tuning Penuh (5-Fold)**: Melatih dan mengevaluasi `tiny-ft` (CPU, 5 fold) menggunakan LR terbaik terhadap *baseline* `tiny-pretrained`, serta melatih dan mengevaluasi model utama `small-ft` (GPU, 5 fold) menggunakan LR terbaik terhadap *baseline* `small-pretrained`.

Tabel 6.1 merangkum matriks ke-12 skenario eksperimen tersebut.

**Tabel 6.1. Matriks skenario eksperimen (`configs/experiments.yaml`)**

| Nama Eksperimen | Model Dasar | Jenis | Encoder | Peak Norm | Beam | Epoch | Learning Rate | Cakupan Fold | Perangkat | Tujuan Variasi |
|---|---|---|---|---|---|---|---|---|---|---|
| `tiny-pretrained` | `whisper-tiny` | Pretrained | - | −3 dBFS | 1 | - | - | Fold 1–5 | CPU | *Baseline* ukuran kecil |
| `base-pretrained` | `whisper-base` | Pretrained | - | −3 dBFS | 1 | - | - | Fold 1–5 | CPU | Variasi ukuran model (74M) |
| `small-pretrained` | `whisper-small` | Pretrained | - | −3 dBFS | 1 | - | - | Fold 1–5 | GPU T4 | *Baseline* model utama (244M) |
| `tiny-pretrained-nopeak` | `whisper-tiny` | Pretrained | - | **Tanpa** | 1 | - | - | Fold 1–5 | CPU | Ablasi *preprocessing* amplitudo |
| `tiny-pretrained-beam5` | `whisper-tiny` | Pretrained | - | −3 dBFS | **5** | - | - | Fold 1–5 | CPU | Variasi *decoding* (*beam search*) |
| `tiny-ft-lr1e-5` | `whisper-tiny` | Fine-tune | Beku | −3 dBFS | 1 | 2 | `1e-5` | Fold 1 | CPU | Pencarian LR `tiny` |
| `tiny-ft-lr5e-5` | `whisper-tiny` | Fine-tune | Beku | −3 dBFS | 1 | 2 | `5e-5` | Fold 1 | CPU | Pencarian LR `tiny` |
| `tiny-ft` | `whisper-tiny` | Fine-tune | Beku | −3 dBFS | 1 | 2 | **`5e-5`** *(terpilih)* | Fold 1–5 | CPU | Pretrained vs *fine-tuned* (CPU) |
| `small-ft-lr5e-6` | `whisper-small` | Fine-tune | Dilatih | −3 dBFS | 1 | 5 | `5e-6` | Fold 1 | GPU T4 | Pencarian LR `small` |
| `small-ft-lr1e-5` | `whisper-small` | Fine-tune | Dilatih | −3 dBFS | 1 | 5 | `1e-5` | Fold 1 | GPU T4 | Pencarian LR `small` |
| `small-ft-lr3e-5` | `whisper-small` | Fine-tune | Dilatih | −3 dBFS | 1 | 5 | `3e-5` | Fold 1 | GPU T4 | Pencarian LR `small` |
| `small-ft` *(utama)* | `whisper-small` | Fine-tune | Dilatih | −3 dBFS | 1 | 5 | **`1e-5`** *(terpilih)* | Fold 1–5 | GPU T4 | Pretrained vs *fine-tuned* utama |

### 6.2. Protokol Pencarian *Learning Rate* dan Evaluasi Pendamping (*Subset Bersih*)

Fungsi `best_source()` pada `src/run_experiments.py` memilih *learning rate* secara ketat berdasarkan **WER pada *validation set* Fold 1** (bukan *test set*), dan secara otomatis memakai ulang (*reuse*) bobot model Fold 1 dari eksperimen pencarian LR yang terpilih agar tidak terjadi komputasi ganda.

Di samping evaluasi utama pada seluruh **3.090 segmen *usable***, `src/evaluate.py` juga menjalankan evaluasi pendamping pada **Subset Bersih (2.592 segmen: 882 `k05` + 1.710 `k11`)** dengan menyisihkan segmen yang berpotensi mengaburkan pengukuran akurasi Bahasa Jawa murni, yakni: durasi `< 1` detik (257 segmen), berlabel murni Bahasa Indonesia atau Inggris pada `k11` (185 segmen), laju karakter tidak wajar `> 25` karakter/detik indikasi salah selaras (33 segmen), memuat tag `[...]` di referensi (31 segmen), bertanda hening digital atau halusinasi ASR (21 segmen), penutur membacakan pertanyaan panduan (12 segmen), atau memuat angka (8 segmen).

---

## 7. Hasil dan Evaluasi

### 7.1. Metrik Evaluasi (WER, CER, dan RTF)

Sesuai Spesifikasi Bagian 5.C, kinerja pengenalan ucapan diukur menggunakan dua metrik utama berbasis jarak edit minimum Levenshtein (*Dynamic Programming* pada `src/evaluate.py`):

1. **Word Error Rate (WER)** — tingkat kesalahan pada level kata:
   $$\text{WER (\%)} = \frac{S_w + D_w + I_w}{N_w} \times 100\%$$
   dengan $S_w$, $D_w$, dan $I_w$ berturut-turut adalah jumlah total kata yang mengalami substitusi, penghapusan (*deletion*), dan penyisipan (*insertion*) di seluruh ujaran uji, serta $N_w$ adalah jumlah total kata referensi (11.354 kata pada `k05`, 12.651 kata pada `k11`, atau 24.005 kata gabungan).
2. **Character Error Rate (CER)** — tingkat kesalahan pada level karakter (termasuk spasi antarkata):
   $$\text{CER (\%)} = \frac{S_c + D_c + I_c}{N_c} \times 100\%$$
   dengan $N_c$ adalah jumlah karakter referensi ternormalisasi (67.535 karakter pada `k05`, 69.170 karakter pada `k11`, atau 136.705 karakter gabungan). CER sangat penting untuk bahasa aglutinatif seperti Bahasa Jawa karena kesalahan satu huruf vokal (`sego` vs `sega`) bernilai kesalahan 100% pada satu kata di WER, tetapi hanya meleset 1 dari 4 karakter (25%) pada CER.
3. **Real-Time Factor (RTF)**: Rasio total waktu inferensi dinding (*wall-clock time*) terhadap total durasi audio yang ditranskripsi ($\text{RTF} < 1$ menandakan sistem bekerja lebih cepat dari waktu nyata).

### 7.2. Hasil Utama Seluruh Eksperimen (5-Fold *Cross-Validation*)

Tabel 7.1 dan **Gambar 7.1** (`report/figures/fig7_1_perbandingan_eksperimen.png`) merangkum hasil evaluasi lengkap pada ketujuh eksperimen 5-fold (3.090 ujaran). Mengingat transkripsi `k11` masih berupa draf ASR yang belum diverifikasi manusia, **kolom `k05` dijadikan tolok ukur utama** keberhasilan pemodelan.

**Tabel 7.1. Ringkasan hasil evaluasi eksperimen lengkap 5-fold (WER / CER dalam %)**

| Eksperimen | Beam | `k05` WER / CER (%) *(Utama)* | `k11` (draf) WER / CER (%) | Gabungan WER / CER (%) | WER `k05` Rata-rata Fold ± SD | WER Gabungan Rata-rata Fold ± SD | RTF* |
|---|---|---|---|---|---|---|---|
| `tiny-pretrained-beam5` | 5 | 97,58 / 42,51 | 109,43 / 60,02 | 103,82 / 51,37 | 97,40 ± 4,52 | 103,91 ± 9,74 | 0,041 (CPU) |
| `tiny-pretrained-nopeak` | 1 | 98,75 / 47,47 | 101,58 / 60,92 | 100,24 / 54,27 | 98,65 ± 2,47 | 100,25 ± 4,08 | 0,014 (CPU) |
| `tiny-pretrained` | 1 | 98,72 / 46,88 | 101,16 / 60,19 | 100,01 / 53,61 | 98,67 ± 2,72 | 100,06 ± 4,14 | 0,014 (CPU) |
| `small-pretrained` | 1 | 93,97 / 49,28 | 98,59 / 67,70 | 96,40 / 58,60 | 93,93 ± 7,63 | 96,41 ± 5,86 | 0,165 (T4) |
| `base-pretrained` | 1 | 86,89 / 34,67 | 91,44 / 44,95 | 89,29 / 39,88 | 86,84 ± 3,57 | 89,31 ± 6,99 | 0,023 (CPU) |
| **`tiny-ft` (CPU)** | 1 | **58,64 / 23,17** | **71,50 / 34,92** | **65,42 / 29,11** | **58,18 ± 4,19** | **65,51 ± 4,94** | 0,012 (CPU) |
| **`small-ft` (GPU)** | 1 | **41,47 / 13,27** | **53,25 / 24,28** | **47,68 / 18,84** | **41,31 ± 3,48** | **47,74 ± 6,68** | 0,058 (T4/CPU) |

*\*Catatan: RTF bergantung pada perangkat eksekusi inferensi masing-masing eksperimen sebagaimana tercatat di `summary.json`.*

![Gambar 7.1. Perbandingan WER dan CER antar-eksperimen pada korpus k05 dan gabungan](../report/figures/fig7_1_perbandingan_eksperimen.png)

Lima temuan eksperimental utama terlihat jelas dari Tabel 7.1:
1. **Model *pretrained* tanpa *fine-tuning* gagal mengenali ucapan spontan Bahasa Jawa secara layak**: Ketiga ukuran model *pretrained* menghasilkan WER di rentang **86,89%–98,72%** pada `k05`. Menariknya, dalam kondisi *zero-shot*, `base-pretrained` (WER `k05` 86,89%, CER 34,67%) justru mengungguli `small-pretrained` (WER `k05` 93,97%, CER 49,28%). Pemeriksaan `summary.json` mengungkap penyebabnya: `small-pretrained` mengalami *over-suppression* ketika dipaksa menggunakan token bahasa Jawa `<|jw|>` pada segmen pendek sehingga menghasilkan **1.337 prediksi kosong** (43,3% dari seluruh ujaran!), yang memicu 8.882 kesalahan penghapusan kata (*deletion*).
2. **Dampak sangat signifikan dari *fine-tuning***:
   - Pada perangkat CPU terbatas, melatih *decoder* `whisper-tiny` selama 2 epoch saja (`tiny-ft`, ~2 menit/fold) menurunkan WER `k05` sebesar **40,08 poin persentase** (dari 98,72% menjadi **58,64%**) dan memangkas CER lebih dari separuh (dari 46,88% menjadi **23,17%**).
   - Pada GPU Tesla T4, *full fine-tuning* `whisper-small` (`small-ft`) memberikan lompatan kinerja terbaik dengan menurunkan WER `k05` sebesar **52,50 poin persentase** (dari 93,97% menjadi **41,47%**, penurunan relatif 55,9%) dan menurunkan CER `k05` sebesar **36,01 poin persentase** (dari 49,28% menjadi hanya **13,27%**, penurunan relatif 73,1%). Prediksi kosong yang semula berjumlah 1.337 pada `small-pretrained` turun drastis menjadi **0 prediksi kosong** pada `small-ft` maupun `tiny-ft`.
3. **Pengaruh *Peak Normalization* (−3 dBFS)**: Membandingkan `tiny-pretrained` terhadap `tiny-pretrained-nopeak`, normalisasi puncak amplitudo memberikan perbaikan konsisten meskipun moderat: CER `k05` membaik sebesar **0,59 poin** (47,47% → 46,88%) dan CER gabungan membaik **0,66 poin** (54,27% → 53,61%), serta WER gabungan sedikit lebih rendah (100,24% → 100,01%). Hal ini mengonfirmasi manfaat penyeragaman level sinyal masukan sebelum ekstraksi fitur *log-Mel*.
4. **Pengaruh *Beam Search* (`num_beams=5`) pada Model Pretrained**: Pada `k05` yang bersegmen panjang, `tiny-pretrained-beam5` memang menurunkan WER sebesar 1,14 poin (98,72% → 97,58%) dan CER sebesar **4,37 poin** (46,88% → 42,51%) dibanding *greedy*. Namun pada `k11` yang penuh segmen pendek `< 3` detik, *beam search* 5 justru memperburuk WER dari 101,16% menjadi **109,43%** (khususnya Fold 1 melonjak ke 123,32%) akibat halusinasi penyisipan deretan angka/kata pada segmen pendek sambil memperlambat inferensi hampir 3 kali lipat (RTF 0,014 → 0,041). Oleh sebab itu, *greedy decoding* (`num_beams=1`) dipertahankan untuk eksperimen utama.
5. **Kecepatan Inferensi**: Seluruh model memiliki RTF jauh di bawah 1,0 (0,012–0,023 di CPU untuk `tiny`/`base`, dan 0,058 untuk `small-ft`), menunjukkan sistem sangat layak dijalankan secara interaktif pada aplikasi demonstrasi.

### 7.3. Hasil Pencarian *Learning Rate* dan Dinamika Kurva Pelatihan

Tabel 7.2 menyajikan hasil pencarian *learning rate* pada Fold 1 beserta rincian waktu dan penurunan WER validasi seluruh proses pelatihan, sedangkan **Gambar 7.2** (`report/figures/fig7_2_kurva_pelatihan.png`) memvisualisasikan kurva *training cross-entropy loss* kelima fold `small-ft` dan kurva WER validasi pencarian *learning rate*.

**Tabel 7.2. Hasil pencarian *learning rate* pada Fold 1 dan rekapitulasi pelatihan 5-fold**

| Eksperimen | Fold | Encoder | Param Dilatih | Learning Rate | Epoch (Best Epoch) | WER Val Sebelum → Terbaik (%) | Test `k05` WER / CER (%) | Test Gabungan WER / CER (%) | Durasi Latih | Perangkat |
|---|---|---|---|---|---|---|---|---|---|---|
| `tiny-ft-lr1e-5` | 1 | Beku | 29,6M | `1e-5` | 2 (ep 2) | 99,08 → 75,13 | 74,42 / 29,44 | 84,72 / 41,07 | 2 menit | CPU |
| `tiny-ft-lr5e-5` *(dipilih)* | 1 | Beku | 29,6M | **`5e-5`** | 2 (ep 2) | 99,08 → **68,65** | 60,66 / 24,64 | 75,28 / 37,50 | 2 menit | CPU |
| `small-ft-lr5e-6` | 1 | Dilatih | 241,7M | `5e-6` | 5 (ep 5) | 94,86 → 51,00 | 48,94 / 15,00 | 61,19 / 27,26 | 30 menit | Tesla T4 |
| `small-ft-lr1e-5` *(dipilih)* | 1 | Dilatih | 241,7M | **`1e-5`** | 5 (ep 3) | 94,86 → **49,46** | 46,86 / 14,57 | 60,95 / 27,25 | 30 menit | Tesla T4 |
| `small-ft-lr3e-5` | 1 | Dilatih | 241,7M | `3e-5` | 5 (ep 5) | 94,86 → 50,17 | 40,14 / 12,21 | 56,64 / 25,98 | 30 menit | Tesla T4 |
| `small-ft` | 1 | Dilatih | 241,7M | `1e-5` | 5 (ep 3) | 94,86 → 49,46 | 46,86 / 14,57 | 60,95 / 27,25 | *reused* (30 mnt) | Tesla T4 |
| `small-ft` | 2 | Dilatih | 241,7M | `1e-5` | 5 | 95,29 → 50,71 | 42,73 / 12,64 | 45,50 / 17,31 | 35 menit | Tesla T4 |
| `small-ft` | 3 | Dilatih | 241,7M | `1e-5` | 5 | 87,18 → 37,31 | 37,36 / 12,31 | 45,19 / 16,93 | 36 menit | Tesla T4 |
| `small-ft` | 4 | Dilatih | 241,7M | `1e-5` | 5 | 99,92 → 44,83 | 41,74 / 13,50 | 44,44 / 16,98 | 40 menit | Tesla T4 |
| `small-ft` | 5 | Dilatih | 241,7M | `1e-5` | 5 | 110,01 → 49,15 | 37,85 / 13,21 | 42,61 / 15,93 | 40 menit | Tesla T4 |

![Gambar 7.2. Kurva training loss small-ft (Fold 1–5) dan kurva validation WER pencarian learning rate](../report/figures/fig7_2_kurva_pelatihan.png)

Dari Gambar 7.2 dan Tabel 7.2 dapat diamati dua perilaku penting:
1. Pada `tiny-ft` yang membekukan *encoder* dan hanya berjalan 2 epoch, *learning rate* yang lebih agresif (`5e-5`) diperlukan agar bobot *decoder* konvergen dengan cepat (WER validasi turun ke 68,65% dibanding 75,13% pada `1e-5`).
2. Pada *full fine-tuning* `small-ft`, kurva *cross-entropy training loss* di kelima fold turun secara seragam dan mulus dari ~5,6 pada awal epoch 1 menuju ~0,12 pada akhir epoch 5. Namun, evaluasi pada *validation set* menunjukkan bahwa penurunan paling tajam terjadi pada **Epoch 1 hingga Epoch 3** (WER validasi Fold 1 turun dari 94,86% → 54,64% → 50,63% → **49,46%** pada Epoch 3), lalu mulai mengalami sedikit kenaikan (*mild overfitting* ke draf teks latih) pada Epoch 4 (50,71%) dan Epoch 5 (52,13%). Mekanisme `load_best_model_at_end=True` dengan metrik `eval_wer` terbukti efektif memilih *checkpoint* puncak sebelum *overfitting* berlanjut. Menarik dicatat bahwa secara *post-hoc* pada *test set* Fold 1, `lr=3e-5` mencapai WER `k05` 40,14%, tetapi `lr=1e-5` tetap dipilih secara disiplin mengikuti protokol ilmiah karena memiliki WER *validation* terendah (49,46% vs 50,17%).

### 7.4. Hasil pada Subset Bersih, Per Fold, dan Per Penutur

Pada evaluasi pendamping **Subset Bersih (2.592 ujaran)**, tren peringkat antarmode tidak berubah sama sekali dan seluruh model memperoleh penurunan kesalahan sekitar 0,7–1,6 poin persentase: `small-ft` mencapai **WER 40,72% / CER 12,65%** pada `k05` (dan 46,37% / 17,71% gabungan), sedangkan `tiny-ft` mencapai **WER 57,93% / CER 22,60%** pada `k05`. Konsistensi antara seluruh segmen *usable* (3.090) dan *subset bersih* (2.592) membuktikan bahwa peningkatan besar dari *fine-tuning* bukan artefak dari segmen rusak atau non-Jawa.

Distribusi WER per fold (Tabel 7.3) dan per penutur (**Gambar 7.3**, `report/figures/fig7_3_wer_per_penutur.png`) memperlihatkan bahwa peningkatan kinerja `small-ft` terjadi **pada seluruh 20 penutur tanpa terkecuali**:

**Tabel 7.3. Perbandingan WER (%) per fold pada data gabungan dan pada `k05`**

| Eksperimen | Fold 1 (Gab / `k05`) | Fold 2 (Gab / `k05`) | Fold 3 (Gab / `k05`) | Fold 4 (Gab / `k05`) | Fold 5 (Gab / `k05`) |
|---|---|---|---|---|---|
| `tiny-pretrained` | 108,32 / 102,88 | 98,37 / 99,76 | 98,24 / 97,06 | 97,78 / 98,02 | 97,57 / 95,63 |
| `base-pretrained` | 103,03 / 93,14 | 88,36 / 89,07 | 85,54 / 86,29 | 84,30 / 85,54 | 85,30 / 80,18 |
| `small-pretrained` | 107,47 / 106,38 | 96,08 / 97,47 | 93,88 / 92,08 | 90,18 / 90,08 | 94,46 / 83,66 |
| `tiny-ft` (CPU) | 75,28 / 60,66 | 62,44 / 58,97 | 63,07 / 51,07 | 64,36 / 63,86 | 62,39 / 56,33 |
| **`small-ft` (GPU)** | **60,95 / 46,86** | **45,50 / 42,73** | **45,19 / 37,36** | **44,44 / 41,74** | **42,61 / 37,85** |

![Gambar 7.3. Perbandingan WER (%) per penutur antara small-pretrained dan small-ft](../report/figures/fig7_3_wer_per_penutur.png)

Pada korpus `k05` (`S11`–`S20`), WER per penutur `small-ft` berkisar dari yang terbaik pada **`S12` (WER 23,39% / CER 6,41%)**, **`S19` (WER 27,83% / CER 7,16%)**, **`S11` (WER 31,45% / CER 8,28%)**, dan **`S15` (WER 33,96% / CER 11,70%)**, hingga tertinggi pada `S13` (54,95% / 18,40%) dan `S17` (52,24% / 16,09%). Sementara pada `k11` (`S01`–`S10`), sembilan dari sepuluh penutur berada pada rentang WER yang sempit (**43,73%–52,28%**), kecuali satu pencilan ekstrem yaitu **`S07` (WER 96,58% / CER 66,70%)** yang menyebabkan WER gabungan Fold 1 tampak jauh lebih tinggi (60,95%) dibanding Fold 2–5 (42,61%–45,50%).

### 7.5. Contoh Hasil Pengenalan Ucapan Lintas Model

Sesuai format wajib pada Spesifikasi Fase 2 Bagian 5.C, Tabel 7.4 menyajikan contoh hasil transkripsi model utama `small-ft` dibandingkan dengan referensi dan *baseline* `small-pretrained` / `tiny-ft` pada beragam penutur dari kedua korpus.

**Tabel 7.4. Contoh hasil pengenalan ucapan lintas penutur dan model (Spesifikasi §5C)**

| Audio / Ujaran | Model | Transkripsi Referensi (Ternormalisasi) | Prediksi Model (Ternormalisasi) | WER (%) | CER (%) |
|---|---|---|---|---|---|
| **S11_0002** (`k05`, L, *non-native*) | `small-pretrained`<br>`tiny-ft`<br>**`small-ft`** | `aku lair ing bandung tanggal rong puluh papat juni` | *(kosong)*<br>`aku lahir ing bandung tanggal rong puluh babat june`<br>**`aku lahir ing bandung tanggal rong puluh papat juni`** | 100,00<br>33,33<br>**11,11** | 100,00<br>8,00<br>**2,00** |
| **S13_0004** (`k05`, P, Solo, *native*) | `small-pretrained`<br>`tiny-ft`<br>**`small-ft`** | `eee aku ket cilik uripe ning klaten` | *(kosong)*<br>`aku kacili uripening latan`<br>**`eee aku ket dile uripe ning klaten`** | 100,00<br>85,71<br>**14,29** | 100,00<br>31,43<br>**8,57** |
| **S18_0003** (`k05`, P, Jogja, *native*) | `small-pretrained`<br>`tiny-ft`<br>**`small-ft`** | `omahku ono ing rt rol candran sidoarum godean sleman jogjakarta` | `dteag kcf z o b t d`<br>`omahku ono ing air terlalu tanuran siituarom ngutiyan seleman cuwi jakarta`<br>**`omaku ono ing erti roh tantaran cidwarom ngudian cileman jogjakarta`** | 100,00<br>80,00<br>**70,00** | 87,30<br>38,10<br>**23,81** |
| **S03_0002** (`k11` draf, L, Solo, *non-native*) | `small-pretrained`<br>`tiny-ft`<br>**`small-ft`** | `aku asline teko bengkulu sumatera tapi pas sma aku merantau nang solo jawa tengah` | *(kosong)*<br>`kuas li ne teko konggu sumatrat tapi pas sma aku merang tau nang solok jawa tengah`<br>**`aku asline tego bungkulu sumatra tapi pas sma aku merantau nang solo jawab tengah`** | 100,00<br>57,14<br>**28,57** | 100,00<br>17,28<br>**4,94** |
| **S07_0010** (`k11` draf, P, Timuran, *native*) | `small-pretrained`<br>`tiny-ft`<br>**`small-ft`** | `cedek lah ambik bantah bantah selatan` *(draf ASR salah tulis "pantai")* | `ne toeakgdb um tu p wu vir dc ee o oe`<br>`jidik lah mep penting penting selatan`<br>**`jedek lah ame pantai pantai selatan`** | 183,33<br>66,67<br>**66,67** | 83,78<br>45,95<br>**21,62** |

Contoh `S11_0002` memperlihatkan bahwa satu-satunya "kesalahan" `small-ft` (WER 11,11%, CER 2,00%) hanyalah perbedaan ejaan `lair` (referensi) vs `lahir` (prediksi). Lebih menarik lagi, pada `S07_0010` (`k11`), teks referensi draf ASR salah mentranskripsikan frasa *"pantai pantai selatan"* menjadi *"bantah bantah selatan"*; model `small-ft` kita justru berhasil mengenali kata yang benar secara semantik dan akustik (`jedek lah ame pantai pantai selatan`), tetapi dihukum memiliki WER 66,67% karena referensi draf `k11` belum dikoreksi manusia! Sebaliknya, contoh `S18_0003` menunjukkan kelemahan nyata model ketika berhadapan dengan deretan nama tempat mikro lokal (*Candran, Sidoarum, Godean*) yang tidak pernah muncul di data latih.

---

## 8. Analisis Kesalahan

Analisis kesalahan mendalam dijalankan secara otomatis menggunakan `src/analyze_errors.py` pada model terbaik `small-ft` dengan pembanding `small-pretrained` (`results/analysis/small-ft.md`), dan dirangkum secara visual pada **Gambar 8.1** (`report/figures/fig8_1_analisis_kesalahan.png`).

![Gambar 8.1. Analisis kesalahan small-ft: komposisi jenis error, pengaruh frekuensi kata OOV, dialek, dan durasi ujaran](../report/figures/fig8_1_analisis_kesalahan.png)

### 8.1. Komposisi Kesalahan dan Kata yang Sering Salah Dikenali

Sebagaimana terlihat pada Gambar 8.1(a), kesalahan pada `small-ft` didominasi oleh **substitusi kata**:
- Pada **`k05`** (WER 41,47%, CER 13,27%): tercatat **3.854 substitusi (82%)**, **420 penghapusan / delesi (9%)**, dan **434 penyisipan / insersi (9%)**.
- Pada **`k11`** (WER 53,25%, CER 24,28%): tercatat **4.752 substitusi (71%)**, **1.011 penghapusan (15%)**, dan **974 penyisipan (14%)**.

Rendahnya proporsi delesi dan insersi (masing-masing hanya 9% pada `k05`), disertai jurang yang lebar antara WER (41,47%) dan CER (13,27%), membuktikan bahwa model telah berhasil mendeteksi jumlah suku kata dan batas kata hampir secara tepat; mayoritas mutlak kesalahan berasal dari perbedaan ejaan beberapa huruf di dalam kata yang sama.

Ketika dibandingkan dengan `small-pretrained` (di mana 873 dari 922 ujaran `k05` membaik dan hanya 15 ujaran memburuk), kosakata inti dan kata fungsi Bahasa Jawa mengalami penurunan kesalahan yang dramatis setelah *fine-tuning*: pada `k05`, kata `aku` turun dari 357 salah menjadi 32 salah (dari 498 kemunculan), `ing` dari 129 → 12 (dari 137), `kanggo` dari 72 → 9 (dari 75), `lan` dari 192 → 41 (dari 276), `sing` dari 219 → 54 (dari 254), `ora` dari 107 → 26 (dari 118), dan `sinau` dari 55 → 7 (dari 60).

Sebaliknya, kata-kata yang paling sering salah dikenali pada `small-ft` terbagi menjadi tiga kelompok (Tabel 8.1):
1. **Partikel wacana dan kata fungsi pendek bervariasi vokal**: `ning` ↔ `neng` (40 kali di `k05`, 19 kali di `k11`), `yo` ↔ `ya` (31 kali di `k05`, 86 kali di `k11`), `sing` ↔ `seng` (26 kali gabungan), `wis` ↔ `wes` (36 kali gabungan), `kuwi` ↔ `kui` (23 kali gabungan), serta penghapusan *filler* lisan pendek seperti `eee` (15 delesi di `k05`), `ra` (13 delesi), dan `eh` (34 delesi di `k11`).
2. **Bentuk reduksi fonologis lisan vs bentuk utuh**: `trus` selalu ditulis model sebagai `terus` (salah 22 dari 22 kemunculan = 100% di `k05`), `crita` ditulis `cerita`, dan `mlaku` disisipi vokal epentetis menjadi `melaku` (11 kali).
3. **Interferensi pasangan kognat Jawa–Indonesia**: `dadi` ↔ `jadi` (16 kali di `k05`, 13 kali di `k11`) dan `soalnya` → `soale` (27 kali di `k11`), karena kedekatan akustik serta percampuran kedua bahasa di data latih.

**Tabel 8.1. Pasangan substitusi kata tersering pada `small-ft` (`results/analysis/small-ft.md`)**

| Peringkat | `k05`: Referensi → Prediksi | Frekuensi | `k11` (draf): Referensi → Prediksi | Frekuensi | Kategori Fenomena |
|---|---|---|---|---|---|
| 1 | `ning` → `neng` | 40 | `ya` → `yo` | 67 | Variasi vokal tinggi-tengah `i/e` & `a/o` |
| 2 | `yo` → `ya` | 20 | `yow` → `yo` | 48 | Artefak ejaan draf ASR `k11` (`yow`) |
| 3 | `dhewe` → `dewe` | 18 | `seng` → `sing` | 29 | Konsonan retrofleks `dh/d` & vokal `e/i` |
| 4 | `wis` → `wes` | 17 | `soalnya` → `soale` | 27 | Vokal `i/e` & sufiks Jawa `-e` vs `-nya` |
| 5 | `dadi` → `jadi` | 16 | `ne` → `nek` | 23 | Kognat Jawa–Indonesia & hentian glotal `-k` |
| 6 | `trus` → `terus` | 14 | `yo` → `ya` / `wes` → `wis` / `neng` → `ning` | 19 (masing-masing) | Reduksi gugus konsonan & variasi vokal |
| 7 | `eee` → `eh` / `sing` → `seng` | 13 | `lana` → `lan` | 16 | *Filler* jeda lisan & artefak draf `k11` |
| 8 | `bocah` → `puja` | 12 | `kayak` → `kaya` | 15 | Asimilasi bunyi / pelepasan `-k` akhir |
| 9 | `mlaku` → `melaku` / `dina` → `dino` | 11 | `jadi` → `dadi` / `kui` → `kuwi` | 13 | Epentesis pepet & ortografi baku vs fonetis |
| 10 | `kuwi` → `kui` / `ana` → `ono` | 10 | `ini` → `ki` | 13 | Semivokal `w` & ortografi `a` vs `o` |

### 8.2. Perbedaan Bahasa Lisan dan Bentuk Penulisan (Variasi Ortografi Jawa)

Tantangan paling khas pada ASR Bahasa Jawa adalah ketiadaan satu standar ejaan yang diikuti secara konsisten antara penulisan sastra/baku (misalnya pedoman ejaan Bahasa Jawa yang menulis vokal `[ɔ]` terbuka sebagai huruf `a` pada *dina*, *ana*, *uga*, serta membedakan konsonan retrofleks `dh` dan `th` dari dental `d` dan `t`) dan penulisan fonetis sehari-hari (*dino*, *ono*, *ugo*, *dewe*, *mesti*). Lebih jauh lagi, korpus `k05` cenderung memakai sebagian ejaan baku (`dhewe`, `dina`, `ana`, `ning`), sementara sebagian penutur dan korpus `k11` menulis secara fonetis (`dewe`, `yo`, `neng`, `wes`).

Skrip `src/analyze_errors.py` mendeteksi pasangan substitusi yang **identik setelah penyamaan aturan varian ejaan** (lafal sama atau hampir sama). Hasilnya pada `small-ft` sangat mencolok:
- Pada **`k05`**, tercatat **558 substitusi (14,5% dari seluruh substitusi kata!)** yang murni berupa perbedaan konvensi ejaan:
  - Variasi **`a/o`**: 222 kejadian (5,8%), contoh `yo`↔`ya`, `dina`→`dino`, `ana`→`ono`.
  - Variasi **`e/i`**: 171 kejadian (4,4%), contoh `ning`→`neng`, `wis`→`wes`, `sing`→`seng`, `pengin`→`pengen`.
  - Variasi **`o/u`**: 64 kejadian (1,7%), contoh `teros`→`terus`, `mung`→`mong`, `esuk`→`esok`.
  - Variasi retrofleks **`dh/d`**: 55 kejadian (1,4%), contoh `dhewe`→`dewe` (18), `kadhang`→`kadang` (7), `budal`→`budhal` (5).
  - Variasi **huruf ganda**: 33 kejadian (0,9%), contoh `awake`→`awakke`, `nggarap`→`ngarap`, `villa`→`vila`.
  - Variasi retrofleks **`th/t`**: 13 kejadian (0,3%), contoh `mesthi`→`mesti` (4), `kanthi`→`kanti`, `nyathet`→`nyatet`.
- Pada **`k11`**, tercatat **402 substitusi (8,5% dari seluruh substitusi)** dengan pola serupa (`ya`→`yo` 67 kali, `seng`→`sing` 29 kali, `kanggu`→`kanggo` 8 kali).

Artinya, sekitar **satu dari tujuh kesalahan substitusi pada `k05`** sebenarnya bukan kegagalan pengenalan bunyi oleh model, melainkan ketidakselarasan konvensi ortografi antara anotator data latih dan data uji.

### 8.3. Kesulitan Mengenali Kata Jarang (*Out-of-Vocabulary* / OOV)

Sebagaimana ditunjukkan pada Gambar 8.1(b), tingkat kesalahan kata referensi (substitusi + delesi) berbanding terbalik secara monotonik dan tajam terhadap frekuensi kemunculan kata tersebut pada data latih fold bersangkutan (Tabel 8.2).

**Tabel 8.2. Tingkat kesalahan kata menurut frekuensi kemunculan di data latih fold**

| Frekuensi Kata di Data Latih Fold | Jumlah Kata Uji `k05` | Tingkat Salah `k05` (`tiny-ft` → `small-ft`) | Jumlah Kata Uji `k11` | Tingkat Salah `k11` (`tiny-ft` → `small-ft`) |
|---|---|---|---|---|
| **0 kali / tidak ada di data latih (OOV)** | 1.790 kata (15,8%) | 91,3% → **66,3%** | 2.468 kata (19,5%) | 93,2% → **76,0%** |
| **1 – 5 kali (jarang)** | 1.902 kata (16,8%) | 71,3% → **46,5%** | 2.108 kata (16,7%) | 78,4% → **53,2%** |
| **6 – 50 kali (menengah)** | 4.019 kata (35,4%) | 46,1% → **34,9%** | 3.734 kata (29,5%) | 56,6% → **41,2%** |
| **> 50 kali (sering)** | 3.643 kata (32,1%) | 30,4% → **22,0%** | 4.341 kata (34,3%) | 39,8% → **28,3%** |

Tiga hal penting terungkap dari analisis OOV ini:
1. Proporsi kata OOV pada korpus ucapan spontan sangat tinggi (**15,8% dari total token kata `k05` dan 19,5% pada `k11`**) karena morfologi aglutinatif Bahasa Jawa yang kaya akan afiksasi dan klitik (`ngrungokke`, `nyiapake`, `panganane`, `sakbanjure`) serta kemunculan nama diri, nama daerah mikro (`Candran`, `Sidoarum`, `Godean`), dan istilah teknis kuliah (`koas`, `sipil`, `paud`, `basecamp`).
2. Kata OOV memiliki tingkat salah tiga kali lipat lebih tinggi dibanding kata sering (**66,3% vs 22,0%** pada `k05`).
3. Kapasitas prapelatihan multibahasa `whisper-small` yang di-*fine-tune* penuh memberikan keunggulan generalisasi sub-kata yang jauh lebih baik dibanding `tiny-ft`: pada kata OOV murni yang belum pernah dilihat saat *fine-tuning*, `small-ft` masih mampu menebak benar **33,7% kata OOV** di `k05` (tingkat salah 66,3%), jauh melampaui `tiny-ft` yang gagal pada 91,3% kata OOV.

### 8.4. Pengaruh Variasi Dialek dan Ketidakseimbangan Distribusi Dialek

Gambar 8.1(c) dan Tabel 8.3 memperlihatkan kinerja model menurut kelompok dialek penutur, baik secara gabungan maupun dipisah per korpus untuk menghindari bias kualitas transkripsi `k11`.

**Tabel 8.3. Perbandingan WER dan CER `small-ft` menurut kelompok dialek penutur**

| Kelompok Dialek | Ujaran Gabungan | WER `small-pretrained` (%) | WER `small-ft` Gabungan (%) | Rincian `k05` (WER / CER %) | Rincian `k11` draf (WER / CER %) |
|---|---|---|---|---|---|
| **Tidak dirinci** (`S11`, `S12`) | 166 | 83,35 | **28,27** | **28,27 / 7,57** (166 uj.) | - |
| **Solo-Jogja (Mataraman)** | 1.443 | 97,68 | **45,51** | **45,03 / 14,92** (668 uj.) | **46,57 / 16,49** (775 uj.) |
| **Semarangan** (`S02`, `S06`) | 283 | 95,23 | **51,07** | - | **51,07 / 20,55** (283 uj.) |
| **Campuran** (`S09`) | 67 | 85,19 | **52,28** | - | **52,28 / 27,18** (67 uj.) |
| **Timuran** (`S01`, `S07`, `S08`, `S10`, `S14`) | 1.131 | 100,05 | **56,12** | **40,86 / 12,76** (88 uj., `S14`) | **58,85 / 31,23** (1.043 uj.) |

Terlihat adanya **ketimpangan distribusi dialek** pada dataset gabungan: dialek **Solo-Jogja (Mataraman)** menyumbang 10 dari 20 penutur (6 dari 10 penutur `k05`), sedangkan Semarangan hanya 2 penutur dan seluruhnya berada di `k11`. Pada korpus `k11`, dialek **Timuran** mencatat WER tertinggi (58,85%, CER 31,23%) dibanding Solo-Jogja (46,57%, CER 16,49%) dan Semarangan (51,07%, CER 20,55%). Dua faktor bekerja secara bersamaan: (1) kosakata khas Suroboyoan/Timuran (seperti *ambik/ame*, *lek*, *mari*, *arek*, *kon*, *gak*) lebih jarang muncul di data latih yang didominasi Mataraman dari `k05`, dan (2) kelompok Timuran `k11` mencakup penutur `S07` (527 segmen pendek draf ASR berkualitas rendah dengan WER 96,58%). Ketika `S07` dikeluarkan atau ketika melihat penutur Timuran pada `k05` (`S14`, WER 40,86% / CER 12,76%) serta `S01` (`k11`, WER 45,92%), model sebenarnya mampu mengenali dialek Timuran secara kompetitif, namun tetap memerlukan penambahan penutur Timuran dan Semarangan agar representasi kosakata regional lebih seimbang.

### 8.5. Pengaruh Penutur, Status Penutur, dan Gender

1. **Pengaruh Status Penutur (*Native* vs *Non-Native* vs *Heritage*)**: Secara mengejutkan, penutur **non-native mencatat WER lebih rendah** dibanding penutur *native*, baik secara gabungan (`non-native` 39,63%, `heritage` 43,73%, `native` 49,75%) maupun di dalam masing-masing korpus (`k05`: `non-native` **28,27% / CER 7,57%** vs `native` **44,58% / CER 14,68%**; `k11`: `heritage` `S05` **43,73%**, `non-native` **51,66%**, `native` **54,79%**). Fenomena ini memiliki penjelasan fonetik dan leksikal yang logis: penutur *non-native* (`S11`, `S12`, `S03`, `S09`) dan *heritage* (`S05`) berbicara dengan tempo artikulasi yang lebih perlahan dan hati-hati, menggunakan kosakata dasar ngoko yang berfrekuensi tinggi di data latih, serta memiliki intonasi dan realisasi fonem yang lebih dekat ke Bahasa Indonesia standar (yang sangat dikuasai oleh model dasar Whisper). Sebaliknya, penutur *native* berbicara spontan dengan tempo cepat, reduksi suku kata (`ora` → `ra`, `terus` → `trus`, `bocah` → `cah`), dan idiom daerah yang kaya (banyak menjadi OOV).
2. **Pengaruh Gender**: Penutur laki-laki menghasilkan WER lebih rendah daripada perempuan pada `small-ft` (**42,80% vs 53,13%** gabungan). Namun pemeriksaan per penutur menunjukkan kesenjangan ini sebagian besar disebabkan oleh penutur `S07` (perempuan, 527 ujaran, WER 96,58%) di `k11` serta hadirnya `S11` dan `S12` (*non-native* ber-WER 23–31%) di kelompok laki-laki `k05`; sementara penutur perempuan `S19` di `k05` justru meraih WER terbaik kedua di seluruh korpus (**27,83%**, CER 7,16%).

### 8.6. Pengaruh *Noise*, Kejadian Rekaman, Durasi Ujaran, Campur Kode, dan Halusinasi Decoding

1. **Pengaruh *Noise* dan Kejadian Khusus (`event`)**:
   - Pada `k05`, ujaran bersih tanpa label kejadian memiliki WER **40,95% (CER 12,99%)**. Ujaran yang mengalami gangguan artikulasi langsung—yakni **`napas/batuk/tawa` (WER 59,69%, CER 20,93%)** dan **`tidak jelas/terpotong` (`[UNCLEAR]`/`[TRUNCATED]`, WER 55,83%, CER 21,56%)**—mengalami lonjakan kesalahan hampir 15–19 poin persentase. Menariknya, segmen berlabel `noise latar/musik/hewan` ringan pada `k05` (28 ujaran) masih dikenali dengan sangat baik (WER 32,31%), mengonfirmasi ketahanan representasi akustik Whisper terhadap *background noise* stasioner selama ucapan utama tidak terpotong.
   - Pada `k11`, segmen dengan `catatan masalah ASR/hening` memiliki WER tertinggi kedua (**62,16%, CER 40,06%**), termasuk kasus ekstrem `S06_0070` (durasi 27,84 detik, WER **556%**) di mana draf referensi ASR Fase 1 mengalami kegagalan halusinasi (`nah terus terus terus...` 8 kali), sedangkan `small-ft` justru berhasil mentranskripsikan isi audio sebenarnya tentang makanan khas Semarang *bandeng presto*!
2. **Pengaruh Durasi Ujaran**: Gambar 8.1(d) menunjukkan pola kurva-U yang jelas: segmen sangat pendek **`< 1 s`** memiliki WER paling buruk (**64,26%** gabungan; **90,00%** pada `k05`) diikuti segmen pendek **`1–3 s` (58,30%)**, sementara performa puncak dicapai pada segmen berdurasi ideal **`3–10 s` (WER 42,79%)** dan **`>= 10 s` (WER 44,87%, atau 38,51% pada `k05`)**. Karena *encoder* Whisper selalu melakukan *zero-padding* ke jendela 30 detik, segmen `< 1` detik tidak menyediakan konteks koartikulasi maupun konteks kalimat yang cukup bagi *decoder*, sehingga rentan memicu tebakan kata yang meleset.
3. **Pengaruh Campur Kode (*Code-Switching* pada `k11`)**: Ujaran murni berlabel `Jawa` memiliki WER **52,58% (CER 23,64%)**, lebih baik dibandingkan `Campur (Jawa-Indonesia)` (**56,34%, CER 28,79%**), `Indonesia` murni (**57,78%**), dan `Inggris` (**61,76%**). Ketika prefix decoder dikunci ke `<|jw|>` dan model di-*fine-tune* pada ortografi Jawa, kata bahasa Inggris atau Indonesia sering diadaptasi secara fonetis ke ejaan Jawa (misalnya `basecamp` pada `S07_0189` diprediksi menjadi `base game`, dan `programming` diadaptasi menjadi `programing`).
4. **Kegagalan Decoding dan Halusinasi**: Sebelum *fine-tuning*, `small-pretrained` mengalami kegagalan *decoding* parah berupa **1.337 prediksi kosong** (396 di `k05` dan 941 di `k11`). Setelah *fine-tuning* (`small-ft`), prediksi kosong turun menjadi **0 di kedua korpus**. Kasus penyisipan berlebih (*runaway insertions* di mana $I_w > N_w$) hampir hilang sepenuhnya pada `k05` (**hanya 1 ujaran** dari 922 ujaran), sementara pada `k11` masih tercatat 71 ujaran (menyumbang 28% dari seluruh insersi `k11`) yang sebagian besar bukan halusinasi model kita, melainkan segmen di mana referensi draf ASR Fase 1 terpotong/kehilangan klausa sementara audio aslinya masih memuat ucapan lanjutan penutur (seperti `S06_0070` dan `S01_0060`).

---

## 9. Kesimpulan dan Keterbatasan

### 9.1. Kesimpulan

Berdasarkan perancangan sistem, dua belas skenario eksperimen, dan evaluasi *5-fold speaker-independent cross-validation* yang telah dilakukan, dapat ditarik lima kesimpulan utama:
1. **Keberhasilan Pembangunan Sistem ASR Bahasa Jawa Berbasis Whisper**: Sistem *end-to-end* mulai dari penyatuan manifest dua korpus (20 penutur, 3.090 segmen *usable*, 196,0 menit bertranskripsi), *preprocessing* sinyal di memori, normalisasi teks lintas konvensi, pelatihan, inferensi *resumable*, evaluasi mandiri Levenshtein DP, hingga aplikasi demonstrasi Web Gradio dan CLI berhasil diimplementasikan secara utuh dan *reproducible*.
2. **Lompatan Kinerja Signifikan Melalui *Fine-Tuning***: Model Whisper *pretrained* tanpa adaptasi belum mampu mengenali ucapan spontan Bahasa Jawa secara memadai (WER `k05` berkisar 86,89%–98,72%, dengan 1.337 prediksi kosong pada `small-pretrained`). Melalui *full fine-tuning* `openai/whisper-small` selama 5 epoch dengan $\text{LR} = 10^{-5}$ di GPU Tesla T4 (`small-ft`), **WER pada korpus acuan `k05` turun drastis sebesar 52,50 poin persentase menjadi 41,47% (rata-rata fold 41,31% ± 3,48%) dan CER turun menjadi 13,27%**, serta menghilangkan prediksi kosong sepenuhnya menjadi 0.
3. **Efektivitas Adaptasi Ringan pada Perangkat CPU Terbatas**: Membekukan *encoder* dan hanya melatih *decoder* `openai/whisper-tiny` (29,6M parameter) selama 2 epoch dengan $\text{LR} = 5 \times 10^{-5}$ (`tiny-ft`) hanya membutuhkan **~2 menit per fold di CPU**, namun mampu memangkas WER `k05` dari 98,72% menjadi **58,64%** (CER 23,17%), membuktikan solusi praktis untuk keterbatasan perangkat keras lokal.
4. **Pengaruh Preprocessing dan Strategi Decoding**: Normalisasi puncak amplitudo ke −3,0 dBFS memperbaiki CER secara konsisten (~0,6 poin persentase), sedangkan *beam search* lebar 5 pada model *pretrained* memperbaiki CER pada segmen panjang (`k05`) namun memicu lonjakan halusinasi insersi pada segmen pendek (`k11`) serta meningkatkan beban komputasi hampir 3 kali lipat dibanding *greedy decoding* dengan `no_repeat_ngram_size=3`.
5. **Sumber Utama Kesalahan Pengenalan Ucapan Bahasa Jawa**: Sebanyak 82% kesalahan `small-ft` pada `k05` berupa substitusi kata (bukan delesi/insersi), di mana **14,5% dari seluruh substitusi tersebut semata-mata merupakan variasi ejaan bunyi yang sama** (`a/o`, `e/i`, `dh/d`, `th/t`, huruf ganda). Faktor penyumbang kesalahan terbesar berikutnya adalah tingginya kata jarang/OOV (tingkat salah 66,3% vs 22,0% pada kata sering), durasi potongan segmen yang terlalu pendek (`< 3` detik), ketimpangan jumlah penutur dialek Timuran dan Semarangan, serta gangguan artikulasi seperti tawa/batuk dan ujaran terpotong.

### 9.2. Keterbatasan Sistem dan Evaluasi

1. **Status Draf Transkripsi `corpus_k11` dan Konvensi Belum Seragam**: Transkripsi `k11` masih berasal dari draf ASR Fase 1 yang belum dikoreksi manusia (mengandung kesalahan kata dan halusinasi referensi seperti `bantah` untuk *pantai* atau pengulangan `terus` pada `S06_0070`), sementara status review `k05` juga tidak terdokumentasi rinci dan konvensi ejaan vokal `a/o` antarpenutur belum dibakukan. Hal ini tidak hanya mendistorsi skor evaluasi `k11`, tetapi juga memasukkan *noisy labels* ke dalam data latih setiap fold.
2. **Ukuran Korpus dan Ketimpangan Dialek**: Total data latih per fold hanya ~136–141 menit dari 14 penutur dan didominasi oleh dialek Solo-Jogja/Mataraman (10 dari 20 penutur), sehingga kosakata khas dialek Jawa Timuran dan Semarangan kurang terwakili.
3. **Granularitas Segmen Pendek**: Rata-rata durasi segmen `k11` hanya 2,65 detik (258 segmen gabungan `< 1` detik), jauh di bawah konteks akustik optimal 30 detik pada *encoder* Whisper.
4. **Ukuran Sampel Penutur per Fold dan Pemilihan Hyperparameter**: Setiap fold hanya memiliki 4 penutur uji dan 2 penutur validasi sehingga simpangan baku antar-fold dipengaruhi penutur pencilan (`S07`). Selain itu, pemilihan *learning rate* pada *validation set* Fold 1 menimbulkan sedikit irisan informasi terhadap penutur uji Fold 2.

---

## 10. Saran Perbaikan

Untuk pengembangan sistem ASR Bahasa Jawa pada tahap berikutnya, direkomendasikan enam langkah perbaikan konkret:
1. **Verifikasi Manusia (*Human Review*) dan Pembakuan Pedoman Ortografi Transkripsi**: Melakukan koreksi manual penuh terhadap transkripsi `corpus_k11` (khususnya penutur `S07`, `S06_0070`, dan segmen berlabel masalah ASR), lalu melatih ulang model. Arsitektur kode repositori ini telah disiapkan sehingga pembaruan transkripsi cukup diikuti eksekusi ulang `build_manifest.py`, `normalize_text.py`, dan pelatihan tanpa mengubah struktur *split*. Selain itu, penyusunan kamus padanan ejaan kanonik (atau pelaporan metrik pendamping *orthography-tolerant WER* yang menyetarakan varian sah `a/o`, `dh/d`, `th/t`) akan memisahkan kesalahan akustik sejati dari perbedaan gaya penulisan.
2. **Penggabungan Segmen Berurutan (*Utterance Concatenation / Context Packing*)**: Menggabungkan segmen-segmen pendek berurutan dari penutur dan berkas yang sama hingga mendekati durasi 10–25 detik saat pelatihan dan evaluasi. Langkah ini akan mengurangi proporsi *zero-padding* 30 detik secara drastis sekaligus memberi konteks kalimat yang jauh lebih kaya bagi *decoder* Whisper.
3. **Penyeimbangan Korpus Antardialek dan Augmentasi Akustik (*SpecAugment*)**: Menambah rekaman penutur asli dialek Jawa Timuran (Suroboyoan/Malangan), Semarangan, serta Banyumasan (*Ngapak*), dikombinasikan dengan teknik *SpecAugment* (*time/frequency masking* pada *log-Mel spectrogram*) untuk menekan *overfitting* sesudah Epoch 3.
4. **Eksplorasi *Parameter-Efficient Fine-Tuning* (LoRA) pada Model Lebih Besar**: Menerapkan *Low-Rank Adaptation* (LoRA / QLoRA) pada `openai/whisper-medium` (769M) atau `openai/whisper-large-v3-turbo` (809M) sehingga model berkapasitas kosakata multilinguistik lebih besar dapat dilatih di GPU T4 16 GB tanpa melampaui batas memori maupun mengalami *catastrophic forgetting* pada istilah *code-switching* Indonesia/Inggris.
5. **Penerapan *Nested Cross-Validation* atau *Validation Split* Terpisah untuk Hyperparameter**: Memilih *learning rate* di dalam *inner loop* khusus setiap fold jika anggaran komputasi memungkinkan, agar tidak ada irisan sama sekali antara penutur pemilih *hyperparameter* dan penutur uji di fold mana pun.
6. **Penanganan *Code-Switching* Dinamis**: Menghindari penguncian keras token `<|jw|>` pada ujaran campuran atau melatih model tanpa memaksa satu token bahasa tunggal ketika terdeteksi peralihan kode ke Bahasa Indonesia/Inggris.

---

## 11. Referensi

1. Radford, A., Kim, J. W., Xu, T., Brockman, G., McLeavey, C., & Sutskever, I. (2022). *Robust Speech Recognition via Large-Scale Weak Supervision*. arXiv preprint arXiv:2212.04356 (`https://arxiv.org/abs/2212.04356`).
2. Gandhi, S. (2022). *Fine-Tune Whisper For Multilingual ASR with Transformers*. Hugging Face Blog (`https://huggingface.co/blog/fine-tune-whisper`).
3. Wolf, T., Debut, L., Sanh, V., Chaumond, J., Delangue, C., Moi, A., ... & Rush, A. M. (2020). *Transformers: State-of-the-Art Natural Language Processing*. Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing: System Demonstrations, 38–45 (`https://huggingface.co/docs/transformers/model_doc/whisper`).
4. Paszke, A., Gross, S., Massa, F., Lerer, A., Bradbury, J., Chanan, G., ... & Chintala, S. (2019). *PyTorch: An Imperative Style, High-Performance Deep Learning Library*. Advances in Neural Information Processing Systems (NeurIPS), 32.
5. Abid, A., Abdalla, A., Abid, A., Khan, D., Alfozan, A., & Zou, J. (2019). *Gradio: Hassle-Free Sharing and Testing of ML Models in the Wild*. arXiv preprint arXiv:1906.02569 (`https://www.gradio.app`).
6. Lestari, D. (2026). *Feature Extraction & Automatic Speech Recognition* [Slide Kuliah]. IF4071 Pemrosesan Ucapan, Sekolah Teknik Elektro dan Informatika, Institut Teknologi Bandung.
7. Hoesen, D. (2026). *Rekayasa Fitur Ucapan* [Slide Kuliah]. IF4071 Pemrosesan Ucapan, Sekolah Teknik Elektro dan Informatika, Institut Teknologi Bandung.
8. Novitasari, S., Tjandra, A., Sakti, S., & Nakamura, S. (2020). *Cross-lingual Machine Speech Chain for Javanese, Sundanese, Balinese, and Bataks Speech Recognition and Synthesis*. Proceedings of the 1st Joint Workshop on SLTU and CCURL, ELRA, 131–138.
9. Wibawa, J. A. E., Sarin, S., Li, C., Pipatsrisawat, K., Sodimana, K., Kjartansson, O., ... & Ha, L. (2018). *Building Open Javanese and Sundanese Corpora for Multilingual Text-to-Speech*. Proceedings of the Eleventh International Conference on Language Resources and Evaluation (LREC 2018), ELRA (`https://aclanthology.org/L18-1255`).
10. Arisaputra, P., Handoyo, A. T., & Zahra, A. (2024). *XLS-R Deep Learning Model for Multilingual ASR on Low-Resource Languages: Indonesian, Javanese, and Sundanese*. Bina Nusantara University.

---

## 12. Tautan Repositori, Penyimpanan Model, dan Pembagian Tugas

### 12.1. Tautan Repositori dan Aset Tugas Besar

Sesuai Spesifikasi Bagian 6.2, 6.3, dan 6.4 butir 12, seluruh kode sumber, berkas konfigurasi, dokumentasi pembagian dataset, hasil prediksi, evaluasi, dan laporan dikelola pada tautan berikut:
- **Repositori Utama Tugas Besar Fase 2 (Source Code, Split, Hasil Evaluasi, Demo)**:  
  `https://github.com/jonathankenan/korpus-asr-jawa-whisper`
- **Repositori Korpus Suara Fase 1 Kelompok 11 (`corpus_k11`, commit `7f1c3ef`)**:  
  `https://github.com/rlukassa/Korpus_Bahasa_Jawa`
- **Repositori Korpus Suara Fase 1 Kelompok 5 (`corpus_k05`, rilis `v1.1-koreksi`, commit `20047ca`)**:  
  `https://github.com/angelinaefrina/Korpus_Bahasa_Jawa`
- **Model Pretrained Pembanding (Hugging Face Hub, Apache-2.0)**:  
  `https://huggingface.co/openai/whisper-tiny`, `https://huggingface.co/openai/whisper-base`, dan `https://huggingface.co/openai/whisper-small` (revisi terkunci pada `configs/models.yaml`).
- **Tautan Penyimpanan Bobot Model Hasil Fine-Tuning (`small-ft` & `tiny-ft`)**:  
  `[ISI TAUTAN GOOGLE DRIVE / HUGGING FACE MODEL HASIL PELATIHAN DI SINI SEBELUM DIKUMPULKAN]` *(Bobot berukuran ~967 MB per fold untuk `whisper-small` tidak di-commit langsung ke Git; tersimpan di folder Google Drive `/MyDrive/whisper-jv/models/` dari eksekusi `notebooks/finetune_gpu.ipynb`).*

### 12.2. Pembagian Tugas dalam Kelompok

Seluruh anggota kelompok membaca referensi utama, memahami cara kerja keseluruhan arsitektur sistem serta hasil eksperimen, dan berkontribusi sesuai pembagian tanggung jawab pada Tabel 12.1.

**Tabel 12.1. Pembagian tanggung jawab anggota kelompok (Spesifikasi §7)**

| Anggota Kelompok (NIM) | Tanggung Jawab Utama |
|---|---|
| **Danendra Shafi Athallah** (13523136) | Membaca dan memahami referensi; koordinasi kelompok dan lintas kelompok (Kelompok 5), penyatuan korpus (`src/build_manifest.py`), audit kualitas manifest, dan perancangan strategi *5-fold speaker-independent split* (`src/make_splits.py`, `data/DATASET.md`). |
| **Jonathan Kenan Budianto** (13523139) | Membaca dan memahami referensi; perancangan arsitektur repositori, implementasi pemuatan & *preprocessing* sinyal audio di memori (`src/audio.py`, `src/preprocess_audio.py`), normalisasi teks Bahasa Jawa (`src/normalize_text.py`), dan utilitas model Whisper (`src/model.py`). |
| **Jovandra Otniel Pangalambok Siregar** (13523141) | Membaca dan memahami referensi; integrasi program *end-to-end*, aplikasi demonstrasi Web Gradio & CLI (`demo/app.py`), dokumentasi teknis (`README.md`, `docs/MODEL.md`), penyusunan Laporan Tugas Besar Fase 2, dan materi presentasi/demonstrasi. |
| **Muhammad Farrel Wibowo** (13523153) | Membaca dan memahami referensi; implementasi pipa *fine-tuning* (`src/train.py`), inferensi & strategi *decoding* (`src/infer.py`), orkestrasi konfigurasi eksperimen CPU & GPU Colab/Tesla T4 (`configs/*.yaml`, `src/run_experiments.py`, `notebooks/finetune_gpu.ipynb`). |
| **Lukas Raja Agripa** (13523158) | Membaca dan memahami referensi; implementasi algoritma evaluasi mandiri Levenshtein WER/CER (`src/evaluate.py`), pengembangan modul analisis kesalahan linguistik/OOV/dialek (`src/analyze_errors.py`), serta pembuatan visualisasi grafik evaluasi (`report/figures/`). |
