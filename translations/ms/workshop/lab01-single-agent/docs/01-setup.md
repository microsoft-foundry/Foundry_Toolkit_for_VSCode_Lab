# Persediaan: Sambungan, Projek & Model

⏱️ ~15 minit

Dalam modul ini, anda memasang dan mengesahkan sambungan Foundry Toolkit, mencipta (atau menyambung kepada) projek Foundry, dan menggunakan model yang akan digunakan oleh ejen anda.

## Langkah 1: Pasang Foundry Toolkit

**Foundry Toolkit untuk VS Code** ialah sambungan utama untuk bengkel ini. Sambungan ini menyediakan penciptaan projek, penggunaan model, rangka ejen, pengujian setempat (Agent Inspector), dan penggunaan awan — semuanya daripada VS Code.

1. Buka VS Code kemudian tekan `Ctrl+Shift+X` untuk membuka panel **Extensions** .
2. Cari **Foundry Toolkit**.
3. Pasang **Foundry Toolkit untuk VS Code** (Penerbit: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. Selepas pemasangan, ikon **Foundry Toolkit** akan muncul dalam Bar Aktiviti (bar sisi kiri).

> *Nota: Bar Aktiviti mungkin memaparkan "AI TOOLKIT" dalam versi sambungan yang lebih lama. Fungsinya sama.*

![Ikon Foundry Toolkit dipilih dalam Bar Aktiviti VS Code, dengan bar sisi memaparkan My Resources (projek dengan Models, Agents, Tools, Knowledge dan Evaluations) serta Developer Tools](../../../../../translated_images/ms/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## Langkah 2: Sediakan berdasarkan akses anda

> **Pilih laluan anda:** Kembangkan bahagian di bawah yang sepadan dengan persediaan anda. Anda hanya perlu melengkapkan **satu** laluan.

<details>
<summary><strong>🅰️ Laluan A - Awan Azure (memerlukan langganan Azure)</strong></summary>

### Azure CLI

1. Pasang daripada [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Sahkan: `az --version` (jangkakan 2.80.0+).
3. Log masuk: `az login`

### Pilihan Pengesahan

Rangka Kerja Ejen Microsoft [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) menggunakan [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) yang mencuba beberapa kaedah pengesahan mengikut turutan. Pilih kaedah yang sesuai dengan persekitaran anda:

#### Pilihan 1: Akaun VS Code (disyorkan untuk bengkel)
1. Klik ikon **Accounts** (Akaun) (siluet orang) di penjuru kiri bawah VS Code.
2. Pilih **Sign in to use Microsoft Foundry** (atau **Sign in with Azure**).
3. Pelayar akan dibuka — log masuk dengan akaun Azure yang mempunyai akses kepada langganan anda.
4. Kembali ke VS Code. Nama akaun anda sepatutnya kelihatan di penjuru kiri bawah.

#### Pilihan 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### Pilihan 3: Prinsipal Perkhidmatan (Perusahaan/CI)
Untuk persekitaran terkawal ketat atau CI/Saluran paip CD, tetapkan pemboleh ubah persekitaran ini dalam fail `.env` :
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Cara `DefaultAzureCredential` ia berfungsi:** Ia mencuba pemboleh ubah persekitaran dahulu, kemudian identiti terurus, kemudian log masuk VS Code, kemudian Azure CLI — dan menggunakan kaedah yang berjaya dahulu. Lihat [dokumen rantaian kelayakan](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Pasang: `winget install microsoft.azd` (Windows) atau lihat [dokumen pemasangan](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Sahkan: `azd version`
3. Log masuk: `azd auth login`

### Docker Desktop (pilihan)

Docker hanya diperlukan jika anda mahu membina kontena secara setempat. Sambungan Foundry mengendalikan binaan secara automatik semasa penggunaan.

1. Pasang daripada [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Sahkan: `docker info`

### Langganan Azure & RBAC

1. Log masuk di [portal.azure.com](https://portal.azure.com).
2. Pergi ke **Subscriptions** dan sahkan bahawa sekurang-kurangnya satu berstatus **Active**.
3. Catat **ID Langganan** anda — anda akan memerlukannya dalam Modul 01.

![Panel Langganan Azure Portal yang menunjukkan langganan aktif dengan ID Langganan](../../../../../translated_images/ms/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### Jadual Senario RBAC

[Ejen Dihoskan](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) penggunaan memerlukan **tindakan data** kebenaran yang tidak disertakan dalam peranan Azure standard `Owner` dan `Contributor` peranan **tersebut** . Gunakan jadual di bawah untuk menentukan peranan yang anda perlukan:

| Senario | Peranan yang diperlukan | Tempat untuk menetapkannya |
|----------|---------------|----------------------|
| Cipta projek Foundry baharu | **Azure AI Owner** pada sumber Foundry | Sumber Foundry dalam Azure Portal |
| Gunakan pada projek sedia ada (sumber baharu) | **Azure AI Owner** + **Contributor** pada langganan | Langganan + sumber Foundry |
| Gunakan pada projek yang dikonfigurasi sepenuhnya | **Reader** pada akaun + **Azure AI User** pada projek | Akaun + Projek dalam Azure Portal |
| Pengujian setempat sahaja (tiada penggunaan) | **Azure AI User** pada projek | Projek dalam Azure Portal |

> **Perkara utama:** Azure `Owner` dan `Contributor` peranan hanya meliputi kebenaran *pengurusan* sahaja (operasi ARM). Anda memerlukan [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (atau lebih tinggi) untuk *tindakan data* seperti `agents/write` yang diperlukan untuk mencipta dan menggunakan ejen.

## Sambung atau cipta projek Foundry

![Perintah Foundry Toolkit dalam Palet Perintah VS Code](../../../../../translated_images/ms/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Tekan `Ctrl+Shift+P` → taip **Foundry Toolkit: Create Project** → pilihnya.
2. Pilih **langganan Azure anda** daripada menu juntai bawah.
3. Pilih atau cipta **kumpulan sumber** (cth., `rg-hosted-agents-workshop`).
4. Pilih **rantau** yang menyokong ejen dihoskan: `East US`, `West US 2`, atau `Sweden Central`. Lihat [ketersediaan rantau](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Masukkan nama projek (cth., `workshop-agents`).
6. Tunggu 2–5 minit untuk peruntukan. Pemberitahuan kemajuan akan muncul dalam VS Code.
7. Setelah selesai, projek anda akan muncul dalam bar sisi **Foundry Toolkit** di bawah **My Resources**.

![Bar sisi Foundry Toolkit yang menunjukkan projek di bawah My Resources bersama nod Models dan Agents](../../../../../translated_images/ms/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Gunakan model & tetapkan RBAC

Ejen dihoskan anda memerlukan model AI untuk menjana respons.

#### Matriks Pemilihan Model
Bergantung pada keperluan anda, anda boleh memilih daripada beberapa tahap model:

| Model | Terbaik untuk | Kos | Nota |
|-------|----------|------|-------|
| `gpt-4.1` | Respons berkualiti tinggi dan bernuansa | Lebih tinggi | Hasil terbaik, disyorkan untuk pengujian akhir |
| `gpt-4.1-mini/gpt-5-mini` | Ulangan pantas, kos lebih rendah | Lebih rendah | Sesuai untuk pembangunan bengkel dan pengujian pantas |
| `gpt-4.1-nano` | Tugas ringan | Paling rendah | Paling menjimatkan, tetapi respons lebih ringkas |

1. Tekan `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (atau klik **Model Catalog** dalam bar sisi di bawah **Developer Tools** → **Discover**).
2. Cari **gpt-4.1** dalam katalog.
3. Cari **OpenAI GPT-4.1-mini** (atau `gpt-5-mini` untuk kualiti yang lebih baik) dan klik **Deploy**.

![Katalog Model yang menunjukkan model gpt-4.1 tersedia untuk digunakan di Microsoft Foundry](../../../../../translated_images/ms/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. Dalam konfigurasi penggunaan:
   - **Nama penggunaan:** Kekalkan nilai lalai atau masukkan nama tersuai. **Ingat nama ini.**
   - **Sasaran:** Pilih **Deploy to Foundry Toolkit** → pilih projek anda.
5. Klik **Deploy** dan tunggu 1–3 minit.

> **Syor:** Gunakan `gpt-4.1-mini/gpt-5-mini` untuk bengkel — pantas, berpatutan dan menghasilkan keputusan yang baik.

### Catat nilai anda

Selepas penggunaan, catat dua nilai ini (anda akan memerlukannya dalam Modul 03):

| Nilai | Tempat untuk mencarinya |
|-------|-----------------|
| **Titik akhir projek** | Klik projek anda dalam bar sisi → paparan butiran menunjukkan URL (cth., `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Nama penggunaan model** | Kembangkan projek → **Models** → nama di sebelah model yang telah anda gunakan (cth., `gpt-4.1-mini/gpt-5-mini`) |

### Tetapkan peranan RBAC

> ⚠️ **Langkah ini paling kerap terlepas pandang.** Tanpa peranan yang betul, penggunaan dalam Modul 05 akan gagal.

#### Peranan yang manakah saya perlukan?
Bergantung pada senario anda, anda memerlukan gabungan peranan berikut:

| Senario | Peranan yang diperlukan | Tempat untuk menetapkannya |
|----------|---------------|----------------------|
| Cipta projek Foundry baharu | **Azure AI Owner** pada sumber Foundry | Sumber Foundry dalam Azure Portal |
| Gunakan pada projek sedia ada (sumber baharu) | **Azure AI Owner** + **Contributor** pada langganan | Langganan + sumber Foundry |
| Gunakan pada projek yang dikonfigurasi sepenuhnya | **Reader** pada akaun + **Azure AI User** pada projek | Akaun + Projek dalam Azure Portal |

**Perkara utama:** Azure `Owner` dan `Contributor` peranan hanya meliputi kebenaran *pengurusan* . Anda memerlukan **Azure AI User** (atau lebih tinggi) untuk *tindakan data* seperti `agents/write` yang diperlukan untuk mencipta dan menggunakan ejen.

1. Buka [portal.azure.com](https://portal.azure.com).
2. Cari **nama projek Foundry anda** → klik hasil jenis **"Projek Foundry Toolkit"** (BUKAN akaun induk).
3. Klik **Access control (IAM)** dalam navigasi kiri.
4. Klik **+ Add** → **Add role assignment**.
5. **Tab Role:** Cari **Azure AI User**, pilihnya, kemudian klik **Next**.
6. **Tab Members:** Pilih **User, group, or service principal** → klik **+ Select members** → cari dan pilih diri anda → klik **Select**.
7. Klik **Review + assign** → **Review + assign** sekali lagi.
8. **Tunggu 1–2 minit** untuk penyebaran perubahan.

> **Mengapa peranan ini?** Azure `Owner`/`Contributor` hanya memberikan kebenaran pengurusan. Peranan **Azure AI User** memberikan `agents/write` tindakan data yang diperlukan untuk mencipta dan menggunakan ejen. Lihat [dokumen RBAC Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Halaman Access Control IAM Azure Portal yang menunjukkan penetapan peranan Azure AI User](../../../../../translated_images/ms/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ Laluan B - Setempat / peringkat percuma (tidak memerlukan langganan Azure)</strong></summary>

### Foundry Local

Foundry Local membolehkan anda menjalankan model AI pada mesin sendiri — tanpa memerlukan akaun awan. Anda boleh mengakses model Foundry Local menggunakan Foundry Toolkit melalui katalog model seperti berikut:

1. Pergi ke sambungan Foundry Toolkit.
2. Dalam navigasi Foundry Toolkit, pergi ke **Developer Tools** > dan pilih **Model Catalog**
3. Dalam tetingkap baharu, pilih **local** daripada bar navigasi. 
4. Tatal ke bawah ke **Phi 4 Mini,** dan klik **butang tambah** tetingkap timbul akan muncul untuk memaklumkan bahawa model sedang dimuat turun.
5. Setelah model dimuat turun, anda boleh meneruskan ke langkah seterusnya.

</details>

### ✅ Titik semakan


- [ ] `Ctrl+Shift+P` → "Foundry Toolkit" memaparkan perintah yang tersedia
- [ ] Sambungan Foundry Toolkit dipasang dan bar sisi dimuatkan tanpa ralat
- [ ] VS Code dibuka dan berjalan dengan betul
- [ ] `python --version` memaparkan 3.12+
- [ ] Ikon Foundry Toolkit kelihatan dalam Bar Aktiviti VS Code
- [ ] **Laluan A:** `az login` berjaya, langganan berstatus Active
- [ ] **Laluan B:** Foundry Local sedang berjalan (`foundry local status`)
- [ ] **Laluan A:** Projek Foundry kelihatan dalam bar sisi, model telah digunakan, peranan Azure AI User telah ditetapkan
- [ ] **Laluan B:** Foundry Local berjalan dengan model
- [ ] Anda telah mencatat **titik akhir** dan **nama penggunaan model**



**Sebelumnya:** [00 - Prasyarat](00-prerequisites.md) · **Seterusnya:** [02 - Cipta Ejen Dihoskan →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Penafian**:
Dokumen ini telah diterjemahkan menggunakan perkhidmatan terjemahan AI [Co-op Translator](https://github.com/Azure/co-op-translator). Walaupun kami berusaha untuk ketepatan, sila ambil maklum bahawa terjemahan automatik mungkin mengandungi kesilapan atau ketidaktepatan. Dokumen asal dalam bahasa asalnya harus dianggap sebagai sumber yang sahih. Untuk maklumat penting, terjemahan oleh manusia profesional adalah disyorkan. Kami tidak bertanggungjawab terhadap sebarang salah faham atau salah tafsir yang timbul daripada penggunaan terjemahan ini.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->