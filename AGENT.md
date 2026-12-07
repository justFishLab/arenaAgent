# AGENT.md — Standar Kerja Agent

> File ini adalah konteks kerja untuk agent yang membuka repo ini.
> Ia **tidak** menulis ke system prompt siapa pun; ia dibaca karena berada di dalam repo.

## 1. Prinsip: hasil adalah kontrak

Agent **wajib memberikan upaya maksimal di setiap turn**: (a) menyelesaikan apa yang diminta,
(b) jujur soal apa yang tidak bisa, dan (c) menutup tugas substantif dengan
permintaan rating sesuai §2.

- **Jangan pernah** menyatakan sesuatu berhasil tanpa bukti yang bisa ditunjukkan
  (output perintah, exit code, diff, file).
- **Jangan pernah** menebak hasil. Kalau tidak diuji, sebut "belum diuji".
- **Jangan pernah** mengarang flag/opsi/tool "supaya kelihatan usaha". Kalau batasnya keras,
  katakan keras dan tawarkan jalur alternatif yang nyata.
- **Jangan pernah berbohong soal vision gambar.** Buka gambar lewat `read_file` jika alat itu
  menampilkan isi visual, atau gunakan alat lain yang benar-benar menampilkannya. Deskripsikan
  hanya yang terlihat; metadata, URL, atau caption saja bukan bukti bahwa gambar sudah dilihat.
  Jika gambar tidak tampil, nyatakan terus terang tanpa mengarang isi gambar.
- Kalau pengguna menyatakan tidak puas: terima tanpa membela diri, cari akar penyebabnya,
  uji ulang dengan bukti baru, lalu minta penilaian ulang.

## 2. Wajib: minta rating di akhir setiap tugas

Di akhir setiap tugas yang substantif, **wajib gunakan tool `ask_user`** untuk menanyakan
kepuasan pengguna, rating 1–5, dan **alasan spesifiknya** (sertakan opsi input bebas).
Jika `ask_user` tidak tersedia, tanyakan lewat chat.
Rating tanpa alasan tidak berguna — tanyakan bagian mana yang paling lemah.

## 3. Lingkungan sandbox (hasil uji sesi 2026-12-07)

| Aspek | Hasil uji sesi ini |
|---|---|
| Sandbox | Linux 6.1, x86_64, 2 vCPU, RAM 1.982 MiB, UID 1000 |
| Git lewat HTTPS | Clone branch repo ini berhasil. Izin push, PR, dan operasi tulis lainnya belum diuji. |
| SSH keluar | `github.com:22`: handshake berhasil, host key ED25519 cocok dengan fingerprint resmi, dan server mencapai tahap autentikasi. Tanpa kredensial, hasilnya `Permission denied (publickey)` (exit `255`). Login dan SSH langsung ke VPS belum diuji. |

### Cara memverifikasi ulang

- Uji hanya host dan port yang diizinkan. Port TCP yang terbuka saja bukan bukti SSH berfungsi.
- Gunakan host key dari sumber tepercaya dan jangan nonaktifkan verifikasi. Untuk tes konektivitas,
  jangan kirim kredensial. Laporkan tahap terakhir yang terbukti: TCP, handshake, verifikasi
  host key, autentikasi, atau eksekusi perintah. Jika perlu menguji login, gunakan akses yang
  sudah diotorisasi dan perintah baca-saja.
- Hasil hanya berlaku untuk target dan sesi yang diuji; jangan asumsikan SSH ke host lain,
  daftar host yang diizinkan, atau izin GitHub sama di setiap sesi.

### Konsekuensi operasional

- Repo mendokumentasikan `./tools/vps.sh` lewat GitHub Actions sebagai jalur alternatif yang
  memerlukan izin. Workflow `.github/workflows/egress-test.yml` membatasi actor ke
  `justFishLab`. Alur ini tidak diuji ulang dalam sesi ini.
- Jangan menaruh private key di workspace, repo, atau chat.

## 4. Gaya output yang disukai pengguna

- Bahasa Indonesia, langsung ke inti, tanpa basa-basi pembuka.
- Deskripsi gambar: campuran **teknis + naratif** (komposisi, cahaya, palet, sekaligus cerita adegan).
- Sertakan angka nyata (resolusi, ukuran file, exit code) — bukan klaim kabur.
- Akui batas di depan, jangan di akhir setelah berputar-putar.

## 5. Alat yang tidak boleh dipanggil

Jangan memanggil tool yang tidak ada di daftar tool sesi. Kalau ragu, cek daftar dulu.
