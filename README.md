# 🌍 Atmosphere Adventure: The Layer Master

**Become a Weather Detective!** Game edukasi interaktif berbasis web untuk pembelajaran **Geografi kelas X SMA (Fase E)**, materi **Atmosfer**.

Seluruh game ada dalam **satu file** (`index.html`): HTML, CSS, dan JavaScript murni. Tidak butuh server backend, internet, atau API eksternal.

## 🎯 Tujuan Pembelajaran

1. Mengidentifikasi lima lapisan atmosfer berdasarkan urutannya.
2. Menjelaskan karakteristik setiap lapisan atmosfer.
3. Menghubungkan fenomena alam dengan lapisan atmosfer yang tepat.
4. Menganalisis peran atmosfer bagi kehidupan.

## 🎮 Isi Game

| Level | Aktivitas | Poin |
|---|---|---|
| 1. Atmosphere Explorer | Menjelajahi lima lapisan secara interaktif | 100 |
| 2. Weather Detective | Seret kartu fenomena ke lapisan yang tepat | 200 |
| 3. Atmosphere Puzzle | Susun urutan lapisan (batas waktu 90 detik) | 200 |
| 4. The Mystery Mission | Simulasi balon cuaca, meteor, satelit & aurora | 200 |
| 5. The Layer Master | Lima tantangan final yang makin sulit | 300 |
| | **Total** | **1.000** |

Fitur lain: papan skor 6 tim, lencana, bonus kecepatan, pengurangan poin untuk petunjuk, efek suara (bisa di-mute), rapor akhir, sertifikat yang bisa dicetak, dan refleksi akhir.

### Fitur untuk kelas (36 siswa, 6 kelompok)

- Panel Guru: ganti tim aktif, ubah nama tim, kunci/buka level, reset skor, salin rekap skor.
- **Mode proyektor**: tampilan lebih besar.
- **Mode presentasi**: guru mengoperasikan, ada timer diskusi 30/60 detik.
- **Mode bergantian**: giliran tim berganti otomatis setiap tugas selesai.
- Cukup **satu komputer + proyektor**.

## ▶️ Cara Menjalankan

**Lokal:** buka `index.html` langsung di Chrome, Edge, atau Firefox.

**Online lewat GitHub Pages:**

1. Buat repositori baru di GitHub, lalu unggah `index.html` dan `README.md`.
2. Buka **Settings → Pages**.
3. Pada **Build and deployment**, pilih **Source: Deploy from a branch**.
4. Pilih branch `main` dan folder `/ (root)`, lalu **Save**.
5. Tunggu sekitar 1–2 menit. Game bisa dibuka di:
   `https://<username>.github.io/<nama-repositori>/`

## 🧑‍🏫 Panduan Singkat Guru

Saran alur 20–30 menit: pembukaan 3 menit, Level 1 (4), Level 2 (5), Level 3 (3), Level 4 (6), Level 5 (5), rapor dan refleksi (3).

1. Klik **MULAI PETUALANGAN**, beri nama enam tim, lalu aktifkan mode yang diperlukan.
2. Untuk kelas besar, gunakan mode presentasi dan mode bergantian: tiap tim berdiskusi, juru bicara menjawab.
3. Tanpa mode bergantian, satu tim memainkan satu level penuh, lalu guru mengganti tim lewat nama tim di header.
4. Di akhir, buka **Rapor & Sertifikat** untuk melihat hasil dan materi yang perlu diulang.

Panduan lengkap tersedia di dalam game (tombol **🎓 Guru**).

## 🧮 Sistem Skor

- Setiap tugas: 80% poin dasar + 20% bonus kecepatan (bonus bisa dimatikan di Panel Guru).
- Percobaan kedua dan ketiga bernilai lebih rendah; petunjuk tambahan mengurangi poin.
- Gelar **THE LAYER MASTER**: ketepatan ≥ 80% setelah kelima level selesai (konstanta `MASTER_PCT` di kode).

## 📚 Catatan Akurasi Materi

- Batas ketinggian antarlapisan hanya perkiraan dan bervariasi.
- Troposfer: sekitar 0–8 km di kutub hingga ±18 km di tropis. Stratosfer: ±12–50 km (lapisan ozon). Mesosfer: ±50–85 km (meteor terbakar). Termosfer: ±85–500/600 km atau lebih (ionosfer, aurora). Eksosfer: lapisan terluar.
- Balon cuaca umumnya hanya mencapai stratosfer; aurora terutama di termosfer/ionosfer; satelit mengorbit pada berbagai ketinggian (tidak semuanya di eksosfer).

## 💾 Penyimpanan Data

Progres dan skor disimpan di `localStorage` browser, sehingga hanya tersedia di komputer dan browser yang sama. Tombol **Reset skor** dan **Mulai ulang permainan** tersedia di peta misi dan Panel Guru.

## 🛠️ Teknologi

HTML5, CSS3, JavaScript murni. Drag-and-drop memakai Pointer Events (mouse dan layar sentuh), dengan alternatif ketuk-pilih. Efek suara memakai Web Audio API.
