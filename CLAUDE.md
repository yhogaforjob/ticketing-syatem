Diperbarui 11 Des 2026

# Peta Comet (fitur -> file)

Aturan pakai:
- Buka hanya file atau bagian yang dibutuhkan tugas. Di `www/index.html` (±3.800 baris), cari nama fungsi atau komentar penanda di bawah (pakai grep), jangan baca seluruh file.
- Perbarui peta ini hanya saat ada file atau fitur baru. Baris pertama selalu "Diperbarui <tanggal>".
- Propose dulu, tunggu OK. Ubah bagian yang berubah saja, jangan tulis ulang file.
- Jangan tulis kunci agent, kunci web, token, atau password di repo, commit, PR, atau catatan rilis. Repo ini publik.

## Struktur repo `ticketing-syatem` (publik)
- `www/index.html`: seluruh aplikasi (CSS di `<style>` atas, JS di `<script>`). Satu kode untuk web dan APK.
- `www/comet.png`, `www/nebula.png`, `www/favicon.png`: logo Comet, avatar Nebula AI, favicon.
- `android-src/`: kode native yang disalin CI ke proyek Android: `ApkInstaller.java` (unduh + pasang pembaruan), `BgService.java` (cek tiket/prospek di latar belakang + notifikasi), `BootReceiver.java` (nyalakan lagi setelah HP restart), `NotifBg.java` (jembatan web ke BgService).
- `scripts/patch-android.sh`: dijalankan CI setelah `npx cap add android`: ikon, warna bar, target SDK, keyboard, izin pasang APK, `MainActivity` (plugin + jembatan `CometNative` untuk login Google), layanan latar, versionCode, tanda tangan tetap.
- `signing/tiket.keystore`: kunci tanda tangan APK. Jangan diganti, supaya pembaruan menimpa versi lama.
- `capacitor.config.json`: ID app `id.dutakasir.tiket`, nama "Comet". `vercel.json`: web statis dari folder `www`.
- `.github/workflows/build-apk.yml`: build APK dan rilis `apk-terbaru`.
- `README.md`: penjelasan fitur untuk manusia (login, Shopee, pelanggan, promo, cara pasang APK).

## Fitur -> bagian di `www/index.html`
| Fitur | Cari nama ini |
|---|---|
| Konfigurasi (SLA, kategori, sumber app) | komentar `===== KONFIGURASI`, `SLA_WARN`, `APPS`, `CATS`, `classify`, `applyCat` |
| Mode demo, data contoh | komentar `===== DATA DUMMY`, `seed(`, `startDemo`, `simNew` |
| State, simpan lokal | komentar `===== STATE & UTIL`, `let S =`, `load(`, `save(` |
| Lonceng pembaruan APK | komentar `===== CEK VERSI BARU`, `BUILD`, `checkUpdate`, `installUpdate`, `refreshBell` |
| Server tiket n8n | komentar `===== MODE LIVE`, `API`, `api(`, `initLive`, `refreshList`, `fromRow`, `applyRow` |
| Tiket Shopee (Supabase) | komentar `Sumber kedua: chat Shopee`, `SB_URL`, `sb(`, `sbList`, `bridgeTxt`, `isSB` |
| Login email, akses | `login(`, `enterWith`, `sbAuth`, `sbRpc`, `comet_allowed`, `comet_session`, `renderLogin` |
| Login Google (SSO) | komentar `Login SSO Google`, `G_CLIENT`, `gExch`, `gNative`, `gisLoad`, `gIn` |
| Nebula AI, ambil alih, kembalikan ke AI | komentar `Penanda Nebula AI`, `aiOwned`, `canHand`, `takeoverLive`, `handbackLive`, `aiStripHtml` |
| Penangan tiket (lingkaran agen) | `PPL`, `people(`, `ppHtml` |
| Percakapan: buka, balas, selesai, kategori | `openLive`, `pollDetail`, `replyLive`, `solveLive`, `catLive`, `drawThread`, `msgHtml` |
| Notifikasi tab/desktop, bunyi | komentar `Peringatan pesan baru`, `alertNew`, `setTitle`, `askNotif` |
| Notifikasi latar APK | `bgStart`, `bgStop`, `bgCall` (+ `BgService.java`, `NotifBg.java`) |
| Layar: daftar, kartu, detail | komentar `===== LAYAR`, `renderList`, `card(`, `kcard`, `renderGrid`, `renderDetail`, `srcChips`, `slaInfo` |
| Router, menu | `function render(`, `go(`, `openMenu`, `data-nav` (list, dash, pros, kon, qa, mon, toko, promo) |
| Dashboard (tren, Sankey) | komentar `Dashboard: ringkasan`, `renderDash`, `dbSankey`, `dbRange` |
| Bulk selesai | komentar `Bulk selesai`, `SELM`, `selRun`, `selAsk` |
| Lebar daftar bisa digeser | `LW`, `applyLW`, `saveLW` |
| Kartu pelanggan + reset PIN Duta Kasir | komentar `===== PELANGGAN + RESET PIN`, `custHtml`, `loadCust`, `rsOpen`, `rsGo` |
| Prospek Threads (sales agent) | komentar `===== PROSPEK (Threads)`, `PR_API`, `prCall`, `prDraw`, `prSheet`, `prDemoCall` |
| Konten Threads | komentar `===== KONTEN (Threads)`, `KO_API`, `koCall`, `koDraw` |
| Tarik untuk muat ulang (APK) | komentar `Tarik ke bawah` |
| Aksi klik, tombol Back Android | komentar `===== AKSI`, `backButton` |
| Timer durasi | komentar `===== TIMER BERJALAN`, `tick(` |
| Branch + Portal Branch + alur knowledge | komentar `===== BRANCH`, `BR`, `brailDraw`, `PT`, `ptLoad`, `ptSave`, `ptWire`, `ptKb`, `ptDraw`, `ptTry` |
| Audit QA | komentar `===== AUDIT QA`, `qaLoad`, `qaDraw` |
| Monitor AI dan n8n | komentar `===== MONITOR`, `monLoad`, `monDraw`, `mnTerm` |
| Pop-up promo Duta Kasir | komentar `===== POP-UP PROMO`, `PM_API`, `pmApi`, `pmSave`, `pmImage`, `pmPreview`, `pmForm`, `pmDraw` |
| Gaya tampilan Comet (palet hitam + lime) | CSS komentar `===== Comet v3`, `===== Comet v4` (yang terakhir menang) |

## Repo dan layanan terkait
- n8n (Sumopod): workflow utama "duta apps all in" (webhook `tiket-agen` untuk Comet, tiket/chat Duta Kasir dan website, `comet-masuk`, `comet-uji`). Flow lain: "Comet - Nebula Shopee", "Comet Monitor" (tiap 5 menit), "Comet Prospek" (webhook `comet-prospek`, pakai Tebar untuk Threads), Konten (`comet-konten`), Laporan Mingguan.
- Data tiket aktif: n8n Data Table `tickets_live`, `messages_live`. Arsip + tab `sources`, `categories`: Google Sheet tiket. Data pelanggan POS: tab `POS Registrasi` di Sheet log versi Duta Kasir.
- Supabase proyek `nusavera-pos`: tabel `tiket_*` (Shopee), `comet_*` (akses, branch, knowledge, pintu, QA, monitor). RPC utama: `tiket_agent`, `comet_session`, `comet_store_save`, `comet_qa`, `comet_monitor`. Edge Function `dutakasir-promo-admin` (sumber di repo `duta_kasir`).
- `nebula-shopee-bridge` (privat): APK tablet yang membaca dan mengirim chat Shopee lewat Duoke. Push main = build + pembaruan dalam app.
- `duta_kasir` (privat): aplikasi kasir; tiket dan chat bantuannya masuk ke Comet. Peta sendiri di `CLAUDE.md` repo itu.
- Web: ticketing-syatem.vercel.app (Vercel, folder `www`).

## Aturan rilis
- Push ke `main` = rilis: GitHub Actions membangun APK dan memperbarui rilis `apk-terbaru` (nomor build = nomor run, lonceng di app agen menyala), dan Vercel memasang web produksi. Cabang lain tidak memicu build APK; Vercel hanya membuat preview.
- Workflow memakai `paths-ignore` untuk `*.md`, jadi perubahan dokumen saja tidak membangun APK. Vercel tetap memasang ulang web yang sama (tidak berbahaya).
- Kerjakan di cabang, cek preview Vercel, lalu gabung ke `main` setelah pemilik OK. Kumpulkan perbaikan kecil jadi satu rilis.
- Perubahan di n8n berlaku langsung tanpa rilis APK. Fitur yang butuh aksi baru di n8n harus diterbitkan di n8n bersamaan dengan rilis app.
- Jangan panggil API eksekusi n8n dengan `includeData=true` secara massal (pernah membuat n8n crash).
- Pesan commit dan catatan rilis singkat. Jangan tulis kunci agent, kunci web, atau token.
