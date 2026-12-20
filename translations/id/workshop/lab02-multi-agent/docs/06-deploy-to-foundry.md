# Modul 6 - Deploy ke Foundry Agent Service

⏱️ ~10 menit

Dalam modul ini, Anda men-deploy alur kerja multi-agen yang telah diuji secara lokal ke [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) sebagai **Agen Ter-host**. Proses deployment membuat image kontainer Docker, mengunggahnya ke [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro), dan membuat versi agen ter-host di [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Perbedaan utama dari Lab 01:** Proses deployment-nya sama. Foundry memperlakukan alur kerja multi-agen Anda sebagai satu agen ter-host - kompleksitasnya berada di dalam kontainer, tetapi proses deployment-nya tetap sama `/responses` endpoint.

### Pipeline deployment

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## Pemeriksaan prasyarat

Sebelum melakukan deployment, pastikan setiap butir di bawah ini terpenuhi:

1. **Agen berhasil melewati pengujian smoke lokal:**
   - Anda telah menyelesaikan kedua pengujian smoke di [Modul 5](05-test-locally.md) dan alur kerja menghasilkan keluaran lengkap dengan kartu kesenjangan dan URL Microsoft Learn.

2. **Anda memiliki peran [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) Untuk melakukan deployment, setidaknya Anda memerlukan** (peran **Foundry Project Manager** pada cakupan proyek):

   > **Catatan:** Peran RBAC Foundry baru-baru ini diganti namanya - **Foundry User**, **Foundry Owner**, dan **Foundry Project Manager** sebelumnya bernama Azure AI User, Azure AI Owner, dan Azure AI Project Manager. ID peran dan izinnya tidak berubah.

   - Verifikasi di [Azure Portal](https://portal.azure.com) → sumber daya **proyek** → **Kontrol akses (IAM)** → **Penetapan peran** → pastikan **Foundry User** (atau peran yang lebih tinggi) tercantum untuk akun Anda.

3. **Anda sudah masuk ke Azure di VS Code:**
   - Periksa ikon Accounts di sudut kiri bawah VS Code. Nama akun Anda seharusnya terlihat.

4. **`agent.yaml` memiliki nilai yang benar:**
   - Buka `PersonalCareerCopilot/agent.yaml` dan verifikasi:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` adalah **tidak** tercantum di sini - Foundry menyuntikkannya saat runtime. Hanya `AZURE_AI_MODEL_DEPLOYMENT_NAME` yang perlu dideklarasikan.

5. **`requirements.txt` memiliki versi yang benar:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## Langkah 1: Mulai deployment

### Opsi A: Deploy dari Agent Inspector (disarankan)

Jika agen dijalankan menggunakan F5 dan Agent Inspector terbuka:

1. Lihat di **sudut kanan atas** panel Agent Inspector.
2. Klik tombol **Deploy** ikon awan dengan panah ke atas ↑ (Wizard deployment akan terbuka.).
3. Wizard deployment akan terbuka.

![Sudut kanan atas Agent Inspector yang menampilkan tombol Deploy (ikon awan)](../../../../../translated_images/id/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### Opsi B: Deploy dari Command Palette

1. Tekan `Ctrl+Shift+P` untuk membuka **Command Palette**.
2. Ketik: **Foundry Toolkit: Deploy Hosted Agent** lalu pilih.
3. Wizard deployment akan terbuka.

---

## Langkah 2: Konfigurasikan deployment

### 2.1 Pilih proyek target

1. Menu tarik-turun menampilkan proyek Foundry Anda.
2. Pilih proyek yang Anda gunakan sepanjang lokakarya (mis., `workshop-agents`).

### 2.2 Pilih file agen kontainer

1. Anda akan diminta memilih titik masuk agen.
2. Buka `workshop/lab02-multi-agent/PersonalCareerCopilot/` lalu pilih **`main.py`**.

### 2.3 Konfigurasikan sumber daya

| Pengaturan | Nilai yang disarankan | Catatan |
|---------|------------------|-------|
| **Metode Deployment** | **Container** (disarankan) atau **Code** | Container membuat image Docker; Code mengunggah kode sumber sebagai ZIP (pratinjau) |
| **Container Registry** | **ACR Default** | Foundry akan membuat dan mengelolanya untuk Anda |
| **CPU** | `0.5` | Default. Alur kerja multi-agen tidak memerlukan CPU lebih besar karena pemanggilan model bersifat I/O-bound |
| **Memori** | `1.0Gi` | Default. Tingkatkan jika Anda menambahkan alat pemrosesan data berukuran besar |

---

## Langkah 3: Konfirmasi dan deploy

1. Wizard menampilkan ringkasan deployment.
2. Tinjau lalu klik **Confirm and Deploy**.
3. Pantau progresnya di VS Code.

### Yang terjadi selama deployment

Pantau panel **Output** VS Code (pilih menu tarik-turun "Microsoft Foundry"):

1. **Build Docker** - Membuat kontainer dari `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Push Docker** - Mengunggah image ke ACR (1-3 menit pada deployment pertama).

3. **Pendaftaran agen** - Foundry membuat agen ter-host menggunakan `agent.yaml` metadata. Nama agennya adalah `PersonalCareerCopilot`.

4. **Memulai kontainer** - Kontainer dimulai di infrastruktur terkelola Foundry dengan identitas yang dikelola sistem.

> **Deployment pertama lebih lambat** (Docker mengunggah semua lapisan). Deployment berikutnya menggunakan kembali lapisan yang tersimpan dalam cache sehingga lebih cepat.

### Catatan khusus untuk multi-agen

- **Keempat agen berada di dalam satu kontainer.** Foundry melihat satu agen ter-host. Graf WorkflowBuilder berjalan secara internal.
- **Panggilan MCP dilakukan ke luar.** Kontainer memerlukan akses internet untuk terhubung ke `https://learn.microsoft.com/api/mcp`. Infrastruktur terkelola Foundry menyediakannya secara default.
- **[Managed Identity](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry secara otomatis membuat **identitas Entra khusus untuk setiap agen** untuk setiap agen ter-host saat deployment. Di lingkungan ter-host, `DefaultAzureCredential` secara otomatis merujuk ke identitas agen ini - konfigurasi managed identity secara manual tidak diperlukan.

---

## Langkah 4: Verifikasi status deployment

1. Buka bilah sisi **Foundry Toolkit** klik ikon Foundry Toolkit di Activity Bar (klik ikon Foundry Toolkit di Activity Bar).
2. Di bawah proyek Anda, pada bagian **My Resources**, klik **Agents**, lalu pilih tab **Hosted Agent** .
3. Klik **PersonalCareerCopilot** (atau nama agen Anda).
4. Arena bermain agen ter-host **akan terbuka di tab** tab **Details** . Periksa **Deployment Details** → **Status**:

![Arena bermain agen ter-host terbuka pada tab Details, dengan Deployment Details yang menunjukkan status agen sebagai Running](../../../../../translated_images/id/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| Status | Arti |
|--------|---------|
| **aktif** | Agen sedang berjalan dan siap menerima permintaan |
| **sedang dibuat** | Kontainer sedang dimulai (tunggu 30–60 detik) |
| **gagal** | Kontainer gagal dimulai (periksa log - lihat di bawah) |

> **Catatan:** Tab **Details** mungkin menampilkan label seperti "Running" atau "Started", sementara status API yang mendasarinya menggunakan `active`/`creating`. Kedua tampilan tersebut menunjukkan status yang sama.

> **Proses startup multi-agen memerlukan waktu lebih lama** daripada agen tunggal karena kontainer membuat 4 instans agen saat startup. `creating` hingga 2 menit adalah waktu yang wajar.

---

## Kesalahan umum deployment dan solusinya

### Kesalahan 1: Izin ditolak - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Solusi:** Tetapkan peran **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** sebelumnya bernama (sebelumnya **Azure AI User**) pada tingkat **proyek** . Lihat [Modul 8 - Pemecahan Masalah](08-troubleshooting.md) untuk petunjuk langkah demi langkah.

### Kesalahan 2: Docker tidak berjalan

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Solusi:**
1. Jalankan Docker Desktop.
2. Tunggu hingga muncul pesan "Docker Desktop is running".
3. Verifikasi: `docker info`
4. **Windows:** Pastikan backend WSL 2 diaktifkan pada pengaturan Docker Desktop.
5. Coba lagi.

### Kesalahan 3: pip install gagal selama build Docker

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**Solusi:** Pastikan `requirements.txt` sesuai:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

Jika build masih gagal, jaringan Docker Anda mungkin memblokir PyPI. Periksa `docker info` pengaturan proxy.

### Kesalahan 4: Alat MCP gagal pada agen ter-host

Jika Gap Analyzer berhenti menghasilkan URL Microsoft Learn setelah deployment:

**Penyebab utama:** Kebijakan jaringan mungkin memblokir HTTPS keluar dari kontainer.

**Solusi:**
1. Biasanya, konfigurasi default Foundry tidak menyebabkan masalah ini.
2. Jika hal ini terjadi, periksa apakah jaringan virtual proyek Foundry memiliki NSG yang memblokir HTTPS keluar.
3. Alat MCP memiliki URL cadangan bawaan, sehingga agen tetap akan menghasilkan keluaran (tanpa URL langsung).

---

### Pemeriksaan

- [ ] Perintah deployment selesai tanpa kesalahan di VS Code
- [ ] Agen muncul di tab **Hosted Agent** saat Anda mengeklik **Agents** di bawah proyek Anda pada bilah sisi Foundry Toolkit
- [ ] Nama agen adalah `PersonalCareerCopilot` (atau nama yang Anda pilih)
- [ ] Status kontainer menunjukkan **Started** atau **Running**
- [ ] (Jika terjadi kesalahan) Anda telah mengidentifikasi kesalahan, menerapkan solusinya, dan berhasil melakukan deployment ulang

---

**Sebelumnya:** [05 - Uji Secara Lokal](05-test-locally.md) · **Berikutnya:** [07 - Verifikasi di Playground →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Penafian**:
Dokumen ini telah diterjemahkan menggunakan layanan terjemahan AI [Co-op Translator](https://github.com/Azure/co-op-translator). Meskipun kami berupaya untuk mencapai akurasi, harap diketahui bahwa terjemahan otomatis mungkin mengandung kesalahan atau ketidakakuratan. Dokumen asli dalam bahasa aslinya harus dianggap sebagai sumber yang sah. Untuk informasi penting, disarankan menggunakan terjemahan profesional oleh manusia. Kami tidak bertanggung jawab atas kesalahpahaman atau penafsiran yang keliru yang timbul dari penggunaan terjemahan ini.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->