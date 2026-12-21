---
layout: post
title: 'Muse Glimmer 1.5: AI Agent Meta yang Jalan Offline di Satu GPU'
date: 2026-12-21 12:00:34 +0700
category: ai
categories:
- ai
excerpt: 'Meta merilis Muse Glimmer 1.5, model AI terbuka 30 miliar parameter yang bisa menjalankan agen coding langsung di Mac atau PC dengan satu GPU konsumen, bahkan tanpa internet.'
cover: muse-glimmer-offline
video: https://www.youtube.com/watch?v=38rFcKcgNPA
author: kasibat
---

Bayangkan punya asisten AI yang cukup pintar untuk mengerjakan tugas coding bertahap, membaca dokumen dan tangkapan layar, lalu memanggil berbagai alat — tapi semuanya berjalan di komputer kamu sendiri, tanpa mengirim data ke server perusahaan AI. Itulah janji Muse Glimmer 1.5, model AI terbaru dari Meta yang dirilis 18 Desember 2026 dan masih ramai dibicarakan sampai hari ini, Senin 21 Desember 2026, termasuk masuk daftar kabar AI utama hari ini di beberapa rangkuman teknologi.

## Apa yang dirilis Meta?

Muse Glimmer 1.5 adalah model multimodal berukuran sekitar 30 miliar parameter. Ia menerima masukan teks, gambar, dan video, lalu menjawab dalam bentuk teks. Meta menyebutnya model lokal terbuka terkuat mereka sejauh ini, dirancang khusus untuk agen AI dan pekerjaan coding di Mac atau PC dengan satu GPU kelas konsumen — bahkan bisa dipakai tanpa koneksi internet.

Yang membuatnya viral bukan cuma ukurannya, tapi lisensinya. Bobot model ini dibuka dengan lisensi Apache 2.0, artinya pengembang dan perusahaan boleh mengunduh, mengubah, dan memakainya untuk keperluan komersial di perangkat sendiri tanpa membayar biaya per token ke Meta. Meta juga merilis muse-inference, mesin open source untuk menjalankan model ini secara lokal, plus varian terkompresi INT4 dan NVFP4 agar muat di perangkat rumahan.

## Seberapa kecil perangkat yang dibutuhkan?

Menurut Meta, varian 4-bit-nya hanya butuh sekitar 22 GB memori untuk bobot model plus cache konteks 1 juta token. RAM 32 GB disebut cukup untuk konteks penuh 1 juta token, sementara GPU 24 GB seperti RTX 4090 bisa menampung konteks 512 ribu token. Konteks sebesar itu penting buat agen AI, karena agen perlu mengingat riwayat tugas yang panjang dan membaca basis kode yang besar tanpa cepat lupa.

## Kenapa orang-orang heboh?

Alasan utamanya adalah lompatan kemampuannya. Di tabel benchmark yang diterbitkan Meta, Glimmer 1.5 mencetak skor 74,1 pada tes agen coding DeepSWE v1.1, naik jauh dari 4,4 pada versi 1.0 dan melewati Qwen4-35B-A3B yang berada di 63,0. Lembaga benchmark independen Artificial Analysis juga memberi skor 31 pada Intelligence Index mereka, tertinggi untuk model open weight di bawah 40 miliar parameter — padahal model ini jauh lebih kecil dari model-model raksasa berukuran triliunan parameter.

Tapi ada catatan jujur yang perlu kamu tahu. Skor-skor itu sebagian besar dilaporkan Meta sendiri dengan pengaturan penalaran tertinggi, jadi anggap saja sebagai bahan uji, bukan bukti mutlak. Pengetahuan umum model ini juga tergolong lemah: ia sering menolak menjawab pertanyaan pengetahuan dan batas pengetahuannya berhenti di Februari 2026. Jadi Glimmer 1.5 lebih cocok jadi mesin kerja agen daripada ensiklopedia berjalan — jawaban faktualnya tetap wajib kamu periksa.

## Apa artinya buat pembaca?

Buat pelajar, kreator, dan pekerja kantoran, arah trennya jelas: AI yang kuat makin bergeser dari awan ke perangkat pribadi. Model lokal berarti data sensitif tidak perlu keluar dari komputer, tidak ada tagihan langganan per pemakaian, dan tetap bisa bekerja saat internet mati. Buat pengembang dan pelaku usaha kecil di Indonesia, ini membuka peluang membangun agen AI sendiri di atas perangkat yang sudah dimiliki, tanpa bergantung penuh pada API berbayar dari luar negeri.

Tentu, syarat perangkatnya belum ramah semua orang — GPU 24 GB atau Mac 32 GB masih tergolong mahal. Tapi pola sejarah teknologi biasanya begini: yang hari ini butuh perangkat kelas atas, beberapa tahun lagi jadi standar di laptop biasa. Muse Glimmer 1.5 adalah tanda bahwa perlombaan AI tidak lagi hanya soal siapa yang modelnya paling besar, tapi siapa yang paling pintar memadatkan kecerdasan ke perangkat yang sudah ada di meja kita.

## Sumber Berita
- Komunitech — Muse Glimmer 1.5: Model AI Lokal 30B Meta yang Jalan di Satu GPU (2026): https://komunitech.com/blog/riset/muse-glimmer-1-5-model-ai-lokal-30b-2026/
- All Things Muse — Meta Releases Muse Glimmer 1.5, a 30B Model That Runs Coding Agents Locally on One Consumer GPU: https://www.allthingsmuse.com/articles/meta-releases-muse-glimmer-1-5/
- TSN — Muse Glimmer 1.5: Meta's 30B Local Model, Apache 2.0: https://tsnmedia.org/meta-muse-glimmer-local-model/
- RiauOnline — Deretan Rilis AI Terbaru dari OpenAI hingga Meta Minggu Ini: https://riauonline.id/deretan-rilis-ai-terbaru-dari-openai-hingga-meta-minggu-ini/
- ZIO SIGNAL 9 — SIGNAL 106 · 2026-12-21: https://ziosignal9.com/en/editions/2026-12-21
