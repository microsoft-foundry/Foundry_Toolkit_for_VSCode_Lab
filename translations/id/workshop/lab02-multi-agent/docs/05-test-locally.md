# Modul 5 - Uji Secara Lokal

⏱️ ~15 menit

Dalam modul ini, Anda menjalankan alur kerja multiagen secara lokal, mengujinya dengan Agent Inspector, dan memverifikasi bahwa keempat agen serta alat MCP berfungsi dengan benar sebelum menerapkannya.

---

## Langkah 1: Mulai server agen

### Opsi A: Menggunakan tugas VS Code (disarankan)

1. Buka `workshop/lab02-multi-agent/PersonalCareerCopilot/` sebagai folder VS Code Anda.
2. Tekan `Ctrl+Shift+P` → ketik **Tasks: Run Task** → pilih **Run Agent HTTP Server**.
3. Tugas ini memulai server dengan debugpy terpasang pada port `5679` dan agen pada port `8088`.
4. Tunggu hingga keluaran menampilkan pesan startup, diikuti pesan siap dari server (baris log lain mungkin muncul di antaranya):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### Opsi B: Menggunakan F5 (mode debug)

1. Tekan `F5` → pilih **Debug Local Agent HTTP Server**.
2. Server dimulai dengan dukungan breakpoint penuh - berguna untuk memeriksa respons MCP atau keluaran agen.

---

## Langkah 2: Buka Agent Inspector

1. Tekan `Ctrl+Shift+P` → ketik **Foundry Toolkit: Open Agent Inspector**.
2. Agent Inspector terbuka sebagai panel VS Code yang terhubung ke `http://localhost:8088`.
3. Anda akan melihat antarmuka agen yang siap menerima pesan.

![Agent Inspector terbuka dan siap - Playground menampilkan prompt sambutan](../../../../../translated_images/id/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **Jika Agent Inspector tidak terbuka:** Pastikan server sudah sepenuhnya dimulai (Anda melihat `Running on http://0.0.0.0:8088` log). Jika port 5679 sedang digunakan, lihat [Modul 8 - Pemecahan Masalah](08-troubleshooting.md).

---

## Langkah 2b: (Opsional) Buka Workflow Visualizer

Foundry Toolkit menyertakan **Workflow Visualizer** real-time yang menampilkan interaksi antaragen saat grafik dijalankan. Fitur ini sangat berguna untuk men-debug alur kerja multiagen.

1. Tekan `Ctrl+Shift+P` → ketik **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. Tab VS Code baru akan terbuka dan menampilkan grafik eksekusi langsung.
3. Saat Anda mengirim pesan di Agent Inspector, visualizer diperbarui secara otomatis - simpul hijau menandakan agen yang telah selesai, sedangkan sisi yang dianimasikan menunjukkan aliran data di antaranya.

> **Konflik port:** Jika port visualizer sedang digunakan, ubah di Pengaturan VS Code → **Ekstensi** → **Konfigurasi Microsoft Foundry** → **Hosted Agents: Visualizer Port**.

---

## Langkah 3: Jalankan uji asap

Jalankan dua pengujian ini secara berurutan. Masing-masing menguji bagian alur kerja yang semakin banyak.

### Pengujian 1: Resume dasar + deskripsi pekerjaan

Tempelkan teks berikut ke Agent Inspector:

```
Resume:
Jane Doe
Senior Software Engineer with 5 years of experience in Python, Django, and AWS.
Built microservices handling 10K+ requests/second. Led a team of 4 developers.
Certifications: AWS Solutions Architect Associate.
Education: B.S. Computer Science, State University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**Struktur keluaran yang diharapkan:**

Respons harus berisi keluaran dari keempat agen secara berurutan:

1. **Keluaran Resume Parser** - Dua bagian berlabel: `[PARSED RESUME]` (profil kandidat dengan keahlian yang dikelompokkan) dan `[JOB DESCRIPTION PASS-THROUGH]` (teks JD verbatim yang diteruskan ke JD Agent)
2. **Keluaran JD Agent** - Persyaratan terstruktur dengan keahlian wajib dan yang diutamakan dipisahkan
3. **Keluaran Matching Agent** - Skor kecocokan (0-100) beserta perinciannya, keahlian yang cocok, keahlian yang kurang, dan kesenjangan
4. **Keluaran Gap Analyzer** - Kartu kesenjangan tersendiri untuk setiap keahlian yang kurang, masing-masing dengan URL Microsoft Learn

![Agent Inspector menampilkan respons lengkap dengan skor kecocokan, kartu kesenjangan, dan URL Microsoft Learn](../../../../../translated_images/id/05-inspector-test1-complete-response.8c63a52995899333.webp)

![Panel respons Agent Inspector menampilkan sumber belajar dengan tautan Microsoft Learn](../../../../../translated_images/id/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### Hal yang perlu diverifikasi dalam Pengujian 1

| Periksa | Hasil yang diharapkan | Lulus? |
|-------|----------|-------|
| Respons berisi skor kecocokan | Angka antara 0-100 beserta perinciannya | |
| Keahlian yang cocok tercantum | Python, CI/CD (sebagian), dan sebagainya. | |
| Keahlian yang kurang tercantum | Azure, Kubernetes, Terraform, dan sebagainya. | |
| Terdapat kartu kesenjangan untuk setiap keahlian yang kurang | Satu kartu untuk setiap keahlian | |
| URL Microsoft Learn tersedia | Tautan `learn.microsoft.com` asli | |
| Tidak ada pesan kesalahan dalam respons | Keluaran terstruktur yang bersih | |

### Pengujian 2: Kasus tepi - kandidat dengan kecocokan tinggi

Tempelkan resume yang sangat sesuai dengan JD untuk memverifikasi bahwa GapAnalyzer menangani skenario dengan kecocokan tinggi:

```
Resume:
Alex Chen
Senior Cloud Engineer with 7 years of experience.
Skills: Python, Azure (AKS, Functions, DevOps), Kubernetes, Terraform, CI/CD (GitHub Actions, Azure Pipelines), Go, Prometheus, Grafana, cost optimization.
Certifications: Azure Solutions Architect Expert, Azure DevOps Engineer Expert.
Led infrastructure migration to Azure for 3 enterprise clients.
Education: M.S. Computer Science, Tech University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**Perilaku yang diharapkan:**
- Skor kecocokan harus **80+** (sebagian besar keahlian cocok)
- Kartu kesenjangan sebaiknya berfokus pada penyempurnaan/kesiapan wawancara, bukan pembelajaran dasar
- Instruksi GapAnalyzer berbunyi: "Jika kecocokan >= 80, fokus pada penyempurnaan/kesiapan wawancara"

---

## Langkah 4: Uji dengan data Anda sendiri (opsional)

Coba tempelkan resume Anda sendiri dan deskripsi pekerjaan sungguhan. Ini membantu memverifikasi bahwa:

- Agen dapat menangani berbagai format resume (kronologis, fungsional, hibrida)
- JD Agent dapat menangani berbagai gaya JD (poin-poin, paragraf, terstruktur)
- Alat MCP memberikan sumber yang relevan untuk keahlian nyata
- Kartu kesenjangan dipersonalisasi sesuai latar belakang spesifik Anda

> **Privasi - Jalur A (Foundry cloud):** Teks resume dan JD dikirim ke deployment Azure OpenAI Anda untuk inferensi. Teks tersebut tidak dicatat atau disimpan oleh infrastruktur lokakarya. Gunakan nama samaran (misalnya, "Jane Doe") jika Anda menginginkannya.
>
> **Privasi - Jalur B (Foundry Local):** Semua inferensi keempat agen dijalankan sepenuhnya di perangkat Anda. Teks resume dan deskripsi pekerjaan Anda **tidak pernah meninggalkan perangkat Anda**. Satu-satunya panggilan keluar adalah alat MCP yang mengambil sumber daya dari `https://learn.microsoft.com/api/mcp`; kueri tersebut hanya memuat nama keahlian, bukan data pribadi Anda.

---

### Titik pemeriksaan

- [ ] Server berhasil dimulai pada port `8088` (log menampilkan `Running on http://0.0.0.0:8088`)
- [ ] Agent Inspector terbuka dan terhubung ke agen
- [ ] Pengujian 1: Respons lengkap dengan skor kecocokan, keahlian yang cocok/keahlian yang kurang, kartu kesenjangan, dan URL Microsoft Learn
- [ ] Pengujian 2: Kandidat dengan kecocokan tinggi mendapat skor 80+ dengan rekomendasi yang berfokus pada penyempurnaan
- [ ] Semua kartu kesenjangan tersedia (satu untuk setiap keahlian yang kurang, tidak ada pemotongan)
- [ ] Tidak ada kesalahan atau pelacakan tumpukan di terminal server

---

**Sebelumnya:** [04 - Pola Orkestrasi](04-orchestration-patterns.md) · **Berikutnya:** [06 - Terapkan ke Foundry →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Penafian**:
Dokumen ini telah diterjemahkan menggunakan layanan terjemahan AI [Co-op Translator](https://github.com/Azure/co-op-translator). Meskipun kami berupaya untuk mencapai akurasi, harap diketahui bahwa terjemahan otomatis mungkin mengandung kesalahan atau ketidakakuratan. Dokumen asli dalam bahasa aslinya harus dianggap sebagai sumber yang sah. Untuk informasi penting, disarankan menggunakan terjemahan profesional oleh manusia. Kami tidak bertanggung jawab atas kesalahpahaman atau penafsiran yang keliru yang timbul dari penggunaan terjemahan ini.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->