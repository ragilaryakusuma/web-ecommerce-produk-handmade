# HandmadeKu - Marketplace Produk Handmade

Website marketplace untuk produk-produk handmade (buatan tangan) yang unik dan berkualitas.

## 🚀 Fitur

- **Katalog Produk**: Tampilan produk berdasarkan kategori
- **Profil Artisan**: Informasi lengkap tentang pembuat produk
- **Wishlist**: Simpan produk favorit
- **Admin Panel**: Kelola produk dan data artisan
- **Responsive Design**: Tampilan optimal di semua perangkat

## 📦 Teknologi yang Digunakan

- HTML5
- CSS3 & Bootstrap 5
- JavaScript (Vanilla)
- Firebase (Database & Authentication)

## 🌐 Deployment ke Netlify via GitHub

### Langkah-langkah:

1. **Push ke GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin <URL_REPO_GITHUB_ANDA>
   git push -u origin main
   ```

2. **Deploy di Netlify**
   - Login ke [Netlify](https://netlify.com)
   - Klik "Add new site" > "Import an existing project"
   - Pilih GitHub dan authorize
   - Pilih repository Anda
   - Build settings sudah otomatis terdeteksi dari `netlify.toml`
   - Klik "Deploy site"

3. **Konfigurasi Firebase**
   - Pastikan Firebase config Anda sudah benar
   - Update Firebase rules untuk production

## 📁 Struktur Folder

```
ProjectAkhir/
├── public/              # File HTML utama
│   ├── index.html
│   ├── artisan.html
│   ├── admin.html
│   └── ...
├── netlify.toml         # Konfigurasi Netlify
├── package.json         # Dependencies
├── .gitignore          # File yang diabaikan Git
└── README.md           # Dokumentasi
```

## 🔧 Development

Untuk menjalankan secara lokal:

```bash
# Install dependencies
npm install

# Buka index.html di browser
# Atau gunakan live server
```

## 📝 Lisensi

Project ini dibuat untuk keperluan tugas akhir Web Multimedia.

## 👤 Author

Mahasiswa PENS 2023 - Semester 4
