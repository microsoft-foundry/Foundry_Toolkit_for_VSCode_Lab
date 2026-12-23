# Penyiapan: Ekstensi, Proyek & Model

⏱️ ~15 menit

Dalam modul ini, Anda menginstal dan memverifikasi ekstensi Foundry Toolkit, membuat (atau terhubung ke) proyek Foundry, lalu menerapkan model yang akan digunakan agen Anda.

## Langkah 1: Instal Foundry Toolkit

**Foundry Toolkit untuk VS Code** adalah ekstensi utama untuk lokakarya ini. Ekstensi ini menyediakan pembuatan proyek, penerapan model, kerangka agen, pengujian lokal (Agent Inspector), dan penerapan cloud - semuanya dari VS Code.

1. Buka VS Code, lalu tekan `Ctrl+Shift+X` untuk membuka panel **Extensions** .
2. Cari **Foundry Toolkit**.
3. Instal **Foundry Toolkit untuk VS Code** (Penerbit: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. Setelah penginstalan, ikon **Foundry Toolkit** muncul di Activity Bar (bilah sisi kiri).

> *Catatan: Activity Bar mungkin menampilkan "AI TOOLKIT" pada versi ekstensi yang lebih lama. Fungsinya sama.*

![Ikon Foundry Toolkit dipilih di Activity Bar VS Code, dengan bilah sisi yang menampilkan My Resources (proyek dengan Models, Agents, Tools, Knowledge, dan Evaluations) serta Developer Tools](../../../../../translated_images/id/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## Langkah 2: Siapkan sesuai akses Anda

> **Pilih jalur Anda:** Buka bagian di bawah yang sesuai dengan penyiapan Anda. Anda hanya perlu menyelesaikan **satu** jalur.

<details>
<summary><strong>🅰️ Jalur A - Azure cloud (memerlukan langganan Azure)</strong></summary>

### Azure CLI

1. Instal dari [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Verifikasi: `az --version` (harapkan versi 2.80.0+).
3. Masuk: `az login`

### Opsi autentikasi

Kerangka [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) menggunakan [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) yang mencoba beberapa metode autentikasi secara berurutan. Pilih yang sesuai dengan lingkungan Anda:

#### Opsi 1: Akun VS Code (disarankan untuk lokakarya)
1. Klik ikon **Accounts** ikon (siluet orang) di sudut kiri bawah VS Code.
2. Pilih **Sign in to use Microsoft Foundry** (atau **Sign in with Azure**).
3. Browser akan terbuka - masuk dengan akun Azure yang memiliki akses ke langganan Anda.
4. Kembali ke VS Code. Nama akun Anda akan terlihat di sudut kiri bawah.

#### Opsi 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### Opsi 3: Service Principal (Enterprise/CI)
Untuk lingkungan terkunci atau CI/CD, atur variabel lingkungan ini di berkas `.env` :
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Cara kerja `DefaultAzureCredential` berfungsi:** Fitur ini mencoba variabel lingkungan terlebih dahulu, lalu identitas terkelola, kemudian masuk VS Code, lalu Azure CLI - dan menggunakan metode pertama yang berhasil. Lihat [dokumentasi rantai kredensial](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Instal: `winget install microsoft.azd` (Windows) atau lihat [dokumentasi penginstalan](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Verifikasi: `azd version`
3. Masuk: `azd auth login`

### Docker Desktop (opsional)

Docker hanya diperlukan jika Anda ingin membuat kontainer secara lokal. Ekstensi Foundry menangani pembuatan secara otomatis selama penerapan.

1. Instal dari [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Verifikasi: `docker info`

### Langganan Azure & RBAC

1. Masuk di [portal.azure.com](https://portal.azure.com).
2. Buka **Subscriptions** dan pastikan setidaknya satu berstatus **Active**.
3. Catat **Subscription ID** Anda - Anda akan membutuhkannya di Modul 01.

![Panel Subscriptions di Azure Portal yang menampilkan langganan aktif dengan Subscription ID](../../../../../translated_images/id/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### Tabel Skenario RBAC

[Hosted Agent](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) memerlukan izin **tindakan data** yang tidak disertakan dalam peran Azure standar `Owner` dan `Contributor` peran **tidak** sertakan. Gunakan tabel di bawah untuk menentukan peran yang Anda perlukan:

| Skenario | Peran yang diperlukan | Tempat menetapkannya |
|----------|---------------|----------------------|
| Buat proyek Foundry baru | **Azure AI Owner** pada sumber daya Foundry | Sumber daya Foundry di Azure Portal |
| Terapkan ke proyek yang sudah ada (sumber daya baru) | **Azure AI Owner** + **Contributor** pada langganan | Langganan + sumber daya Foundry |
| Terapkan ke proyek yang telah dikonfigurasi sepenuhnya | **Reader** pada akun + **Azure AI User** pada proyek | Akun + Proyek di Azure Portal |
| Pengujian lokal saja (tanpa penerapan) | **Azure AI User** pada proyek | Proyek di Azure Portal |

> **Poin penting:** Peran Azure `Owner` dan `Contributor` hanya mencakup izin *manajemen* izin (operasi ARM). Anda memerlukan [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (atau yang lebih tinggi) untuk *tindakan data* seperti `agents/write` yang diperlukan untuk membuat dan menerapkan agen.

## Hubungkan atau buat proyek Foundry

![Perintah Foundry Toolkit di Command Palette VS Code](../../../../../translated_images/id/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Tekan `Ctrl+Shift+P` → ketik **Foundry Toolkit: Create Project** → pilih perintah tersebut.
2. Pilih **langganan Azure Anda** dari menu tarik-turun.
3. Pilih atau buat **grup sumber daya** (misalnya, `rg-hosted-agents-workshop`).
4. Pilih **wilayah** yang mendukung hosted agents: `East US`, `West US 2`, atau `Sweden Central`. Lihat [ketersediaan wilayah](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Masukkan nama proyek (misalnya, `workshop-agents`).
6. Tunggu 2–5 menit hingga penyediaan selesai. Notifikasi progres akan muncul di VS Code.
7. Setelah selesai, proyek Anda akan muncul di bilah sisi **Foundry Toolkit** di bagian **My Resources**.

![Bilah sisi Foundry Toolkit yang menampilkan proyek di bawah My Resources dengan node Models dan Agents](../../../../../translated_images/id/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Terapkan model & tetapkan RBAC

Agen yang di-host memerlukan model AI untuk menghasilkan respons.

#### Matriks Pemilihan Model
Sesuai kebutuhan, Anda dapat memilih dari berbagai tingkatan model:

| Model | Cocok untuk | Biaya | Catatan |
|-------|----------|------|-------|
| `gpt-4.1` | Respons berkualitas tinggi dan bernuansa | Lebih tinggi | Hasil terbaik, disarankan untuk pengujian akhir |
| `gpt-4.1-mini/gpt-5-mini` | Iterasi cepat, biaya lebih rendah | Lebih rendah | Cocok untuk pengembangan lokakarya dan pengujian cepat |
| `gpt-4.1-nano` | Tugas ringan | Terendah | Paling hemat biaya, tetapi responsnya lebih sederhana |

1. Tekan `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (atau klik **Model Catalog** di bilah sisi, di bagian **Developer Tools** → **Discover**).
2. Cari **gpt-4.1** di katalog.
3. Temukan **OpenAI GPT-4.1-mini** (atau `gpt-5-mini` untuk kualitas lebih baik) dan klik **Deploy**.

![Katalog Model yang menampilkan model gpt-4.1 yang tersedia untuk diterapkan ke Microsoft Foundry](../../../../../translated_images/id/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. Dalam konfigurasi penerapan:
   - **Nama penerapan:** Biarkan nama default atau masukkan nama khusus. **Ingat nama ini.**
   - **Target:** Pilih **Deploy to Foundry Toolkit** → pilih proyek Anda.
5. Klik **Deploy** dan tunggu 1–3 menit.

> **Rekomendasi:** Gunakan `gpt-4.1-mini/gpt-5-mini` untuk lokakarya - cepat, terjangkau, dan memberikan hasil yang baik.

### Catat nilai Anda

Setelah penerapan, catat dua nilai ini (Anda akan membutuhkannya di Modul 03):

| Nilai | Lokasi menemukannya |
|-------|-----------------|
| **Endpoint proyek** | Klik proyek Anda di bilah sisi → tampilan detail menampilkan URL (misalnya, `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Nama penerapan model** | Luaskan proyek → **Models** → nama di samping model yang Anda terapkan (misalnya, `gpt-4.1-mini/gpt-5-mini`) |

### Tetapkan peran RBAC

> ⚠️ **Langkah ini paling sering terlewat.** Tanpa peran yang benar, penerapan di Modul 05 akan gagal.

#### Peran apa yang saya perlukan?
Bergantung pada skenario Anda, diperlukan kombinasi peran berikut:

| Skenario | Peran yang diperlukan | Tempat menetapkannya |
|----------|---------------|----------------------|
| Buat proyek Foundry baru | **Azure AI Owner** pada sumber daya Foundry | Sumber daya Foundry di Azure Portal |
| Terapkan ke proyek yang sudah ada (sumber daya baru) | **Azure AI Owner** + **Contributor** pada langganan | Langganan + sumber daya Foundry |
| Terapkan ke proyek yang telah dikonfigurasi sepenuhnya | **Reader** pada akun + **Azure AI User** pada proyek | Akun + Proyek di Azure Portal |

**Poin penting:** Peran Azure `Owner` dan `Contributor` hanya mencakup izin *manajemen* izin. Anda memerlukan **Azure AI User** (atau yang lebih tinggi) untuk *tindakan data* seperti `agents/write` yang diperlukan untuk membuat dan menerapkan agen.

1. Buka [portal.azure.com](https://portal.azure.com).
2. Cari **nama proyek Foundry Anda** → klik hasil dengan tipe **"Foundry Toolkit project"** (BUKAN akun induk).
3. Klik **Access control (IAM)** di navigasi kiri.
4. Klik **+ Add** → **Add role assignment**.
5. **tab Role:** Cari **Azure AI User**, pilih peran tersebut, lalu klik **Next**.
6. **tab Members:** Pilih **User, group, or service principal** → klik **+ Select members** → temukan dan pilih akun Anda → klik **Select**.
7. Klik **Review + assign** → **Review + assign** sekali lagi.
8. **Tunggu 1–2 menit** agar perubahan diterapkan.

> **Alasan peran ini diperlukan?** Peran Azure `Owner`/`Contributor` hanya memberikan izin manajemen. Peran **Azure AI User** memberikan `agents/write` tindakan data yang diperlukan untuk membuat dan menerapkan agen. Lihat [dokumentasi RBAC Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Halaman Access Control IAM Azure Portal yang menampilkan penetapan peran Azure AI User](../../../../../translated_images/id/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ Jalur B - Lokal / tingkat gratis (tidak memerlukan langganan Azure)</strong></summary>

### Foundry Local

Foundry Local memungkinkan Anda menjalankan model AI di komputer sendiri - tanpa memerlukan akun cloud. Anda dapat mengakses model Foundry Local menggunakan Foundry Toolkit melalui katalog model sebagai berikut:

1. Buka ekstensi Foundry Toolkit.
2. Di navigasi Foundry Toolkit, buka **Developer Tools** > dan pilih **Model Catalog**
3. Di jendela baru, pilih **local** dari bilah navigasi. 
4. Gulir ke bawah ke **Phi 4 Mini,** lalu klik **tombol tambah** jendela pop-up akan muncul yang menunjukkan bahwa model sedang diunduh.
5. Setelah model diunduh, Anda dapat melanjutkan ke langkah berikutnya.

</details>

### ✅ Pemeriksaan


- [ ] `Ctrl+Shift+P` → "Foundry Toolkit" menampilkan perintah yang tersedia
- [ ] Ekstensi Foundry Toolkit terinstal dan bilah sisi dimuat tanpa kesalahan
- [ ] VS Code terbuka dan berjalan dengan benar
- [ ] `python --version` menampilkan versi 3.12+
- [ ] Ikon Foundry Toolkit terlihat di Activity Bar VS Code
- [ ] **Jalur A:** `az login` berhasil, langganan berstatus Active
- [ ] **Jalur B:** Foundry Local sedang berjalan (`foundry local status`)
- [ ] **Jalur A:** Proyek Foundry terlihat di bilah sisi, model telah diterapkan, peran Azure AI User telah ditetapkan
- [ ] **Jalur B:** Foundry Local berjalan dengan sebuah model
- [ ] Anda telah mencatat **endpoint** dan **nama penerapan model**



**Sebelumnya:** [00 - Prasyarat](00-prerequisites.md) · **Berikutnya:** [02 - Buat Hosted Agent →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Penafian**:
Dokumen ini telah diterjemahkan menggunakan layanan terjemahan AI [Co-op Translator](https://github.com/Azure/co-op-translator). Meskipun kami berupaya untuk mencapai akurasi, harap diketahui bahwa terjemahan otomatis mungkin mengandung kesalahan atau ketidakakuratan. Dokumen asli dalam bahasa aslinya harus dianggap sebagai sumber yang sah. Untuk informasi penting, disarankan menggunakan terjemahan profesional oleh manusia. Kami tidak bertanggung jawab atas kesalahpahaman atau penafsiran yang keliru yang timbul dari penggunaan terjemahan ini.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->