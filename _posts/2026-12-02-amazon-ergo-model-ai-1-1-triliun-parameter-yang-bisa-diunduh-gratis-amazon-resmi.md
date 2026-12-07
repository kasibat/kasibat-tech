---
layout: post
title: 'Amazon Ergo: Model AI 1,1 Triliun Parameter yang Bisa Diunduh Gratis, Amazon Resmi Kembali ke Arena LLM'
date: 2026-12-02 11:59:59 +0700
category: ai
categories:
- ai
excerpt: Amazon meluncurkan Ergo, model AI open-weight pertamanya untuk coding dan agen AI perusahaan, di AWS re:Invent 2026 — besar, cepat, murah, dan bobotnya bisa diunduh gratis.
cover: aws-ergo-dc
video: https://www.youtube.com/watch?v=sP07X6AV2Kk
author: kasibat
---

Amazon resmi kembali ke arena model AI besar. Pada 1 Desember 2026, di konferensi tahunan AWS re:Invent di Las Vegas, Amazon meluncurkan Ergo — model AI open-weight pertamanya yang dirancang khusus untuk coding dan agen AI perusahaan. Pengumuman ini langsung ramai dibicarakan karena Amazon sudah setahun tidak merilis model besar sejak keluarga Nova, dan kini mereka datang dengan model raksasa yang bobotnya dibuka untuk publik.

## Apa itu Amazon Ergo?

Ergo adalah model transformer berarsitektur mixture-of-experts (MoE) dengan total 1,1 triliun parameter, tapi hanya sekitar 55 miliar parameter yang aktif untuk setiap token yang diproses. Artinya, model ini punya kapasitas raksasa namun tetap efisien saat berjalan. Ia mendukung context window hingga 1 juta token dengan output maksimal 128.000 token, sehingga cocok untuk tugas panjang seperti mengerjakan satu fitur utuh dari dokumen desain atau memeriksa dokumen terhadap sebuah kebijakan.

## Kenapa Ergo langsung viral?

Alasan pertama adalah statusnya sebagai model open-weight. Bobot Ergo bisa diunduh gratis dari Hugging Face, dijalankan di perangkat sendiri, dan di-fine-tune dengan data sendiri untuk keperluan komersial, selama mengikuti lisensi dan kebijakan penggunaan Amazon. Bagi perusahaan, ini berarti data sensitif tidak harus keluar dari server mereka sendiri — sebuah poin yang selama ini jadi keunggulan model tertutup justru dibalik oleh Amazon.

Alasan kedua adalah harga dan kecepatan. Di Amazon Bedrock, Ergo dibanderol 1 dolar AS per satu juta token input dan 3 dolar AS per satu juta token output, dengan kecepatan lebih dari 400 token output per detik di atas chip Trainium3. Amazon mengklaim Ergo menyelesaikan tugas coding 3,5 kali lebih cepat dan sepersepuluh biaya dibandingkan Claude Opus 5.5, serta 50 persen lebih cepat dan 10 persen lebih murah dari Kimi K3.1 Pro.

Namun, ada catatan jujur yang perlu dibaca. Angka-angka itu adalah klaim Amazon dari pengujiannya sendiri. Lembaga independen Artificial Analysis memberi Ergo skor 38 pada Intelligence Index, di bawah Kimi K3.1 Pro yang mendapat 47. Amazon sendiri mengakui Ergo belum sebaik model tertutup generasi terbaru, tapi sudah mengungguli model-model terbaik beberapa bulan lalu. Jadi, Ergo bukan raja benchmark — ia adalah penantang yang menang di harga, kecepatan, dan keterbukaan.

## Bukan cuma model: ada chip baru juga

Di acara yang sama, Amazon memperkenalkan chip Trainium3SR yang khusus dibuat untuk inference, yaitu tahap ketika AI menjawab pertanyaan atau menjalankan tugas. Chip ini menyimpan lebih banyak memori di dalam chip itu sendiri, sehingga sekelompok chip bisa menampung seluruh model tanpa bolak-balik mengambil data dari memori eksternal. Amazon juga mengumumkan Trainium4 akan hadir pada paruh kedua 2027 dengan lompatan daya komputasi sepuluh kali lipat dari Trainium3.

## Apa artinya buat pembaca?

Buat developer dan perusahaan, Ergo membuka pilihan baru: agen coding yang murah, cepat, dan bisa dikustomisasi tanpa harus bergantung penuh pada satu penyedia model tertutup. Buat pembelajar AI, ini juga kabar baik karena model sebesar ini kini bisa dipelajari dan diutak-atik secara terbuka. Tapi jangan bayangkan mengunduhnya ke laptop biasa — versi terkecilnya saja berukuran sekitar 626 GB, jadi menjalankan sendiri tetap butuh perangkat keras yang sangat besar.

Intinya, Ergo adalah reboot besar-besaran upaya Amazon membuat model AI sendiri setelah reorganisasi timnya pada Desember 2025. Amazon tidak mencoba menjadi yang terpintar, melainkan yang paling praktis: cukup pintar, sangat cepat, murah, dan terbuka. Kalau strategi ini berhasil, persaingan model AI terbuka — yang selama ini didominasi perusahaan China seperti Moonshot AI — akan punya penantang serius dari Amerika.

## Sumber Berita

- The Register — Amazon is back in the LLM race with open-weights Ergo: https://www.theregister.com/ai-and-ml/2026/12/02/amazon-is-back-in-the-llm-race-with-open-weights-ergo/5313855
- Reuters — Amazon unveils new open-weight AI model, faster chip at annual conference: https://www.reuters.com/business/retail-consumer/amazon-unveils-new-open-weight-ai-model-faster-chip-annual-conference-2026-12-01/
- Cointelegraph — Amazon Rolls out Open-Weight Frontier AI Model Ergo: https://cointelegraph.com/news/amazon-enters-open-weight-ai-race-with-first-frontier-model-ergo
- PYMNTS — Amazon Releases Open-Weight Ergo Model for Autonomous Business Tasks: https://www.pymnts.com/news/artificial-intelligence/2026/amazon-releases-open-weight-ergo-model-for-autonomous-business-tasks/
- Bloomberg Technoz — Amazon Jeff Bezos Segera Rilis Chip AI Baru, Lebih Ngebut?: https://www.bloombergtechnoz.com/detail-news/129496/amazon-jeff-bezos-segera-rilis-chip-ai-baru-lebih-ngebut/2
