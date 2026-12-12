---
layout: post
title: 'Dompet Ledger Bikin Heboh: Pengguna Bitcoin Taproot Diminta Pindahkan Dana Hari Ini Juga'
date: 2026-12-12 11:58:27 +0700
category: crypto
categories:
- crypto
excerpt: 'Ledger mengonfirmasi celah pada aplikasi Bitcoin versi lama untuk alamat Taproot bc1p. Sekitar 1.211 BTC dinilai berpotensi terpapar, dan pengguna terdampak diminta update lalu memindahkan dana.'
cover: ledger-taproot-bitcoin
video: https://www.youtube.com/watch?v=bBKuKiLG2XQ
author: kasibat
---

Komunitas crypto lagi ramai membicarakan peringatan keamanan dari Ledger, salah satu merek dompet perangkat keras paling dikenal. Pada 11 Desember 2026, Ledger meminta sebagian pengguna Bitcoin untuk segera memindahkan dana mereka. Bukan semua pengguna, ya — yang terdampak adalah mereka yang pernah mengirim Bitcoin dari alamat Taproot, yaitu alamat yang diawali bc1p, memakai aplikasi Bitcoin Ledger versi lebih lama dari 2.6.0.

## Awalnya dari laporan alamat yang terkuras

Isu ini mencuat setelah Robert Clarke, salah satu pendiri Satflow, memperingatkan lewat X pada 10 Desember. Ia mengaku membantu beberapa orang yang saldo Taproot-nya terkuras, sementara saldo di alamat lain dari frasa pemulihan yang sama tetap utuh. Pola aneh itulah yang membuat banyak orang langsung waspada: kalau seed phrase bocor, biasanya semua alamat ikut kena.

Galaxy Research kemudian meneliti data on-chain dan menemukan 22 alamat Taproot yang dikosongkan antara 1 sampai 10 Desember dengan pola yang cocok dengan laporan tersebut, totalnya sekitar 1,1 BTC. Mereka juga memperkirakan ada sekitar 52.000 alamat yang masuk kelompok berisiko dengan total saldo sekitar 1.211 BTC, atau kira-kira 0,006% dari pasokan Bitcoin. Angka 1.211 BTC itu estimasi paparan, bukan jumlah yang sudah hilang.

## Masalahnya di mana?

Menurut penjelasan para peneliti, biang masalahnya ada pada cara aplikasi Bitcoin versi lama membuat nonce, yaitu angka acak sekali pakai di dalam tanda tangan transaksi Taproot. Kalau angka acak itu lemah, tanda tangan lama yang tercatat permanen di blockchain bisa dikumpulkan dan dipakai untuk menghitung balik kunci privat alamat tersebut. Risiko terutama muncul pada alamat yang sudah sering dipakai, sekitar 55 input transaksi atau lebih.

Kabar baiknya, ini bukan cacat pada Bitcoin atau teknologi Taproot itu sendiri. Galaxy Research menyebut masalah ini hampir pasti spesifik pada aplikasi Bitcoin buatan Ledger. Ledger juga menegaskan frasa pemulihan rahasia tidak terdampak. Alamat Native SegWit bc1q, nested SegWit, alamat legacy, dan akun Taproot yang hanya pernah menerima dana dinyatakan tidak berisiko.

## Kenapa cukup update saja tidak cukup?

Ledger sebenarnya sudah merilis versi 2.6.0 pada 12 November 2026 yang memperbaiki cara pembuatan nonce. Masalahnya, tanda tangan lama tidak bisa dihapus dari blockchain. Jadi memperbarui aplikasi hanya mencegah masalah baru, sedangkan kunci alamat lama yang mungkin sudah terpapar tetap berisiko. Itulah sebabnya dana harus dipindahkan, bukan sekadar update.

Urutan langkahnya penting. Untuk Nano S Plus, Nano X, Nano Gen5, Flex, dan Stax, Ledger menyarankan update aplikasi Bitcoin ke 2.6.0 terlebih dahulu, baru memindahkan dana Taproot — idealnya ke dompet baru dengan frasa pemulihan baru yang dibuat di perangkat yang sudah diperbarui, atau minimal ke akun lain atau alamat bc1q. Pindah ke alamat berikutnya di akun Taproot yang sama dianggap tidak cukup. Pengguna Nano S lama diminta segera memindahkan dana ke akun Native SegWit bc1q dan memverifikasi alamat tujuan di layar perangkat.

## Pelajaran buat kita semua

Buat pembaca Kasibat Tech, kejadian ini pengingat penting bahwa hardware wallet bukan jaminan bebas risiko kalau perangkat lunaknya jarang diperbarui. Biasakan mengecek pembaruan resmi, hindari memakai ulang alamat Bitcoin yang sama berkali-kali, dan selalu cocokkan alamat tujuan di layar perangkat sebelum menandatangani transaksi.

Satu hal lagi yang tidak kalah penting: momen kepanikan seperti ini sering dimanfaatkan penipu. Ledger menegaskan mereka tidak akan menelepon, mengirim DM, atau meminta frasa pemulihan 24 kata. Jadi kalau ada pihak yang mengaku dari dukungan Ledger dan meminta seed phrase kamu, itu sudah pasti penipuan. Tetap tenang, ikuti panduan resmi, dan jangan pernah membagikan frasa pemulihan ke siapa pun.

## Sumber Berita
- Decrypt — Ledger Confirms Taproot Flaw in Older Bitcoin App, Urges Users to Move Funds Today: https://decrypt.co/384994/ledger-users-urged-to-move-taproot-bitcoin-after-researcher-flags-key-exposure-flaw
- The Block — Ledger confirms flaw in older Bitcoin app versions, urges affected Taproot users to move funds today: https://www.theblock.co/news/business/2026-12-11-ledger-confirms-flaw-in-older-bitcoin-app-versions-urges-affected-taproot-users-to-move-funds-today-454711
- CoinMarketCap — Ledger Mengonfirmasi Risiko Taproot pada Aplikasi Bitcoin Versi Lama, Menyarankan Pengguna Memindahkan Dana: https://coinmarketcap.com/academy/id/article/ledger-confirms-taproot-risk-older-bitcoin-app
- TheStreet — Ledger urges Bitcoin holders to act quickly over app flaw: https://www.thestreet.com/crypto/markets/ledger-urges-bitcoin-holders-to-act-quickly-over-app-flaw
- Cryptonesia — Celah Ledger Taproot: Risiko Kunci Bitcoin dan Cara Mitigasi: https://cryptonesia.id/articles/ledger-taproot-celah-kunci-bitcoin
