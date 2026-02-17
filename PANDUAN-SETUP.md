# 📘 PANDUAN SETUP HRIS KLINIK - LENGKAP

## 🎯 METODE SETUP

### **METODE 1: Setup Lokal Sederhana (Tanpa Internet)**
**Kelebihan:** Gratis, mudah, tidak perlu internet
**Kekurangan:** Data tidak sinkron antar device

**Langkah:**
1. Simpan kedua file HTML di 1 folder
2. Buka hris-klinik.html di komputer admin
3. Buka absensi-karyawan.html di HP/tablet karyawan
4. Data tersimpan di masing-masing browser

---

### **METODE 2: Setup dengan Google Drive (MUDAH & GRATIS)**
**Kelebihan:** Gratis, bisa akses dari mana saja, data tersinkron
**Kekurangan:** Perlu internet, setup agak ribet

**Langkah:**
1. Upload file HTML ke Google Drive
2. Share dengan setting "Anyone with link can view"
3. Buka file di browser
4. Karyawan akses via link yang sama

**Cara Upload:**
- Masuk ke drive.google.com
- Upload kedua file HTML
- Klik kanan → Share → Copy link
- Bagikan link ke karyawan

---

### **METODE 3: Setup dengan Hosting Web (PROFESIONAL)**
**Kelebihan:** Domain sendiri (hris.klinikanda.com), data terpusat, akses cepat
**Kekurangan:** Butuh biaya hosting (~Rp50.000-150.000/bulan)

**Langkah:**
1. Beli hosting + domain di Niagahoster, Hostinger, atau Dewaweb
2. Upload file via cPanel File Manager
3. Akses via https://namaklinikanda.com/hris-klinik.html
4. Karyawan akses via https://namaklinikanda.com/absensi-karyawan.html

**Provider Hosting Rekomendasi:**
- Niagahoster: ~Rp10.000/bulan (promo)
- Hostinger: ~Rp15.000/bulan
- Dewaweb: ~Rp20.000/bulan

---

### **METODE 4: Setup dengan GitHub Pages (GRATIS & MUDAH)**
**Kelebihan:** Gratis selamanya, URL publik, mudah update
**Kekurangan:** URL menggunakan github.io

**Langkah Lengkap:**
1. Buat akun di github.com (gratis)
2. Buat repository baru dengan nama "hris-klinik"
3. Upload kedua file HTML
4. Settings → Pages → Deploy from main branch
5. Akses di: https://username.github.io/hris-klinik/

**URL Contoh:**
- Admin: https://klinikanda.github.io/hris-klinik/hris-klinik.html
- Karyawan: https://klinikanda.github.io/hris-klinik/absensi-karyawan.html

---

## 🔧 SETTING AWAL SISTEM

### **A. Setup Data Karyawan (Admin)**

1. Buka `hris-klinik.html`
2. Klik menu "Data Karyawan"
3. Klik "Tambah Karyawan"
4. Isi data:
   - **NIK**: Nomor unik (contoh: KLN001, KLN002)
   - **Nama**: Nama lengkap karyawan
   - **Jabatan**: Dokter, Perawat, Admin, dll
   - **Departemen**: Medis, Keperawatan, Administrasi, Farmasi
   - **Gaji Pokok**: Nominal gaji
   - **Status**: Aktif / Non-Aktif
5. Klik "Simpan"

**Tips NIK:**
- Gunakan format konsisten: KLN001, KLN002, KLN003
- Atau: DOK001 (Dokter), NRS001 (Nurse), ADM001 (Admin)

### **B. Setup Absensi Karyawan**

1. Berikan NIK ke setiap karyawan
2. Karyawan buka `absensi-karyawan.html`
3. Login dengan NIK mereka
4. Mulai absen Check In/Out

---

## 📱 CARA PAKAI UNTUK KARYAWAN

### **Skenario 1: Absen via HP Pribadi**
1. Karyawan save link absensi di bookmark
2. Setiap hari buka link
3. Login dengan NIK
4. Klik "Check In" pagi hari
5. Klik "Check Out" saat pulang

### **Skenario 2: Absen via Tablet di Klinik**
1. Letakkan 1 tablet di dekat pintu masuk
2. Buka halaman absensi (jangan ditutup)
3. Karyawan datang → Login NIK → Check In
4. Setelah selesai → Logout
5. Karyawan berikutnya login

### **Skenario 3: QR Code**
1. Buat QR Code dari URL absensi (via qr-code-generator.com)
2. Cetak dan tempel di dinding
3. Karyawan scan QR → Otomatis buka halaman
4. Login dan absen

---

## 🔐 KEAMANAN & TIPS

### **Keamanan Data**
- Data tersimpan di browser (localStorage)
- Untuk keamanan lebih: gunakan hosting dengan HTTPS
- Backup data secara berkala

### **Backup Data**
**Manual Backup:**
1. Buka Browser Console (F12)
2. Tab "Console"
3. Ketik: `console.log(localStorage)`
4. Copy data yang muncul
5. Simpan di file text

**Auto Backup (Advanced):**
- Gunakan Google Sheets API
- Export data ke email setiap hari

### **Tips Penggunaan**
1. **Jam Masuk**: Default jam 08:00 (terlambat jika lewat)
2. **Edit Jam**: Bisa diubah di kode jika perlu
3. **Data Karyawan**: Update rutin saat ada karyawan baru/resign
4. **Riwayat Absensi**: Simpan laporan bulanan untuk arsip

---

## 🆘 TROUBLESHOOTING

### **Masalah 1: Data Tidak Tersimpan**
**Solusi:**
- Pastikan browser mengizinkan localStorage
- Jangan gunakan mode Incognito/Private
- Clear cache lalu coba lagi

### **Masalah 2: NIK Tidak Ditemukan**
**Solusi:**
- Cek NIK sudah ditambahkan di sistem admin
- NIK harus PERSIS sama (case-sensitive)
- Pastikan tidak ada spasi

### **Masalah 3: Tombol Check In Tidak Muncul**
**Solusi:**
- Refresh halaman
- Logout dan login kembali
- Clear browser cache

### **Masalah 4: Data Admin dan Karyawan Tidak Sync**
**Solusi:**
- Gunakan hosting/server yang sama
- Atau gunakan metode sinkronisasi (lihat ADVANCED)

---

## 🚀 UPGRADE KE VERSI ADVANCED

Jika mau sistem lebih canggih dengan:
- ✅ Database terpusat
- ✅ Sinkronisasi real-time
- ✅ GPS location tracking
- ✅ Foto selfie saat absen
- ✅ Export laporan Excel/PDF otomatis
- ✅ Notifikasi WhatsApp
- ✅ Multi-branch support

Butuh backend (Node.js/PHP + MySQL) atau integrasi dengan Google Sheets API.

---

## 📞 KONTAK & SUPPORT

Jika ada pertanyaan lebih lanjut tentang:
- Custom fitur
- Integrasi dengan sistem lain
- Setup hosting
- Training karyawan

Silakan tanya di chat ini! 😊

---

**Dibuat dengan ❤️ untuk Klinik Anda**
**Versi: 1.0 | Tanggal: 17 Februari 2026**
