---
layout: post
title: 'MiniMax M4: Model AI 2,74 Triliun Parameter yang Bikin Heboh — Murah, Tapi Ada Catatan Penting'
date: 2026-12-07 11:58:36 +0700
category: ai
categories:
- ai
excerpt: MiniMax M4 rilis 3 Desember 2026 dengan 2,74 triliun parameter, konteks 1 juta token, dan harga API yang jauh lebih murah dari para pesaingnya — tapi bobot modelnya yang dijanjikan terbuka justru belum bisa diunduh.
cover: minimax-m4-bobot-belum-rilis
video: https://www.youtube.com/watch?v=Qqfy0eVPMns
author: kasibat
---

Dunia AI baru saja kedatangan pemain raksasa baru. Pada 3 Desember 2026, perusahaan asal Shanghai, MiniMax, resmi merilis MiniMax M4 — model AI andalan terbarunya yang langsung jadi bahan perbincangan di X, YouTube, dan media teknologi. Model ini digadang-gadang sebagai model open-weight terkuat saat ini, dan angka-angkanya memang bikin melongo.

## Seberapa besar sih M4 itu?

M4 adalah model Mixture-of-Experts (MoE) dengan total 2,74 triliun parameter, tapi hanya sekitar 66 miliar parameter yang aktif untuk setiap token yang diproses. Trik inilah yang membuatnya bisa sangat besar sekaligus tetap efisien. Konteksnya pun jumbo: 1 juta token, alias sanggup menelan dokumen, codebase, atau percakapan super panjang dalam sekali jalan. MiniMax menyebut M4 sebagai model multimodal yang dirancang untuk coding jangka panjang, kerja agen AI, riset, sampai analisis keuangan.

## Harganya yang bikin semua orang menoleh

Bagian paling viral dari peluncuran ini adalah harganya. Lewat API MiniMax, M4 dibanderol 0,80 dolar AS per satu juta token input dan 3,10 dolar per satu juta token output, dengan input yang di-cache cuma 0,05 dolar. Sebagai gambaran, sejumlah penguji menyebut biayanya hanya sekitar seperlima dari Claude Opus 5.5 dan sepersepuluh dari GPT-6.2 Astra untuk beban kerja sejenis. Tidak heran kalau para developer dan pemilik startup langsung ramai-ramai menghitung ulang anggaran AI mereka.

## Dibangun untuk jalan tanpa chip Nvidia

Yang membuat M4 makin menarik adalah strategi perangkat kerasnya. MiniMax merancang M4 agar efisien berjalan di akselerator buatan Tiongkok, seperti Huawei Ascend 950DT dan T-Head Zhenwu M890, bukan hanya di chip Nvidia. MiniMax bahkan mengklaim M4 mencapai 1.589 token per detik per chip Ascend 950DT. Di tengah pembatasan ekspor chip dan persaingan teknologi AS–Tiongkok, ini bukan sekadar detail teknis — ini pernyataan sikap.

## Tapi ada satu catatan besar: bobotnya belum bisa diunduh

Di sinilah hype-nya perlu direm sedikit. Meski dipasarkan sebagai model open-weight, sampai hari ini bobot M4 belum bisa diunduh siapa pun. Yang tersedia baru API berbayar, langganan M Plan, dan platform MiniMax Code. MiniMax berjanji bobotnya akan dirilis dalam beberapa minggu ke depan, setelah evaluasi keamanan internal dan pihak ketiga selesai. Lisensinya pun belum dipublikasikan. Jadi, buat yang berencana self-hosting di server sendiri, sabar dulu.

## Benchmark-nya mengesankan, tapi jangan telan mentah-mentah

MiniMax mengklaim M4 menjadi model open-weight terbaik di 27 dari 30 benchmark dalam tabel resminya, dan sempat memuncaki papan peringkat agen open-weight. Namun perlu dicatat, semua angka itu berasal dari MiniMax sendiri dan belum dikonfirmasi pihak ketiga yang independen. Sejumlah penguji independen di YouTube juga menemukan sisi lain: M4 bisa sangat lambat di tugas tertentu — satu pengujian membuat model 3D selama 34 menit, sementara GPT menyelesaikannya dalam 3 menit. Murah per token belum tentu murah per tugas kalau waktunya jauh lebih lama.

## Apa artinya buat kamu?

Kalau kamu developer, pemilik bisnis, atau sekadar penikmat AI, M4 patut dicoba lewat API-nya — apalagi untuk tugas coding dan agen AI yang butuh konteks panjang dengan biaya rendah. Tapi jangan buru-buru pindah total dari model langgananmu sebelum bobotnya benar-benar dirilis dan benchmark independen bermunculan. Persaingan model AI makin panas, dan yang paling diuntungkan adalah kita sebagai pengguna: harga turun, kemampuan naik, dan pilihan makin banyak.

## Sumber Berita

- BetaNews — MiniMax M4 launches by API, open weights promised later: https://betanews.com/article/minimax-m4-model-api-launch/
- AITrove — MiniMax M4: The 2.74T Open-Weight Model Built to Run Without Nvidia Chips: https://www.aitrove.ai/blog/minimax-m4-open-weight-huawei-chips-2026
- TechRepublic — MiniMax M4 API Pricing: What IT Teams Should Test: https://www.techrepublic.com/article/news-minimax-m4-huawei-chips-apac-china/
- SW Architect — December AI: Ergo, MiniMax M4 and ten other launches: https://www.swarchitect.net/en/ai-launches-2026-12/
- The Neuron — Everything That Happened in AI Today Monday, December 7: https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-7-2026/
- i10X News — MiniMax M4: Price, Benchmarks and the Missing Weights: http://i10x.ai/news/minimax-m4-price-benchmarks-open-weights-cyber-edition
