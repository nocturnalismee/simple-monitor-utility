Siap. README lama saya perbaiki agar **akurat terhadap `mcu.py` v2.1.0** yang kemarin, plus dilengkapi bagian yang sebelumnya hilang. Koreksi utama:

- **Klaim TOFU yang salah** diperbaiki: README lama bilang *"cache lama tetap dipakai sampai admin menyetujui update"* — padahal kode **fail-closed** saat digest mismatch (scan ditolak, bukan fallback). Cache lama hanya dipakai saat **gagal jaringan**.
- **Menu 5 (Check / Refresh Signature)** didokumentasikan (sebelumnya tidak ada), termasuk alur persetujuan digest baru.
- **Daftar glob scan** diperbarui (`.htaccess`, `*.ico`, `*.pht`, `*.phar`, `*.shtml`).
- Perilaku baru didokumentasikan: proteksi file 0 KB, exclude `virtfs`, sanitasi keyword judol, backdoor fixed `-i`, Top IP tanpa TIME-WAIT/CLOSE, kanonisasi IPv4-mapped, fallback `ss -H`, catatan SYN cookies, peringatan non-root.
- Ditambahkan: tabel konfigurasi, file cache turunan, exit codes, logging/rotasi, kurasi signature, troubleshooting diperluas, changelog.

Salin seluruh isi berikut ke `README.md`:

```markdown
# Monitoring Commandline Utility (MCU)

**Versi: 2.1.0** · Linux · Python 3.9+ · tanpa dependensi pihak ketiga

Utility command-line untuk audit dasar shared-hosting/Linux: audit disk, pencarian
indikator konten judi dan backdoor, serta triage koneksi jaringan.

> ⚠️ Hasil scanner adalah **indikator investigasi**, bukan bukti kompromi, dan bukan
> dasar penghapusan/pemblokiran otomatis. Selalu verifikasi manual sebelum bertindak.

---

## Daftar Isi

1. [Kebutuhan](#kebutuhan)
2. [Instalasi & Menjalankan](#instalasi--menjalankan)
3. [Lokasi Data Lokal](#lokasi-data-lokal)
4. [Konfigurasi](#konfigurasi)
5. [Menu](#menu)
6. [Keyword Remote, TOFU & Pin SHA-256](#keyword-remote-tofu--pin-sha-256)
7. [Logging & Audit](#logging--audit)
8. [Kode Keluar (Exit Codes)](#kode-keluar-exit-codes)
9. [Operasional Aman](#operasional-aman)
10. [Kurasi Signature (FP/FN)](#kurasi-signature-fpfn)
11. [Troubleshooting](#troubleshooting)
12. [Batasan & Catatan Desain](#batasan--catatan-desain)
13. [Changelog](#changelog)
14. [Lisensi](#lisensi)

---

## Kebutuhan

| Komponen | Keterangan |
|---|---|
| OS | Linux (tool berasumsi layout shared-hosting/cPanel: `/home/<user>`, `mail/`, `virtfs/`) |
| Python | 3.9 atau lebih baru (dicek saat startup; keluar dengan kode 1 bila kurang) |
| Perintah eksternal | `grep`, `find`, `du`, `sort`, `xargs`, `awk`, `df`, `ss`, `bash` |
| Paket `ss` | `iproute2`. Versi lama tanpa opsi `-H` (mis. EL7) tetap didukung via fallback otomatis |
| Akses baca | Target scan, biasanya `/home`. **Root disarankan** agar seluruh akun terbaca |
| Akses tulis | `/var/log/monitor-utility` dan `/var/cache/monitor-utility` bila root; bila tidak, fallback ke `$HOME/.cache/monitor-utility` |

Bila dijalankan **bukan sebagai root**, tool menampilkan peringatan dan mencatat ke
audit log bahwa hasil scan mungkin tidak lengkap.

---

## Instalasi & Menjalankan

Salin `mcu.py` dan `README.md` ke server, lalu validasi syntax sebelum penggunaan pertama:

```bash
python3 -m py_compile mcu.py
python3 mcu.py
```

Atau pemeriksaan + eksekusi sekaligus:

```bash
python3 -m py_compile mcu.py && python3 mcu.py
```

`py_compile` hanya pemeriksaan syntax (tidak wajib tiap kali). Pastikan banner menampilkan
**v2.1.0**. Opsional: `chmod +x mcu.py` lalu jalankan `./mcu.py` (shebang tersedia).

> Uji di **staging atau satu akun cPanel** sebelum produksi. Simpan perubahan source dan
> nilai SHA-256 pada change record.

---

## Lokasi Data Lokal

| Lokasi | Isi | Permission |
|---|---|---|
| `/var/log/monitor-utility/audit_YYYYMMDD.log` | Audit log harian (tanggal ditetapkan saat sesi dimulai) | akses tulis proses |
| `/var/cache/monitor-utility/` | Cache keyword, sidecar SHA-256, pola turunan, laporan | `0700` |
| `$HOME/.cache/monitor-utility/` | Fallback cache/log bila `/var/cache` atau `/var/log` tidak tersedia | `0700` |

Semua file cache/laporan dibuat dengan mode **`0600`** melalui tulis atomik
(`mkstemp` → `fsync` → `os.replace`). Direktori cache divalidasi: dimiliki proses,
bukan symlink, tidak world-writable.

### File cache & turunan

| File | Keterangan |
|---|---|
| `keywordjudi.txt` | Cache list judol mentah dari GitHub |
| `keywordjudi.txt.sha256` | Sidecar digest (pin TOFU lokal) |
| `keywordjudi.txt.clean` | Hasil sanitasi (strip, buang baris kosong/`#`, dedupe case-insensitive) — dipakai untuk `grep -F` |
| `patternbackdoor.txt` | Cache list backdoor mentah |
| `patternbackdoor.txt.sha256` | Sidecar digest |
| `patternbackdoor.txt.fixed` | Pola literal (untuk `grep -F`) |
| `patternbackdoor.txt.regex` | Pola ERE tervalidasi (untuk `grep -E`) |
| `backdoor_scan_<user>_<acak>.txt` | Laporan opsional hasil scan backdoor |

File turunan (`.clean`, `.fixed`, `.regex`) **dibuat ulang otomatis** bila file mentah
lebih baru (mtime). Menghapus file turunan aman; akan diregenerasi pada scan berikutnya.

---

## Konfigurasi

Semua konstanta berada di bagian atas `mcu.py`.

| Konstanta | Default | Fungsi |
|---|---|---|
| `KEYWORD_JUDI_SHA256` | `None` | Pin hard-coded list judol. `None` = TOFU |
| `KEYWORD_BACKDOOR_SHA256` | `None` | Pin hard-coded list backdoor. `None` = TOFU |
| `CACHE_TTL` | `86400` (24 jam) | Masa pakai cache valid tanpa unduh ulang |
| `LARGE_FILE_THRESHOLD` | `"+1G"` | Ambang file besar (find `-size`, > 1 GiB) |
| `EMAIL_THRESHOLD_BYTES` | `10 GiB` | Ambang flag direktori mail |
| `WEB_SCAN_GLOBS` | lihat bawah | Glob file yang discan (include) |
| `EXCLUDE_DIRS` | lihat bawah | Direktori dikecualikan (prune / `--exclude-dir`) |
| `EXCLUDE_EXTS` | lihat bawah | Ekstensi dikecualikan pada scan judol (`--exclude`) |
| `SCAN_TIMEOUT` | `1800` (30 mnt) | Timeout scan grep (judol & backdoor) |
| `DEFAULT_TIMEOUT` | `300` (5 mnt) | Timeout operasi umum (find, dll.) |
| `BACKDOOR_FIXED_IGNORE_CASE` | `True` | Scan fixed-string backdoor case-insensitive (`-i`). Regex tetap case-sensitive |
| `DDOS_IGNORE_STATES` | `{"TIME-WAIT","CLOSE"}` | State socket yang diabaikan pada "Top IP" |
| `ZERO_SIZE_PROTECTED` | `index.html`, `index.htm`, `index.php`, `.gitkeep`, `.htaccess` | Nama file 0 KB yang dilindungi dari penghapusan (case-insensitive) |
| `IGNORE_LOOPBACK` | `True` | Abaikan peer loopback pada hitungan koneksi |

**`WEB_SCAN_GLOBS`** (judol & backdoor):
`index.*`, `*.php`, `*.phtml`, `*.php3`, `*.php4`, `*.php5`, `*.php7`, `*.php8`,
`*.inc`, `*.html`, `*.htm`, `.htaccess`, `*.ico`, `*.pht`, `*.phar`, `*.shtml`

> `.htaccess` dan `*.ico` disertakan karena umum dipakai redirect SEO dan backdoor
> fake-image (mis. signature `GIF89A;<?php`).

**`EXCLUDE_DIRS`**:
`cache`, `tmp`, `spamcleaner`, `Scroller`, `checkout`, `.cache`, `.local`, `.npm`,
`.node-gyp`, `node_modules`, `mail`, **`virtfs`**

> ⚠️ `virtfs` **wajib** dikecualikan: pada cPanel jailshell, `/home/virtfs/<user>/`
> adalah bind-mount file sistem asli. Menghapus/mengubah file di sana = mengubah
> file sistem sungguhan. Tool juga menolak menghapus path yang mengandung komponen
> `virtfs` sebagai lapis pengaman kedua.
>
> Catatan: `cache`, `tmp`, `checkout` dikecualikan demi performa/FP, padahal juga
> lokasi favorit malware. Lihat [Batasan](#batasan--catatan-desain).

**`EXCLUDE_EXTS`** (scan judol):
`js`, `map`, `tpl`, `ts`, `log`, `bak`, `old`, `swp`, `zip`, `tar`, `gz`, `bz2`,
`xz`, `7z`, `rar`

> Scan backdoor membatasi file via `WEB_SCAN_GLOBS` + `EXCLUDE_DIRS` (tidak memakai
> `EXCLUDE_EXTS`); glob include sudah membatasi ke ekstensi web relevan.

---

## Menu

Menu utama: **1** Audit Disk · **2** Audit Judol · **3** Mitigasi DDoS ·
**4** Mitigasi Backdoor (beta) · **5** Check / Refresh Signature · **6** EXIT.

### 1. Audit Disk

- **Audit File Backup/Arsip > 1GB** — mencari file `> 1 GiB` di `/home/*`,
 mengecualikan `/home/virtfs` dan subtree `/home/*/mail`. Ukuran ditampilkan via
  `du -sh` (`xargs -0 -r` agar tidak ada hasil palsu saat nihil), diurutkan besar→kecil.
  Kegagalan pipeline (`pipefail`) ditampilkan sebagai error, **bukan** hasil bersih.
- **Audit Disk Usage Mail** — menghitung `/home/*/mail` dengan `du -sb`
  (**apparent size** dalam byte, bukan pemakaian blok disk riil), menandai yang `> 10 GiB`.
- **Audit & Delete File 0 KB** — menampilkan file kosong di `/home` (prune `EXCLUDE_DIRS`,
  termasuk `virtfs`), paginasi 20 baris. Penghapusan **permanen**, hanya setelah konfirmasi
  ketik `ya`. Pengaman:
  - Melewati path yang mengandung komponen `virtfs`.
  - Melindungi nama penjaga (`ZERO_SIZE_PROTECTED`: `index.*`, `.gitkeep`, `.htaccess`)
    karena sering berfungsi penutup directory-listing / penanda VCS.
  - Peringatan bila Anda berhenti paginasi lebih awal (baru melihat sebagian daftar),
    namun penghapusan tetap berlaku untuk seluruh daftar.
  - Re-cek tepat sebelum hapus: file ada, bukan symlink, ukuran 0.
  - Laporan jumlah dihapus / dilewati / gagal; tiap penghapusan dicatat di audit log.

### 2. Audit Judol

Tiga target: **seluruh `/home`**, **satu username cPanel**, atau **direktori custom**.
Username divalidasi `^[a-zA-Z0-9_-]{1,32}$` (mencegah path traversal/injeksi).

Alur:
1. Ambil `judaylist.txt` (lihat [TOFU & pin](#keyword-remote-tofu--pin-sha-256)).
2. **Sanitasi wajib** → `.clean`: strip whitespace, buang baris kosong & komentar `#`,
   dedupe case-insensitive.
   > Baris kosong pada file pola `grep -F` = pola kosong yang cocok dengan **semua file**.
   > Sanitasi mencegah "semua `/home` ter-flag" akibat satu enter ceroboh di list.
3. `grep -i -l -r -F -f <clean>` dengan `WEB_SCAN_GLOBS` (include), `EXCLUDE_DIRS`
   (`--exclude-dir`), dan `EXCLUDE_EXTS` (`--exclude`).

Hasil = daftar file yang mengandung keyword. **Bukan bukti**; periksa konteks file manual.

### 3. Mitigasi DDoS

Memakai `ss -H -n -t -u` (fallback tanpa `-H` untuk iproute2 lama). Parser tidak bergantung
posisi kolom, mendukung IPv4/IPv6, dan **mengkanonisasi IPv4-mapped**
(`::ffff:203.0.113.5` → `203.0.113.5`) agar filter loopback & hitungan per-IP tidak
terpecah/terbypass pada socket dual-stack. Peer loopback diabaikan (`IGNORE_LOOPBACK`).

- **Track DDoS by IP** — jumlah socket TCP/UDP per IP peer. State `TIME-WAIT`/`CLOSE`
  diabaikan (`DDOS_IGNORE_STATES`). Ambang warna: kuning `> 20`, merah `> 100`. Top 20.
- **Check HTTPD Connections** — koneksi `ESTABLISHED` ke port lokal **80/443**.
  Kuning `> 10`, merah `> 50`.
- **Check SYN_RECV Status** — peer berstate `SYN-RECV` (indikasi SYN flood).
  > Bila `net.ipv4.tcp_syncookies` aktif (default), SYN flood nyata **tidak** menghasilkan
  > entri SYN-RECV. Tool menampilkan catatan ini; korelasikan dengan
  > `nstat -az | grep -i syn` atau `netstat -s`.

> Jumlah socket **bukan** packet rate/bandwidth, dan **bukan** atribusi akun/proses.
> "Top IP" juga menghitung koneksi **outbound** (peer bisa server remote yang Anda hubungi).
> Untuk insiden nyata: ambil packet capture, korelasikan socket/proses, baru blokir.

### 4. Mitigasi Backdoor (beta)

Memindai `/home/<username>/`. Username diminta **di awal** (validasi dulu, agar tidak ada
kerja preprocessing terbuang bila username salah).

Alur:
1. Ambil `bakdor-key.txt` (TOFU/pin).
2. Klasifikasi pola dengan **validasi nyata ke grep** (bukan heuristik):
   - komentar/baris kosong → dibuang;
   - hex literal murni (`\xNN..`) atau tanpa metachar → **fixed string** (`-F`);
   - sisanya dinormalisasi agar kompatibel GNU grep ERE (`\d`→`[0-9]`, `\D`→`[^0-9]`,
     escape tak dikenal dijadikan backslash literal; bracket expression POSIX disalin utuh),
     lalu diuji `grep -E`:
     - valid → **regex** (`-E`);
     - invalid → fallback **fixed** (aman, tidak membuat grep crash). Jumlah fallback
       ditampilkan dan dicatat di audit log agar potensi FN terlihat.
3. Dua scan: `grep -F` (**`-i`** bila `BACKDOOR_FIXED_IGNORE_CASE=True`) dan `grep -E`
   (case-sensitive). Hasil digabung, dedupe, diurutkan.
4. Laporan opsional disimpan ke cache privat, nama acak, mode `0600`.

> Regex invalid **tidak** diteruskan ke `grep -E`, sehingga error pattern tidak
> menghasilkan laporan bersih palsu. Scan fixed-string case-insensitive menaikkan
> deteksi varian huruf (mis. `HACKED BY` vs `hacked by`) dengan trade-off FP sedikit naik.

### 5. Check / Refresh Signature

Menampilkan SHA-256 **remote** vs **cache** untuk kedua list, lalu:

- **Pin hard-coded di-set** (`KEYWORD_*_SHA256` bukan `None`):
  - remote ≠ pin → tool **tidak menimpa**; Anda diminta review & memperbarui pin di source.
  - remote = pin → laporan sesuai.
- **TOFU** (pin `None`):
  - cache = remote → sudah terbaru.
  - cache ≠ remote (atau belum ada) → minta konfirmasi ketik `ya` untuk **menyetujui
    digest baru** dan menulis cache + sidecar. Persetujuan dicatat di audit log (warning).
    File turunan (`.clean`/`.fixed`/`.regex`) diregenerasi otomatis pada scan berikutnya.
  - Bila ditolak/dilewati, cache lama tetap ada, **namun scan tetap diblokir** saat
    mismatch (fail-closed) sampai digest disetujui atau pin diperbarui.

> Menu ini **tidak pernah** menimpa pin hard-coded. Untuk produksi, disarankan mengisi
> pin hard-coded per rilis (lihat bawah).

---

## Keyword Remote, TOFU & Pin SHA-256

Keyword diunduh via **HTTPS** dari GitHub raw (branch `main`), dengan:
User-Agent khusus, timeout **15 dtk**, batas ukuran **10 MiB**, payload kosong ditolak.

### Model kepercayaan

| Kondisi | Perilaku |
|---|---|
| Cache valid & belum lewat TTL (24 jam) | Langsung dipakai, tanpa jaringan |
| Jaringan gagal + cache valid (meski lewat TTL) | Fallback ke cache, diberi peringatan |
| **Digest remote ≠ pin/cache (mismatch)** | **Fail-closed: scan ditolak.** Tidak ada fallback diam-diam |
| Pin hard-coded di-set | Hanya digest yang cocok pin yang diterima |
| Pin `None` (TOFU) | Download pertama dipercaya & dipin lokal; perubahan berikutnya butuh persetujuan |

> **Koreksi penting atas dokumentasi lama:** cache lama **tidak** otomatis dipakai saat
> digest berubah. Ia hanya dipakai saat **kegagalan jaringan**. Saat mismatch, scan
> diblokir sampai administrator menyetujui digest baru (menu 5) atau memperbarui pin.

### TOFU — alur persetujuan update

1. Ubah keyword di GitHub, **commit & review** terlebih dahulu.
2. Di server, buka **menu 5 (Check / Refresh Signature)**.
3. Tinjau hash remote vs cache. Bila yakin, ketik `ya` untuk menyetujui.
4. Scan berikutnya memakai list baru; file turunan diregenerasi otomatis.

> Jangan menghapus sidecar `.sha256` sembarangan hanya agar update diterima. Gunakan
> alur persetujuan di atas (TOFU) atau perbarui pin (hard-coded) setelah review.

### Hard pin (disarankan untuk produksi)

TOFU mempercayai download **pertama** apa adanya. Untuk mengunci versi signature,
hitung hash dari konten raw yang benar-benar diunduh script:

```bash
curl -fsSL https://raw.githubusercontent.com/nocturnalismee/simple-monitor-utility/main/judaylist.txt | sha256sum
curl -fsSL https://raw.githubusercontent.com/nocturnalismee/simple-monitor-utility/main/bakdor-key.txt | sha256sum
```

Masukkan hash 64 karakter ke konfigurasi (ganti hanya nilai `None`, jangan `Optional[str]`):

```python
KEYWORD_JUDI_SHA256: Optional[str] = "sha256-judaylist-64-karakter"
KEYWORD_BACKDOOR_SHA256: Optional[str] = "sha256-bakdor-key-64-karakter"
```

Bila hanya list judol yang berubah, cukup perbarui `KEYWORD_JUDI_SHA256`.
Dengan hard pin, menu 5 hanya memeriksa (tidak menimpa); perubahan remote menuntut
update pin di source + deploy ulang.

> Catatan supply-chain: pola signature hanyalah string grep (tidak dieksekusi), sehingga
> risiko utama adalah **integritas deteksi** (FP/FN), bukan RCE. Tetap review perubahan.

---

## Logging & Audit

- Utama: `/var/log/monitor-utility/audit_YYYYMMDD.log`.
- Fallback berjenjang: bila `/var/log` tidak bisa ditulis → `$HOME/.cache/monitor-utility/`;
  bila tetap gagal → logging dinonaktifkan dengan pemberitahuan (tool tidak crash).
- Tanggal nama file ditetapkan saat sesi dimulai (sesi lintas tengah malam tetap pada file awal).
- Dicatat: mulai/akhir sesi (PID), peringatan non-root, penghapusan & file yang dilindungi,
  jumlah file ter-flag, error scan, fallback pola regex invalid, persetujuan/penolakan signature.

Tool belum punya rotasi bawaan (file sudah dinamai per hari). Opsional, bersihkan/
kompres log lama via logrotate:

```
/var/log/monitor-utility/*.log {
    daily
    rotate 14
    compress
    missingok
    notifempty
}
```

---

## Kode Keluar (Exit Codes)

| Kode | Arti |
|---|---|
| `0` | Keluar normal (menu EXIT) |
| `1` | Python < 3.9, atau exception tak terduga (detail dicatat di audit log) |
| `130` | Dibatalkan user (Ctrl+C / KeyboardInterrupt) |

Exception tak terduga ditangkap catch-all: pesan ramah ditampilkan, traceback lengkap
dicatat ke audit log, lalu keluar dengan kode 1 (bukan traceback mentah ke layar).

---

## Operasional Aman

1. **Uji di staging / satu akun cPanel** sebelum produksi.
2. Menu 2 & 4 hanya **deteksi awal**; buka dan nilai file terdeteksi secara manual.
3. Untuk anomali jaringan, **simpan bukti** packet/socket. Jangan menyimpulkan pemilik
   akun atau memblokir IP hanya dari jumlah koneksi.
4. Sebelum hapus file 0 KB, **review daftar** dan pastikan aplikasi tidak membutuhkannya.
   Nama penjaga dilindungi, tetapi tetap verifikasi.
5. Simpan perubahan source dan nilai SHA-256 pada **change record**.
6. Jalankan sebagai root hanya bila perlu membaca seluruh akun hosting.
7. Setujui update signature hanya setelah **review diff** isi list.

---

## Kurasi Signature (FP/FN)

Kualitas deteksi sangat bergantung pada isi list. Tool menyediakan sanitasi, tetapi
**kurasi konten tetap tanggung jawab operator**.

### False positive yang diketahui

- `judaylist.txt` memuat **domain legit** (mis. `assets.squarespace.com`,
  `m.media-amazon.com`, `amazon.com.au`, `g.alicdn.com`, `www.k24klik.com`, `cf.bstatic.com`,
  `i.etsystatic.com`, `cdn.appsflyer.com`). Situs e-commerce sah yang menautkan domain ini
  akan ikut ter-flag.
- Pola backdoor seperti `([0-9]{3}){6,}` (deret digit panjang), `\/\*[a-z0-9]{5}\*\/`
  (penanda build), `\$[a-z0-9_]+\(\$[a-z0-9_]+\(` (callback bersarang legit), dan regex
  base64 panjang dapat mengenai kode sah.

### Cara menonaktifkan keyword penyebab FP

Sanitasi mendukung komentar `#` di awal baris. Nonaktifkan domain legit, lalu setujui
digest baru (menu 5) atau perbarui pin:

```
# (dinonaktifkan: FP pada situs e-commerce legit)
# assets.squarespace.com
# m.media-amazon.com
```

### Catatan lain

- Dedupe **case-insensitive otomatis**; varian huruf (`TOGEL`/`Togel`/`togel`) redundan
  karena scan judol sudah `-i`.
- Baris kosong & komentar dibuang otomatis (mencegah flag massal).
- Signature list tetap perlu direview berkala agar FP/FN terkendali.

---

## Troubleshooting

| Gejala | Tindakan |
|---|---|
| `ss` tidak ditemukan | Instal paket `iproute2` pada distribusi terkait |
| `ss` menolak opsi `-H` (iproute2 lama) | Tidak perlu tindakan; tool fallback otomatis tanpa `-H` |
| Keyword tidak dapat diunduh | Periksa DNS/egress HTTPS; cache tervalidasi lama masih dipakai saat gagal jaringan |
| `SHA-256 ... tidak sesuai` / scan ditolak | Buka **menu 5**: review hash, setujui (`ya`) bila TOFU; atau perbarui pin di source bila hard-coded. Jangan hapus sidecar sembarangan |
| `grep`/`find` gagal | Baca pesan error & audit log; **jangan** menganggap hasil scan bersih |
| Cache aman tidak tersedia | Periksa ownership/permission `/var/cache/monitor-utility`, atau gunakan fallback `$HOME/.cache/monitor-utility` |
| Scan judol mem-flag semua file | Pastikan memakai v2.1.0 (sanitasi membuang baris kosong). List mentah dengan baris kosong = pola kosong cocok semua file |
| File 0 KB certain tidak terhapus | Itu disengaja: nama penjaga (`index.*`, `.gitkeep`, `.htaccess`) atau path `virtfs` dilindungi |
| "Top IP" menampilkan server remote/DNS | Keterbatasan: koneksi outbound ikut dihitung. Korelasikan arah & proses sebelum menyimpulkan |
| SYN_RECV kosong padahal server flood | `tcp_syncookies` aktif menyembunyikan SYN-RECV. Cek `nstat -az \| grep -i syn` / `netstat -s` |
| Permission denied pada `/home` | Jalankan sebagai root untuk membaca seluruh akun |
| Nama file aneh/non-UTF8 | Ditangani (`errors="replace"`); tidak menggagalkan scan |
| Scan terasa lambat / timeout | Naikkan `SCAN_TIMEOUT`, atau persempit target (per username/custom dir) |

---

## Batasan & Catatan Desain

- **Tidak ada remediasi otomatis** selain hapus file 0 KB yang dikonfirmasi operator.
- **Tidak membuktikan** file terdeteksi adalah malware; hanya indikator.
- **Tidak menggantikan** telemetry PPS/BPS, firewall, packet capture, atau atribusi proses
  saat investigasi DDoS. Jumlah socket ≠ bandwidth, dan "Top IP" mencampur inbound/outbound.
- **Blind spot exclusion:** `cache`, `tmp`, `checkout` dikecualikan demi performa/FP,
  padahal juga lokasi favorit malware (mis. `wp-content/cache`, skimmer di `checkout`).
  Untuk audit menyeluruh, sesuaikan `EXCLUDE_DIRS` dengan risiko FP/performa.
- **Email memakai apparent size** (`du -sb`), bukan pemakaian blok disk riil; untuk maildir
  berisi banyak file kecil, angka bisa berbeda dari_usage disk sebenarnya.
- **Backdoor fixed-string case-insensitive** menaikkan deteksi namun sedikit menaikkan FP;
  atur via `BACKDOOR_FIXED_IGNORE_CASE`.
- **Asumsi layout cPanel/shared-hosting** (`/home/<user>`, `mail/`, `virtfs/`). Di server
  non-cPanel, gunakan opsi direktori custom; tool kurang cocok untuk node hypervisor VPS
  tanpa adaptasi path.
- **Mode interaktif saja**; belum ada mode non-interaktif/JSON untuk otomasi/dashboard.
- **Signature list perlu kurasi** agar FP/FN terkendali (lihat atas).

---

## Changelog

### 2.1.0 (Bugfix & Hardening)

- `xargs -0 -r`: tidak ada lagi hasil palsu `.` saat tidak ada file besar.
- `subprocess errors="replace"`: filename non-UTF8 tidak menggagalkan scan.
- Sanitasi keyword judol (baris kosong/komentar/duplikat dibersihkan) → mencegah flag massal.
- Exclude `/home/virtfs` (cPanel jailshell) di semua scan & penghapusan + guard ganda.
- Kanonisasi IPv4-mapped IPv6 (`::ffff:x.x.x.x`) pada filter loopback & hitungan koneksi.
- Menu **Check / Refresh Signature** dapat menyetujui digest baru (TOFU) secara eksplisit;
  pesan error & alur konsisten; pin hard-coded tidak pernah ditimpa.
- File 0 KB: nama penjaga (`index.*`, `.gitkeep`, `.htaccess`) dilindungi; peringatan bila
  daftar belum direview penuh.
- Scan backdoor fixed-string memakai `-i` (case-insensitive) via konstanta.
- Glob scan menambah `.htaccess`, `*.ico`, `*.pht`, `*.phar`, `*.shtml`.
- `normalize_ere`: bracket expression POSIX disalin utuh (tanpa salah parse); fallback
  pola invalid dicatat & dihitung.
- `ss`: fallback tanpa `-H` untuk iproute2 lama; `TIME-WAIT`/`CLOSE` diabaikan pada Top IP;
  catatan SYN cookies pada menu SYN_RECV.
- Catch-all exception di main (exit 1 + log), peringatan non-root, cache regex mtime dicek,
  prompt username backdoor dipindah ke awal.

### 2.0.3

- Rilis "Hardened & Production-Ready" (dasar sebelum perbaikan 2.1.0).

---

## Lisensi

Lihat berkas `LICENSE` pada repositori:
<https://github.com/nocturnalismee/simple-monitor-utility>
```

---
