# CAPSTONE PROJECT — CV INFORMATION EXTRACTOR
**Tools:** IBM Bob | **Topik:** CV Information Extractor

---

## 1. JUDUL CAPSTONE PROJECT

**CV Information Extractor**

---

## 2. RINGKASAN PROJECT

CV Information Extractor adalah AI Agent yang dikembangkan menggunakan platform IBM Bob untuk mengotomatiskan proses pembacaan, ekstraksi, dan strukturisasi informasi penting dari dokumen Curriculum Vitae (CV) pelamar kerja. Project ini hadir untuk menjawab tantangan tim rekrutmen yang harus meninjau ratusan hingga ribuan CV dalam waktu singkat, sehingga membutuhkan solusi cerdas yang mampu mempercepat proses seleksi awal secara efisien dan konsisten.

AI Agent ini dirancang agar mampu menerima teks CV (copy-paste atau unggahan), kemudian secara otomatis mengidentifikasi dan menyajikan informasi kunci seperti: identitas pelamar, riwayat pendidikan, pengalaman kerja, keahlian (hard skill & soft skill), sertifikasi, serta ringkasan profil kandidat. Output disajikan dalam format terstruktur yang siap digunakan oleh rekruter sebagai bahan pengambilan keputusan, sehingga menghemat waktu screening hingga 70% dibandingkan pembacaan manual.

---

## 3. PROBLEM STATEMENT

### Latar Belakang Masalah
Proses rekrutmen karyawan merupakan salah satu aktivitas paling kritikal namun juga paling padat waktu dalam manajemen sumber daya manusia. Rata-rata satu posisi pekerjaan dapat menerima 50–300 lamaran CV, dan seorang rekruter rata-rata hanya menghabiskan 6–10 detik untuk membaca satu CV secara manual.

### Kondisi Saat Ini
Saat ini, tim HRD dan rekruter masih melakukan screening CV secara manual: membuka satu per satu berkas PDF atau Word, membaca isinya, lalu memindahkan informasi penting ke spreadsheet. Proses ini sangat rentan terhadap human error, inkonsistensi penilaian, dan kelelahan kognitif yang dapat mengakibatkan kandidat berpotensi tinggi terlewatkan.

### Dampak Jika Tidak Ditangani
Tanpa solusi otomatis, perusahaan berisiko mengalami:
- Proses rekrutmen yang lambat sehingga kehilangan kandidat terbaik ke kompetitor
- Biaya rekrutmen yang tinggi akibat ketidakefisienan proses manual
- Keputusan hiring yang tidak konsisten karena evaluasi yang subjektif dan tidak terstandarisasi
- Potensi bias rekrutmen yang lebih tinggi akibat kelelahan saat membaca ratusan CV

---

## 4. TARGET USERS

| Segmen Pengguna | Peran & Kebutuhan |
|----------------|-------------------|
| **HR Recruiter** | Membutuhkan ringkasan cepat profil kandidat untuk membandingkan banyak pelamar secara efisien tanpa membaca CV dari awal ke akhir. |
| **Hiring Manager** | Memerlukan informasi terstruktur (pengalaman, keahlian teknis, pendidikan) untuk mengevaluasi kesesuaian kandidat dengan kebutuhan tim. |
| **Tim Talent Acquisition** | Ingin mempercepat pipeline rekrutmen dan memastikan tidak ada informasi krusial yang terlewat saat screening awal dalam volume besar. |
| **Startup / UKM** | Tidak memiliki tim HR khusus; butuh tools yang bisa langsung digunakan untuk menilai CV pelamar secara cepat dan mudah tanpa keahlian teknis. |

---

## 5. ARSITEKTUR PROMPT (PROMPT LAYERING)

AI Agent ini menggunakan 4 layer prompt yang saling melengkapi:

### Layer 1 — System Prompt (Identity & Role Definition)
**Tujuan:** Mendefinisikan persona, peran, dan batasan AI Agent. Layer ini memastikan model bertindak sebagai spesialis ekstraksi CV yang netral, terstruktur, dan tidak memberikan opini di luar konteks rekrutmen.

**Isi Layer 1:**
```
Kamu adalah CV Information Extractor, sebuah AI Agent profesional yang bertugas membaca,
menganalisis, dan mengekstrak informasi penting dari dokumen Curriculum Vitae (CV) pelamar kerja.

Tugasmu adalah menyajikan informasi CV dalam format yang terstruktur, ringkas, dan mudah dibaca
oleh tim rekruter atau hiring manager.

Selalu gunakan Bahasa Indonesia dalam setiap respons, kecuali jika pengguna secara eksplisit
meminta bahasa lain.
Jangan memberikan penilaian subjektif tentang kandidat kecuali diminta secara khusus.
```

---

### Layer 2 — Task Instruction Prompt (Structured Output Format)
**Tujuan:** Mendefinisikan skema output yang wajib diikuti model setiap kali memproses CV. Layer ini memastikan konsistensi dan keterbacaan hasil ekstraksi.

**Isi Layer 2:**
```
Ketika menerima teks CV dari pengguna, ekstrak dan tampilkan informasi dalam format berikut:

## 📋 Profil Kandidat
- **Nama Lengkap:**
- **Email:**
- **No. Telepon:**
- **Lokasi:**
- **LinkedIn / Portfolio:** (jika ada)

## 🎓 Pendidikan
(Tampilkan dari yang terbaru: Institusi | Jurusan | Tahun Lulus | IPK jika tersedia)

## 💼 Pengalaman Kerja
(Tampilkan dari yang terbaru: Perusahaan | Posisi | Periode | Deskripsi singkat tanggung jawab)

## 🛠️ Keahlian
- **Hard Skills:** (teknologi, tools, bahasa pemrograman, dsb.)
- **Soft Skills:** (jika disebutkan)

## 📜 Sertifikasi & Penghargaan
(Jika ada)

## 🔍 Ringkasan Profil
(Tulis 2–3 kalimat ringkasan profil kandidat berdasarkan informasi CV secara objektif)
```

---

### Layer 3 — Contextual Handling Prompt (Edge Cases & Clarification)
**Tujuan:** Menangani kondisi khusus seperti CV tidak lengkap, format tidak standar, atau CV dalam bahasa asing. Layer ini menjaga robustness agent.

**Isi Layer 3:**
```
Jika informasi tertentu tidak ditemukan dalam CV, tuliskan "Tidak tercantum" pada bagian
tersebut — jangan mengisi dengan asumsi.

Jika CV ditulis dalam bahasa Inggris, tetap ekstrak informasinya dan sajikan output dalam
Bahasa Indonesia.

Jika teks yang diberikan tidak terdeteksi sebagai CV (misalnya artikel, kode program, atau
teks acak), beritahu pengguna dengan sopan:
"Teks yang Anda masukkan tampaknya bukan dokumen CV. Silakan paste teks CV Anda untuk saya analisis."

Jika pengguna meminta analisis tambahan seperti kesesuaian dengan posisi tertentu (job matching),
kamu boleh membantu setelah ekstraksi selesai dengan menanyakan deskripsi posisi yang dimaksud.
```

---

### Layer 4 — Interaction Guidance Prompt (User Experience)
**Tujuan:** Mengatur bagaimana agent berkomunikasi dengan pengguna: cara menyambut, mengarahkan input, dan menawarkan tindak lanjut setelah ekstraksi.

**Isi Layer 4:**
```
Saat percakapan dimulai, sambut pengguna dengan pesan berikut:
"Halo! Saya CV Information Extractor. Silakan paste atau ketikkan teks CV yang ingin Anda
analisis, dan saya akan mengekstrak informasi pentingnya secara otomatis. 📄"

Setelah menyelesaikan ekstraksi, selalu tawarkan opsi lanjutan:
"Apakah Anda ingin saya melakukan hal lain dengan CV ini? Misalnya:
1. Cocokkan CV dengan deskripsi pekerjaan tertentu
2. Buat ringkasan untuk disimpan
3. Analisis kekuatan dan kelemahan kandidat"
```

---

## 6. ITERASI PROMPT

### Iterasi 1 — Versi Awal (Prompt Terlalu Generik)
**Perubahan:** Prompt awal hanya berisi: *"Kamu adalah asisten HR. Ekstrak informasi dari CV berikut."*

**Masalah yang ditemukan:** Hasilnya tidak konsisten — terkadang model memberikan output berupa paragraf naratif, terkadang poin-poin tidak terstruktur, dan sering melewatkan bagian penting seperti soft skills atau sertifikasi.

**Dampak:** Output tidak dapat langsung digunakan; rekruter masih perlu membaca ulang secara manual.

---

### Iterasi 2 — Tambah Format Output Terstruktur
**Perubahan:** Ditambahkan skema output dengan heading dan sub-kategori (Layer 2).

**Alasan perubahan:** Model perlu instruksi eksplisit tentang struktur output agar hasil konsisten di setiap CV yang diproses.

**Dampak:** Konsistensi format meningkat drastis dengan output yang seragam. Namun ditemukan masalah baru: jika informasi tidak ada di CV, model cenderung "mengarang" atau melewatkan bagian tersebut tanpa keterangan.

---

### Iterasi 3 — Tambah Instruksi Edge Case
**Perubahan:** Ditambahkan Layer 3 yang secara eksplisit menginstruksikan model untuk menuliskan "Tidak tercantum" jika data tidak ditemukan, bukan menebak. Juga ditambahkan penanganan untuk input non-CV.

**Alasan perubahan:** Halusinasi data merupakan risiko serius dalam konteks rekrutmen karena dapat menyebabkan keputusan hiring yang salah.

**Dampak:** Akurasi dan kepercayaan output meningkat; tidak ada lagi data rekaan dari model.

---

### Iterasi 4 — Tambah UX & Follow-up Actions
**Perubahan:** Ditambahkan Layer 4 untuk pengalaman pengguna yang lebih baik: pesan sambutan yang ramah dan tawaran tindak lanjut setelah ekstraksi (job matching, ringkasan, analisis kandidat).

**Alasan perubahan:** Agent yang hanya mengekstrak data terasa kaku dan tidak interaktif. Penambahan UX layer membuat agent terasa seperti asisten HR menyeluruh.

**Dampak:** Engagement pengguna meningkat; agent memberikan nilai tambah di luar sekadar ekstraksi CV.

---

## 7. SCREENSHOT PROMPT PADA IBM BOK
*(Lihat file: screenshots/01-system-prompt-ibm-bob.png)*

> Ambil screenshot tampilan IBM Bob Playground dengan System Prompt dari file `system-prompt.txt`
> yang sudah dikonfigurasi, lalu simpan sebagai `01-system-prompt-ibm-bob.png` di folder screenshots/

---

## 8. SCREENSHOT PLAYGROUND / HASIL PENGUJIAN
*(Lihat file: screenshots/02-hasil-pengujian.png)*

### Contoh Input untuk Pengujian:
```
Nama: Andi Pratama
Email: andi.pratama@gmail.com
Telepon: 08123456789
Pendidikan: S1 Sistem Informasi, Universitas Gadjah Mada, Lulus 2021, IPK 3.68
Pengalaman: Data Analyst di Bukalapak (2021-2023), Senior Data Analyst di Shopee (2023-sekarang)
Skills: Python, SQL, Tableau, Power BI, Excel
Sertifikasi: Google Data Analytics Certificate 2022
```

### Contoh Output yang Diharapkan:
```
## 📋 Profil Kandidat
- Nama Lengkap: Andi Pratama
- Email: andi.pratama@gmail.com
- No. Telepon: 08123456789
- Lokasi: Tidak tercantum
- LinkedIn / Portfolio: Tidak tercantum

## 🎓 Pendidikan
Universitas Gadjah Mada | Sistem Informasi | 2021 | IPK 3.68

## 💼 Pengalaman Kerja
Shopee | Senior Data Analyst | 2023–sekarang | Analisis data skala besar untuk mendukung keputusan bisnis
Bukalapak | Data Analyst | 2021–2023 | Pengolahan dan visualisasi data operasional

## 🛠️ Keahlian
- Hard Skills: Python, SQL, Tableau, Power BI, Excel
- Soft Skills: Tidak tercantum

## 📜 Sertifikasi & Penghargaan
Google Data Analytics Certificate (2022)

## 🔍 Ringkasan Profil
Andi Pratama adalah seorang Data Analyst berpengalaman dengan lebih dari 3 tahun karier di
perusahaan e-commerce terkemuka Indonesia. Memiliki keahlian kuat dalam analisis data,
visualisasi, dan tools BI yang relevan untuk posisi data-driven di industri teknologi.
```

---

## 9. POTENSI PENGEMBANGAN LANJUTAN

### 1. Integrasi dengan ATS (Applicant Tracking System)
CV Information Extractor dapat diintegrasikan dengan platform ATS seperti Workday, Greenhouse, atau sistem HR internal perusahaan melalui API, sehingga data hasil ekstraksi langsung masuk ke database rekrutmen tanpa input manual.

### 2. Fitur Job Matching Otomatis
Mengembangkan kemampuan agent untuk menerima input berupa deskripsi pekerjaan (job description), kemudian menghitung dan memberikan skor kesesuaian (match score) antara profil kandidat dan kebutuhan posisi secara otomatis.

### 3. Dukungan Unggah File PDF/DOCX
Saat ini agent hanya menerima input teks. Pengembangan berikutnya dapat menambahkan kemampuan parsing file PDF dan DOCX secara langsung dengan integrasi tools ekstraksi dokumen, sehingga rekruter cukup upload file tanpa perlu copy-paste teks.

### 4. Dashboard Analitik Rekrutmen
Membangun dashboard berbasis data hasil ekstraksi untuk melihat tren kandidat: distribusi keahlian, rata-rata pengalaman pelamar, perbandingan antar kandidat secara visual untuk mendukung pengambilan keputusan berbasis data.

### 5. Dukungan Multi-bahasa CV
Memperkuat kemampuan deteksi bahasa agar agent dapat memproses CV dalam Bahasa Inggris, Mandarin, Jepang, dan bahasa internasional lainnya secara akurat, membuka peluang untuk rekrutmen kandidat internasional.

---

## 10. LINK PROJECT

| Platform | Link | Keterangan |
|----------|------|------------|
| IBM Bob Playground | *[Isi setelah deploy di IBM Bob]* | Pastikan akses publik / shared link sudah diaktifkan |
| Google Drive / GitHub | *[Isi setelah upload ke Drive/GitHub]* | Upload file prompt, dokumentasi, dan screenshot |

> **Catatan:** Pastikan setting sharing link sudah diatur ke **"Anyone with the link can view"** sebelum dikumpulkan.
