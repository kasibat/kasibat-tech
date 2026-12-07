---
layout: post
title: AI Menemukan Celah di Enkripsi Internet, OpenAI dan Anthropic Akhirnya Buka Suara
date: 2026-12-06 12:00:05 +0700
category: ai
categories:
- ai
excerpt: Dua raksasa AI mengonfirmasi model mereka yang belum dirilis menemukan kelemahan matematika di sistem kriptografi pelindung internet — dan keduanya mempercepat migrasi ke enkripsi post-quantum hingga paruh pertama 2027.
cover: openai-anthropic-enkripsi
video: https://www.youtube.com/watch?v=GjSZIecWSz0
author: kasibat
---

Dunia teknologi sempat dibuat heboh selama sepekan terakhir oleh rumor bahwa AI sudah berhasil membobol enkripsi internet. Pada Sabtu, 5 Desember 2026, Anthropic dan OpenAI akhirnya buka suara lewat pernyataan bersama: para peneliti di kedua perusahaan memang menemukan kelemahan pada sebagian kriptografi yang melindungi internet — tapi ceritanya jauh lebih tenang daripada rumor yang beredar di media sosial.

## Apa yang sebenarnya ditemukan?

Menurut pernyataan bersama itu, kelemahan tersebut ditemukan secara terpisah oleh peneliti Anthropic dan OpenAI saat mereka menguji model-model AI yang belum dirilis, dalam beberapa bulan terakhir. Kelemahannya ada pada matematika di balik sistem enkripsi itu — dan menurut kedua perusahaan, kelemahan itu sebenarnya sudah ada sejak dulu, bukan sesuatu yang baru diciptakan AI.

Yang penting: kedua lab menegaskan temuan ini tidak memengaruhi standar kriptografi post-quantum dari NIST, dan bukan ancaman langsung bagi masyarakat umum. Mereka juga menegaskan temuan ini tidak ada hubungannya dengan makalah lattice cryptography Anthropic yang ramai dibahas akhir November lalu.

## Kenapa kabar ini sempat bikin panik?

Sebelum pernyataan resmi keluar, rumor di X sudah telanjur liar: ada yang mengklaim RSA-2048 — enkripsi yang dipakai perbankan dan banyak layanan online — sudah jebol. Faktanya, tidak ada lab AI yang pernah mengklaim berhasil memecahkan RSA. Yang benar-benar dipublikasikan Anthropic pada 30 November adalah empat makalah tentang algoritma kuantum teoretis menyerang enkripsi berbasis lattice, yang oleh para kriptografer disebut "galactic" alias secara praktis tidak mungkin dijalankan, bahkan dengan komputer kuantum masa depan.

Kepanikan itu sempat terasa nyata di pasar: harga kripto merosot pada Kamis, 3 Desember, dan bursa seperti Binance serta River memindahkan dana cold-storage mereka ke alamat baru yang lebih aman sebagai langkah pencegahan.

## Pemerintah AS ikut turun tangan

Anthropic dan OpenAI mengatakan mereka langsung melaporkan temuan ini ke pemerintah Amerika Serikat, dan pemerintah menyinggung penemuan tersebut dalam pengumuman pada 2 Desember 2026. Badan keamanan NSA bersama CISA dan Kantor Direktur Siber Nasional kemudian mendesak pemilik sistem keamanan nasional untuk mempercepat migrasi ke kriptografi post-quantum.

Desakan itu tidak datang sendirian. Pada 3 Desember, koalisi perusahaan teknologi besar — Amazon, Apple, Cloudflare, Google, Meta, Microsoft, Oracle, plus OpenAI dan Anthropic — ikut menyerukan agar semua organisasi mempercepat migrasi ke enkripsi post-quantum "sesegera mungkin". CEO Cloudflare, Matthew Prince, bahkan menulis di X bahwa ini masalah mendesak, meski detail lengkapnya belum bisa dibagikan.

## Migrasi dipercepat ke 2027

Langkah paling konkret datang dari kedua lab itu sendiri. Anthropic dan OpenAI menyatakan mereka "secara agresif" memajukan migrasi sistem internal mereka ke kriptografi post-quantum — dari jadwal semula yang masih beberapa tahun lagi, menjadi paruh pertama 2027, dengan sistem-sistem kritis yang selesai lebih dulu.

Di sisi lain, mereka justru mengetatkan keran informasi: akses ke temuan tersebut dibatasi, keamanan di sekitar model-model paling canggih diperketat, dan metode penemuan maupun lini masa pastinya tidak dipublikasikan. Alasannya jelas — mereka tidak mau temuan ini dipakai pihak jahat untuk menyerang kriptografi yang masih dipakai luas hari ini.

## Apa artinya buat kita?

Buat pengguna biasa, pesannya menenangkan: tidak ada alasan untuk panik atau buru-buru mengganti semua password hanya karena kabar ini. Enkripsi yang melindungi email, perbankan online, dan pesanmu hari ini tidak serta-merta jebol. Tapi buat perusahaan dan lembaga yang mengelola data sensitif, pesannya berbeda: jadwal migrasi ke enkripsi post-quantum yang dulu terasa masih jauh, kini mendadak terasa dekat.

Kisah ini juga menandai babak baru yang menarik: AI kini bukan cuma alat bantu riset, tapi sudah bisa menemukan kelemahan matematika yang lolos dari mata manusia selama puluhan tahun. Pertanyaannya bukan lagi apakah AI bisa menemukan celah enkripsi — tapi seberapa cepat para pembela bisa menambalnya sebelum ada yang menyalahgunakannya.

## Sumber Berita

- Anthropic — Joint statement from Anthropic and OpenAI on recent advances in cryptography: https://www.anthropic.com/news/joint-statement-cryptography
- Reuters — OpenAI, Anthropic speed up efforts to prevent cryptography attacks: https://www.reuters.com/technology/openai-anthropic-speed-up-efforts-prevent-cryptography-attacks-2026-12-05/
- Engadget — OpenAI and Anthropic confirm their models found weaknesses in the internet's encryption: https://www.engadget.com/2337128/openai-and-anthropic-confirm-their-models-found-weaknesses-in-the-internets-encryption/
- The Block — OpenAI, Anthropic say their AI models found weaknesses in internet cryptography as Binance, River move coins: https://www.theblock.co/news/ecosystems/2026-12-05-openai-anthropic-say-their-ai-models-found-weaknesses-in-internet-cryptography-as-binance-river-move-coins-450786
- Reuters — US tech companies tell organizations to migrate to advanced encryption 'as soon as possible': https://www.reuters.com/business/retail-consumer/us-tech-companies-tell-organizations-migrate-advanced-encryption-as-soon-2026-12-03/
- CTech — OpenAI and Anthropic confirm cryptographic weaknesses in internet security, move post-quantum upgrade to 2027: https://www.calcalistech.com/ctechnews/article/bjnbs1feqe
