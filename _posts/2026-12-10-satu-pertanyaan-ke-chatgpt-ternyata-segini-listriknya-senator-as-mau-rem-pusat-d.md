---
layout: post
title: 'Satu Pertanyaan ke ChatGPT Ternyata Segini Listriknya — Senator AS Mau Rem Pusat Data AI'
date: 2026-12-10 12:02:26 +0700
category: ai
categories:
- ai
excerpt: OpenAI akhirnya buka-bukaan soal listrik dan air yang dipakai tiap pertanyaan ChatGPT, tepat di hari yang sama senator AS mengusulkan moratorium pembangunan pusat data AI selama setahun. Angkanya kecil per pertanyaan — tapi tagihannya besar buat warga sekitar.
cover: chatgpt-pusat-data-listrik
video: https://www.youtube.com/watch?v=2ewtDmSYB_E
author: kasibat
---

## OpenAI Akhirnya Buka Kartu

Pada 9 Desember 2026, OpenAI merilis laporan berjudul "How much water and electricity does AI use?" — jawaban terukur pertama atas pertanyaan yang sudah bertahun-tahun ditanyakan publik: sebenarnya berapa listrik dan air yang dipakai satu pertanyaan ke ChatGPT? Laporan ini bukan perkiraan kasar. OpenAI memakai data nyata: sampel 0,1 persen dari seluruh query ChatGPT dan Codex selama Juli 2026, lengkap dengan catatan listrik dan air dari tiga penyedia cloud tempat servernya menumpang — Google Cloud, Microsoft Azure, dan CoreWeave. Cakupannya sedikit di atas seperempat kapasitas inferensi OpenAI.

## Angkanya: Sekecil Biji Wijen

Hasilnya, satu query tipikal (median) memakai 0,33 watt-jam listrik — kira-kira setara TV menyala 15 detik — dan 0,002 mililiter air di lokasi pusat data, yang OpenAI gambarkan sebesar biji wijen. Kedengarannya nyaris tidak ada. Tapi jangan berhenti di angka median. Rata-ratanya jauh lebih besar: 2,9 watt-jam dan 0,97 ml air. Kenapa jomplang? Karena sebagian kecil query berat — misalnya Codex yang diminta memilih kandidat obat dari data laboratorium — menyedot daya jauh lebih besar dan menarik rata-rata ke atas. Bahkan rata-rata itu masih di atas persentil ke-90, yaitu 2,7 Wh.

## Ada Air yang Tak Terlihat

Yang paling bikin ramai justru air yang tidak kelihatan di angka utama. Air 0,002 ml itu hanya air yang dipakai di dalam pusat data. Kalau dihitung air untuk membangkitkan listriknya, angka median melonjak jadi 0,91 ml — sekitar 455 kali lipat — dan rata-ratanya 11 ml. Emisinya: median 0,15 gram CO2e per query, rata-rata 1,5 gram. OpenAI sendiri mengakui batasannya: angka ini tidak mencakup pelatihan model (untuk satu model flagship terbaru saja, biaya pelatihannya setara sekitar 2,43 Wh per query sejauh ini), lalu lintas API, pembangunan pusat data, dan pembuatan chip. Angka air dan emisi pembangkit listriknya pun hanya untuk lokasi di AS.

## Efisiensinya Membaik, Tapi Skalanya Tetap Besar

Kabar baiknya, OpenAI mencatat efisiensi yang membaik cepat: dari Maret ke Juli 2026, rata-rata listrik per query turun 27 persen dan air di pusat data turun 49 persen, padahal query rata-rata makin panjang. Ini penting karena selama ini estimasi publik soal jejak AI berbeda-beda sampai ribuan kali lipat — dari "cuma beberapa tetes air" sampai "satu botol penuh" per prompt. Kini ada angka resmi yang terukur, meski tetap hanya sepotong gambaran, bukan total jejak perusahaan.

## Di Hari yang Sama, Senator AS Injak Rem

Laporan itu terbit di hari yang sama dengan kabar besar lain: Senator Josh Hawley dari Missouri mengajukan Moratorium on AI Data Centers Act pada 9 Desember 2026. RUU itu meminta pembangunan dan peningkatan pusat data AI dijeda selama satu tahun — kecuali pengembangnya memenuhi lima syarat ketat. Hawley adalah senator pertama dari Partai Republik yang menyerukan moratorium seperti ini. "Kita perlu moratorium pusat data AI federal sampai Kongres mengesahkan bill of rights yang menjamin pembayar pajak tidak kena kenaikan tarif," katanya.

## Lima Syarat yang Bikin Pengembang Pusing

Lima syaratnya: pusat data wajib menanggung sendiri semua biaya listrik, air, dan utilitas lain sehingga tagihan warga tidak naik; pemilik lahan yang tanahnya diambil lewat eminent domain dibayar 150 persen dari harga pasar; wajib ada dengar pendapat dan masukan komunitas; semua insentif finansial — termasuk keringanan pajak dan subsidi — harus diungkap ke publik; dan dilarang memakai perjanjian kerahasiaan (NDA) yang menghalangi warga memeriksa proyek sebelum disetujui. RUU ini menyasar fasilitas AI berkapasitas 20 megawatt ke atas.

## Warga Ternyata Sudah Ogah Duluan

Kenapa isu ini meledak sekarang? Karena penolakan warga terhadap pusat data makin meluas di AS. Survei University of Massachusetts Amherst yang dikutip TechCrunch menemukan hanya 1 dari 9 warga Amerika yang mendukung pembangunan pusat data di komunitas mereka — bahkan di kalangan Republik, penolakannya hampir 3 banding 1. Di hari yang sama, Nscale mengumumkan jeda pembangunan pusat data Anthropic berkapasitas 460 MW di West Virginia karena pendanaan penuhnya belum didapat, dengan target pendanaan ditutup pada kuartal pertama 2027.

## Apa Artinya buat Kita di Indonesia

Debatnya kini bergeser: bukan lagi sekadar "AI-nya makin pintar", tapi "siapa yang membayar listrik dan airnya". Indonesia juga sedang dilirik sebagai lokasi pusat data AI — pertanyaan yang sama cepat atau lambat akan sampai ke sini: tagihan listrik warga ikut naik atau tidak, air tanah aman atau tidak. Buat kita sebagai pengguna, pelajarannya sederhana: satu pertanyaan ringan memang murah, tapi query berat — apalagi yang melibatkan coding panjang, gambar, dan audio — biayanya berkali-kali lipat. Dan kalau kamu penasaran, OpenAI berjanji setiap pusat data miliknya kelak punya rencana air khusus per lokasi dan akan melaporkan pemakaian air aktualnya ke publik. Janji itu yang akan ditagih banyak orang.

## Sumber Berita

- OpenAI — How much water and electricity does AI use?: https://openai.com/index/how-much-water-and-electricity-does-ai-use
- TechCrunch — Senator Hawley introduces a data center moratorium bill, the first from a Republican: https://techcrunch.com/2026/12/09/senator-hawley-introduces-a-data-center-moratorium-bill-the-first-from-a-republican/
- Kantor Senator Josh Hawley — Hawley Introduces AI Data Center Moratorium Bill to Protect American Families: https://www.hawley.senate.gov/hawley-introduces-ai-data-center-moratorium-bill-to-protect-american-families/
- Interesting Engineering — OpenAI addresses data center concerns, reveals 0.002 mL water use: https://interestingengineering.com/ai-robotics/openai-chatgpt-energy-data-center-water-consumption
- Telset.id — OpenAI Ungkap Penggunaan Air dan Energi per Query ChatGPT: https://telset.id/news/ai/openai-ungkap-konsumsi-air-dan-energi-per-query-chatgpt
- Crypto Briefing — OpenAI says median ChatGPT query uses 0.33 watt-hours of energy: https://cryptobriefing.com/openai-chatgpt-query-energy-water-use/
- Engadget — Missouri senator proposes a one-year moratorium on AI data center construction: https://www.engadget.com/2341643/missouri-senator-proposes-a-one-year-moratorium-on-ai-data-center-construction/
- AI Weekly — AI News Today, December 10: Top Stories: https://aiweekly.co/ai-news-today
