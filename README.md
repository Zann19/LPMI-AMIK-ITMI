# Website LPMI AMIK ITMI

Website resmi Lembaga Penjaminan Mutu Internal (LPMI) AMIK ITMI yang melengkapi visi misi dan fungsi tujuan institusi.

## 🎯 Tentang LPMI

Lembaga Penjaminan Mutu Internal (LPMI) AMIK ITMI berkomitmen dalam menjamin dan meningkatkan mutu pendidikan tinggi melalui sistem penjaminan mutu internal yang berkelanjutan dan komprehensif.

## ✨ Fitur Website

### 🏠 Halaman Utama
- **Hero Section** - Perkenalan LPMI dengan CTA yang jelas
- **Statistik Kinerja** - Data performa LPMI dalam angka
- **Navigasi Responsif** - Menu yang mudah digunakan di semua perangkat

### 👥 Profil LPMI
- **Visi & Misi** - Arah dan tujuan LPMI
- **Fungsi** - Peran LPMI dalam institusi
- **Tujuan** - Target pencapaian LPMI
- **Struktur Organisasi** - Susunan kepengurusan LPMI

### 📋 Dokumen SPMI
- **Kebijakan Mutu** - Dokumen kebijakan dan pedoman
- **Standar Mutu** - Standar nasional dan internal
- **Laporan AMI** - Hasil audit mutu internal
- **Formulir** - Template untuk proses SPMI

### 🔍 Audit Mutu Internal (AMI)
- **Proses AMI** - Tahapan pelaksanaan audit
- **Jadwal AMI** - Timeline audit per unit
- **Tim Auditor** - Daftar auditor internal
- **Status Pelaksanaan** - Progress audit real-time

### 📰 Berita & Kegiatan
- **Workshop & Pelatihan** - Kegiatan capacity building
- **Pengumuman** - Informasi terkini LPMI
- **Event** - Agenda kegiatan mendatang

### 📞 Kontak
- **Informasi Kontak** - Alamat, telepon, email
- **Formulir Kontak** - Komunikasi langsung dengan LPMI
- **Jam Operasional** - Waktu pelayanan
- **Media Sosial** - Link ke platform digital

## 🚀 Teknologi yang Digunakan

- **HTML5** - Struktur semantic modern
- **CSS3** - Styling responsif dengan Flexbox dan Grid
- **JavaScript ES6+** - Interaktivitas dan animasi
- **Font Awesome** - Icon library
- **Google Fonts** - Tipografi (Inter)

## 📱 Fitur Responsif

Website ini dioptimalkan untuk berbagai perangkat:
- 💻 **Desktop** (1200px+)
- 📱 **Tablet** (768px - 1199px)
- 📱 **Mobile** (320px - 767px)

## 🎨 Desain & UX

### Skema Warna
- **Primary**: #1e40af (Blue 700)
- **Secondary**: #3b82f6 (Blue 500)
- **Background**: #f8fafc (Slate 50)
- **Text**: #1e293b (Slate 800)
- **Accent**: #10b981 (Emerald 500)

### Tipografi
- **Font Primary**: Inter (Google Fonts)
- **Font Weight**: 300, 400, 500, 600, 700

## 🛠️ Instalasi & Penggunaan

### Persyaratan
- Web browser modern (Chrome, Firefox, Safari, Edge)
- Tidak memerlukan server khusus (static website)

### Langkah Instalasi

1. **Download/Clone repository**
   ```bash
   git clone [repository-url]
   cd lpmi-amik-itmi
   ```

2. **Buka file index.html**
   - Double-click `index.html`, atau
   - Buka melalui web browser
   - Gunakan local server untuk development

3. **Local Development Server** (opsional)
   ```bash
   # Menggunakan Python
   python -m http.server 8000
   
   # Menggunakan Node.js (http-server)
   npx http-server
   
   # Menggunakan PHP
   php -S localhost:8000
   ```

### Struktur Folder
```
lpmi-amik-itmi/
├── index.html          # Halaman utama
├── styles.css          # Stylesheet utama
├── script.js           # JavaScript functionality
├── assets/             # Folder untuk media
│   ├── logo-amik-itmi.png
│   ├── news1.jpg
│   ├── news2.jpg
│   └── news3.jpg
└── README.md           # Dokumentasi ini
```

## 🔧 Kustomisasi

### Mengganti Logo
1. Siapkan logo dalam format PNG/SVG
2. Simpan di folder `assets/`
3. Update path di `index.html`:
   ```html
   <img src="assets/logo-anda.png" alt="Logo" class="logo">
   ```

### Mengubah Warna
1. Edit file `styles.css`
2. Cari variabel warna di bagian `:root` atau langsung edit kelas
3. Ganti dengan warna sesuai brand guidelines

### Menambah Konten
1. **Berita Baru**: Edit section `#news` di `index.html`
2. **Dokumen Baru**: Edit section `#documents`
3. **Update Informasi**: Edit bagian profil, kontak, dll.

## 📊 Performa & Optimasi

- ✅ **Lazy Loading** untuk gambar
- ✅ **Responsive Images** dengan srcset
- ✅ **CSS Minification** ready
- ✅ **JavaScript Optimization** dengan debouncing
- ✅ **SEO Friendly** dengan semantic HTML
- ✅ **Accessibility** compliant

## 🔒 Keamanan

- ✅ Form validation pada client-side
- ✅ XSS protection pada input
- ✅ Safe external links dengan `rel="noopener"`
- ⚠️ **Note**: Implementasi server-side security diperlukan untuk production

## 🌐 Browser Support

| Browser | Version |
|---------|---------|
| Chrome  | 60+     |
| Firefox | 55+     |
| Safari  | 12+     |
| Edge    | 79+     |

## 📈 Analytics & Monitoring

Website siap untuk integrasi dengan:
- Google Analytics
- Google Search Console
- Facebook Pixel
- Hotjar/Crazy Egg

Tambahkan tracking code di bagian `<head>` sebelum tag penutup.

## 🚀 Deployment

### GitHub Pages
1. Push ke repository GitHub
2. Aktifkan GitHub Pages di Settings
3. Pilih branch `main` atau `gh-pages`

### Netlify
1. Drag & drop folder ke Netlify
2. Atau connect dengan Git repository
3. Deploy otomatis dengan setiap commit

### Hosting Tradisional
1. Upload semua file via FTP/SFTP
2. Pastikan `index.html` di root directory
3. Set permissions yang sesuai

## 📝 Maintenance

### Update Rutin
- ✅ Update konten berita setiap bulan
- ✅ Refresh jadwal AMI setiap semester
- ✅ Update laporan AMI setiap tahun
- ✅ Review dan update dokumen SPMI

### Backup
- 📁 Backup file website secara berkala
- 💾 Simpan versi sebelumnya untuk rollback
- ☁️ Gunakan cloud storage untuk backup

## 🤝 Kontribusi

Jika Anda ingin berkontribusi pada pengembangan website ini:

1. Fork repository
2. Buat branch fitur (`git checkout -b fitur-baru`)
3. Commit perubahan (`git commit -m 'Menambah fitur baru'`)
4. Push ke branch (`git push origin fitur-baru`)
5. Buat Pull Request

## 📞 Dukungan

Untuk pertanyaan teknis atau dukungan:

- **Email**: lpmi@amikitmi.ac.id
- **Telepon**: +62 21 [Nomor Telepon]
- **Website**: https://amikitmi.ac.id

## 📄 Lisensi

Website ini dibuat untuk AMIK ITMI. Semua hak cipta dilindungi.

---

**Dibuat dengan ❤️ untuk LPMI AMIK ITMI**

*Versi 1.0 - Januari 2024*
