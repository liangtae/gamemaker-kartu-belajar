# gamemaker-kartu-belajar
336 kartu belajar GameMaker (GML) dalam Bahasa Indonesia, lengkap dengan contoh kode dan analogi sederhana. Satu file HTML, tanpa instalasi.

# 🌸 GameMaker Kartu Belajar

> Kartu belajar (flashcard) GameMaker dalam Bahasa Indonesia: 336 kartu, 40 kategori, lengkap dengan contoh kode GML dan analogi sederhana.

![HTML5](https://img.shields.io/badge/HTML5-single%20file-e34f26?logo=html5&logoColor=white)
![Tanpa build](https://img.shields.io/badge/build-tanpa%20build-4f7348)
![Bahasa](https://img.shields.io/badge/bahasa-Indonesia-c8453b)
![Lisensi](https://img.shields.io/badge/lisensi-MIT-blue)

Aplikasi web satu file (`index.html`) untuk belajar **GameMaker** (GML) dari ringkasan manual resmi. Tidak perlu instalasi, tidak perlu internet setelah font termuat, dan data kartu kamu tersimpan di peramban sendiri.

## ✨ Fitur

- **336 kartu** dalam **40 kategori** (Variabel, Struktur Data, Alur Kode, Fungsi, Gerak & Tabrakan, Fisika, Partikel, Jaringan, Debugging, dan lainnya)
- **Kartu putar 3D**: depan berisi judul, belakang berisi poin penting, contoh kode, dan analogi
- **Pencarian** instan, contoh: `array`, `loop`, `room`
- **Filter kategori** dan **urutkan** (terbaru, terlama, A-Z, Z-A, favorit, per kategori)
- **Favorit** ♡ untuk menandai kartu penting
- **Kartu baru**: tambah dan edit kartu sendiri
- **Backup & Restore** data ke file JSON
- **Tema terang/gelap** (mengikuti sistem, bisa diganti manual)
- **Paginasi** dengan jumlah kartu per halaman yang bisa diatur (3 sampai 24)
- Desain responsif dengan nuansa Jepang (sakura, matcha, hanko)

## 🚀 Cara pakai

### Langsung buka
1. Unduh atau *clone* repo ini
2. Buka `index.html` di peramban

```bash
git clone https://github.com/USERNAME/gamemaker-kartu-belajar.git
cd gamemaker-kartu-belajar
# lalu buka index.html
```

### Jalankan server lokal (opsional)
```bash
python3 -m http.server 8000
# buka http://localhost:8000
```

### Deploy ke GitHub Pages
1. Buka **Settings → Pages**
2. Pada *Source* pilih **Deploy from a branch**, branch `main`, folder `/ (root)`
3. Simpan, situs akan tersedia di `https://USERNAME.github.io/gamemaker-kartu-belajar/`

## 🗂️ Struktur repo

```
.
├── index.html     # seluruh aplikasi (HTML + CSS + JS + data kartu)
├── README.md
├── LICENSE
├── .gitignore
└── .nojekyll
```

## 💾 Penyimpanan data

Perubahan (kartu baru, favorit, hasil edit) disimpan di `localStorage` peramban dengan kunci `gmk-kartu-v1`. Artinya:

- Data tidak dikirim ke server mana pun
- Data hilang jika kamu menghapus data situs atau berganti peramban/perangkat
- Gunakan tombol **⬇ Backup** secara berkala, dan **⬆ Restore** untuk memulihkan atau memindahkan data

## 🧩 Struktur data kartu

Setiap kartu memiliki bentuk berikut:

```json
{
  "id": 1,
  "kat": "Variabel",
  "judul": "Variabel lokal",
  "poin": "Dibuat dengan var. Hanya hidup di satu event atau fungsi...",
  "contoh": "var kecepatan = 4;\nx += kecepatan;",
  "bayi": "Seperti mainan yang kamu pegang sebentar...",
  "src": "GML_Overview/Variables/Local_Variables",
  "fav": false
}
```

| Field | Keterangan |
|-------|------------|
| `kat` | Kategori kartu |
| `judul` | Judul (maks. 80 karakter) |
| `poin` | Penjelasan inti |
| `contoh` | Contoh kode GML |
| `bayi` | Analogi sederhana |
| `src` | Rujukan bagian di manual resmi |
| `fav` | Status favorit |

## 🛠️ Teknologi

HTML, CSS, dan JavaScript murni (vanilla). Tanpa framework, tanpa dependensi npm, tanpa proses build. Satu-satunya sumber daya eksternal adalah Google Fonts (*Shippori Mincho* dan *Zen Maru Gothic*); jika offline, tampilan memakai font bawaan sistem.

## 🤝 Kontribusi

Saran dan perbaikan sangat diterima:

1. *Fork* repo ini
2. Buat branch: `git checkout -b perbaikan-kartu`
3. Edit `index.html` (data kartu ada di bagian `<script>`)
4. *Commit* dan buka *Pull Request*

Jika menemukan kartu yang keliru atau kurang jelas, silakan buka **Issue**.

## 📚 Sumber

Isi kartu merujuk pada [manual resmi GameMaker](https://manual.gamemaker.io/). Proyek ini tidak berafiliasi dengan YoYo Games atau Opera. *GameMaker* adalah merek dagang pemiliknya masing-masing.

## 📄 Lisensi

Dirilis di bawah [Lisensi MIT](LICENSE).
