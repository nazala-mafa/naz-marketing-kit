---
status: partly-verified
checked: 2026-12-23
source: Obsidian Vault/ai/Model (Small language model, Open-weight, Model, Model reasoning)
---

# Model Besar atau Kecil? Cara Memilih untuk Tugas Sempit

**Pembaca:** developer atau tim kecil yang sedang memilih model untuk satu fitur AI, misalnya klasifikasi atau ekstraksi teks berbahasa Indonesia.
**Inti:** untuk tugas sempit yang berulang, uji small language model (SLM) lebih dulu sebelum memakai model besar.
**Nilai sendiri:** belum ada. Rencananya uji satu tugas berbahasa Indonesia, lihat [Uji yang direncanakan](#uji-yang-direncanakan).

Angka dalam kurung, misalnya [4], menunjuk nomor baris di tabel klaim.

## Poin utama

1. **Masalah: model besar mudah jadi pilihan bawaan**
   - Menurut saya, pilih model dari tugasnya, bukan dari ukurannya. [1]
   - Kalau aturannya pasti (hitung pajak, validasi format), saran saya pakai kode biasa, tanpa model. [2]

2. **Penjelasan: apa itu SLM**
   - Tidak ada batas ukuran yang baku. Survei memakai batas atas yang berbeda, sekitar 5 sampai 10 miliar parameter atau lebih. [3]
   - Salah satu cara membuatnya adalah distilasi: model kecil belajar meniru keluaran model besar. [4]
   - Kuantisasi menurunkan presisi bobot supaya hemat memori, dengan risiko akurasi turun. [5]
   - Lebih hemat biaya dan bisa jalan di ponsel atau desktop. Data bisa tetap lokal jika dijalankan di perangkat. [6] [7]

3. **Bukti: seberapa jauh bedanya untuk bahasa Indonesia**
   - Di tabel SEA-HELM, Gemma 9B yang dituning untuk Asia Tenggara mendapat 65,1. Versi tanpa tuning itu 62,7 dan GPT-4o 74,5. [8]
   - Artinya tuning membantu, tapi selisih sekitar 9 poin masih ada. Angka ini hanya berlaku untuk model yang diuji di sana.

4. **Batasan: kapan tidak memakai SLM**
   - Penalaran dan matematika cenderung lebih lemah, walau selisihnya mengecil. [9]
   - Soal banyak langkah seperti perencanaan lebih cocok untuk model reasoning. [10]
   - Lisensi model bisa membatasi pemakaian. Baca sebelum memilih. [11]
   - Menjalankan sendiri berarti perangkat keras, pemeliharaan, dan keamanan jadi tanggungan sendiri. [12]

5. **Keputusan dan langkah berikutnya** [13] [14]

   | Kebutuhan | Saran |
   | --- | --- |
   | Aturan pasti | Kode biasa |
   | Klasifikasi atau ekstraksi, offline, volume tinggi | Uji SLM dulu |
   | Banyak langkah | Model reasoning |
   | Belum ada syarat privasi atau volume besar | Mulai dari API |

   - Kumpulkan contoh nyata, termasuk kasus sulit, dan tetapkan batas mutu sebelum menguji.
   - Uji SLM dan model besar dengan masukan yang sama, lalu pilih yang paling ringan yang lolos batas mutu.
   - Model kecil bukan versi murah untuk semua hal. Ia cocok kalau tugasnya sempit dan hasilnya bisa diperiksa.

## Uji yang direncanakan

- [ ] Tugas: satu klasifikasi atau ekstraksi berbahasa Indonesia, sekitar 20 contoh.
- [ ] Model: satu SLM dan satu model besar (belum dipilih), beserta lisensi SLM-nya.
- [ ] Catat: jawaban benar, biaya, dan waktu respons.

Dengan 20 contoh, hasilnya hanya ilustrasi, bukan bukti umum. Sebutkan itu di artikel.

## Tabel klaim

| # | Klaim | Sumber | Status |
| --- | --- | --- | --- |
| 1 | Model dipilih dari tugasnya | Saran sendiri | Opinion |
| 2 | Aturan pasti cukup pakai kode biasa | Catatan Obsidian | Opinion |
| 3 | Tidak ada batas baku ukuran SLM | [S1](https://arxiv.org/html/2501.05465v1), [S2](https://arxiv.org/html/2409.15790v1), [S3](https://arxiv.org/html/2411.03350v2) | Supported |
| 4 | Distilasi: model kecil meniru keluaran model besar | [S3](https://arxiv.org/html/2411.03350v2), [Hinton dkk.](https://arxiv.org/abs/1503.02531) | Supported |
| 5 | Kuantisasi hemat memori dengan risiko akurasi turun | [Hugging Face](https://huggingface.co/docs/transformers/quantization/concept_guide) | Supported |
| 6 | SLM lebih hemat biaya, bisa jalan di ponsel atau desktop | [S2](https://arxiv.org/html/2409.15790v1), [S3](https://arxiv.org/html/2411.03350v2) | Supported |
| 7 | Menjalankan di perangkat menjaga data tetap lokal | [S3](https://arxiv.org/html/2411.03350v2) | Supported |
| 8 | Skor bahasa Indonesia: 65,1 / 62,7 / 74,5 | [SEA-HELM](https://arxiv.org/html/2502.14301v2), tabel 2 | Supported |
| 9 | Penalaran dan matematika SLM cenderung lebih lemah, selisihnya mengecil | [S2](https://arxiv.org/html/2409.15790v1), [S3](https://arxiv.org/html/2411.03350v2) | Supported |
| 10 | Model reasoning cocok untuk soal banyak langkah | [OpenAI](https://developers.openai.com/api/docs/guides/reasoning-best-practices) (masih menyebut model lama) | Supported |
| 11 | Lisensi model bisa membatasi pemakaian | [Gemma Terms](https://gemma.ai/resources/terms/) (contoh Gemma, tidak berlaku untuk Gemma 4) | Supported |
| 12 | Menjalankan sendiri menambah tanggungan perangkat keras, pemeliharaan, keamanan | Catatan Obsidian | Opinion |
| 13 | Pilihan per kebutuhan (tabel di poin 5) | Saran sendiri | Opinion |
| 14 | Uji dengan masukan yang sama, pilih yang paling ringan yang lolos | [OpenAI](https://developers.openai.com/api/docs/guides/model-selection) untuk bagian ini; mengumpulkan contoh dan menetapkan batas di awal adalah saran sendiri | Partly |

**Belum dibaca penuh:** S1, S2, S3, dan SEA-HELM. Domain `gemma.ai` belum dikonfirmasi milik Google; cek sebelum dikutip.

## Skor: 6 / 7, belum lolos

| Pertanyaan | Nilai |
| --- | --- |
| Pembaca dan masalahnya disebut | 1 |
| Inti satu kalimat dengan posisi | 1 |
| Semua poin mendukung inti | 1 |
| Semua klaim punya sumber atau ditandai | 1 |
| Ada nilai sendiri (wajib) | 0 |
| Ada batasan | 1 |
| Pembaca bisa memutuskan sesuatu | 1 |
