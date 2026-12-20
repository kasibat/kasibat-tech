---
layout: post
title: 'Meta Rilis Muse Glimmer 1.5: AI Agent Gratis yang Jalan di Komputer Sendiri, Tanpa Internet'
date: 2026-12-20 11:59:26 +0700
category: ai
categories:
- ai
excerpt: 'Meta merilis Muse Glimmer 1.5, model AI open-weight 30 miliar parameter yang bisa menjalankan agen coding di Mac atau PC dengan satu GPU konsumen — bahkan tanpa koneksi internet.'
cover: muse-glimmer-1-5-lokal
video: https://www.youtube.com/watch?v=Jt7z1fv517k
author: kasibat
---

Biasanya, AI paling pintar hanya bisa dipakai lewat cloud: kita kirim pertanyaan, server perusahaan yang menjawab, dan kita membayar per pemakaian. Akhir pekan ini Meta membalik pola itu. Pada 18 Desember 2026 Meta merilis Muse Glimmer 1.5, model AI berukuran 30 miliar parameter yang bobotnya dibuka untuk publik dengan lisensi Apache 2.0. Artinya, siapa pun boleh mengunduh, menjalankan, bahkan memodifikasinya — dan kabar ini masih jadi bahan pembahasan utama di berbagai rangkuman AI hari Minggu, 20 Desember 2026.

## Kenapa ramai dibicarakan?

Yang membuat Glimmer 1.5 viral bukan sekadar ukurannya, melainkan tempat ia bisa berjalan. Meta merancangnya untuk Mac atau PC dengan satu GPU kelas konsumen, bukan deretan server di pusat data. Karena berjalan lokal di komputer sendiri, model ini bisa dipakai tanpa internet, data tidak perlu keluar dari mesin kita, dan tidak ada tagihan per token seperti layanan AI berbayar. Di komunitas r/LocalLLaMA, utas rilisnya dilaporkan langsung ramai dalam sejam pertama, dengan pengguna saling berbagi versi unduhan dan perbaikan konfigurasi.

Kemampuan utamanya diarahkan ke pekerjaan agen dan coding: membaca teks, gambar, dan video, lalu mengerjakan tugas bertahap sambil memanggil alat (tool calling). Jendela konteksnya mencapai sekitar 1 juta token — cukup untuk menampung basis kode besar atau riwayat kerja yang panjang dalam satu sesi. Dengan versi terkompresi 4-bit, Meta menyebut RAM 32 GB cukup untuk konteks penuh itu, sedangkan GPU 24 GB seperti RTX 4090 bisa menampung konteks 512 ribu token, atau tetap 1 juta token bila bagian pengolah gambarnya dipindah ke CPU.

## Seberapa pintar?

Di tabel pengujian yang diterbitkan Meta, lompatannya dari versi sebelumnya terasa dramatis: skor DeepSWE v1.1 untuk tugas coding agen naik dari 4,4 menjadi 74,1, mengungguli Qwen4-35B-A3B di angka 63,0. Penilaian independen Artificial Analysis juga menempatkannya di skor 31 pada Intelligence Index v5.1, tertinggi di kelas model open-weight di bawah 40 miliar parameter. Perlu dicatat, sebagian besar angka benchmark berasal dari laporan Meta sendiri dengan pengaturan berpikir tertinggi, jadi hasil di pemakaian nyata bisa berbeda.

Meta juga merilis muse-inference, paket open-source untuk menjalankan model ini sebagai server lokal di komputer sendiri, lengkap dengan dukungan tool calling dan banyak sesi. Modelnya tersedia di situs pengembang Meta dan Hugging Face dalam versi presisi penuh maupun dua versi ringkas, INT4 dan NVFP4, yang disesuaikan dengan jenis perangkat keras.

## Catatan penting sebelum ikut mencoba

"Gratis" di sini berarti unduhannya gratis, bukan berarti bisa jalan di semua laptop. Butuh perangkat kelas 24–32 GB, unduhan belasan gigabyte, dan sedikit keberanian teknis untuk memasangnya. Selain itu, Glimmer 1.5 adalah spesialis agen dan coding, bukan ensiklopedia berjalan: pengujian independen mencatat pengetahuan umumnya lemah dan model ini jauh lebih sering menolak menjawab daripada pendahulunya — sikap hati-hati yang mengurangi jawaban ngawur, tetapi tetap mengharuskan kita memeriksa fakta dan kode hasil kerjanya.

Buat pembaca di Indonesia, arti rilis ini sederhana tapi besar: kemampuan agen AI yang dulu hanya ada di server perusahaan raksasa kini mulai bisa dimiliki sendiri, dengan privasi lebih terjaga dan biaya yang berpindah ke listrik serta perangkat keras kita. Persaingan AI pun bergeser — bukan lagi hanya siapa model terbesar, melainkan siapa yang paling pintar di komputer yang benar-benar kita miliki.

## Sumber Berita
- Meta AI Research — Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models: https://research.meta.ai/blog/muse-glimmer-1-5
- AI Frontier Post — Meta's Muse Glimmer 1.5 is a 30B open model built to run agents on one consumer GPU: https://aifrontierpost.com/articles/meta-muse-glimmer-1-5-local-agentic-model-dec18/
- All Things Muse — Meta Releases Muse Glimmer 1.5, a 30B Model That Runs Coding Agents Locally on One Consumer GPU: https://www.allthingsmuse.com/articles/meta-releases-muse-glimmer-1-5/
- NHỊP — LLM & Agent · Briefing for December 20, 2026: https://nhip.verai.vn/en/2026-12-20
