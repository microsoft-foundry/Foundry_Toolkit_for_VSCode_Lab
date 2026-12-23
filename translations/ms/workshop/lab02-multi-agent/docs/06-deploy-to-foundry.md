# Modul 6 - Deploy ke Foundry Agent Service

⏱️ ~10 minit

Dalam modul ini, anda deploy aliran kerja berbilang ejen yang telah diuji secara setempat ke [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) sebagai **Ejen Dihoskan**. Proses deployment membina imej bekas Docker, menolaknya ke [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro), dan mencipta versi ejen dihoskan dalam [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Perbezaan utama daripada Makmal 01:** Proses deployment adalah sama. Foundry menganggap aliran kerja berbilang ejen anda sebagai satu ejen dihoskan — kerumitannya berada di dalam bekas, tetapi permukaan deployment adalah sama `/responses` titik akhir.

### Saluran paip deployment

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## Semakan prasyarat

Sebelum melakukan deployment, sahkan setiap perkara di bawah:

1. **Ejen lulus ujian asap setempat:**
   - Anda telah melengkapkan kedua-dua ujian asap dalam [Modul 5](05-test-locally.md) dan aliran kerja menghasilkan output lengkap dengan kad jurang dan URL Microsoft Learn.

2. **Anda mempunyai peranan [Pengguna Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) ;** (untuk melakukan deployment, sekurang-kurangnya anda memerlukan peranan **Pengurus Projek Foundry** pada skop projek):

   > **Nota:** Peranan RBAC Foundry baru-baru ini dinamakan semula — **Pengguna Foundry**, **Pemilik Foundry**, dan **Pengurus Projek Foundry** sebelum ini dinamakan Azure AI User, Azure AI Owner dan Azure AI Project Manager. ID peranan dan kebenaran tidak berubah.

   - Sahkan dalam [Portal Azure](https://portal.azure.com) → sumber **projek** Foundry anda → **Kawalan akses (IAM)** → **Penetapan peranan** → sahkan bahawa **Pengguna Foundry** (atau lebih tinggi) disenaraikan untuk akaun anda.

3. **Anda telah log masuk ke Azure dalam VS Code:**
   - Semak ikon Accounts di penjuru kiri bawah VS Code. Nama akaun anda sepatutnya kelihatan.

4. **`agent.yaml` mempunyai nilai yang betul:**
   - Buka `PersonalCareerCopilot/agent.yaml` dan sahkan:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` ialah **tidak** disenaraikan di sini — Foundry menyuntikkannya semasa masa jalan. Hanya `AZURE_AI_MODEL_DEPLOYMENT_NAME` perlu diisytiharkan.

5. **`requirements.txt` mempunyai versi yang betul:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## Langkah 1: Mulakan deployment

### Pilihan A: Deploy daripada Agent Inspector (disyorkan)

Jika ejen sedang berjalan melalui F5 dengan Agent Inspector terbuka:

1. Lihat di **penjuru kanan atas** panel Agent Inspector.
2. Klik butang **Deploy** ikon (awan dengan anak panah ke atas ↑).
3. Wizard deployment akan dibuka.

![Penjuru kanan atas Agent Inspector yang menunjukkan butang Deploy (ikon awan)](../../../../../translated_images/ms/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### Pilihan B: Deploy daripada Command Palette

1. Tekan `Ctrl+Shift+P` untuk membuka **Command Palette**.
2. Taip: **Foundry Toolkit: Deploy Hosted Agent** dan pilihnya.
3. Wizard deployment akan dibuka.

---

## Langkah 2: Konfigurasikan deployment

### 2.1 Pilih projek sasaran

1. Menu lungsur memaparkan projek Foundry anda.
2. Pilih projek yang anda gunakan sepanjang bengkel ini (cth., `workshop-agents`).

### 2.2 Pilih fail ejen bekas

1. Anda akan diminta memilih titik masuk ejen.
2. Navigasi ke `workshop/lab02-multi-agent/PersonalCareerCopilot/` dan pilih **`main.py`**.

### 2.3 Konfigurasikan sumber

| Tetapan | Nilai yang disyorkan | Nota |
|---------|------------------|-------|
| **Kaedah Deployment** | **Bekas** (disyorkan) atau **Kod** | Bekas membina imej Docker; Kod memuat naik sumber sebagai ZIP (pratonton) |
| **Container Registry** | **ACR Lalai** | Foundry akan mencipta dan mengurusnya untuk anda |
| **CPU** | `0.5` | Lalai. Aliran kerja berbilang ejen tidak memerlukan lebih banyak CPU kerana panggilan model terikat pada I/O |
| **Memori** | `1.0Gi` | Lalai. Tingkatkan jika anda menambah alat pemprosesan data yang besar |

---

## Langkah 3: Sahkan dan deploy

1. Wizard memaparkan ringkasan deployment.
2. Semak dan klik **Confirm and Deploy**.
3. Pantau kemajuan dalam VS Code.

### Perkara yang berlaku semasa deployment

Pantau panel **Output** VS Code (pilih menu lungsur "Microsoft Foundry"):

1. **Binaan Docker** - Membina bekas daripada `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Docker push** - Menolak imej ke ACR (1–3 minit untuk deployment pertama).

3. **Pendaftaran ejen** - Foundry mencipta ejen dihoskan menggunakan `agent.yaml` metadata. Nama ejen ialah `PersonalCareerCopilot`.

4. **Permulaan bekas** - Bekas bermula dalam infrastruktur terurus Foundry dengan identiti terurus sistem.

> **Deployment pertama mengambil masa lebih lama** (Docker menolak semua lapisan). Deployment seterusnya menggunakan semula lapisan yang dicache dan lebih pantas.

### Nota khusus untuk berbilang ejen

- **Keempat-empat ejen berada dalam satu bekas.** Foundry melihat satu ejen dihoskan. Graf WorkflowBuilder berjalan secara dalaman.
- **Panggilan MCP dibuat ke luar.** Bekas memerlukan akses internet untuk mencapai `https://learn.microsoft.com/api/mcp`. Infrastruktur terurus Foundry menyediakannya secara lalai.
- **[Identiti Terurus](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry mencipta secara automatik **identiti Entra khusus bagi setiap ejen** untuk setiap ejen dihoskan pada masa deployment. Dalam persekitaran dihoskan, `DefaultAzureCredential` diselesaikan secara automatik kepada identiti ejen ini — konfigurasi identiti terurus secara manual tidak diperlukan.

---

## Langkah 4: Sahkan status deployment

1. Buka bar sisi **Foundry Toolkit** (klik ikon Foundry Toolkit dalam Bar Aktiviti) (klik ikon Foundry Toolkit dalam Bar Aktiviti).
2. Di bawah projek anda dalam **My Resources**, klik **Agents**, kemudian pilih tab **Hosted Agent** .
3. Klik **PersonalCareerCopilot** (atau nama ejen anda).
4. Taman permainan ejen dihoskan **akan dibuka pada tab** Details **. Semak** Deployment Details **Status** → **Status**:

![Taman permainan ejen dihoskan dibuka pada tab Details, dengan Deployment Details menunjukkan status ejen sebagai Running](../../../../../translated_images/ms/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| Status | Maksud |
|--------|---------|
| **aktif** | Ejen sedang berjalan dan sedia menerima permintaan |
| **sedang dicipta** | Bekas sedang dimulakan (tunggu 30–60 saat) |
| **gagal** | Bekas gagal dimulakan (semak log — lihat di bawah) |

> **Nota:** Tab **Details** mungkin memaparkan label seperti "Running" atau "Started" walaupun status API yang mendasarinya menggunakan `active`/`creating`. Kedua-dua paparan menunjukkan keadaan yang sama.

> **Permulaan berbilang ejen mengambil masa lebih lama** daripada ejen tunggal kerana bekas mencipta 4 tika ejen semasa permulaan. `creating` sehingga 2 minit adalah perkara biasa.

---

## Ralat deployment biasa dan pembaikannya

### Ralat 1: Kebenaran ditolak - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Pembaikan:** Berikan peranan **[Pengguna Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** kepada akaun (sebelum ini **Azure AI User**) pada peringkat **projek** . Lihat [Modul 8 - Penyelesaian Masalah](08-troubleshooting.md) untuk arahan langkah demi langkah.

### Ralat 2: Docker tidak berjalan

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Pembaikan:**
1. Mulakan Docker Desktop.
2. Tunggu sehingga "Docker Desktop is running".
3. Sahkan: `docker info`
4. **Windows:** Pastikan bahagian belakang WSL 2 didayakan dalam tetapan Docker Desktop.
5. Cuba semula.

### Ralat 3: pip install gagal semasa binaan Docker

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**Pembaikan:** Sahkan bahawa `requirements.txt` sepadan:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

Jika binaan masih gagal, rangkaian Docker anda mungkin menyekat PyPI. Semak `docker info` tetapan proksi.

### Ralat 4: Alat MCP gagal dalam ejen dihoskan

Jika Gap Analyzer berhenti menghasilkan URL Microsoft Learn selepas deployment:

**Punca utama:** Dasar rangkaian mungkin menyekat HTTPS keluar daripada bekas.

**Pembaikan:**
1. Biasanya, konfigurasi lalai Foundry tidak menyebabkan masalah ini.
2. Jika masalah berlaku, semak sama ada rangkaian maya projek Foundry mempunyai NSG yang menyekat HTTPS keluar.
3. Alat MCP mempunyai URL sandaran terbina dalam, jadi ejen masih akan menghasilkan output (tanpa URL langsung).

---

### Titik semakan

- [ ] Arahan deployment selesai tanpa ralat dalam VS Code
- [ ] Ejen muncul pada tab **Hosted Agent** apabila anda mengklik **Agents** di bawah projek anda dalam bar sisi Foundry Toolkit
- [ ] Nama ejen ialah `PersonalCareerCopilot` (atau nama pilihan anda)
- [ ] Status bekas menunjukkan **Started** atau **Running**
- [ ] (Jika terdapat ralat) Anda mengenal pasti ralat, menggunakan pembaikan dan berjaya melakukan deployment semula

---

**Sebelumnya:** [05 - Uji Secara Setempat](05-test-locally.md) · **Seterusnya:** [07 - Sahkan dalam Taman Permainan →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Penafian**:
Dokumen ini telah diterjemahkan menggunakan perkhidmatan terjemahan AI [Co-op Translator](https://github.com/Azure/co-op-translator). Walaupun kami berusaha untuk ketepatan, sila ambil maklum bahawa terjemahan automatik mungkin mengandungi kesilapan atau ketidaktepatan. Dokumen asal dalam bahasa asalnya harus dianggap sebagai sumber yang sahih. Untuk maklumat penting, terjemahan oleh manusia profesional adalah disyorkan. Kami tidak bertanggungjawab terhadap sebarang salah faham atau salah tafsir yang timbul daripada penggunaan terjemahan ini.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->