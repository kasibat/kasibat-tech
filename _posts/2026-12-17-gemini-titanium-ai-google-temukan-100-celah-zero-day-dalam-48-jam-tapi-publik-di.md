---
layout: post
title: 'Gemini Titanium: AI Google Temukan 100+ Celah Zero-Day dalam 48 Jam, Tapi Publik Dilarang Pakai'
date: 2026-12-17 11:59:12 +0700
category: ai
categories:
- ai
excerpt: 'Google merilis Gemini Titanium, model AI khusus keamanan siber yang dalam uji 48 jam membantu peneliti menemukan lebih dari 100 celah zero-day. Aksesnya dikunci hanya untuk mitra terverifikasi — dan justru itu yang membuatnya viral.'
cover: gemini-titanium-keamanan-siber
video: https://www.youtube.com/watch?v=KHudyYPGigk
author: kasibat
---

Bayangkan sebuah AI yang tugasnya bukan menulis puisi atau menjawab chat, melainkan berburu celah keamanan di internet — dan dalam dua hari saja menemukan lebih dari 100 celah yang belum diketahui siapa pun. Itulah Gemini Titanium, model terbaru Google DeepMind yang diumumkan 16 Desember 2026 dan langsung ramai dibicarakan hari ini, 17 Desember 2026.

## Apa Itu Gemini Titanium?

Titanium adalah model frontier pertama Google yang didedikasikan khusus untuk keamanan siber. Menurut Google, model ini dilatih untuk tujuh pekerjaan sekaligus: menemukan kerentanan, membuktikan celah bisa dieksploitasi, melakukan penetration testing, membuat patch perbaikan, membedah malware, membantu operasi keamanan, dan melakukan red-teaming terhadap sistem AI lain. Jadi ini bukan chatbot biasa yang diberi prompt keamanan, melainkan mesin spesialis dari awal.

Angka yang membuat heboh datang dari uji awalnya. Google meminjamkan Titanium selama 48 jam kepada lima peneliti dan kelompok riset keamanan eksternal. Hasilnya, mereka menemukan dan melaporkan lebih dari 100 kerentanan zero-day — celah yang belum diketahui pembuat softwarenya sehingga belum ada perbaikannya — di sistem-sistem kritis di internet. Semua temuan itu kini masuk proses responsible disclosure, artinya dilaporkan diam-diam ke pemilik sistem agar diperbaiki dulu sebelum diumumkan ke publik.

Di internal Google, tim keamanan Chrome memakai Titanium lewat CodeMender, agen AI pencari dan penambal celah, untuk memeriksa kode Chromium. Google mengklaim model ini menemukan lima kali lebih banyak kerentanan terverifikasi dibanding model pesaing sekelasnya, termasuk 140 kerentanan yang sebelumnya tidak diketahui. Di benchmark publik, Titanium mencatat 92,2% di SEC-bench Pro untuk penemuan kerentanan dan 99,2% di SRE-Bench untuk reverse engineering. Perlu dicatat, angka-angka ini berasal dari pengujian Google dan mitranya, belum ada reproduksi independen.

## Kenapa Publik Tidak Boleh Memakainya?

Di sinilah letak viralnya: AI sekuat ini justru tidak dijual bebas. Akses Titanium hanya dibuka lewat Fairwind Beacon, tingkatan baru yang lebih ketat dari program pertahanan siber Fairwind milik Google. Yang boleh masuk hanya operator infrastruktur kritis yang disetujui, pemerintah sekutu, serta penyedia red-team dan riset keamanan berizin yang lolos pemeriksaan tambahan. Mitra awal yang disebut antara lain CrowdStrike, Palo Alto Networks, SentinelOne, Zscaler, Fortinet, Chainguard, Snowflake, Menlo Security, dan Armadin.

Alasannya masuk akal sekaligus bikin debat. Kemampuan menemukan dan mengeksploitasi celah adalah pedang bermata dua: di tangan pembela, ia mempercepat penambalan; di tangan penyerang, ia bisa mengotomatisasi serangan. Google menyatakan para penyerang sudah mulai memakai agen AI untuk mengotomatisasi operasi siber, sehingga para pembela butuh alat yang sama kuatnya — tapi dengan gerbang yang rapat. Harganya pun bukan harga konsumen: 6 dolar AS per juta token input dan 30 dolar AS per juta token output untuk mitra yang diterima, dan Google menegaskan saat ini tidak ada rencana menjadikannya model Gemini arus utama untuk publik.

## Apa Artinya Buat Kita?

Buat pengguna biasa, Titanium tidak akan muncul di aplikasi Gemini di HP kita. Manfaatnya terasa tidak langsung: browser Chrome, layanan cloud, dan infrastruktur penting seperti listrik, perbankan, dan rumah sakit berpotensi ditambal celahnya jauh lebih cepat sebelum dieksploitasi penjahat siber. Kecepatan menemukan 100+ celah dalam 48 jam menunjukkan perlombaan baru — bukan lagi manusia lawan manusia, melainkan AI pembela lawan AI penyerang.

Namun ada sisi yang patut diawasi. Kalau hanya segelintir organisasi besar dan pemerintah yang memegang AI keamanan terkuat, perusahaan kecil dan pembela independen di luar daftar bisa tertinggal. Pertanyaan besarnya ke depan: seberapa luas Google membuka akses ini, dan apakah temuan-temuan zero-day tadi benar-benar berakhir menjadi patch yang sampai ke pengguna. Untuk sekarang, Titanium adalah sinyal jelas bahwa era AI spesialis yang dikunci rapat sudah dimulai.

## Sumber Berita
- TechCrunch — Google launches Titanium, its first dedicated frontier cyber model: https://techcrunch.com/2026/12/16/google-launches-titanium-its-first-dedicated-frontier-cyber-model/
- 9to5Google — Gemini Titanium is Google’s new frontier cybersecurity model: https://9to5google.com/2026/12/16/gemini-titanium/
- The Hindu BusinessLine — Google launches Gemini Titanium AI model to detect software vulnerabilities and counter cyberattacks: https://www.thehindubusinessline.com/info-tech/google-rolls-out-gemini-titanium-as-ai-driven-cyber-threats-raise-security-concerns/article71825667.ece
- Neowin — Google unveils Gemini Titanium, its most powerful AI cybersecurity model yet: https://www.neowin.net/news/google-unveils-gemini-titanium-its-most-powerful-ai-cybersecurity-model-yet/
