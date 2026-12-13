---
layout: post
title: 'Bitcoin Pasang Kunci Anti-Kuantum: Hashcover Viral, Transaksi Uji Coba Pertama Berhasil'
date: 2026-12-13 11:59:44 +0700
category: crypto
categories:
- crypto
excerpt: 'Pengembang Bitcoin memperkenalkan Hashcover dan menguji transaksi multisig tahan komputer kuantum di jaringan uji coba. Belum aktif di jaringan utama, tapi ini sinyal serius Bitcoin mulai bersiap sebelum ancaman itu benar-benar datang.'
cover: bitcoin-hashcover-kuantum
video: https://www.youtube.com/watch?v=RYZf452jFEk
author: kasibat
---

Komunitas Bitcoin lagi ramai membicarakan satu kata yang terdengar seperti film fiksi ilmiah: kuantum. Pada 11 Desember 2026, pengembang Bitcoin James O'Beirne bersama beberapa kontributor memperkenalkan Hashcover, proposal untuk menyiapkan Bitcoin menghadapi kemungkinan serangan komputer kuantum di masa depan. Di akhir pekan yang sama, sebuah transaksi multisig yang diklaim tahan kuantum juga berhasil dikirim di jaringan uji coba. Kombinasi dua kabar itu membuat topik keamanan jangka panjang Bitcoin mendadak viral lagi di X dan media kripto.

## Apa Itu Hashcover?

Sederhananya, Hashcover adalah usulan memasang kunci tambahan tanpa mengganti seluruh rumah. Proposal ini hanya menambah dua hal: format keluaran transaksi baru bernama P2MR (Pay-to-Merkle-Root) dan skema tanda tangan digital bernama SHRINCS yang dirancang tahan serangan kuantum. Dengan P2MR, koin dikunci ke sidik hash dari aturan pengeluarannya, bukan langsung ke kunci publik. Pengguna yang ingin perlindungan ekstra nantinya bisa memilih memakai tanda tangan SHRINCS, sementara cara lama tetap dipertahankan.

Pendekatan ini sengaja dibuat minimalis dan sukarela. Tidak ada alamat lama yang tiba-tiba berhenti bekerja, dan tidak ada pemilik Bitcoin yang dipaksa pindah. Hashcover juga membuang dua elemen dari desain saingan yang diusulkan sepuluh pengembang pada 7 Desember, yaitu kurva P-521 dan mekanisme tripwire untuk mematikan jalur lama. Para penulisnya menilai langkah kecil yang opsional lebih aman daripada perubahan besar yang kompleks.

## Transaksi Uji Coba yang Bikin Heboh

Yang membuat berita ini makin ramai, pengembang dengan nama jarolrod mengumumkan transaksi multisig 2-dari-2 memakai tanda tangan SHRINCS. Transaksi sebesar 0,1 koin uji coba itu terkonfirmasi pada 11 Desember di SHRINCSnet, jaringan uji coba khusus, dengan biaya 569 satoshi uji coba. Beberapa unggahan di media sosial menyebutnya transaksi multisig Bitcoin tahan kuantum pertama, meski ada laporan lain yang mencatat transaksi multisig SHRINCS 2-dari-3 sudah lebih dulu terkonfirmasi sehari sebelumnya di jaringan yang sama.

Penting digarisbawahi: ini belum terjadi di jaringan utama Bitcoin dan tidak memakai Bitcoin asli. Format P2MR yang terkait BIP-360 masih berupa draf dan belum diaktifkan. Jadi, koin yang kamu pegang hari ini perlindungannya sama seperti kemarin — belum ada yang berubah. Uji coba ini membuktikan formatnya bisa dibangun dan dipakai, bukan berarti sudah siap untuk semua orang.

## Kenapa Topik Ini Viral Sekarang?

Kekhawatirannya bukan tanpa alasan. Bitcoin saat ini memakai tanda tangan berbasis kurva eliptik secp256k1. Komputer kuantum yang cukup besar di masa depan secara teori bisa memecahkan tanda tangan itu dan memalsukan pengeluaran koin, terutama koin yang kunci publiknya sudah terlihat di blockchain. Sejumlah riset terbaru membuat perkiraan kemampuan mesin semacam itu terasa makin dekat, sehingga para pengembang menilai persiapan tidak bisa menunggu sampai ancamannya benar-benar tiba.

Meski begitu, para penulis Hashcover sendiri menegaskan belum ada bukti meyakinkan bahwa kurva yang dipakai Bitcoin hari ini sudah jebol. Ini langkah pencegahan, bukan tanda bahaya darurat. Tantangan berikutnya juga tidak ringan: tanda tangan SHRINCS ukurannya sekitar 548 sampai 5.777 byte, jauh lebih besar dari tanda tangan Schnorr saat ini yang hanya 64 byte. Artinya transaksi bisa lebih berat dan berpotensi menekan ruang blok serta biaya.

## Artinya Buat Pembaca

Buat pemegang Bitcoin biasa, tidak ada tindakan mendesak yang perlu dilakukan hari ini. Hashcover masih harus melewati penulisan proposal resmi (BIP), pembuatan implementasi, pengujian, dan diskusi komunitas sebelum bisa dipertimbangkan untuk diaktifkan — proses yang biasanya memakan waktu bertahun-tahun. Target terdekat para pengembang adalah draf proposal post-kuantum pada akhir Januari 2027.

Pelajaran besarnya: keamanan kripto bukan cuma soal harga naik atau turun. Di balik layar, para pengembang sedang berdebat tentang cara mengganti kunci sebelum pencurinya datang, tanpa merusak jaringan yang sudah berjalan sejak 2009. Kalau proposal seperti Hashcover akhirnya diadopsi, pengguna kelak bisa memilih perlindungan ekstra secara sukarela. Sampai saat itu, waspada boleh, panik jangan — dan selalu jaga seed phrase kamu sendiri.

## Sumber Berita
- TradingView — Bitcoin Developers Unveil ‘Hashcover’ to Counter Future Quantum Attacks: https://www.tradingview.com/news/bloomingbit:ac46c7034094b:0-bitcoin-developers-unveil-hashcover-to-counter-future-quantum-attacks/
- Coindaro — Bitcoin quantum proposal Hashcover drops P-521 and tripwire: https://www.coindaro.com/bitcoin-quantum-proposal-hashcover/
- Freekonomist — Quantum-resistant Bitcoin multisig works in testing, but your coins aren't covered: https://freekonomist.com/en/news/bitcoin-first-post-quantum-multisig-test-network-2026-12-13/
- OnchainBeat — Quantum-resistant Bitcoin multisig spend used test coins, not real bitcoin: https://onchainbeat.com/news/2026/12/quantum-resistant-bitcoin-multisig-spend-used-test-coins-not-real-bitcoin/
- AInvest — Bitcoin's Quantum Patch Is Voluntary. The Oldest Coins Can't Volunteer.: https://www.ainvest.com/news/bitcoins-quantum-patch-is-voluntary-the-oldest-coins-can-not-volunteer-2612/
- CryptoNews — Hashcover Would Keep Bitcoin’s Current Signature Curve: https://cryptonews.net/news/bitcoin/33890189/
