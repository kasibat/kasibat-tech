---
layout: post
title: Cogentic, Agen AI Google, Tulis 6 Paper Matematika dalam Sehari — Tanpa Campur Tangan Manusia
date: 2026-11-28 11:59:46 +0700
category: ai
categories:
- ai
excerpt: Google Research mengunggah enam paper matematika yang ditulis agen AI Cogentic berbasis Gemini 4, dengan klaim memecahkan batas faktorisasi yang bertahan sejak 1992 — tapi tenang, password dan enkripsi kamu belum terancam.
cover: ai-math
video: https://www.youtube.com/watch?v=1DCF4S3mq5c
author: kasibat
---

Pada 25 November 2026, Google Research mengunggah enam paper matematika sekaligus ke repositori publik GitHub-nya — dan semuanya diklaim ditulis oleh Cogentic, sistem agen AI yang berjalan di atas Gemini 4. Yang bikin heboh: di setiap paper tertulis bahwa tidak ada interaksi manusia selain prompt awal. Manusia mengetik satu perintah, lalu agen AI itu bekerja sendiri sampai paper selesai.

Cogentic bukan chatbot biasa. Ini adalah sistem multi-agen untuk penemuan bukti matematika: sebagian agen mencoba menyusun pembuktian atas masalah terbuka, sementara agen lain berperan sebagai pemeriksa yang berusaha meruntuhkan pembuktian itu. Hanya langkah yang lolos dari serangan pemeriksa yang diteruskan ke ronde berikutnya — mirip cara kerja kelompok riset manusia, tapi semuanya dikerjakan mesin. Kerangka ini pertama kali dijelaskan dalam paper arXiv pada September 2026 oleh tujuh peneliti Google Research dan Google DeepMind.

## Klaim Paling Besar: Memfaktorkan Bilangan Lebih Cepat — di Atas Kertas

Paper utama dalam batch ini mengklaim algoritma faktorisasi bilangan bulat tanpa syarat (unconditional) dengan waktu L[1/3, 105]. Sederhananya, faktorisasi adalah memecah sebuah bilangan menjadi bilangan-bilangan primanya — dan inilah masalah yang membuat enkripsi RSA aman, karena memfaktorkan bilangan raksasa itu sangat sulit.

Klaimnya menggantikan batas terbukti terbaik sejak 1992, dari L[1/2] karya Lenstra dan Pomerance menjadi L[1/3] — kelas yang sama dengan metode praktis terbaik saat ini, number field sieve. Bedanya, number field sieve selama ini hanya didukung asumsi yang belum terbukti, sementara Cogentic mengklaim punya bukti tanpa asumsi seperti itu. Itulah kenapa kabar ini langsung meledak di Hacker News dan X.

## Tenang, RSA Kamu Aman — Untuk Sekarang

Sebelum panik soal password dan rekening bank: klaim ini adalah hasil teori, bukan senjata pembobol enkripsi. Konstanta yang dijamin paper itu adalah 105, jauh lebih besar dari konstanta sekitar 1,92 milik number field sieve. Satu analisis bahkan menghitung bahwa batas baru ini baru mengungguli batas 1992 untuk bilangan yang panjangnya lebih dari 60 triliun bit — sementara kunci RSA-2048 yang umum dipakai hanya 2.048 bit. Ilmuwan komputer Scott Aaronson pun menegaskan hasil ini tidak punya relevansi praktis untuk kriptografi.

Lima paper lainnya juga tidak kalah ambisius: algoritma faktorisasi deterministik tanpa unsur acak, hasil baru soal logaritma diskret, algoritma untuk ekuilibrium Nash yang memperbaiki batas kesalahan dari sekitar 1/3 menjadi 1/5, perbaikan atas konjektur log-rank, sampai pembuktian konjektur rekonstruksi graf Harary dari tahun 1964. Total enam paper itu mencapai 274 halaman.

## Tapi, Ini Semua Masih Klaim — Belum Terbukti

Di sinilah bagian pentingnya: keenam paper itu belum melewati peer review, alias belum diperiksa dan disetujui ilmuwan independen. Google memang menyatakan bukti formal yang bisa dicek komputer (formalasi Lean 4) sudah selesai dan akan dirilis dalam pengajuan pendamping, tetapi saat paper-paper itu diunggah, file Lean tersebut belum tersedia untuk publik. Artinya, sampai ada matematikawan di luar Google yang memeriksa dan mengonfirmasi, semua ini masih berstatus klaim — sehebat apa pun bunyinya.

## Kenapa Ini Viral dan Apa Artinya Buat Kita

Viralnya Cogentic bukan cuma soal matematika. Ini adalah momen ketika agent AI terlihat benar-benar bekerja seperti peneliti: diberi tujuan, menyusun langkah sendiri, saling mengoreksi, lalu menghasilkan karya yang biasanya butuh tim manusia berbulan-bulan. Di saat yang sama, ini juga memperlihatkan masalah barunya: kalau AI bisa menghasilkan paper secepat ini, siapa yang akan memeriksa semuanya? Kecepatan produksi kini jauh melampaui kecepatan verifikasi manusia.

Buat pembaca biasa, pelajarannya sederhana: AI sudah naik kelas dari sekadar menjawab pertanyaan menjadi agen yang meneliti. Tapi klaim besar tetap harus ditunggu pembuktiannya — terutama yang menyangkut keamanan digital kita semua. Ikuti saja kabar lanjutannya: begitu bukti Lean-nya dirilis dan matematikawan independen mulai memeriksa, kita akan tahu apakah ini terobosan bersejarah atau sekadar klaim yang runtuh saat dicek.

## Sumber Berita

- FourWeekMBA — Google's Cogentic Posts 6 AI Math Papers, One on Factoring: https://fourweekmba.com/ai-googles-cogentic-posts-6-ai-math-papers-one-on-factoring/
- Times of AI — Google's Cogentic Posts Six AI-Written Math Papers: https://timesof.ai/2026/11/google-cogentic-six-ai-math-papers-unconditional-factoring-lean-proofs-unreleased
- Dealroom — Google AI agent posts six math papers in a day, led by L[1/3] factoring bound: https://dealroom.co/news/176577-google-ai-agent-posts-six-math-papers-in-a-day-led-by-l-1-3-factoring-bo/
- Zeniteq — Google's Gemini 4 Math Papers Make Unverified Claims: https://www.zeniteq.com/news/google-s-gemini-4-math-papers-make-unverified-claims-xamf6f
- Temperature2 — Google's Cogentic AI posts six math proofs in a day: https://temperature2.com/p/2026-11-26-google-cogentic-six-math-proofs-factoring/
- Emergent — Google Cogentic AI Releases 6 Math Papers in One Day: https://emergent.sh/news/google-cogentic-ai-releases-6-math-papers-one
