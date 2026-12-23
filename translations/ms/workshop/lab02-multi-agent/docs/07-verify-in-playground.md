# Modul 7 - Sahkan dalam Playground

⏱️ ~10 min

Dalam modul ini, anda menguji aliran kerja berbilang ejen yang telah digunakan dalam VS Code dan Foundry Portal, serta mengesahkan bahawa ejen berfungsi sama seperti semasa ujian setempat.

---

## Mengapa perlu menguji semula selepas penggunaan?

Persekitaran yang dihoskan berbeza daripada persekitaran setempat dalam beberapa perkara penting:

| | Setempat | Dihoskan |
|--|-------|--------|
| **Identiti** | Log masuk peribadi anda (`DefaultAzureCredential`) | Identiti Entra khusus bagi setiap ejen (diperuntukkan secara automatik semasa penggunaan) |
| **Titik akhir** | `http://localhost:8088/responses` | URL terurus Foundry Agent Service |
| **Rangkaian** | Mesin anda → Azure OpenAI + MCP | Tulang belakang Azure (latensi lebih rendah) |

Pemboleh ubah persekitaran yang salah konfigurasi, isu RBAC atau panggilan keluar MCP yang disekat akan mula kelihatan di sini.

---

## Pilihan A: Uji dalam VS Code Playground (disyorkan dahulu)

### Langkah 1: Navigasi ke ejen yang dihoskan

1. Klik ikon **Foundry Toolkit** pada Bar Aktiviti.
2. Di bawah **Sumber Saya**, klik **Ejen** di bawah projek anda, pilih tab **Ejen Dihoskan** kemudian klik ejen anda.

![Playground ejen yang dihoskan dibuka pada tab Details, dengan Deployment Details menunjukkan status ejen sebagai Running](../../../../../translated_images/ms/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### Langkah 2: Semak status

1. Playground ejen yang dihoskan **dibuka pada tab** Butiran **.** tab.
2. Sahkan bahawa **Butiran Penggunaan** → **Status** ialah **aktif** (VS Code mungkin memaparkan "Running" atau "Started" - kedua-duanya menunjukkan keadaan sedia yang sama).

### Langkah 3: Buka Playground

1. Klik tab **Playground** .
2. Tetingkap sembang dibuka dalam tab VS Code.

### Langkah 4: Jalankan ujian asas anda

Jalankan tiga ujian asas di bawah - Ujian 1 menggunakan semula gesaan daripada [Modul 5](05-test-locally.md). Taip setiap mesej dalam kotak input Playground dan tekan **Hantar** (atau **Enter**).

#### Ujian 1 - Resume penuh + JD (aliran standard)

Tampal gesaan resume penuh + JD daripada Modul 5, Ujian 1 (Jane Doe + Jurutera Awan Kanan di Contoso Ltd).

**Dijangka:**
- Skor kesesuaian dengan pengiraan pecahan (skala 100 mata)
- Bahagian Kemahiran Sepadan
- Bahagian Kemahiran Tiada
- **Satu kad jurang bagi setiap kemahiran yang tiada** dengan URL Microsoft Learn
- Pelan pembelajaran dengan garis masa

#### Ujian 2 - Ujian ringkas pantas (input minimum)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Dijangka:**
- Skor kesesuaian lebih rendah (< 40)
- Penilaian jujur dengan laluan pembelajaran berperingkat
- Berbilang kad jurang (AWS, Kubernetes, Terraform, CI/CD, jurang pengalaman)

#### Ujian 3 - Calon dengan kesesuaian tinggi

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Dijangka:**
- Skor kesesuaian tinggi (≥ 80)
- Fokus pada persediaan temu duga dan penggilapan
- Sedikit atau tiada kad jurang
- Garis masa singkat yang tertumpu pada persediaan

### Langkah 5: Bandingkan dengan hasil setempat

Buka nota atau tab pelayar anda daripada Modul 5, tempat anda menyimpan respons setempat. Bagi setiap ujian:

- Adakah respons mempunyai **struktur yang sama** (skor kesesuaian, kad jurang, pelan hala tuju)?
- Adakah respons mengikuti **rubrik pemarkahan yang sama** (pecahan 100 mata)?
- Adakah **URL Microsoft Learn** masih disertakan dalam kad jurang?
- Adakah terdapat **satu kad jurang bagi setiap kemahiran yang tiada** (tidak dipendekkan)?

> **Perbezaan kecil dalam pemilihan kata adalah biasa** - model ini tidak deterministik. Tumpukan pada struktur, konsistensi pemarkahan dan penggunaan alat MCP.

---

## Pilihan B: Uji dalam Foundry Portal

Foundry Portal [menyediakan playground berasaskan web yang berguna untuk dikongsi dengan rakan sepasukan atau pihak berkepentingan.](https://ai.azure.com) .

### Langkah 1: Buka Foundry Portal

1. Buka pelayar anda dan navigasi ke [https://ai.azure.com](https://ai.azure.com).
2. Log masuk dengan akaun Azure yang sama yang telah anda gunakan sepanjang bengkel ini.

### Langkah 2: Navigasi ke projek anda

1. Pada halaman utama, cari **Projek terkini** di bar sisi kiri.
2. Klik nama projek anda (contohnya, `workshop-agents`).
3. Jika anda tidak melihatnya, klik **Semua projek** dan cari projek tersebut.

### Langkah 3: Cari ejen anda yang telah digunakan

1. Dalam navigasi kiri projek, klik **Bina** → **Ejen** (atau cari bahagian **Ejen** .).
2. Anda sepatutnya melihat senarai ejen. Cari ejen anda yang telah digunakan (contohnya, `PersonalCareerCopilot`).
3. Klik nama ejen untuk membuka halaman butirannya.

### Langkah 4: Buka Playground

1. Halaman ejen dibuka pada tab **Playground** . Jika tab lain dipilih, klik **Playground**.
2. Pastikan pemilih **Versi** di bahagian atas kanan menunjukkan versi yang baru sahaja anda gunakan.
3. Antara muka sembang akan dibuka.

### Langkah 5: Jalankan ujian asas yang sama

Ulang ketiga-tiga ujian daripada bahagian VS Code Playground di atas. Bandingkan setiap respons dengan hasil setempat (Modul 5) dan hasil VS Code Playground (Pilihan A di atas).

---

## Pengesahan khusus berbilang ejen

Selain ketepatan asas, sahkan tingkah laku khusus berbilang ejen ini:

### Pelaksanaan alat MCP

| Semakan | Cara mengesahkan | Syarat lulus |
|-------|---------------|----------------|
| Panggilan MCP berjaya | Kad jurang mengandungi `learn.microsoft.com` URL | URL sebenar, bukan mesej sandaran |
| Berbilang panggilan MCP | Setiap jurang keutamaan Tinggi/dan Sederhana mempunyai sumber | Bukan hanya kad jurang pertama |
| Sandaran MCP berfungsi | Jika URL tiada, semak teks sandaran | Ejen masih menghasilkan kad jurang (sama ada dengan atau tanpa URL) |

### Penyelarasan ejen

| Semakan | Cara mengesahkan | Syarat lulus |
|-------|---------------|----------------|
| Keempat-empat ejen dijalankan | Output mengandungi skor kesesuaian DAN kad jurang | Skor daripada MatchingAgent, kad daripada GapAnalyzer |
| Pelaksanaan berjujukan | Masa respons munasabah (< 2 min) | Jika melebihi > 3 min, semak ralat dalam log terminal |
| Integriti aliran data | Kad jurang merujuk kemahiran daripada laporan pemadanan | Tiada kemahiran rekaan yang tiada dalam JD |

---

## Rubrik pengesahan

Gunakan rubrik ini untuk menilai tingkah laku aliran kerja berbilang ejen anda dalam persekitaran dihoskan:

| # | Kriteria | Syarat lulus | Lulus? |
|---|----------|---------------|-------|
| 1 | **Ketepatan fungsi** | Ejen memberikan respons kepada resume + JD dengan skor kesesuaian dan analisis jurang | |
| 2 | **Konsistensi pemarkahan** | Skor kesesuaian menggunakan skala 100 mata dengan pengiraan pecahan | |
| 3 | **Kelengkapan kad jurang** | Satu kad bagi setiap kemahiran yang tiada (tidak dipendekkan atau digabungkan) | |
| 4 | **Integrasi alat MCP** | Kad jurang menyertakan URL Microsoft Learn yang sebenar | |
| 5 | **Konsistensi struktur** | Struktur output sepadan antara proses setempat dan dihoskan | |
| 6 | **Masa respons** | Ejen yang dihoskan memberikan respons dalam masa 2 minit untuk penilaian penuh | |
| 7 | **Tiada ralat** | Tiada ralat HTTP 500, tamat masa atau respons kosong | |

> "Lulus" bermaksud kesemua 7 kriteria dipenuhi untuk ketiga-tiga ujian asas dalam sekurang-kurangnya satu playground (VS Code atau Portal).

---

## Penyelesaian masalah isu Playground

| Gejala | Punca yang mungkin | Penyelesaian |
|---------|-------------|-----|
| Playground tidak dimuatkan | Kontena bukan dalam keadaan `active` keadaan | Kembali ke [Modul 6](06-deploy-to-foundry.md), sahkan status penggunaan. Tunggu jika `creating` |
| Ejen memberikan respons kosong | Nama penggunaan model tidak sepadan | Semak bahawa `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` sepadan dengan model yang telah digunakan |
| Ejen memberikan mesej ralat | [RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) kebenaran tiada | Berikan peranan **[Foundry User](https://aka.ms/foundry-ext-project-role)** (sebelum ini Azure AI User) pada skop projek |
| Tiada URL Microsoft Learn dalam kad jurang | Sambungan keluar MCP disekat atau pelayan MCP tidak tersedia | Semak sama ada kontena boleh mencapai `learn.microsoft.com`. Lihat [Modul 8](08-troubleshooting.md) |
| Hanya 1 kad jurang (dipendekkan) | Arahan GapAnalyzer tiada blok "CRITICAL" | Semak [Modul 3, Langkah 2.4](03-configure-agents.md) |
| Skor kesesuaian jauh berbeza daripada hasil setempat | Model atau arahan yang digunakan berbeza | Bandingkan `agent.yaml` pemboleh ubah persekitaran dengan yang setempat `.env`. Gunakan semula jika perlu |
| "Ejen tidak ditemui" dalam Portal | Penggunaan masih sedang disebarkan atau gagal | Tunggu 2 minit, muat semula. Jika masih tiada, gunakan semula daripada [Modul 6](06-deploy-to-foundry.md) |

---

### Pusat pemeriksaan

- [ ] Menguji ejen dalam VS Code Playground - ketiga-tiga ujian asas lulus
- [ ] Menguji ejen dalam [Foundry Portal](https://ai.azure.com) Playground - ketiga-tiga ujian asas lulus
- [ ] Respons konsisten dari segi struktur dengan ujian setempat (skor kesesuaian, kad jurang, pelan hala tuju)
- [ ] URL Microsoft Learn disertakan dalam kad jurang (Alat MCP berfungsi dalam persekitaran dihoskan)
- [ ] Satu kad jurang bagi setiap kemahiran yang tiada (tiada pemendekan)
- [ ] Tiada ralat atau tamat masa semasa ujian
- [ ] Melengkapkan rubrik pengesahan (kesemua 7 kriteria lulus)

---

**Sebelumnya:** [06 - Gunakan Foundry](06-deploy-to-foundry.md) · **Seterusnya:** [08 - Penyelesaian masalah →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Penafian**:
Dokumen ini telah diterjemahkan menggunakan perkhidmatan terjemahan AI [Co-op Translator](https://github.com/Azure/co-op-translator). Walaupun kami berusaha untuk ketepatan, sila ambil maklum bahawa terjemahan automatik mungkin mengandungi kesilapan atau ketidaktepatan. Dokumen asal dalam bahasa asalnya harus dianggap sebagai sumber yang sahih. Untuk maklumat penting, terjemahan oleh manusia profesional adalah disyorkan. Kami tidak bertanggungjawab terhadap sebarang salah faham atau salah tafsir yang timbul daripada penggunaan terjemahan ini.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->