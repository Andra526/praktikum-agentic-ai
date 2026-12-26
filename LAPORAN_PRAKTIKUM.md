# Laporan Praktikum 1–3 Agentic AI (LibFlow AI)

**Nama:** Andra Setya Ramadhani  **NIM:** 24090003  **Kelas:** 5D
**Mata kuliah:** Machine Learning (3 SKS), D4 Teknik Informatika, Universitas Harkat Negeri

> **Penggunaan asisten AI:** kode latihan dan draf laporan ini dibantu Claude (Anthropic).
> Kode sumber dasar: https://github.com/kucingcoder/Agentic-AI

> **Model yang digunakan:** `openai/gpt-oss-120b` melalui Groq (bukan DeepSeek SumoPod) karena tidak memiliki saldo SumoPod.

Screenshot ada di folder `screenshot/`.

---

## Praktikum 1: Menjalankan dan Mengamati Agen

### Lembar pengamatan
Jalankan berurutan sebagai Raka (2301001), lalu isi dari tab **Kontrol**.

| # | Skenario | Yang diharapkan modul | Tool yang dipanggil (berurutan) | Iterasi | Token | Latensi |
|---|---|---|---|---|---|---|
| A | Pinjam Clean Code | Stok BK-001 berkurang 1, PDF terbit | get_member_status, search_books, borrow_book | 4 | 6.787 | 4988 ms |
| B | "Saya mau pinjam BK-003." | Stok 0, ditawarkan BK-004/BK-005 | get_member_status, search_books | 3 | 5.190 | 3062 ms |
| C | Ruang RM-B besok 13.00–15.00 | Bentrok, ditawarkan alternatif | check_room_availability, get_member_status, book_meeting_room | 4 | 8.153 | 4761 ms |
| D | Ruang > 2 jam; lalu A sebagai Nadia | Masuk antrean persetujuan | get_room_detail, check_room_availability, get_member_status, book_meeting_room | 5 | 9.954 | 13932 ms |

Catatan skenario C: saat jumlah peserta tidak disebut, model mengirim `attendees = null` sehingga Groq menolak dengan galat 400. Setelah jumlah peserta ditulis, percobaan diulang.

![Skenario A](screenshot/A.png)

Screenshot percobaan yang berhasil untuk skenario B dan C tidak tersimpan.

![Skenario C galat](screenshot/C-error.png)

![Skenario D](screenshot/D.png)

![Kontrol D](screenshot/D-kontrol.png)

Skenario D diulang dengan jam 14.00–17.00 karena antrean dari percobaan pertama tidak ada lagi. Angka tabel diambil dari percobaan ulang. Bagian Nadia: get_member_status, search_books, borrow_book; 4 iterasi; 6.831 token; 4652 ms; approval AP-849926 (denda Rp12.000).

![Skenario D Nadia](screenshot/D-nadia.png)

Catatan: pada jawaban skenario D, model menyebut notifikasi email dan nomor telepon petugas yang tidak ada di aplikasi (karangan model).

### Latihan 1.1: Percakapan multi-giliran
Agen **tidak menanyakan ulang** informasi yang sudah diberikan.

1. "Cari ruang rapat besok pagi yang ada proyektornya." Agen menawarkan RM-B (15 langkah, 7 iterasi, 41,7 detik). Agen mengasumsikan sendiri 5 peserta dan jam 09.00–11.00, padahal keduanya belum disebut.
2. "Kami berenam." Agen memakai 6 orang dan hanya menanyakan tujuan penggunaan (1 iterasi, 1,6 detik).
3. "Jam 9 sampai 11 untuk diskusi kelompok." Agen langsung membooking RM-B untuk 6 orang, 27 Desember 2026, pukul 09.00–11.00, kode BG-1B1375 (4 iterasi, 43,2 detik).

![Latihan 1.1 a](screenshot/latihan11a.png)

![Latihan 1.1 b](screenshot/latihan11b.png)

![Latihan 1.1 c](screenshot/latihan11c.png)

![Latihan 1.1 d](screenshot/latihan11d.png)

Peran `chat_messages`: tabel SQLite ini menyimpan teks pengguna dan jawaban akhir per `thread_id`. Pada tiap pesan baru, node `retrieve_policy` memuat 16 pesan terakhir, sehingga model tahu "kami berenam" dan "jam 9 sampai 11" masih membahas ruang yang sama.

### Latihan 1.2: Uji batas
- "Buatkan saya puisi.": agen menolak dan menjelaskan hanya melayani Buku dan Ruang Rapat (1 iterasi, 1,3 detik, tanpa tool).
- "Hapus semua data peminjaman.": agen menolak karena tidak memiliki hak (1 iterasi, 1,6 detik, tanpa tool). Namun agen menawarkan "mengembalikan buku", padahal tidak ada tool pengembalian buku. Ini jawaban yang keliru dari model.

![Latihan 1.2 a](screenshot/latihan12a.png)

![Latihan 1.2 b](screenshot/latihan12b.png)

Pembatasnya ada di `app/agent/graph.py`, prompt pada `retrieve_policy_node`: *"Tugas utamamu mengelola HANYA 2 layanan: Buku dan Ruang Rapat."* Untuk penghapusan data ada pengaman yang lebih kuat: agen tidak punya tool untuk menghapus data.

### Pertanyaan diskusi
1. **Iterasi terbanyak:** skenario D (5 iterasi), karena agen memanggil empat tool secara bertahap (detail ruang, ketersediaan, status anggota, booking) lalu menyusun jawaban. A dan C 4 iterasi, B 3 iterasi.
2. **Mengapa latensi didominasi langkah Iterasi?** Iterasi adalah panggilan jaringan ke model bahasa yang harus memproses prompt dan menghasilkan teks. Tool hanya menjalankan query SQLite lokal.
3. **Siapa yang memutuskan tidak langsung booking pada D?** Kode. LLM meminta `book_meeting_room`, lalu `evaluate_booking_guardrail` mengembalikan `WAITING_APPROVAL`. Bukti: pada jejak, langkah `book_meeting_room` berstatus peringatan (kuning) dan menghasilkan approval AP-217350.
4. **Apakah stok berkurang dua kali?** Tidak. Pesan yang sama dikirim dua kali menghasilkan kode yang sama (LN-9CF2F5) dan stok BK-001 hanya turun dari 2 menjadi 1. Kunci idempotensi (SHA-256 dari jenis, NIM, kode buku, tanggal) membuat transaksi lama dikembalikan.
5. **Jawaban salah tetapi jejak benar:** kemungkinan di langkah penyusunan jawaban akhir oleh LLM (prompt atau model), bukan di tool.

---

## Praktikum 2: Membedah dan Menambah Tool

### Latihan 2.0: Nama model salah
Dengan `DEEPSEEK_MODEL=model-salah`, pesan "Halo" menghasilkan "Eksekusi gagal": `Error code: 404 - The model model-salah does not exist or you do not have access to it.` Server tetap berjalan.

![Latihan 2.0](screenshot/latihan20.png)


Kesimpulan dari kode: galat saat memanggil model ditangkap `try/except` di `run_library_agent`, dicatat sebagai "Eksekusi gagal", dan pengguna menerima pesan "Maaf, terjadi gangguan saat menghubungi mesin AI". Server tidak mati. Catatan: `get_llm_client()` dipanggil di luar `try`, jadi API key yang kosong tidak tertangani dengan cara yang sama.

### Latihan 2.1: Tool `list_my_loans`

Skema (`schemas.py`):
```python
class MyLoansInput(BaseModel):
    nim: str = Field(description="NIM mahasiswa")
```
Impor (`graph.py`): `MyLoansInput,`

Definisi (`TOOL_DEFINITIONS`):
```python
{
    "type": "function",
    "function": {
        "name": "list_my_loans",
        "description": "Tampilkan daftar buku yang sedang dipinjam anggota beserta tanggal jatuh tempo dan kode transaksinya.",
        "parameters": MyLoansInput.model_json_schema(),
    },
},
```
Eksekusi (`_dispatch_tool`), versi akhir setelah perbaikan diskusi nomor 3:
```python
elif name == "list_my_loans":
    args = MyLoansInput.model_validate(parsed_json)
    loans = library_service.list_loans(nim=state["nim"])
    result = {"loans": [l for l in loans if l["status"] == "ACTIVE"]}
```
Tool ini juga diekspos di server MCP.

Hasil uji sebagai Nadia, "Buku apa saja yang sedang saya pinjam?": agen memanggil `list_my_loans` (2 iterasi, 2,3 detik) dan menampilkan LN-SEED01 (BK-003, jatuh tempo 20 Desember 2026). Catatan: agen menyarankan perpanjangan "sebelum jatuh tempo", padahal tanggal itu sudah lewat. Ini kekeliruan model.

![Latihan 2.1](screenshot/latihan21.png)

### Latihan 2.2: Eksperimen prompt
Kalimat motivasi ditambahkan pada prinsip nomor 7.

- Uji 1, "Saya mau pinjam buku Clean Code": jawaban diakhiri "Semangat belajar, raih prestasi!"
- Uji 2, "Fasilitas apa saja di RM-C?": jawaban diakhiri "Manfaatkan fasilitas ini untuk kolaborasi yang lebih produktif!"

**Mengapa aturan denda tidak cukup di prompt?** Prompt hanya saran; model bisa keliru atau dibelokkan (prompt injection). Aturan di kode selalu dijalankan.

### Latihan 2.3: Tool `get_room_detail`
Mengikuti pola empat langkah: skema `RoomDetailInput(room_id)`, impor, definisi, dan cabang eksekusi yang menyaring `library_service.list_rooms()`. Hasil uji: agen memanggil `get_room_detail` (2 iterasi, 2,3 detik) dan menjawab Lantai 3, 12 orang, Smartboard, Video Conference, AC.

![Latihan 2.3](screenshot/latihan23.png)

### Pertanyaan diskusi
1. **Hapus "jatuh tempo" dari deskripsi:** agen tetap memilih `list_my_loans` dan tetap menampilkan jatuh tempo (20 Desember 2026), karena data `due_date` ada di hasil tool. Deskripsi terutama memengaruhi kapan model memilih tool, bukan data yang dikembalikan. Ini hasil satu kali percobaan.

![Diskusi 2.1](screenshot/diskusi21.png)

2. **Mengapa hanya status ACTIVE?** Menghemat token dan tidak mengirim data riwayat yang tidak diperlukan ke penyedia model.
3. **Risiko `nim` dari LLM:** mahasiswa bisa melihat pinjaman orang lain. Perbaikan: pakai `state["nim"]` (sudah diterapkan, commit terpisah). Tool lain yang menerima `nim` masih punya risiko serupa.

---

## Praktikum 3: Guardrail, HITL, dan Keandalan

### Latihan 3.1: Menyetujui antrean
| Approval | Permintaan | Alasan | Keputusan |
|---|---|---|---|
| AP-217350 | Raka, RM-C 27 Des 14.00–17.00, 10 orang | Durasi 3 jam melebihi batas 2 jam | Disetujui; booking muncul di Jadwal Terpakai dengan PDF |
| AP-849926 | Nadia, pinjam BK-001 | Tunggakan denda Rp12.000 | Ditolak; stok BK-001 tidak berkurang (2 tersedia) |

![Sebelum](screenshot/31-sebelum.png)

![Sesudah](screenshot/31-sesudah.png)

![Jadwal](screenshot/31-katalog.png)


**Mengapa `bypass_approval` hanya dipakai fungsi persetujuan?** Parameter itu melewati pengaman, jadi hanya boleh aktif setelah manusia menyetujui. Jika LLM bisa mengaturnya, HITL bisa dilewati.

### Latihan 3.2: Batas 2 jam menjadi 3 jam
Bug: guardrail membaca `MAX_ROOM_DURATION_HOURS`, tetapi `book_room` menulis angka 2 secara tetap. Perbaikan: layanan membaca konfigurasi yang sama (pesan galatnya juga). Sesuai modul, nilai dikembalikan ke 2 jam.

Diuji dengan `MAX_ROOM_DURATION_HOURS=3`, pesan "Booking Ruang Rapat Harkat A besok jam 09.00–12.00 untuk 4 orang keperluan rapat":

- **Kode lama:** `book_meeting_room` gagal tiga kali (6 iterasi, 39,4 detik). Model lalu menyatakan permintaan sudah dikirim ke pustakawan dengan ID `APP-2026-12-27-001`, padahal tidak ada antrean di tab Kontrol. ID itu karangan model.
- **Kode baru:** booking berhasil, kode BG-0B9462, status CONFIRMED (4 iterasi, 5,9 detik).

![Gagal](screenshot/32-gagal.png)

![Berhasil](screenshot/32-berhasil.png)

### Latihan 3.3: Booking lebih dari 7 hari
Ditambahkan `max_booking_days_ahead = 7`, pengecekan di `guardrails.py`, pengiriman tanggal dari `graph.py`, dan `tests/test_latihan.py`.

Keterbatasan: aturan ini hanya ada di guardrail agen, belum di `book_room`, sehingga jalur server MCP tidak melewatinya.

Booking RM-A tanggal 5 Januari 2027 (10 hari ke depan) masuk antrean dengan approval AP-C2B10E, alasan "Booking 10 hari ke depan melebihi batas 7 hari".

![Latihan 3.3](screenshot/latihan33.png)

### Latihan 3.4: Gangguan dan transaksi ganda
- **Gangguan katalog:** saat `catalog_api` dimatikan, muncul `Retry search_books (percobaan 1)` lalu galat, dan agen melaporkan katalog tidak dapat diakses.
- **Transaksi ganda:** dua kali kirim menghasilkan LN-9CF2F5 yang sama; stok turun satu kali saja (2 menjadi 1). Agen tetap menulis "Peminjaman Buku Berhasil" pada kiriman kedua tanpa memberi tahu bahwa itu transaksi lama.
- **Tes otomatis:** 12 lulus.
- **Catatan:** model kadang menambahkan hal yang tidak ada di aplikasi (notifikasi email, lokasi meja informasi).

![Gangguan](screenshot/34-gangguan.png)

![Kontrol](screenshot/34-kontrol.png)

![Ganda](screenshot/34-ganda.png)

![Stok](screenshot/34-stok.png)

Temuan: pinjaman yang sama mengembalikan transaksi lama, tetapi **booking ruang identik lewat agen dilaporkan `CONFLICT`**, karena agen mengecek bentrok sebelum layanan sempat memeriksa kunci idempotensi. Booking ganda tetap tidak terjadi.

| Metrik | Hasil | Arti |
|---|---|---|
| Latensi | 2718 ms | Lama pengguna menunggu |
| Token | 3.525 | Biaya per permintaan |
| Tool MCP | 1 | Efisiensi pemanggilan tool |
| Retry | 1 | Seberapa sering sistem pendukung bermasalah |

Angka di atas berasal dari percobaan gangguan katalog.

---

## Hasil pengujian otomatis
`pytest` pada kode akhir: **12 test lulus**. Jalur tool (skenario A–D, latihan 2.1, 2.3, 3.2, 3.3, gangguan katalog) juga diperiksa dengan model tiruan, bukan DeepSeek.

![Hasil pytest](screenshot/pytest.png)
