---
layout: post
title: 'Qwen4-35B-A3B: Model AI Gratis dari Alibaba yang Bisa Jalan di Laptop Sendiri'
date: 2026-12-05 11:59:21 +0700
category: ai
categories:
- ai
excerpt: Alibaba merilis Qwen4-35B-A3B pada 4 Desember 2026 — model AI open-weight pertama dari keluarga Qwen4 dengan konteks 1 juta token yang bahkan bisa jalan di laptop. Ini yang bikin komunitas AI langsung heboh.
cover: qwen4-laptop-ai
video: https://www.youtube.com/watch?v=QdWDtbbH0aY
author: kasibat
---

Alibaba baru saja melepas Qwen4-35B-A3B pada 4 Desember 2026, model open-weight pertama dari keluarga Qwen4 — dan sambutannya langsung meledak. Di Hacker News, pengumuman ini melesat ke peringkat pertama dengan 953 poin, mengalahkan semua berita teknologi lain hari itu. Komunitas AI open-source memang sudah menunggu momen ini sejak Alibaba mengumumkan Qwen4-Max, dan kini giliran model yang bisa diunduh siapa saja yang jadi pusat perhatian.

## Apa itu Qwen4-35B-A3B?

Qwen4-35B-A3B adalah model AI multimodal dari tim Qwen Alibaba yang bisa menerima teks, gambar, dan video, lalu menjawab dalam bentuk teks. Namanya menyimpan spesifikasi intinya: total ada sekitar 35 miliar parameter, tapi hanya sekitar 3 miliar yang aktif untuk setiap token yang diproses. Trik ini memakai arsitektur Mixture-of-Experts (MoE), di mana ratusan sub-jaringan kecil bergiliran menangani tiap langkah, sehingga kerja komputasinya terasa seperti model yang jauh lebih kecil.

## Konteks 1 juta token, gratis pula

Yang paling bikin orang melongo adalah jendela konteksnya: 1.048.576 token, bawaan dari lahir, bukan hasil tempelan belakangan. Artinya model ini bisa menelan dokumen super panjang, seluruh isi codebase, atau arsip obrolan berbulan-bulan dalam sekali baca. Ditambah lisensi Apache 2.0, model ini boleh diunduh, dimodifikasi, bahkan dipakai di produk komersial tanpa bayar sepeser pun.

## Beneran bisa jalan di laptop?

Ini bagian yang bikin komunitas lokal-AI heboh. Versi terkompresi 4-bit dari model ini butuh sekitar 21–25 GB memori, sehingga muat di satu GPU 24 GB atau Mac dengan RAM besar. Bahkan versi 3-bit disebut bisa jalan di mesin dengan RAM 18 GB. Sejak hari pertama rilis, tersedia file GGUF untuk llama.cpp, build MLX untuk chip Apple, sampai dukungan vLLM dan SGLang untuk server. Singkatnya, kamu tidak perlu sewa cloud mahal untuk mencoba arsitektur Qwen4.

## Seberapa pintar sih model ini?

Menurut klaim Alibaba, Qwen4-35B-A3B mengalahkan Qwen3.8-27B di hampir semua pengujian dan menempel ketat Qwen3.8-Flash-Next, misalnya menang di DeepSWE (61,8 vs 58,7) dan HealthBench (47,4 vs 34,8). Artificial Analysis menempatkannya di peringkat pertama di antara 17 model open-weight kelas 4B–40B. Tapi jangan telan mentah-mentah: itu angka dari Alibaba sendiri. Tes komunitas awal justru beragam — ada pengujian independen yang menemukan versi 4-bit-nya kalah tipis dari Qwen3.8-27B. Jadi, pintarnya nyata, tapi seberapa jauh masih perlu pembuktian.

## Kenapa topik ini viral banget?

Ada tiga alasan. Pertama, ini model Qwen4 pertama yang benar-benar bisa dimiliki publik, bukan sekadar disewa lewat API. Kedua, kombinasi gratis, open, dan konteks 1 juta token itu langka — biasanya kamu cuma bisa dapat dua dari tiga hal itu. Ketiga, timing-nya pas: Desember 2026 lagi ramai peluncuran model, dari MiniMax M4 sampai Amazon Ergo, dan Qwen4 datang sebagai jawaban kubu open-source. Di X, Reddit, dan YouTube, para kreator langsung berlomba mengujinya di laptop dan Mac masing-masing.

## Apa artinya buat kamu?

Buat pelajar dan developer, ini kesempatan mencoba model generasi terbaru tanpa kartu kredit: unduh dari Hugging Face, jalankan lokal, dan data kamu tetap di mesin sendiri. Buat yang membangun agent AI, konteks 1 juta token membuka tugas-tugas panjang seperti menganalisis repo besar atau menjaga memori percakapan yang panjang. Tapi ingat, unduhannya tetap besar — total file termasuk tabel n-gram 20 miliar parameter mencapai sekitar 57 miliar parameter — jadi siapkan ruang disk dan cek dulu versi kuantisasi yang cocok dengan perangkatmu.

## Sumber Berita

- TechNode — Alibaba opens Qwen4-35B-A3B with multimodal input and million-token context: https://technode.com/2026/12/04/alibaba-opens-qwen4-35b-a3b-with-multimodal-input-and-million-token-context/
- Neowin — Qwen4-35B-A3B is here and it can run locally on your PC: https://www.neowin.net/news/qwen4-35b-a3b-is-here-and-it-can-run-locally-on-your-pc/
- MarkTechPost — Alibaba Releases Qwen4-35B-A3B: Open-Weight MoE Model With 1M Context: https://www.marktechpost.com/2026/12/04/alibaba-qwen4-35b-a3b-open-weight-moe-1m-context/
- AI Weekly — Alibaba Open-Sources Qwen4-35B-A3B With 1M-Token Context: https://aiweekly.co/alerts/alibaba-open-sources-qwen4-35b-a3b-with-1m-token-context
- The Context — AI Frontier Daily Briefing: 2026-12-05: https://thecontext.dev/en/briefing/2026-12-05/
- SW Architect — December AI: Ergo, MiniMax M4 and five other launches: https://www.swarchitect.net/en/ai-launches-2026-12/
- Dev.to — Qwen4 35B A3B: Alibaba's open-weight Qwen4 you can run on a laptop: https://dev.to/programmer_arnab_96fb057e/qwen4-35b-a3b-alibabas-open-weight-qwen4-you-can-run-on-a-laptop-4l9f
- East Frontier — Alibaba Open-Sources a Midsize Qwen4 AI Model That Activates 3B Parameters: https://eastfrontier.com/2026/12/04/alibaba-open-sources-a-midsize-qwen4-ai-model-that-activates-3b-parameters/
