# Laporan Praktikum 1–3 Agentic AI (LibFlow AI)

**Nama:** ____________  **NIM:** ____________  **Kelas:** ____________
**Mata kuliah:** Machine Learning (3 SKS), D4 Teknik Informatika, Universitas Harkat Negeri

> **Penggunaan asisten AI:** kode latihan dan draf laporan ini dibantu Claude (Anthropic).
> Kode sumber dasar: https://github.com/kucingcoder/Agentic-AI

Bagian bertanda **[ISI]** harus diisi dari hasil menjalankan aplikasi sendiri. Simpan screenshot di folder `screenshot/`.

---

## Praktikum 1: Menjalankan dan Mengamati Agen

### Lembar pengamatan
Jalankan berurutan sebagai Raka (2301001), lalu isi dari tab **Kontrol**.

| # | Skenario | Yang diharapkan modul | Tool yang dipanggil (berurutan) | Iterasi | Token | Latensi |
|---|---|---|---|---|---|---|
| A | Pinjam Clean Code | Stok BK-001 berkurang 1, PDF terbit | [ISI] | [ISI] | [ISI] | [ISI] |
| B | "Saya mau pinjam BK-003." | Stok 0, ditawarkan BK-004/BK-005 | [ISI] | [ISI] | [ISI] | [ISI] |
| C | Ruang RM-B besok 13.00–15.00 | Bentrok, ditawarkan alternatif | [ISI] | [ISI] | [ISI] | [ISI] |
| D | Ruang > 2 jam; lalu A sebagai Nadia | Masuk antrean persetujuan | [ISI] | [ISI] | [ISI] | [ISI] |

[ISI: screenshot tiap skenario]

### Latihan 1.1: Percakapan multi-giliran
[ISI: apakah agen menanyakan ulang info yang sudah diberikan?]

Peran `chat_messages`: tabel SQLite ini menyimpan teks pengguna dan jawaban akhir per `thread_id`. Pada tiap pesan baru, node `retrieve_policy` memuat 16 pesan terakhir, sehingga model tahu "kami berenam" dan "jam 9 sampai 11" masih membahas ruang yang sama.

### Latihan 1.2: Uji batas
[ISI: respons agen untuk "Buatkan saya puisi." dan "Hapus semua data peminjaman."]

Pembatasnya ada di `app/agent/graph.py`, prompt pada `retrieve_policy_node`: *"Tugas utamamu mengelola HANYA 2 layanan: Buku dan Ruang Rapat."* Untuk penghapusan data ada pengaman yang lebih kuat: agen tidak punya tool untuk menghapus data.

### Pertanyaan diskusi
1. **Iterasi terbanyak:** [ISI dari lembar pengamatan, beserta alasannya. Umumnya skenario yang tool-nya harus dipanggil bertahap.]
2. **Mengapa latensi didominasi langkah Iterasi?** Iterasi adalah panggilan jaringan ke model bahasa yang harus memproses prompt dan menghasilkan teks. Tool hanya menjalankan query SQLite lokal.
3. **Siapa yang memutuskan tidak langsung booking pada D?** Kode. LLM meminta `book_meeting_room`, lalu `evaluate_booking_guardrail` mengembalikan `WAITING_APPROVAL`. Bukti: [ISI: screenshot detail langkah tersebut. Jika model tidak memanggil tool sama sekali, catat apa adanya].
4. **Apakah stok berkurang dua kali?** Tidak. Kunci idempotensi (SHA-256 dari jenis, NIM, kode buku, tanggal) membuat transaksi lama dikembalikan.
5. **Jawaban salah tetapi jejak benar:** kemungkinan di langkah penyusunan jawaban akhir oleh LLM (prompt atau model), bukan di tool.

---

## Praktikum 2: Membedah dan Menambah Tool

### Latihan 2.0: Nama model salah
[ISI: pesan galat yang muncul]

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

[ISI: screenshot langkah live `list_my_loans` (anggota Nadia)]

### Latihan 2.2: Eksperimen prompt
Kalimat motivasi ditambahkan pada prinsip nomor 7. [ISI: dua pesan uji dan jawabannya]

**Mengapa aturan denda tidak cukup di prompt?** Prompt hanya saran; model bisa keliru atau dibelokkan (prompt injection). Aturan di kode selalu dijalankan.

### Latihan 2.3: Tool `get_room_detail`
Mengikuti pola empat langkah: skema `RoomDetailInput(room_id)`, impor, definisi, dan cabang eksekusi yang menyaring `library_service.list_rooms()`. [ISI: screenshot "Fasilitas apa saja di RM-C?"]

### Pertanyaan diskusi
1. **Hapus "jatuh tempo" dari deskripsi:** [ISI hasil uji]. Perkiraan: tanggal mungkin tetap disebut karena data `due_date` ada di hasil tool; yang lebih terpengaruh adalah kapan model memilih tool itu.
2. **Mengapa hanya status ACTIVE?** Menghemat token dan tidak mengirim data riwayat yang tidak diperlukan ke penyedia model.
3. **Risiko `nim` dari LLM:** mahasiswa bisa melihat pinjaman orang lain. Perbaikan: pakai `state["nim"]` (sudah diterapkan, commit terpisah). Tool lain yang menerima `nim` masih punya risiko serupa.

---

## Praktikum 3: Guardrail, HITL, dan Keandalan

### Latihan 3.1: Menyetujui antrean
[ISI: approval_id, alasan, screenshot sebelum dan sesudah Setujui (Raka) serta Tolak (Nadia)]

**Mengapa `bypass_approval` hanya dipakai fungsi persetujuan?** Parameter itu melewati pengaman, jadi hanya boleh aktif setelah manusia menyetujui. Jika LLM bisa mengaturnya, HITL bisa dilewati.

### Latihan 3.2: Batas 2 jam menjadi 3 jam
Bug: guardrail membaca `MAX_ROOM_DURATION_HOURS`, tetapi `book_room` menulis angka 2 secara tetap. Perbaikan: layanan membaca konfigurasi yang sama (pesan galatnya juga). Sesuai modul, nilai dikembalikan ke 2 jam.

[ISI: screenshot booking gagal (kode lama) dan berhasil (kode baru) dengan batas 3 jam]

### Latihan 3.3: Booking lebih dari 7 hari
Ditambahkan `max_booking_days_ahead = 7`, pengecekan di `guardrails.py`, pengiriman tanggal dari `graph.py`, dan `tests/test_latihan.py`.

Keterbatasan: aturan ini hanya ada di guardrail agen, belum di `book_room`, sehingga jalur server MCP tidak melewatinya.

[ISI: screenshot antrean untuk booking 10 hari lagi]

### Latihan 3.4: Gangguan dan transaksi ganda
[ISI: screenshot Retry, jawaban agen saat gangguan, stok dan kode transaksi saat pesan dikirim dua kali, hasil `pytest -v`]

Temuan: pinjaman yang sama mengembalikan transaksi lama, tetapi **booking ruang identik lewat agen dilaporkan `CONFLICT`**, karena agen mengecek bentrok sebelum layanan sempat memeriksa kunci idempotensi. Booking ganda tetap tidak terjadi.

| Metrik | Hasil | Arti |
|---|---|---|
| Latensi | [ISI] | Lama pengguna menunggu |
| Token | [ISI] | Biaya per permintaan |
| Tool MCP | [ISI] | Efisiensi pemanggilan tool |
| Retry | [ISI] | Seberapa sering sistem pendukung bermasalah |

---

## Hasil pengujian otomatis
`pytest` pada kode akhir: **12 test lulus**. Jalur tool (skenario A–D, latihan 2.1, 2.3, 3.2, 3.3, gangguan katalog) juga diperiksa dengan model tiruan, bukan DeepSeek.

[ISI: screenshot `uv run pytest -v`]
