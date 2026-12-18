# Chatbot Asisten & Pencatat Perawatan Motor (n8n + DeepSeek + Supabase)

## Penjelasan Singkat

Proyek ini adalah **backend chatbot perawatan sepeda motor** yang dibuat menggunakan **n8n** (platform otomasi *low-code*), **DeepSeek** (model AI), dan **Supabase** (database).

Bayangkan aplikasi ini seperti **admin bengkel pribadi**. Lewat obrolan santai berbahasa Indonesia, pengguna bisa bertanya soal perawatan motor, mencatat riwayat servis otomatis ke database, hingga menghitung total pengeluaran biaya bulanan. Karena menggunakan **Webhook**, backend ini bisa dihubungkan ke website, WhatsApp, atau Telegram.

### Komponen Utama (Node n8n)

| Komponen | Analogi Sederhana | Tugas di Sistem |
| :--- | :--- | :--- |
| **Webhook (`POST /itbyadika`)** | Pintu masuk pesan | Menerima pesan (`text`) dan ID pengguna (`sessionId`) dari frontend. |
| **AI Agent** | Manajer / pengatur | Mengatur alur kerja AI, validasi data, aturan keselamatan, dan memilih tool. |
| **DeepSeek Chat Model** | Otak AI | Memahami maksud pesan pengguna dan menyusun jawaban. |
| **Simple Memory** | Ingatan obrolan | Menyimpan konteks chat per `sessionId` agar percakapan tetap nyambung. |
| **Create a row in Supabase** | Menulis catatan | Menyimpan data servis baru ke tabel `servis_motor`. |
| **Get many rows in Supabase** | Membaca catatan | Mengambil riwayat servis pengguna untuk cek histori dan hitung total biaya. |
| **Respond to Webhook** | Pintu keluar | Mengirimkan teks jawaban akhir dari AI kembali ke pengguna. |

---

## Fitur Utama

- **Tanya Jawab Perawatan Motor:** Menjawab pertanyaan seputar oli, rem, ban, aki, rantai, dan servis berkala dengan bahasa ramah pemula.
- **Catat Servis Otomatis ke Database:** Menyimpan data ke Supabase lengkap dengan tanggal (otomatis hari ini jika tidak disebut), jenis motor, kategori baku (`Ganti Oli`, `Kampas Rem`, `Minyak Rem`, `Pelumas Rantai`, `Lainnya`), kilometer, dan biaya.
- **Validasi & Pisah Multi-Servis:** Bot akan bertanya dulu jika jenis motor/servis belum jelas. Jika pengguna melapor dua servis sekaligus (misal ganti oli dan kampas rem), bot otomatis menyimpannya jadi dua baris terpisah.
- **Cek Riwayat & Rekap Biaya:** Menampilkan histori servis berdasarkan bulan (termasuk *"bulan ini"*) atau jenis motor, lalu menghitung totalnya dalam Rupiah.
- **Data Terpisah per Pengguna:** Setiap user dibedakan lewat `sessionId` agar ingatan chat dan data servis tidak tercampur.
- **Jujur & Aman:** Bot baru mengonfirmasi data tersimpan jika Supabase benar-benar sukses (menampilkan error jika gagal), memberi peringatan ke bengkel untuk kerusakan berbahaya, dan menolak topik di luar motor.

---

## Manfaat

- **Bagi Pengguna Motor:** Tidak perlu mengingat jadwal ganti oli secara manual, pengeluaran bulanan lebih terkontrol, dan mudah mendapatkan panduan awal perawatan.
- **Bagi Mahasiswa / Pemula:** Cocok sebagai proyek belajar untuk memahami konsep **Webhook API**, **AI Tool Calling** (AI yang bisa baca-tulis database), dan **integrasi backend *low-code*** tanpa harus membangun server dari nol.

---

## Alur Kerja (Workflow)

```mermaid
flowchart LR
    U[User / Frontend] -->|POST text & sessionId| W[Webhook /itbyadika]
    W --> A[AI Agent]
    M[DeepSeek AI] -.-> A
    MEM[Simple Memory] -.-> A
    A <-->|Simpan Data| C[(Supabase: Create Row)]
    A <-->|Ambil Riwayat| G[(Supabase: Get Rows)]
    A --> R[Respond to Webhook]
    R -->|Balasan Teks| U
```

### Cara Kerja dalam 4 Langkah
1. **Pesan Masuk:** Frontend mengirim data JSON (`text` dan `sessionId`) ke endpoint `POST /webhook/itbyadika`.
2. **Baca Konteks:** `AI Agent` mengecek tanggal hari ini dan membaca riwayat obrolan sebelumnya dari `Simple Memory`.
3. **Pilih Aksi:**
   - **Tanya umum** → Langsung dijawab DeepSeek.
   - **Catat servis** → Simpan data ke Supabase lewat `Create a row`.
   - **Cek riwayat/biaya** → Ambil data dari Supabase lewat `Get many rows`, lalu hitung totalnya.
   - **Di luar topik motor** → Tolak dengan pesan standar.
4. **Kirim Balasan:** Jawaban akhir dikirim ke layar user lewat `Respond to Webhook`.

### Contoh Request & Struktur Database

**Contoh Request (`POST /webhook/itbyadika`):**
```json
{
  "text": "Catat servis hari ini Honda Vario 160 ganti oli Rp65000 di KM 12500",
  "sessionId": "user-001"
}
```

**Tabel Supabase (`servis_motor`):**

| Kolom | Tipe | Contoh Isi |
| :--- | :--- | :--- |
| `bulan` | `text` | `2026-12` (`YYYY-MM`) |
| `tanggal_servis` | `text` / `date` | `2026-12-15` (`YYYY-MM-DD`) |
| `jenis_motor` | `text` | `Honda Vario 160` |
| `jenis_perawatan` | `text` | `Ganti Oli` / `Kampas Rem` / `Minyak Rem` / `Pelumas Rantai` / `Lainnya` |
| `detail_kerusakan` | `text` | `Ganti oli mesin rutin` |
| `kilometer` | `numeric` | `12500` (`0` jika tidak disebut) |
| `biaya` | `numeric` | `65000` (`0` jika tidak disebut) |
| `session_id` | `text` | `user-001` (default `'1'` jika kosong) |

---

## Foto & Video Demo

> Ganti path gambar dan link video di bawah ini dengan dokumentasi proyek Anda.

### Tangkapan Layar
| Tampilan | Preview |
| :--- | :--- |
| **Workflow n8n** | ![Workflow n8n](./assets/workflow-n8n.png) |
| **Demo Chat & Catat Servis** | ![Demo Chat](./assets/demo-chat.png) |
| **Data di Tabel Supabase** | ![Tabel Supabase](./assets/tabel-supabase.png) |

### Video Demo
- **Demo Lengkap Aplikasi:** [![Tonton Video Demo](./assets/thumbnail-demo.png)](https://link-video-demo-anda.com)  
  *(Tips GitHub: Anda juga bisa langsung seret file `.mp4` ke editor `README.md` agar video otomatis bisa diputar di halaman repo.)*
