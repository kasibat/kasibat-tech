---
layout: post
title: 'MiniMax M4: Model AI 2,74 Triliun Parameter yang Bikin Heboh karena Murah dan Kuat di Chip Non-Nvidia'
date: 2026-12-06 11:58:53 +0700
category: ai
categories:
- ai
excerpt: MiniMax M4 rilis 3 Desember 2026 dengan 2,74 triliun parameter, konteks 1 juta token, dan harga API mulai $0,80 per juta token — tapi bobot open-weight-nya belum bisa diunduh.
cover: minimax-m4-chip
video: https://www.youtube.com/watch?v=dpp8RLwXdeU
author: kasibat
---

MiniMax M4 resmi meluncur pada 3 Desember 2026 dan langsung jadi salah satu topik AI paling ramai minggu ini. Model flagship terbaru dari perusahaan AI asal Tiongkok ini hadir sebagai model multimodal dengan total 2,74 triliun parameter, 66 miliar parameter aktif per token, dan jendela konteks sampai 1 juta token. Angka-angkanya terdengar raksasa, tapi justru cara MiniMax mengemasnya yang bikin banyak orang penasaran.

## Kenapa M4 langsung viral?

M4 datang di momen yang pas: hanya beberapa hari setelah gelombang rilis model AI awal Desember, dan di tengah perbincangan soal pembatasan ekspor chip. MiniMax mengklaim M4 dirancang untuk tetap kencang meski tidak berjalan di chip Nvidia kelas atas. Model ini dioptimalkan untuk chip dalam negeri Tiongkok seperti Huawei Ascend 950DT dan T-Head Zhenwu M890, lengkap dengan teknologi MSA2 dan MFlashKV yang memindahkan sebagian memori kerja ke SSD agar kebutuhan memori cepat (HBM) bisa ditekan.

Singkatnya, M4 bukan cuma pamer ukuran. Ia membawa pesan: model AI kelas frontier bisa dibuat lebih hemat komputasi. Klaim MiniMax, di chip Ascend 950DT, M4 bisa mencapai throughput decoding 1.589 token per detik per chip. Angka dari vendor memang perlu diuji independen, tapi arahnya jelas — efisiensi jadi senjata utama M4.

## Seberapa pintar dan semurah apa?

Dari sisi harga, M4 terbilang agresif. Lewat API MiniMax, tarifnya $0,80 per juta token input, $3,10 per juta token output, dan $0,05 per juta token input yang ter-cache. Itu jauh lebih murah dibanding banyak model proprietary papan atas, sehingga menarik buat developer dan perusahaan yang menjalankan agent AI dalam volume besar.

Soal kemampuan, MiniMax mengklaim M4 meraih skor terbaik di antara model open-weight pada 27 dari 30 benchmark dalam laporan teknisnya. Sementara itu, Artificial Analysis mencatat skor 47 untuk M4, setara dengan Kimi K3.1 Pro sebagai model open-weight teratas. Artinya, M4 berada di papan atas kelasnya — meski tetap berada di bawah model proprietary terbaik dari Anthropic, OpenAI, dan Google.

## Buat apa M4 paling cocok?

MiniMax memosisikan M4 untuk tugas-tugas berat dan berjangka panjang: coding, alur kerja agent AI, riset, computer use, sampai analisis keuangan. Konteks 1 juta token membuatnya bisa “membaca” dokumen, codebase, atau riwayat percakapan yang sangat panjang tanpa mudah lupa. Ada juga pengaturan kedalaman penalaran (low, medium, high, xhigh, max) sehingga pengguna bisa memilih antara hemat biaya atau berpikir lebih dalam.

Buat kamu yang suka eksperimen, M4 sudah bisa dicoba lewat MiniMax API, langganan M Plan, dan platform MiniMax Code. Beberapa kreator di YouTube sudah mengujinya untuk coding, membuat game, sampai render 3D — hasilnya ada yang mengesankan, ada juga yang lambat di tugas tertentu. Jadi, jangan telan mentah-mentah klaim benchmark; coba sendiri untuk kebutuhanmu.

## Satu catatan penting: belum benar-benar open-weight

Meski sering disebut model open-weight, bobot M4 belum bisa diunduh saat artikel ini ditulis. MiniMax berjanji merilis bobotnya dalam beberapa minggu ke depan, setelah evaluasi keamanan internal dan pihak ketiga selesai. Jadi untuk sekarang, M4 adalah model yang bisa dipakai lewat API — bukan model yang bisa kamu jalankan sendiri di laptop.

Buat pembaca di Indonesia, pelajarannya sederhana: perang model AI kini bukan cuma soal siapa paling pintar, tapi siapa paling efisien dan paling murah. Kalau janji bobot terbukanya ditepati, M4 bisa jadi pilihan menarik untuk riset, coding, dan agent AI. Kalau tidak, ia tetap akan dikenang sebagai rilis yang membuktikan bahwa keterbatasan chip justru bisa melahirkan inovasi arsitektur.

## Sumber Berita
- BetaNews — MiniMax M4 launches by API, open weights promised later: https://betanews.com/article/minimax-m4-model-api-launch/
- AF.net — MiniMax Launches 2.74T Parameter M4 Model at $0.80 per Million Tokens: https://af.net/realtime/minimax-launches-2-74t-parameter-m4-model-at-0-80-per-million-tokens/
- SW Architect — December AI: Ergo, MiniMax M4 and eight other launches: https://www.swarchitect.net/en/ai-launches-2026-12/
- The Model Atlas — MiniMax M4 explained: specs, pricing, benchmarks and access: https://themodelatlas.com/blog/minimax-m4-explained/
- AI in China — MiniMax M4: The 2.74-Trillion-Parameter Model Built for a World Without Nvidia: https://www.ainchina.com/blog/minimax-m4-china-frontier-model-compute-constraints-2026/
- Longbridge — MiniMax Releases 2.74 Trillion Parameter Flagship M4: https://longbridge.com/en/news/307679594
