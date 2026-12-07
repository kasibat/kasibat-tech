# Kasibat Tech

Website belajar teknologi untuk semua generasi: AI, Agent AI, Blockchain, Crypto, Bitcoin, NFT, dan berita dunia. Semua artikel ditulis oleh **kasibat**.

🌐 **Alamat website:** https://kasibat.github.io/kasibat-tech/

Website ini dibangun dengan [Jekyll](https://jekyllrb.com/) dan di-hosting gratis lewat GitHub Pages. Isinya bermigrasi dari situs Kasibat Tech versi Muse (60 artikel pertama), dan setelah ini artikel baru bisa ditambah manual langsung dari GitHub — lewat HP pun bisa.

## Struktur repo

| Folder / file | Isi |
|---|---|
| `_posts/` | Semua artikel (1 artikel = 1 file Markdown) |
| `assets/covers/` | Gambar sampul artikel (1 gambar = 1 artikel, tidak dipakai ulang) |
| `assets/style.css` | Tampilan website |
| `_layouts/` | Kerangka halaman (header, footer, halaman artikel) |
| `index.html` | Beranda — semua artikel, terbaru di atas |
| `crypto.html`, `ai.html`, `berita.html` | Halaman per kolom |
| `TEMPLATE-artikel.md` | Contoh format artikel siap salin |

## Cara Menambah Artikel Manual

Artikel baru = membuat **satu file teks baru** di folder `_posts`. Bisa dari browser HP atau aplikasi GitHub.

### Langkah-langkah (lewat github.com di browser)

1. Buka repo ini di github.com, masuk ke folder **`_posts`**.
2. Klik tombol **Add file → Create new file** (di kanan atas).
3. Isi **nama file** dengan format wajib:
   `TAHUN-BULAN-TANGGAL-judul-artikel.md`
   Contoh: `2026-12-08-bitcoin-naik-lagi.md`
   - Judul ditulis huruf kecil semua, spasi diganti tanda `-`, tanpa tanda baca.
   - Tanggalnya adalah tanggal terbit artikel.
4. Di kotak isi file, **salin seluruh isi `TEMPLATE-artikel.md`** (buka file itu di repo, klik tombol salin/copy), lalu ubah isinya:
   - `title:` → judul artikel kamu
   - `date:` → tanggal & jam terbit (biarkan akhirannya `+0700` untuk WIB)
   - `category:` dan daftar di bawahnya → pilih satu: `crypto`, `ai`, atau `berita`
   - `excerpt:` → ringkasan 1–2 kalimat
   - `cover:` → nama file gambar sampul (lihat langkah 5)
   - `video:` → link YouTube terkait, atau kosongkan (`""`) kalau tidak ada
   - `author:` → biarkan `kasibat`
   - Di bawah garis `---` kedua, tulis isi artikelnya. Akhiri dengan bagian `## Sumber Berita` berisi link sumber asli.
5. **Upload gambar sampul:** kembali ke halaman utama repo, masuk folder **`assets/covers`**, klik **Add file → Upload files**, pilih gambarnya (usahakan ukuran sekitar 1280×720, format JPG), lalu **Commit changes**.
   - Nama file gambar harus sama dengan yang ditulis di kolom `cover:` — contoh: kolom `cover: bitcoin-naik` berarti file-nya harus `assets/covers/bitcoin-naik.jpg`.
   - Satu gambar hanya untuk satu artikel. Jangan memakai ulang gambar artikel lain.
6. Klik **Commit changes** (tombol hijau) untuk menyimpan file artikel.
7. Tunggu sekitar **1 menit** — GitHub Pages otomatis menerbitkan ulang website, dan artikel barumu tampil paling atas di beranda.

### Lewat aplikasi GitHub (Android/iPhone)

Prinsipnya sama: buka repo → folder `_posts` → tombol **+ / Create new file** → isi nama file dan isi artikel (salin dari `TEMPLATE-artikel.md`) → commit. Upload gambar lewat menu yang sama di folder `assets/covers`.

## Cara Mengedit Artikel yang Sudah Terbit

1. Buka folder `_posts`, cari file artikelnya (urut berdasarkan tanggal di nama file).
2. Klik file-nya, lalu klik ikon **pensil (Edit)** di kanan atas.
3. Ubah teks yang perlu diubah, lalu klik **Commit changes**.
4. Sekitar 1 menit kemudian versi barunya tayang. Mengubah judul tampil cukup dengan mengubah baris `title:` — nama file tidak perlu diganti.

## Catatan

- Website diperbarui otomatis setiap ada commit baru; tidak ada yang perlu di-install.
- Repo ini sengaja **tidak** memakai file `.nojekyll`, karena kita justru ingin Jekyll yang memproses artikel Markdown menjadi halaman web.
- Urutan artikel selalu terbaru → terlama, tanpa pin.
