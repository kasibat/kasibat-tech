---
layout: post
title: 'Mistral 5 Nano & Flash Meluncur: AI Terbuka Eropa yang Kecil, Murah, dan Berani Lawan Raksasa Tiongkok'
date: 2026-12-18 11:59:20 +0700
category: ai
categories:
- ai
excerpt: 'Mistral AI merilis dua model terbuka baru, Mistral 5 Nano dan Flash, hasil kerja bareng NVIDIA. Keduanya menawarkan konteks 1 juta token dan harga API yang sangat murah, dengan Nano bahkan cukup dijalankan di satu GPU H100.'
cover: mistral-5-nano-flash
video: https://www.youtube.com/watch?v=410sYc5eDY4
author: kasibat
---

Dunia AI kembali ramai. Pada Kamis, 17 Desember 2026, perusahaan AI asal Prancis, Mistral AI, merilis dua model baru sekaligus: **Mistral 5 Nano** dan **Mistral 5 Flash**. Keduanya dijuluki "NemoChonks" dan langsung jadi bahan obrolan karena strateginya beda dari kebanyakan raksasa AI: bukan makin besar, melainkan makin efisien dan makin murah.

## Apa yang sebenarnya dirilis?

Kedua model ini berstatus *preview* dan bersifat *open-weight*, artinya bobot modelnya bisa diunduh dari Hugging Face dan dijalankan di server sendiri, selain tersedia lewat API Mistral dan OpenRouter. Keduanya dilatih dari awal bersama NVIDIA lewat Nemotron Coalition, menerima masukan teks dan gambar, dan punya jendela konteks 1 juta token — cukup untuk membaca dokumen sangat panjang atau riwayat percakapan agen AI yang berlarut-larut dalam sekali jalan.

Mistral 5 Nano adalah varian rampingnya: 95 miliar parameter total, tetapi hanya sekitar 7 miliar yang aktif setiap kali memproses token, berkat arsitektur *mixture-of-experts* (MoE). Ibaratnya, model ini punya banyak "spesialis" di dalam, tetapi yang dipanggil bekerja hanya segelintir yang relevan. Hasilnya, Nano cukup dijalankan pada satu GPU NVIDIA H100 atau H200 — kelas perangkat yang terjangkau untuk lab kecil, kampus, atau perusahaan menengah.

Saudaranya, Mistral 5 Flash, jauh lebih besar: 422 miliar parameter total dengan 24 miliar aktif. Flash ditujukan untuk pekerjaan berat seperti coding, penalaran rumit, dan tugas agen AI bertahap banyak, dan membutuhkan delapan GPU H100, empat H200, atau dua GPU B200/B300. Jadi jangan bayangkan menjalankannya di laptop rumahan; ini kelas server sungguhan.

## Kenapa ramai dibicarakan?

Ada dua alasan utama: skor dan harga. Pada Artificial Analysis Intelligence Index, Flash mencatat skor 40,4 — nyaris menyamai DeepSeek V4.1 Flash dari Tiongkok yang mencetak 40,6, padahal ukuran Flash jauh lebih kecil. Nano sendiri mencatat sekitar 35,6. Mistral pun mengklaim Flash sebagai model terbuka tercerdas yang dikembangkan di luar Tiongkok saat ini.

Soal harga, tarif API-nya memang agresif. Nano dibanderol US$0,105 per juta token masukan dan US$0,30 per juta token keluaran, sedangkan Flash dua kali lipatnya: US$0,21 dan US$0,60. Untuk gambaran, itu jauh di bawah tarif model flagship tertutup yang bisa mencapai belasan hingga puluhan dolar per juta token. Buat pengembang dan UKM yang membangun chatbot, asisten dokumen, atau otomasi layanan pelanggan, selisih ini bisa menentukan apakah sebuah fitur AI layak jalan atau tidak.

## Apa artinya buat pembaca?

Rilis ini menandai babak baru persaingan AI: kemenangan tidak lagi hanya ditentukan siapa yang modelnya paling besar, tetapi siapa yang paling pintar per dolar dan per watt listrik. Model terbuka seperti Mistral 5 juga memberi pilihan bagi perusahaan yang ingin data sensitifnya tetap di server sendiri, bukan dikirim ke cloud pihak lain — hal yang makin penting untuk keuangan, kesehatan, dan instansi pemerintah.

Tetapi ada catatan penting. Lisensinya adalah MIT yang dimodifikasi: penggunaan komersial bebas untuk kebanyakan pihak, namun perusahaan berpendapatan di atas US$1 miliar per tahun atau yang menjual model ini sebagai layanan API harus membuat perjanjian terpisah dengan Mistral. Selain itu, statusnya masih *preview* — bobot, perilaku, dan harga bisa berubah, pengujian keamanan eksternal belum tuntas, dan seperti semua model bahasa, keduanya masih bisa mengarang informasi. Jadi untuk pekerjaan kritis, verifikasi manusia tetap wajib.

Singkatnya, Mistral 5 Nano dan Flash menunjukkan bahwa AI kelas atas kini makin murah dan makin bisa dimiliki sendiri. Kalau tren efisiensi ini berlanjut, tahun depan kita mungkin tidak lagi bertanya "model apa yang paling besar?", melainkan "model apa yang paling masuk akal untuk kebutuhan dan kantong saya?" — dan itu kabar baik untuk semua orang.

## Sumber Berita
- WIRED — Mistral Thinks Its New Open-Weight AI Models Are Cheap Enough to Leapfrog China's: https://www.wired.com/story/mistral-nano-flash-5-ai-models-china
- DropsTab News — Mistral bertaruh pada model AI berukuran lebih kecil: https://news.dropstab.com/id/aggregator/cd8xn6eo-mistral-bets-on-smaller-ai-models-to-challenge-china-s-open-weight-lead
- Argia Academy — Mistral 5: 6 Fakta Model Open-Weight Terbaik Yang Terbukti Efisien: https://argiaacademy.com/mistral-5-nano-flash-open-weight-satu-gpu/
- Arietama — Mistral Rilis Mistral 5 Nano dan Flash: Model Terbuka 95B Jalan di Satu H100, Konteks 1 Juta Token, dan Biaya per Tugas untuk UKM Indonesia: https://arietama.id/articles/mistral-rilis-mistral-5-nano-dan-flash-model-terbuka-95b-jalan-di-satu-h100-konteks-1-juta-token-dan-biaya-per-tugas-untuk-ukm-indonesia-869
