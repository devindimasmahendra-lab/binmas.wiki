# 🏁 Panduan Memulai

Panduan langkah demi langkah untuk menginstall dan menjalankan BINMAS Command Center untuk pertama kali.

---

## 📋 Persyaratan Sistem

| Komponen | Versi Minimum |
|----------|---------------|
| Python | 3.8.0 atau lebih baru |
| RAM | 512 MB |
| Storage | 100 MB kosong |
| OS | Windows 10+, Linux Ubuntu 18.04+, macOS 10.15+ |
| Koneksi Internet | Diperlukan untuk maps dan CDN asset |

---

## 🚀 Instalasi Langkah Demi Langkah

### 1. Download Project
Download atau clone repository ini ke komputer anda:

```bash
git clone https://github.com/username/binmas.git
cd binmas/experimental
```

### 2. Install Dependencies
Jalankan perintah berikut untuk menginstall semua library yang diperlukan:

```bash
pip install -r requirements.txt
```

### 3. (Opsional) Konfigurasi Environment
Buat file `.env` di folder `experimental` untuk mengatur custom password:

```env
# Password Default Akun
ADMIN_PASS=password_admin_anda
DIREKTUR_PASS=password_direktur
SATPAM_DEFAULT_PASS=password_satpam
ANGGOTA_DEFAULT_PASS=password_anggota

# Secret Key Aplikasi
SECRET_KEY=buat_random_string_disini_32_karakter
```

### 4. Jalankan Aplikasi
```bash
python binmas.py
```

✅ Jika berhasil anda akan melihat output di console seperti ini:
```
[INIT] Akun 'admin' dibuat, password: xxxxxxxxxxxx
[INIT] Akun 'direktur' dibuat, password: xxxxxxxxxxxx
[INIT] Akun 'satpam1' dibuat, password: xxxxxxxxxxxx
[INIT] Akun 'anggota1' dibuat, password: xxxxxxxxxxxx
 * Running on http://127.0.0.1:5000
```

> ⚠️ **PENTING:** Catat password default yang muncul di console! Password ini hanya ditampilkan SEKALI saat pertama kali menjalankan aplikasi.

### 5. Buka Aplikasi
Buka browser dan akses:
```
http://localhost:5000
```

Login menggunakan akun `admin` dengan password yang tertera di console.

---

## ✅ Verifikasi Instalasi Berhasil

Setelah login sebagai admin:
1.  Buka menu Dashboard
2.  Buka menu Monitor Maps
3.  Coba buka halaman manajemen BUJP
4.  Coba kirim test laporan emergency

Jika semua halaman bisa dibuka tanpa error berarti instalasi anda berhasil.

---

## ⏯️ Selanjutnya
- 📖 Baca [Panduan Pengguna Berdasarkan Role](Panduan-Pengguna)
- ⚙️ Pelajari [Konfigurasi Sistem](Panduan-Administrator)
- 🚀 Lihat [Panduan Deployment Production](Deployment-Production)

---

[← Kembali ke Halaman Utama](Home)