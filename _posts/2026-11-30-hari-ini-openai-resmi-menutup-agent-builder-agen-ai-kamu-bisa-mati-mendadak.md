---
layout: post
title: Hari Ini! OpenAI Resmi Menutup Agent Builder, Agen AI Kamu Bisa Mati Mendadak
date: 2026-11-30 12:00:50 +0700
category: ai
categories:
- ai
excerpt: OpenAI menutup Agent Builder tepat hari ini, 30 November 2026, bersama Evals dan prompt tersimpan — agen AI yang dibangun di atasnya berhenti jalan kalau belum dipindahkan.
cover: openai-agent-builder
video: https://www.youtube.com/watch?v=g4zCBo3jl3I
author: kasibat
---

Hari ini, Senin 30 November 2026, OpenAI resmi menutup Agent Builder. Kalau kamu atau kantormu pernah membangun chatbot atau agen AI lewat kanvas drag-and-drop itu, ini bukan sekadar kabar lewat — agen yang masih tertinggal di sana berhenti berjalan mulai hari ini.

Agent Builder adalah bagian dari AgentKit yang diluncurkan OpenAI pada 6 Oktober 2025 di DevDay. Idenya menggoda: siapa pun bisa merangkai agen AI multi-langkah dengan menyusun kotak-kotak di layar, tanpa harus menulis banyak kode. Banyak bisnis kecil sampai tim developer memakainya untuk chatbot customer service dan asisten internal.

## Kenapa penutupannya ramai dibicarakan?

Yang bikin heboh bukan cuma tanggalnya, tapi umurnya yang super pendek. Agent Builder baru berumur sekitar 13 bulan sejak diluncurkan, dan pengumuman penutupannya sudah keluar sejak 3 Juni 2026. Artinya, developer diberi waktu transisi sekitar enam bulan — tapi tetap saja, banyak yang kaget karena OpenAI sendiri yang dulu menyuruh mereka membangun di atas alat ini.

Yang ikut mati hari ini bukan cuma Agent Builder. Platform Evals (dashboard, API, dan grader untuk menguji agen) juga ditutup, setelah sebelumnya sudah dibuat read-only sejak 31 Oktober 2026. Endpoint `v1/prompts` dan prompt tersimpan (prompt objects) ikut dimatikan. Jadi ini penutupan paket, bukan satu produk saja.

## Terus, agen saya pindah ke mana?

OpenAI menunjuk dua jalur resmi. Pertama, Agents SDK — agen ditulis ulang sebagai kode, dengan cara mengekspor workflow lama lewat tombol Code di Agent Builder, lalu memilih TypeScript atau Python. Kedua, ChatGPT Workspace Agents, untuk agen yang dibangun dengan bahasa natural dan dipakai di dalam tim — tapi ini butuh workspace ChatGPT Business, Enterprise, atau Edu.

Ada satu peringatan penting yang sering terlewat: ekspor itu tidak menjamin agenmu berperilaku persis sama seperti sebelumnya. Panduan migrasi OpenAI sendiri menyebut proses ekspor tidak mengonversi grafik workflow dan tidak menjamin semua perilaku berpindah utuh. Jadi jangan asal ekspor lalu berharap semuanya beres — uji lagi satu per satu.

## Yang masih hidup dan yang harus diselamatkan

Kabar baiknya, tidak semua ikut mati. ChatKit — tampilan chat yang bisa disematkan di website — tetap tersedia. Begitu juga Responses API, Agents SDK, dan tool MCP. Yang hilang adalah backend yang di-host OpenAI dari workflow Agent Builder. Kalau chatbotmu memakai ChatKit yang terhubung ke workflow itu, jendela chatnya boleh jadi masih ada, tapi otaknya sudah tidak jalan.

Untuk Evals, OpenAI mengarahkan pengguna ke Promptfoo, tool evaluasi open-source, dengan catatan evaluasinya harus dibuat ulang secara manual. Sementara pengguna prompt tersimpan diminta memindahkan isi prompt ke dalam kode aplikasi sendiri — dan hati-hati, prompt dengan ID berawalan `pmpt_` tidak bisa diekspor lewat API, jadi harus disalin manual sebelum terlambat.

## Pelajaran buat kita semua

Buat pembaca Kasibat Tech, pelajarannya jelas dan agak pahit: alat no-code dari penyedia besar itu ibarat sewa, bukan milik. Selama penyedianya mendukung, semuanya gampang. Begitu roadmap mereka berubah, agen yang kamu bangun dengan susah payah ikut jadi taruhannya. Karena itu, simpan selalu logika, prompt, dan evaluasi agenmu di repositori sendiri — jangan cuma di kanvas orang lain.

Jadi, kalau kamu pernah membuat sesuatu di Agent Builder, cek hari ini juga: apakah workflow-mu sudah diekspor dan dipindahkan ke Agents SDK atau Workspace Agents? Kalau belum, anggap saja agen itu sudah berhenti. Dan buat yang baru mau mulai belajar agent AI, ini pengingat bagus: kuasai dasarnya lewat kode, karena kode bisa kamu bawa ke mana saja.

## Sumber Berita

- APIPedia — OpenAI Close Agent Builder & Evals: How to Migrate: https://apipedia.id/blog/openai-agent-builder-evals-tutup-30-november?lang=en
- DotsBot — OpenAI Agent Builder and Evals: November 30, 2026 shutdown: https://dotsbot.co/news/openai-agent-builder-evals-prompts-shutdown-november-30
- GenZNewz — OpenAI Agent Builder Shutdown Hits Tomorrow as Evals Go Dark: https://genznewz.com/openai-agent-builder-shutdown-hits-tomorrow-as-evals-go-dark
- CofounderBase — AI Agent News November 2026: Agent Builder, n8n 3.0: https://www.cofounderbase.com/blog/trending-ai-agents-tools-november-2026/
- RamaDigital — OpenAI Agent Builder Shuts Down 30 Nov 2026: Check Your Agent: https://ramadigital.id/en/blog/agent-builder-openai-tutup-30-november-2026
