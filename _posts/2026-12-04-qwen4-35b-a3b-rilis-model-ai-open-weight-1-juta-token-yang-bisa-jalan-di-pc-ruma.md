---
layout: post
title: 'Qwen4-35B-A3B Rilis: Model AI Open-Weight 1 Juta Token yang Bisa Jalan di PC Rumah'
date: 2026-12-04 11:59:36 +0700
category: ai
categories:
- ai
excerpt: Alibaba akhirnya merilis Qwen4-35B-A3B pada 4 Desember 2026 — model AI open-weight pertama dari keluarga Qwen 4 dengan konteks 1 juta token, input teks, gambar, dan video, yang bisa dijalankan di PC sendiri berkat lisensi Apache 2.0.
cover: qwen4-pc-local
video: https://www.youtube.com/watch?v=Q33awtD7yh8
author: kasibat
---

Komunitas AI open-source akhirnya mendapat kabar yang ditunggu-tunggu. Pada 4 Desember 2026, tim Qwen dari Alibaba merilis Qwen4-35B-A3B — model AI open-weight pertama dari keluarga Qwen 4 — dan langsung bisa diunduh gratis di Hugging Face. Yang bikin heboh: model ini membawa konteks 1 juta token, bisa membaca teks, gambar, dan video, tapi tetap ringan enough untuk dijalankan di komputer sendiri.

## Apa itu Qwen4-35B-A3B?

Qwen4-35B-A3B adalah model multimodal berarsitektur Mixture-of-Experts (MoE). Total parameternya sekitar 35 miliar, tapi hanya sekitar 3,8 miliar yang aktif untuk setiap token yang diproses — jadi komputasinya jauh lebih hemat daripada ukurannya. Di balik layar ada 256 expert yang dipilih 8 per token, plus tabel embedding n-gram sekitar 20,5 miliar parameter dan modul multi-token prediction 2 miliar parameter. Arsitekturnya memadukan Gated DeltaNet (linear attention) dengan Qwen Sparse Attention, dan kombinasi inilah yang memungkinkan jendela konteks native 1.048.576 token. Lisensinya Apache 2.0, alias bebas dipakai, termasuk untuk keperluan komersial.

## Kenapa rilis ini bikin ramai?

Ceritanya sudah panas jauh sebelum rilis. Sejak Qwen4-Max diluncurkan 16 November 2026, versi flagship itu hanya tersedia lewat cloud Alibaba — tidak ada bobot yang bisa diunduh. Komunitas pun menanti versi terbukanya. Pada 30 November, kode untuk model 35B ini sempat bocor lewat repositori AMD, lalu ditarik kurang dari dua jam kemudian. Bocoran itu ternyata benar: empat hari kemudian bobot resminya benar-benar mendarat di Hugging Face, lengkap dengan versi FP8, dan akun resmi Qwen mengumumkannya di X pada hari yang sama.

## Bisa jalan di PC sendiri? Bisa

Ini bagian yang paling disukai komunitas AI lokal. Sejak hari pertama, model ini sudah didukung llama.cpp, Ollama, vLLM, SGLang, MLX, dan Unsloth, dengan pilihan file GGUF 4-bit, 6-bit, dan 8-bit. Versi kuantisasi Unsloth bahkan disebut bisa jalan mulai dari memori sekitar 18 GB — artinya kartu grafis kelas 24 GB sudah cukup untuk mencobanya. Di sisi server, vLLM melaporkan checkpoint FP8-nya mencapai 514 token per detik untuk satu permintaan di satu GPU B300, dengan cache konteks 1 juta token yang ditekan hingga 8 GB. Intinya: AI sekelas ini tidak lagi cuma milik data center raksasa.

## Seberapa pintar modelnya?

Menurut angka yang dibagikan Qwen, Qwen4-35B-A3B mengungguli Qwen3.8-27B yang padat di hampir semua pengujian, dan menandingi Qwen3.8-Flash-Next yang jauh lebih besar dengan ukuran sekitar sepertiganya. Contohnya di DeepSWE ia meraih 61,8 berbanding 58,7, dan di HealthBench 47,4 berbanding 34,8 — meski di beberapa pengujian lain seperti FrontierCode ia masih kalah. Alibaba sendiri memposisikannya sebagai model untuk tugas agen jangka panjang: analisis dokumen panjang, basis pengetahuan perusahaan, dan deployment di perangkat edge.

## Apa artinya buat kamu?

Buat pengguna biasa, ini kabar baik karena AI makin murah dan makin dekat. Kamu tidak perlu berlangganan API mahal untuk mencoba model yang bisa membaca dokumen super panjang, memahami gambar dan video, lalu bekerja berjam-jam untuk satu tugas. Buat developer dan pemilik usaha kecil, lisensi Apache 2.0 plus dukungan tooling yang lengkap berarti model ini bisa langsung dipasang di server sendiri — data tetap di tangan sendiri, tanpa biaya per token. Dan buat pelajar teknologi, ini contoh nyata tren besar 2026: model open-weight mengejar model tertutup dengan selisih hanya beberapa bulan.

## Yang perlu dicatat

Tetap ada catatan penting: angka benchmark di atas berasal dari Qwen sendiri dan belum diverifikasi pihak independen, jadi jangan langsung dijadikan patokan mutlak. Versi hosted-nya di Qwen Cloud dengan nama qwen4-35b-a3b juga dijanjikan segera hadir, tapi sampai artikel ini ditulis belum live dan belum ada harga resminya. Meski begitu, rilis hari ini sudah cukup jadi bukti: perlombaan model AI terbuka makin sengit, dan pemenangnya adalah siapa pun yang punya PC dan rasa penasaran.

## Sumber Berita

- Hugging Face — Welcome Qwen 4: Cutting-edge intelligence on-device: https://huggingface.co/blog/qwen4
- Neowin — Qwen4-35B-A3B is here and it can run locally on your PC: https://www.neowin.net/news/qwen4-35b-a3b-is-here-and-it-can-run-locally-on-your-pc/
- Unite.AI — Qwen4-35B-A3B Brings 1M-Token Multimodal AI to Local Machines: https://www.unite.ai/qwen4-35b-a3b-brings-1m-token-multimodal-ai-to-local-machines/
- vLLM Blog — Qwen4-35B-A3B on vLLM: Day-0 Support: https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b
- AI Parabellum — Alibaba Releases Qwen4-35B-A3B, Its First Open Qwen 4 Model: https://aiparabellum.com/alibaba-qwen4-35b-a3b-open-model-1m-context/
- AI Weekly — Alibaba Open-Sources Qwen4-35B-A3B With 1M-Token Context: https://aiweekly.co/alerts/alibaba-open-sources-qwen4-35b-a3b-with-1m-token-context
