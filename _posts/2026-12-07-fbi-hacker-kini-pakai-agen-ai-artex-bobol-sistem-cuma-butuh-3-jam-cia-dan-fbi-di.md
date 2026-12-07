---
layout: post
title: 'FBI: Hacker Kini Pakai Agen AI ARTEX, Bobol Sistem Cuma Butuh 3 Jam — CIA dan FBI Diduga Jadi Korban'
date: 2026-12-07 11:59:14 +0700
category: ai
categories:
- ai
excerpt: FBI memperingatkan hacker kini memakai agen AI bernama ARTEX yang bisa membobol sistem dalam waktu kurang dari tiga jam — dan media AS melaporkan CIA hingga FBI diduga jadi korbannya.
cover: fbi-artex-3-jam
video: https://www.youtube.com/watch?v=YJfvlTTA2Dc
author: kasibat
---

FBI mengeluarkan peringatan keras akhir pekan ini: para hacker kini memakai agen AI untuk membobol sistem komputer dengan kecepatan yang tidak masuk akal. Nama alatnya ARTEX — sebuah framework open-source yang awalnya dibuat untuk menguji keamanan, tapi kemudian dibajak jadi senjata serangan siber otomatis. Dan yang bikin heboh, media Amerika melaporkan sistem milik CIA dan FBI sendiri diduga ikut dibobol lewat alat ini.

## Apa Itu ARTEX?

ARTEX adalah platform penetration testing otonom berbasis AI yang ditulis dalam bahasa Go. Sederhananya, kamu cukup mengetik tujuan serangan dalam bahasa sehari-hari, lalu agen-agen AI di dalamnya yang mengerjakan sisanya: memindai target, mencari celah, menulis exploit, menaikkan hak akses, sampai mencuri data — nyaris tanpa campur tangan manusia.

Yang menarik, ARTEX tidak punya model AI sendiri. Ia "menumpang" ke model-model besar seperti Claude, GPT, DeepSeek, Grok, sampai Kimi. Artinya, siapa pun bisa merakit mesin peretas otomatis ini selama punya akses ke model AI tersebut.

Alat ini pertama kali dirilis di GitHub pada Juli 2026 oleh developer bernama Autumn-27 sebagai alat bantu pertahanan siber. Setelah laporan penyalahgunaan mencuat, repositorinya dihapus pada Oktober 2026. Tapi sudah terlambat: salinan dan versi fork-nya terus beredar, bahkan ada versi komersial bernama ARTEX PRO.

## Kenapa FBI Sampai Turun Tangan?

Dalam peringatan resminya pada 13 November 2026, FBI menyebut pelaku kejahatan sudah memakai ARTEX sejak setidaknya Agustus 2026 untuk menyerang organisasi di berbagai sektor: keuangan, pemerintahan, teknologi, pertahanan, semikonduktor, energi, kesehatan, manufaktur, hingga hukum.

Angka yang paling bikin merinding: beberapa serangan berjalan dari penargetan awal sampai akses penuh (privileged access) dalam waktu kurang dari tiga jam. Padahal dulu, proses seperti itu bisa makan waktu berminggu-minggu.

Korban yang sudah tercatat antara lain lembaga keuangan Korea Selatan, dengan data pribadi sekitar 67.000 orang dicuri, serta serangan supply-chain ke ConnectWise Cloud Backup yang berujung pada percobaan masuk ke lebih dari 2.250 tenant Microsoft 365. Per awal November, peneliti menemukan lebih dari 1.600 konsol ARTEX yang terekspos terbuka di internet — dan jumlah aslinya diperkirakan jauh lebih besar.

## CIA dan FBI Diduga Jadi Korban

Cerita ini makin panas pada 4 Desember 2026, ketika The New York Times melaporkan bahwa pejabat AS menduga hacker yang terafiliasi dengan China memakai ARTEX untuk membobol sistem CIA, FBI, dan Departemen Pertanian AS. Sasarannya antara lain sistem analisis intelijen open-source milik CIA, database kejahatan nasional FBI (NCIC), dan sistem pembayaran petani di Departemen Pertanian.

Penting untuk dicatat: ini masih dugaan. Tidak ada lembaga AS yang secara resmi mengonfirmasi siapa pelakunya, dan pejabat menyebut tidak ada informasi rahasia (classified) yang dicuri. Pihak China pun membantah tuduhan tersebut. Microsoft sebelumnya juga melaporkan kelompok yang didukung negara, termasuk klaster Salt Typhoon, memakai ARTEX.

## Bukan Cuma ARTEX, Ini Tren yang Lebih Besar

FBI bukan satu-satunya yang bersuara. Amazon melaporkan sensor honeypot-nya mendeteksi kampanye ARTEX yang mencuri kredensial AI dalam "skala industri", bahkan memakai video deepfake untuk mengelabui verifikasi identitas di bursa kripto. CISA, badan keamanan siber AS, mengeluarkan peringatan terpisah pada 30 November soal framework ofensif berbasis agen AI.

Pada Sabtu, 5 Desember 2026, FBI merilis pengumuman layanan publik (PSA) terbaru dengan 102 alamat IP yang terindikasi terkait serangan AI, plus panduan pertahanan. Pesannya jelas: ini bukan soal satu alat, tapi pergeseran besar menuju serangan siber yang sebagian besar berjalan otomatis.

## Pertahanan Manusia Kalah Cepat, Jadi Harus Otomatis

FBI menyarankan para pembela sistem untuk melawan kecepatan mesin dengan mesin juga: cabut kredensial yang bocor secara otomatis, isolasi sistem yang terinfeksi dalam hitungan menit, ganti kredensial mesin yang permanen dengan token berumur pendek, dan pantau log identitas untuk perubahan izin yang mencurigakan.

FBI juga mengingatkan bahwa ARTEX tidak menemukan trik baru — ia hanya mengeksploitasi kelemahan lama jauh lebih cepat: kata sandi default, kunci API yang tertinggal di kode, antarmuka tanpa autentikasi, dan software yang belum di-patch.

## Apa Artinya Buat Kita?

Buat pengguna biasa, kabar ini bukan alasan panik, tapi alasan untuk berbenah. Nyalakan autentikasi dua faktor di semua akun penting, pakai passkey kalau tersedia, segera instal update keamanan, dan jangan pernah menyimpan kata sandi atau kunci API di dalam kode atau file yang bisa diakses publik.

ARTEX adalah bukti nyata bahwa agen AI kini bekerja di dua sisi: membantu manusia bekerja lebih cepat, tapi juga membantu penjahat menyerang lebih cepat. Perlombaan siber berikutnya bukan lagi manusia melawan manusia — melainkan agen melawan agen. Dan yang paling lambat beradaptasi, dialah yang paling berisiko.

## Sumber Berita

- FBI IC3 — Threat Overview of ARTEX Autonomous Penetration Testing Framework: https://www.ic3.gov/CSA/2026/261113.pdf
- BleepingComputer — FBI warns ARTEX AI hacking tool is powering global cyberattacks: https://www.bleepingcomputer.com/news/security/fbi-warns-artex-ai-hacking-tool-is-powering-global-cyberattacks/
- BleepingComputer — FBI urges automated defenses against AI-powered cyberattacks: https://www.bleepingcomputer.com/news/security/fbi-urges-automated-defenses-against-ai-powered-cyberattacks/
- The Register — Attackers are using AI agents to automate cybercrime at 'industrial scale,' FBI and AWS warn: https://www.theregister.com/a/5310223
- Interesting Engineering — China-linked hackers suspected of using AI tools in CIA, FBI attacks: https://interestingengineering.com/ai-robotics/china-linked-hackers-us-government-cyberattacks
- Sambad English — Report: China-linked hackers suspected of breaching CIA, FBI systems using AI tool: https://sambadenglish.com/miscellany/sci-tech/report-china-linked-hackers-suspected-of-breaching-cia-fbi-systems-using-ai-tool-12869010
