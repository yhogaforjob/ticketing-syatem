# Comet (Tiket Duta Kasir)

Aplikasi tiket sisi agent untuk menangani chat bantuan customer dari aplikasi-aplikasi Duta Kasir.
Satu kode (`www/index.html`) dipakai untuk web dan APK Android (dibungkus Capacitor).

- Status tiket: **Open → In Progress → Resolved**, dengan durasi berjalan dan total durasi.
- Tiket otomatis **In Progress** saat dibuka. Chat dari customer setelah Resolved membuat tiket baru.
- Label sumber aplikasi dan kategori komplain otomatis, plus dashboard tren komplain.
- Balasan agent sampai ke customer dengan jeda beberapa detik (polling ke n8n).

## Cara kerja

```
App Duta Kasir ──form──▶ n8n /dutakasir-tiket ──▶ Google Sheet (tickets, messages)
App Duta Kasir ──chat──▶ n8n /dutakasir-chat  ──▶ Google Sheet
Aplikasi ini ──────▶ n8n /tiket-agen   ──▶ Google Sheet
```

Aplikasi ini tidak membaca Sheet langsung. Semua lewat webhook `tiket-agen` di n8n, yang dilindungi kunci agent.
Workflow n8n-nya ada di file `ticketing_chat.json` dan `ticketing_system_sheet.json` (tidak disimpan di repo ini).

## Chat Shopee (lewat Duoke + tablet bridge)

Tiket Shopee berkode `SHP-xxxxx` dan berlabel sumber **Shopee**. Datanya tidak lewat n8n:

```
Pembeli Shopee ─▶ Duoke ─▶ tablet bridge (script di Duoke web) ─▶ Supabase (tabel tiket_*)
Aplikasi ini ──── RPC tiket_agent (kunci agent yang sama) ───────▶ Supabase
Balasan agent ─▶ tiket_outbox ─▶ tablet bridge ─▶ Duoke ─▶ Shopee
```

- Daftar tiket menggabungkan tiket n8n dan tiket Shopee. Alur Open → In Progress → Resolved, kategori, dan balasan sama seperti tiket lain.
- Balasan Shopee tidak langsung terkirim: masuk antrean lalu dikirim oleh tablet bridge (biasanya beberapa detik). Tanda ⏳ = masih antre, ⚠️ = gagal terkirim. Auto reply Shopee ditandai 🤖 dan tidak dihitung sebagai balasan agent.
- Judul daftar menampilkan status penghubung: *Shopee tersambung*, *Penghubung Shopee offline* (tidak ada heartbeat 3 menit), atau *login ulang Duoke*.
- Kunci agent harus didaftarkan sekali di Supabase (fungsi `tiket_agent_set_key`, hanya service role). Kalau belum, tiket Shopee tidak tampil dan tiket n8n tetap normal.
- Notifikasi latar belakang di APK (NotifBg) masih hanya untuk tiket n8n.

## Info pelanggan dan reset PIN Duta Kasir

Di detail tiket (mode live) ada kartu **Pelanggan**: usaha, paket, lisensi (samar), masa berlaku, email akun, HP, versi app. Datanya dari tab `POS Registrasi` lewat aksi `customer`.
Tombol **Buat kode reset PIN** (aksi `reset`) meminta agent mencentang minimal 2 data yang cocok dengan pelanggan, lalu membuat kode 6 angka (30 menit, sekali pakai) yang bisa disalin atau dikirim ke chat.
Perangkat yang belum terdaftar (Duta Kasir di bawah v0.2.24) tidak punya data, jadi tombolnya tidak muncul. Butuh workflow n8n satu flow `n8n-workflow-dutakasir-satu-flow.json` (repo duta_kasir, folder docs/ticketing).

## Pop-up promo Duta Kasir

Menu **Promo** (rail kiri, atau Pengaturan → Pop-up promo Duta Kasir) mengelola banner pop-up yang tampil di Beranda aplikasi Duta Kasir.

- Daftar promo dengan status Tayang / Terjadwal / Selesai / Mati, plus angka tampil, klik, CTR, dan HP unik.
- Buat, ubah, duplikat, aktifkan/matikan, dan hapus promo. Pratinjau tampilan HP ikut berubah saat form diisi.
- Unggah gambar: otomatis diperkecil ke maks 560×840 dan diubah ke WebP, lalu disimpan di bucket `dutakasir-promo`.
- Aksi saat diketuk: hanya tutup, buka aktivasi, buka Shopee, link web (https), atau **deep link** `dutakasir://<rute>` dengan pemilih rute (home, kasir, produk, laporan, riwayat, kasbon, shift, profil, paket, aktivasi, shopee, chat, panduan, notifikasi) dan rute kustom. Rute yang belum dikenal versi app membuka Beranda.
- Target lingkungan (Produksi/Staging), status pengguna (masa coba/Pro/belum aktif), paket, rentang versionCode, jadwal, frekuensi, batas tampil per HP, dan prioritas.
- Statistik 30 hari per promo dan alat **Cek tampilan HP** untuk melihat promo apa yang diterima satu HP.
- Menyimpan atau mengaktifkan promo untuk Produksi selalu meminta konfirmasi.

Server: Edge Function `dutakasir-promo-admin` (Supabase nusavera-pos, sumber di repo duta_kasir). Aksesnya memakai kunci agent dari `comet_access`, sama seperti Portal Branch. Mode demo memakai data contoh tanpa server.

## Duta POS (versi Google Play)

- Menu **Paket** dan **Promo** punya lingkungan ketiga **Duta POS** (env `dutapos` di Supabase). Banner, tautan web, iklan AdMob, statistik, dan pop-up promo diatur di sana.
- Harga Duta POS selalu dari Google Play. Tab **Penawaran Play** hanya memilih ID penawaran Play yang ditonjolkan di layar paket, plus badge dan hitung mundur.
- Tiket dari Duta POS bersumber `dp` dan masuk ke branch **Duta POS** (AI mode draf). Deep link promo Duta POS memakai `dutapos://<rute>`.

## Login

Dua cara, keduanya hanya untuk email di tabel `comet_access` (Supabase):
- **Email + kata sandi** (Supabase Auth).
- **Masuk dengan Google (SSO)**, alur sama dengan Duta Kasir: Google memberi ID token → `auth/v1/token?grant_type=id_token` → `comet_session`.
  Web memakai Google Identity Services, APK memakai Credential Manager (jembatan `CometNative`). Client ID web sama dengan Duta Kasir.
  Syarat di Google Cloud (project yang sama dengan client ID web):
  - Client OAuth **Web**: tambahkan `https://ticketing-syatem.vercel.app` di *Authorized JavaScript origins*.
  - Client OAuth **Android**: package `id.dutakasir.tiket`, SHA-1 `9C:57:8C:21:27:08:0A:10:C1:17:E1:6E:F4:14:EB:9D:45:58:B7:0B` (dari `signing/tiket.keystore`).

## Tetap sinkron di web

Daftar tiket disimpan di perangkat, jadi saat tab dibuka lagi inbox langsung tampil lalu disegarkan di belakang.
Saat tab tidak dilihat, pengecekan tetap jalan (±15 detik, browser bisa memperlambatnya sampai ±1 menit) dan pesan baru ditandai lewat
angka di judul tab, bunyi singkat, dan notifikasi desktop (izin diminta saat klik pertama).

## Memasang APK

1. Buka halaman **Releases** repo ini, rilis **APK terbaru**.
2. Unduh `tiket-dutakasir.apk` di ponsel Android, lalu buka. Izinkan "pasang dari sumber ini" bila diminta.
3. Saat pertama dibuka, isi **nama agent** dan **kunci agent** (nilai `AK` di node "Cek agen" pada workflow n8n).
   Kunci hanya disimpan di perangkat. Tombol **mode demo** tersedia untuk mencoba tanpa server.

APK yang dibuat adalah build **debug**: cukup untuk dipasang langsung, tetapi bukan untuk Play Store.

## Membangun ulang

Setiap push ke `main` menjalankan workflow **Build APK** (GitHub Actions) dan memperbarui rilis **APK terbaru**.
Bisa juga dijalankan manual dari tab Actions → Build APK → Run workflow. Build memakan waktu sekitar 5 sampai 10 menit.

## Mengubah pengaturan

| Yang diubah | Di mana |
|---|---|
| Alamat webhook agent | konstanta `API` di `www/index.html` |
| Interval polling | `POLL_LIST` dan `POLL_MSG` di `www/index.html` |
| Batas waktu peringatan Open | `SLA_WARN` dan `SLA_CRIT` di `www/index.html` |
| Nama dan ID aplikasi Android | `capacitor.config.json` |
| Ikon | `resources/android/res` (dibuat ulang bila perlu) |

Sumber aplikasi dan kategori komplain dibaca dari tab `sources` dan `categories` di Google Sheet, jadi menambah aplikasi baru cukup dengan menambah baris di sheet.

## Jalankan di komputer

Buka `www/index.html` di browser. Untuk mencoba di Android Studio:

```bash
npm install
npx cap add android
./scripts/patch-android.sh
npx cap sync android
npx cap open android
```

## Catatan keamanan

- Jangan menaruh kunci agent di kode atau di repo. Kunci dimasukkan lewat layar masuk.
- URL webhook ada di kode. Webhook tetap aman selama kunci agent rahasia, tetapi jika repo dibuat publik, ganti kunci bila pernah bocor.

## Pembaruan dalam aplikasi

Setiap push ke `main` membangun APK baru (nomor build = nomor run GitHub Actions) dan memperbarui rilis
`apk-terbaru`. Aplikasi yang sudah terpasang mengecek rilis itu; kalau nomor build lebih baru, lonceng
bertitik dan tombol **Unduh dan pasang** mengunduh APK lalu membuka layar pemasangan Android.
Semua build ditandatangani keystore tetap di `signing/`, jadi pembaruan menimpa versi lama.
