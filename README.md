# CV Information Extractor — IBM Bob AI Agent

## Deskripsi
AI Agent berbasis **IBM Bob** untuk mengekstrak dan menganalisis informasi penting dari dokumen Curriculum Vitae (CV) secara otomatis dan terstruktur. Project ini dirancang untuk membantu tim rekrutmen mempercepat proses screening kandidat tanpa harus membaca CV secara manual satu per satu.

## Topik
CV Information Extractor

## Tools yang Digunakan
- IBM Bob (AI Agent Platform)

## Fungsi Utama
- Ekstraksi identitas, pendidikan, pengalaman kerja, keahlian, dan sertifikasi kandidat
- Ringkasan profil kandidat otomatis dalam format terstruktur
- Penanganan CV tidak lengkap atau format tidak standar
- Tawaran analisis lanjutan (job matching, analisis kekuatan kandidat)

## Struktur Prompt (Prompt Layering)
| Layer | Nama | Fungsi |
|-------|------|--------|
| Layer 1 | Identity & Role Definition | Mendefinisikan persona dan batasan AI Agent |
| Layer 2 | Structured Output Format | Menetapkan skema output yang konsisten |
| Layer 3 | Edge Case Handling | Menangani kondisi input tidak lengkap/tidak valid |
| Layer 4 | Interaction Guidance (UX) | Mengatur sambutan dan tawaran tindak lanjut |

## Target Pengguna
- HR Recruiter
- Hiring Manager
- Tim Talent Acquisition
- Startup / UKM tanpa tim HR khusus

## Struktur Folder
```
cv-information-extractor/
│
├── README.md                          ← Deskripsi project
├── system-prompt.txt                  ← System Prompt lengkap (Layer 1-4)
├── docs/
│   └── capstone-document.md           ← Dokumentasi capstone lengkap
└── screenshots/
    ├── 01-system-prompt-ibm-bob.png   ← Screenshot prompt di IBM Bob (manual)
    └── 02-hasil-pengujian.png         ← Screenshot percakapan pengujian (manual)
```

## Cara Menggunakan AI Agent
1. Buka IBM Bob dan load System Prompt dari file `system-prompt.txt`
2. Mulai percakapan baru
3. Paste teks CV ke dalam chat
4. AI Agent akan otomatis mengekstrak dan menyajikan informasi dalam format terstruktur
5. Ikuti opsi lanjutan yang ditawarkan agent sesuai kebutuhan

## Link IBM Bob Project
> 🔗 [Masukkan link IBM Bob project kamu di sini setelah deploy]

## Screenshot
### System Prompt di IBM Bob
> 📸 Upload file `screenshots/01-system-prompt-ibm-bob.png` setelah mengambil screenshot

### Hasil Pengujian
> 📸 Upload file `screenshots/02-hasil-pengujian.png` setelah melakukan pengujian

## Dibuat Oleh
Capstone Project — IBM Bob AI Agent Development
