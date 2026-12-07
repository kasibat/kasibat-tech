---
layout: post
title: '2 Miliar Data Login Bocor: Gmail, Facebook, sampai Roblox Kena — Cek Akunmu Sekarang'
date: 2026-11-28 11:59:56 +0700
category: berita
categories:
- berita
excerpt: Peneliti keamanan Jeremiah Fowler menemukan database berisi sekitar 2 miliar data login yang bisa diakses siapa saja tanpa password — dan topik ini lagi ramai banget di Indonesia hari ini, dari Gmail sampai Roblox.
cover: data-breach
video: https://www.youtube.com/watch?v=5CJx774pCSY
author: kasibat
---

Bayangin ada sebuah gudang raksasa di internet yang isinya sekitar 2 miliar data login — email, username, password, bahkan cookie dan token sesi — dan gudang itu tidak dikunci sama sekali. Siapa pun yang menemukannya bisa masuk dan mengambil isinya. Itulah yang ditemukan peneliti keamanan siber Jeremiah Fowler dan dilaporkan pada 24 November 2026. Kabar ini masih jadi perbincangan panas di Indonesia sampai hari ini, Sabtu 28 November 2026, karena daftar layanannya berisi nama-nama yang kita pakai tiap hari.

## Apa yang sebenarnya bocor?

Database itu berisi sekitar 2 miliar catatan login yang tersimpan dalam 8.471 folder, semuanya dalam bentuk teks biasa alias tanpa enkripsi dan tanpa perlindungan password. Isinya bukan cuma password: ada alamat email, nama pengguna, cookie browser, token sesi, sampai info perangkat. Fowler menyebut ini kumpulan kredensial terbesar yang pernah ia temukan selama bertahun-tahun meneliti — 13 kali lebih besar dari temuan 149 juta login yang ia laporkan awal tahun ini.

Yang bikin merinding, datanya mencakup layanan yang dipakai hampir semua orang. Berdasarkan hitungan Fowler, ada sekitar 608 juta catatan alamat Gmail, 114 juta akun layanan Google, 88 juta akun Facebook, 41,7 juta akun Roblox, 36,6 juta akun Amazon, 32,8 juta akun X, dan 31 juta akun Instagram. Ada juga puluhan juta akun dari Yahoo, Microsoft, Discord, dan YouTube, plus 61 juta alamat email .gov dan 46 juta alamat .edu.

## Bukan Google atau Facebook yang diretas

Ini bagian yang penting dan sering disalahpahami: tidak ada bukti bahwa Google, Facebook, atau Roblox sendiri yang dibobol. Fowler menegaskan tidak ada indikasi perusahaan-perusahaan itu diretas untuk menyusun database ini. Datanya diduga berasal dari malware pencuri data alias infostealer — program jahat yang diam-diam menyedot semua login yang tersimpan di komputer atau HP korban, biasanya lewat software bajakan, cheat game, tawaran “Robux gratis”, iklan berbahaya, atau email phishing.

Itulah kenapa angka Roblox-nya tinggi banget: 41,7 juta catatan. Anak-anak dan remaja yang suka download mod atau cheat game jadi sasaran empuk malware jenis ini. Lebih jauh lagi, ada sekitar 400.000 dokumen yang diduga berasal dari malware yang lebih canggih, yang sampai membuat folder terpisah untuk tiap korban — lengkap dengan isi clipboard, info sistem, dan data dompet crypto. Fowler juga menemukan ribuan login layanan Tor .onion, sesuatu yang baru pertama kali ia lihat dalam skala sebesar ini.

## Kenapa kabar ini viral banget hari ini?

Selain angkanya yang gila-gilaan, topik “2 miliar data login diduga bocor” masuk daftar paling ramai di Indonesia hari ini, dengan jutaan interaksi di media sosial. Wajar saja: hampir semua orang punya akun Gmail, Facebook, atau Instagram, dan banyak keluarga Indonesia yang anaknya main Roblox tiap hari. Begitu orang sadar bahwa kebocoran ini bukan soal satu perusahaan, tapi soal perangkat mereka sendiri yang mungkin sudah terinfeksi, rasa paniknya langsung menyebar.

Perlu juga diluruskan: 2 miliar catatan bukan berarti 2 miliar korban. Satu orang bisa punya puluhan login di satu perangkat, dan banyak catatan yang duplikat. Tapi tetap saja, Fowler tidak tahu siapa pemilik database itu, sudah berapa lama terbuka, dan apakah ada pihak jahat yang sempat menyalin isinya sebelum penyedia hosting menutup aksesnya beberapa hari setelah dilaporkan.

## Terus, apa yang harus kita lakukan?

Jangan panik, tapi jangan juga santai. Langkah pertama: bersihkan dulu perangkat yang dicurigai terinfeksi — jalankan scan antivirus menyeluruh, atau reset perangkat kalau perlu. Soalnya, ganti password di perangkat yang masih terinfeksi itu percuma; password barumu bisa langsung dicuri lagi.

Setelah perangkat bersih, ganti password mulai dari email utama, karena email adalah kunci untuk mereset semua akun lain. Lalu keluar (sign out) dari semua sesi dan perangkat, supaya token sesi yang bocor tidak bisa dipakai lagi. Aktifkan autentikasi dua faktor dan passkey di mana pun tersedia, dan biasakan satu password unik untuk tiap akun — jangan pakai password yang sama di mana-mana. Terakhir, waspada terhadap tautan dan file mencurigakan, terutama yang menjanjikan cheat game atau software gratisan.

## Intinya

Kebocoran 2 miliar login ini adalah pengingat keras: keamanan akun bukan cuma urusan perusahaan besar, tapi juga soal kebiasaan kita sehari-hari. Sekali malware masuk ke perangkat, semua akun yang tersimpan di browser bisa ikut bocor sekaligus. Momen viral ini adalah waktu yang tepat untuk bersih-bersih perangkat dan memperbarui password — sebelum orang lain yang melakukannya untukmu.

## Sumber Berita

- TechRadar — Massive data breach exposes 2 billion credentials — email addresses, login names, passwords, and more all leaked online in major database breach: https://www.techradar.com/pro/security/massive-data-breach-exposes-2-billion-credentials-email-addresses-login-names-passwords-and-more-all-leaked-online-in-major-database-breach
- Cybernews — 2 Billion Records Exposed in Massive Credential Leak: https://cybernews.com/security/supersized-dataset-2-billion-records-exposed/
- Hackread — Open database exposed 2 billion credential records, including session tokens: https://hackread.com/database-exposed-credential-records-session-tokens/
- HotHardware — Public Server Exposes 2 Billion Logins And Passwords Are Just The Start: https://hothardware.com/news/public-server-exposes-2-billion-logins-and-passwords
- Neowin — Dataset containing 2 billion records gets exposed online: https://www.neowin.net/news/dataset-containing-2-billion-records-gets-exposed-online/
- MediaKompeten — Jeremiah Fowler Temukan 2 Miliar Data Login Bocor di Internet: https://www.mediakompeten.co.id/jeremiah-fowler-data-login-bocor
