# Modul 7 - Verifikasi di Playground

⏱️ ~10 menit

Dalam modul ini, Anda menguji alur kerja multi-agen yang telah diterapkan di VS Code dan Foundry Portal, serta memastikan agen berperilaku sama seperti saat diuji secara lokal.

---

## Mengapa menguji lagi setelah penerapan?

Lingkungan yang dihosting berbeda dari lingkungan lokal dalam beberapa hal penting:

| | Lokal | Dihosting |
|--|-------|--------|
| **Identitas** | Login pribadi Anda (`DefaultAzureCredential`) | Identitas Entra khusus untuk setiap agen (disediakan otomatis saat penerapan) |
| **Titik akhir** | `http://localhost:8088/responses` | URL terkelola Foundry Agent Service |
| **Jaringan** | Komputer Anda → Azure OpenAI + MCP | Jaringan inti Azure (latensi lebih rendah) |

Variabel env yang salah konfigurasi, masalah RBAC, atau panggilan keluar MCP yang diblokir akan terlihat pertama kali di sini.

---

## Opsi A: Uji di VS Code Playground (direkomendasikan untuk langkah pertama)

### Langkah 1: Buka agen yang dihosting

1. Klik ikon **Foundry Toolkit** di Bilah Aktivitas.
2. Di bagian **Sumber Daya Saya**, klik **Agen** di bawah proyek Anda, pilih tab **Agen yang Dihosting** lalu klik agen Anda.

![Playground agen yang dihosting terbuka pada tab Details, dengan Deployment Details menampilkan status agen sebagai Running](../../../../../translated_images/id/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### Langkah 2: Periksa status

1. Playground agen yang dihosting **akan terbuka** tab **Details** .
2. Pastikan **Deployment Details** → **Status** berstatus **aktif** (VS Code mungkin menampilkan "Running" atau "Started" - keduanya menunjukkan status siap yang sama).

### Langkah 3: Buka Playground

1. Klik tab **Playground** .
2. Jendela obrolan akan terbuka di tab VS Code.

### Langkah 4: Jalankan uji asap

Jalankan tiga uji asap di bawah ini - Tes 1 menggunakan kembali prompt dari [Modul 5](05-test-locally.md). Ketik setiap pesan di kotak input Playground, lalu tekan **Kirim** (atau **Enter**).

#### Tes 1 - Resume lengkap + JD (alur standar)

Tempel prompt resume lengkap + JD dari Modul 5, Tes 1 (Jane Doe + Senior Cloud Engineer di Contoso Ltd).

**Hasil yang diharapkan:**
- Skor kecocokan beserta perhitungan rinci (skala 100 poin)
- Bagian Keterampilan yang Cocok
- Bagian Keterampilan yang Belum Terpenuhi
- **Satu kartu kesenjangan untuk setiap keterampilan yang belum terpenuhi** dengan URL Microsoft Learn
- Peta jalan pembelajaran beserta linimasa

#### Tes 2 - Tes singkat cepat (input minimal)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Hasil yang diharapkan:**
- Skor kecocokan lebih rendah (< 40)
- Penilaian jujur dengan jalur pembelajaran bertahap
- Beberapa kartu kesenjangan (AWS, Kubernetes, Terraform, CI/CD, kesenjangan pengalaman)

#### Tes 3 - Kandidat dengan kecocokan tinggi

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Hasil yang diharapkan:**
- Skor kecocokan tinggi (≥ 80)
- Berfokus pada kesiapan wawancara dan penyempurnaan
- Sedikit atau tanpa kartu kesenjangan
- Linimasa singkat yang berfokus pada persiapan

### Langkah 5: Bandingkan dengan hasil lokal

Buka catatan atau tab browser dari Modul 5 tempat Anda menyimpan respons lokal. Untuk setiap tes:

- Apakah respons memiliki **struktur yang sama** (skor kecocokan, kartu kesenjangan, peta jalan)?
- Apakah respons mengikuti **rubrik penilaian yang sama** (perincian 100 poin)?
- Apakah **URL Microsoft Learn** masih ada di kartu kesenjangan?
- Apakah ada **satu kartu kesenjangan untuk setiap keterampilan yang belum terpenuhi** (tidak terpotong)?

> **Perbedaan kecil dalam pilihan kata adalah hal yang wajar** - model bersifat nondeterministik. Berfokuslah pada struktur, konsistensi penilaian, dan penggunaan alat MCP.

---

## Opsi B: Uji di Foundry Portal

menyediakan playground berbasis web yang berguna untuk berbagi dengan rekan tim atau pemangku kepentingan. [Foundry Portal](https://ai.azure.com) menyediakan playground berbasis web yang berguna untuk berbagi dengan rekan tim atau pemangku kepentingan.

### Langkah 1: Buka Foundry Portal

1. Buka browser Anda dan kunjungi [https://ai.azure.com](https://ai.azure.com).
2. Masuk dengan akun Azure yang sama dengan yang telah Anda gunakan selama lokakarya ini.

### Langkah 2: Buka proyek Anda

1. Di halaman beranda, cari **Proyek terbaru** di bilah sisi kiri.
2. Klik nama proyek Anda (misalnya, `workshop-agents`).
3. Jika tidak melihatnya, klik **Semua proyek** lalu cari proyek tersebut.

### Langkah 3: Temukan agen yang telah diterapkan

1. Di navigasi kiri proyek, klik **Build** → **Agents** (atau cari bagian **Agents** bagian).
2. Anda akan melihat daftar agen. Temukan agen yang telah diterapkan (misalnya, `PersonalCareerCopilot`).
3. Klik nama agen untuk membuka halaman detailnya.

### Langkah 4: Buka Playground

1. Halaman agen terbuka pada tab **Playground** . Jika tab lain yang dipilih, klik **Playground**.
2. Pastikan pemilih **Versi** di kanan atas menampilkan versi yang baru saja Anda terapkan.
3. Antarmuka obrolan akan terbuka.

### Langkah 5: Jalankan uji asap yang sama

Ulangi ketiga tes dari bagian VS Code Playground di atas. Bandingkan setiap respons dengan hasil lokal (Modul 5) dan hasil VS Code Playground (Opsi A di atas).

---

## Verifikasi khusus multi-agen

Selain kebenaran dasar, verifikasi perilaku khusus multi-agen berikut:

### Eksekusi alat MCP

| Pemeriksaan | Cara memverifikasi | Kondisi lulus |
|-------|---------------|----------------|
| Panggilan MCP berhasil | Kartu kesenjangan berisi `learn.microsoft.com` URL | URL sungguhan, bukan pesan cadangan |
| Beberapa panggilan MCP | Setiap kesenjangan berprioritas Tinggi/atau Sedang memiliki sumber daya | Bukan hanya kartu kesenjangan pertama |
| Fallback MCP berfungsi | Jika URL tidak ada, periksa teks fallback | Agen tetap menghasilkan kartu kesenjangan (dengan atau tanpa URL) |

### Koordinasi agen

| Pemeriksaan | Cara memverifikasi | Kondisi lulus |
|-------|---------------|----------------|
| Keempat agen berjalan | Output berisi skor kecocokan DAN kartu kesenjangan | Skor berasal dari MatchingAgent, kartu dari GapAnalyzer |
| Eksekusi berurutan | Waktu respons wajar (< 2 menit) | Jika > 3 menit, periksa kesalahan di log terminal |
| Integritas aliran data | Kartu kesenjangan merujuk pada keterampilan dari laporan pencocokan | Tidak ada keterampilan halusinasi yang tidak tercantum dalam JD |

---

## Rubrik validasi

Gunakan rubrik ini untuk mengevaluasi perilaku alur kerja multi-agen Anda di lingkungan hosting:

| # | Kriteria | Kondisi lulus | Lulus? |
|---|----------|---------------|-------|
| 1 | **Kebenaran fungsional** | Agen merespons resume + JD dengan skor kecocokan dan analisis kesenjangan | |
| 2 | **Konsistensi penilaian** | Skor kecocokan menggunakan skala 100 poin dengan perhitungan rinci | |
| 3 | **Kelengkapan kartu kesenjangan** | Satu kartu untuk setiap keterampilan yang belum terpenuhi (tidak terpotong atau digabungkan) | |
| 4 | **Integrasi alat MCP** | Kartu kesenjangan menyertakan URL Microsoft Learn yang valid | |
| 5 | **Konsistensi struktur** | Struktur output sama antara proses lokal dan yang dihosting | |
| 6 | **Waktu respons** | Agen yang dihosting merespons dalam 2 menit untuk penilaian lengkap | |
| 7 | **Tidak ada kesalahan** | Tidak ada kesalahan HTTP 500, waktu habis, atau respons kosong | |

> Status "lulus" berarti ketujuh kriteria terpenuhi untuk ketiga uji asap di setidaknya satu playground (VS Code atau Portal).

---

## Pemecahan masalah Playground

| Gejala | Kemungkinan penyebab | Solusi |
|---------|-------------|-----|
| Playground tidak dimuat | Kontainer tidak dalam status `active` state | Kembali ke [Modul 6](06-deploy-to-foundry.md), verifikasi status penerapan. Tunggu jika `creating` |
| Agen memberikan respons kosong | Nama penerapan model tidak cocok | Periksa `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` cocok dengan model yang telah Anda terapkan |
| Agen memberikan pesan kesalahan | [Izin](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) RBAC tidak ada | Tetapkan peran **[Foundry User](https://aka.ms/foundry-ext-project-role)** (sebelumnya Azure AI User) pada cakupan proyek |
| Tidak ada URL Microsoft Learn di kartu kesenjangan | Akses keluar MCP diblokir atau server MCP tidak tersedia | Periksa apakah kontainer dapat menjangkau `learn.microsoft.com`. Lihat [Modul 8](08-troubleshooting.md) |
| Hanya 1 kartu kesenjangan (terpotong) | Instruksi GapAnalyzer tidak memiliki blok "CRITICAL" | Tinjau [Modul 3, Langkah 2.4](03-configure-agents.md) |
| Skor kecocokan sangat berbeda dari hasil lokal | Model atau instruksi yang diterapkan berbeda | Bandingkan `agent.yaml` variabel env dengan yang lokal `.env`. Terapkan ulang jika perlu |
| "Agen tidak ditemukan" di Portal | Penerapan masih diproses atau gagal | Tunggu 2 menit, lalu segarkan. Jika masih tidak muncul, terapkan ulang dari [Modul 6](06-deploy-to-foundry.md) |

---

### Pemeriksaan

- [ ] Agen diuji di VS Code Playground - ketiga uji asap lulus
- [ ] Agen diuji di [Foundry Portal](https://ai.azure.com) Playground - ketiga uji asap lulus
- [ ] Struktur respons konsisten dengan pengujian lokal (skor kecocokan, kartu kesenjangan, peta jalan)
- [ ] URL Microsoft Learn tersedia di kartu kesenjangan (Alat MCP berfungsi di lingkungan yang dihosting)
- [ ] Satu kartu kesenjangan untuk setiap keterampilan yang belum terpenuhi (tanpa pemotongan)
- [ ] Tidak ada kesalahan atau waktu habis selama pengujian
- [ ] Rubrik validasi selesai (ketujuh kriteria lulus)

---

**Sebelumnya:** [06 - Terapkan ke Foundry](06-deploy-to-foundry.md) · **Berikutnya:** [08 - Pemecahan Masalah →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Penafian**:
Dokumen ini telah diterjemahkan menggunakan layanan terjemahan AI [Co-op Translator](https://github.com/Azure/co-op-translator). Meskipun kami berupaya untuk mencapai akurasi, harap diketahui bahwa terjemahan otomatis mungkin mengandung kesalahan atau ketidakakuratan. Dokumen asli dalam bahasa aslinya harus dianggap sebagai sumber yang sah. Untuk informasi penting, disarankan menggunakan terjemahan profesional oleh manusia. Kami tidak bertanggung jawab atas kesalahpahaman atau penafsiran yang keliru yang timbul dari penggunaan terjemahan ini.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->