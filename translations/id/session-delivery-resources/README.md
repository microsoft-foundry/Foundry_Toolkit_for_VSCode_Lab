# Cara menyampaikan sesi ini

Terima kasih telah menyampaikan sesi ini!

Sebelum menyampaikan lokakarya, harap:

1. Baca dokumen ini dan semua sumber daya yang disertakan hingga tuntas.
2. Tonton rekaman penyampaian sesi dan panduan menyeluruh lokakarya dari awal hingga akhir.
3. Jalankan kedua lab praktik dari awal hingga akhir di komputer Anda sendiri **setidaknya sekali** sebelum acara.
4. Validasi proyek Microsoft Foundry, deployment model, dan kuota Anda.
5. Hubungi pengelola jika ada yang kurang jelas.

---

## Ringkasan file

| Sumber daya                      | Tautan                                                                             | Deskripsi                                                                                |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| Dek presentasi lokakarya           | [Dek Lokakarya](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                               | Slide presentasi untuk lokakarya ini, lengkap dengan catatan presenter dan video demo yang disematkan        |
| Rekaman penyampaian sesi    | _Akan disediakan oleh pengelola_                                               | Rekaman pengantar lokakarya dan panduan slide                                              |
| Rekaman lokakarya dari awal hingga akhir | _Akan disediakan oleh pengelola_                                               | Rekaman kedua lab dari awal hingga akhir, dari sudut pandang peserta                              |
| Dokumentasi lokakarya        | [Repositori](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab) | Repositori sumber, README lab, dan modul langkah demi langkah                                       |
| Lab 01 - agen tunggal         | [Lab 01](../workshop/lab01-single-agent/README.md)                               | Lab praktik: buat, uji, dan deploy *Jelaskan Seperti Saya Seorang Eksekutif* agen yang di-host     |
| Lab 02 - alur kerja multi-agen | [Lab 02](../workshop/lab02-multi-agent/README.md)                                | Lab praktik: buat alur kerja 4 agen *Evaluator Kecocokan Resume dengan Pekerjaan* alur kerja                     |
| Demo 1: Agen Eksekutif             | [agen Lab01](../../../workshop/lab01-single-agent/agent)                                              | Demo Lab 01: terjemahkan jargon teknis menjadi ringkasan eksekutif                          |
| Demo 2: Evaluator Kecocokan Resume dengan Pekerjaan | [PersonalCareerCopilot](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | Demo Lab 02: alur kerja 4 agen yang menilai kecocokan resume dengan pekerjaan dan menghasilkan rekomendasi     |

> **Catatan untuk pelatih:** Tautan dek slide dan video akan ditambahkan setelah rekaman dipublikasikan. Sementara itu, hubungi pengelola (lihat [Kontak](#contacts)) untuk mendapatkan aset terbaru.

---

## Memulai

Lokakarya ini mengajarkan developer cara membuat, menguji, dan men-deploy agen AI ke **Microsoft Foundry Agent Service** sebagai **Hosted Agents** sepenuhnya dari VS Code, menggunakan ekstensi **Microsoft Foundry Toolkit** .

Lokakarya ini dibagi menjadi beberapa bagian, termasuk slide, **2 demo langsung**, dan **2 lab praktik**.

### Durasi

#### Penyampaian lengkap (sekitar 2 jam)

| Waktu            | Deskripsi                                                          |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | Pengantar: hosted agents, Foundry Agent Service, dan toolkit         |
| 10:00 - 20:00   | Demo: Agen Eksekutif dari awal hingga akhir                                     |
| 20:00 - 60:00   | Lab 01 - agen tunggal (membuat, menguji secara lokal, men-deploy, playground)     |
| 60:00 - 110:00  | Lab 02 - alur kerja multi-agen (Evaluator Kecocokan Resume dengan Pekerjaan)         |
| 110:00 - 120:00 | Penutup, tanya jawab, dan sumber belajar lanjutan                       |

#### Penyampaian singkat (sekitar 75 menit)

| Waktu          | Deskripsi                                                  |
|---------------|--------------------------------------------------------------|
| 0:00 - 10:00  | Pengantar dan tinjauan umum                                           |
| 10:00 - 20:00 | Demo: Agen Eksekutif                                        |
| 20:00 - 70:00 | Lab 01 saja (arahkan peserta ke Lab 02 untuk dikerjakan secara mandiri)        |
| 70:00 - 75:00 | Penutup dan tanya jawab                                              |

### Persiapan

| Sumber daya                       | Tautan                                                                                          | Deskripsi                                       |
|--------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| Dokumentasi lokakarya         | [Repositori](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)             | Dokumentasi lokakarya dan sumber                 |
| Petunjuk Lab 01            | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                | Lab praktik: satu agen yang di-host                 |
| Petunjuk Lab 02            | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                  | Lab praktik: alur kerja multi-agen                |
| Daftar periksa prasyarat        | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                | Alat, akun, dan akses Azure yang diperlukan        |
| Panduan cepat hosted agents (azd) | [Pelajari](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | Panduan cepat resmi untuk men-deploy agen yang di-host dengan `azd` |
| Ketersediaan wilayah hosted agents | [Pelajari](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | Wilayah yang didukung untuk hosted agents (pratinjau)     |

### Prasyarat pelatih

Sebelum menyampaikan sesi, pastikan Anda memiliki:

- Langganan **Azure** dengan izin untuk membuat sumber daya (Peran Pemilik atau Kontributor pada grup sumber daya).
- Akses ke proyek **Microsoft Foundry** di [wilayah yang mendukung hosted agents](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- Kuota untuk **gpt-4.1** (atau **gpt-4.1-mini**) di proyek Foundry Anda.
- Alat berikut telah terinstal:
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [Ekstensi Microsoft Foundry Toolkit](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (Opsional)
  - Python 3.12 atau yang lebih baru

Jalankan [panduan cepat hosted agents dengan `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) setidaknya sekali sebelum penyampaian sesi agar Anda memiliki proyek Foundry, deployment model, dan Azure Container Registry yang sudah teruji untuk dijadikan acuan jika peserta mengalami kendala.

---

## Panduan slide

Dek mengikuti alur yang sama dengan lab. Poin pembicaraan yang disarankan untuk setiap bagian:

| Bagian                     | Pesan utama                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| Judul dan agenda            | Gambarkan lokakarya sebagai proses dari *VS Code ke Foundry* tanpa perlu berpindah-pindah portal.                                |
| Mengapa hosted agents?          | Runtime terkelola, deployment berbasis ACR, API yang kompatibel dengan OpenAI, `/responses` dengan cakupan proyek Foundry.        |
| Diagram arsitektur        | Uraikan [arsitektur README](../README.md#architecture): scaffold, Inspector, ACR, Agent Service.   |
| Anatomi hosted agent   | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` - fungsi setiap file.                              |
| Demo langsung: Agen Eksekutif  | Beralih ke VS Code dan jalankan [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) demo dari awal hingga akhir (lihat [Demo 1](#demo-1-executive-agent)). |
| Demo langsung: Evaluator Kecocokan Resume dengan Pekerjaan | Beralih ke VS Code dan jalankan [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) demo 4 agen (lihat [Demo 2](#demo-2-resume-to-job-fit-evaluator)). |
| Ringkasan Lab 01                | Persilakan peserta memulai. Arahkan mereka ke [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md). |
| Pola multi-agen        | Berurutan vs serentak vs serah terima - tinjau sekilas sebelum Lab 02 dimulai.                                           |
| Ringkasan Lab 02                | Persilakan peserta memulai. Arahkan mereka ke [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md). |
| Penutup dan sumber daya       | Tautan untuk belajar lebih lanjut dari bagian [Sumber daya tambahan](#additional-resources) .                      |

---

## Demo

Penyampaian sesi mencakup dua demo langsung. Alokasikan masing-masing 10 menit.

| Demo | Lab | File | Hal yang ditampilkan |
|------|-----|-------|--------------|
| Agen Eksekutif | Lab 01 | [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | Satu agen yang di-host; terjemahkan jargon teknis menjadi ringkasan eksekutif |
| Evaluator Kecocokan Resume dengan Pekerjaan | Lab 02 | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | Orkestrasi 4 agen; nilai kecocokan resume dengan pekerjaan dan buat rekomendasi |

### Demo 1: Agen Eksekutif

Agen mandiri di [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent). Gunakan ini sebagai demo 10 menit sebelum Lab 01.

1. Buka [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) dan bahas definisi agen (perintah sistem, model, kerangka kerja).
2. Tekan `F5` untuk meluncurkan **Agent Inspector** secara lokal.
3. Tempelkan contoh perintah dari [README](../README.md#see-it-in-action) dan tampilkan respons ringkasan eksekutif.
4. Tampilkan [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) dan [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) untuk menjelaskan artefak deployment.
5. Peragakan alur deployment (pembuatan Docker, push ACR, pembuatan hosted agent) tanpa menunggu hingga selesai.

### Demo 2: Evaluator Kecocokan Resume dengan Pekerjaan

Alur kerja 4 agen di [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot). Gunakan ini sebagai demo 10 menit sebelum Lab 02.

1. Buka [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) dan tunjukkan cara keempat agen dihubungkan dalam orkestrasi berurutan.
2. Tekan `F5` untuk meluncurkan **Agent Inspector** untuk alur kerja multi-agen.
3. Tempelkan deskripsi pekerjaan singkat dan contoh resume di obrolan Inspector.
4. Uraikan alur empat agen: pengurai resume, pengekstrak persyaratan pekerjaan, penilai kecocokan, dan penulis rekomendasi.
5. Tunjukkan bagaimana keluaran setiap subagen menjadi konteks bagi agen berikutnya, dengan menyoroti pola serah terima.
6. Tampilkan [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) untuk membandingkannya dengan versi agen tunggal dari Demo 1.

---

## Tips penyampaian

- **Sampaikan ekspektasi sejak awal.** Hosted agents masih dalam pratinjau - jelaskan batasan wilayah dan kuota sejak awal agar peserta tidak terkejut di tengah lab.
- **Jalankan tugas prasyarat terlebih dahulu.** Kedua lab menyertakan tugas `Validate prerequisites` VS Code - minta peserta menjalankannya sebelum menulis kode apa pun.
- **Biarkan Agent Inspector tetap terlihat.** Sebagian besar momen "aha" terjadi saat peserta melihat proses bolak-balik lokal `/responses` berjalan.
- **Siapkan proyek cadangan.** Jika proyek Foundry peserta mencapai batas kuota, bagikan proyek yang sudah disiapkan untuk langkah deployment agar seluruh ruangan tidak terhambat.
- **Pasangkan peserta.** Lab 02 (multi-agen) akan jauh lebih mudah jika peserta dapat mendiskusikan orkestrasi dengan seorang rekan.
- **Gunakan modul dokumentasi sebagai titik pemeriksaan.** Folder `docs/` setiap lab dibagi menjadi beberapa modul bernomor - gunakan modul tersebut sebagai jeda alami.
- **Unduh lebih dahulu image Docker dasar** di komputer lab bersama untuk menghindari batas laju registry.

---

## Pemecahan masalah selama penyampaian sesi

| Gejala                                      | Hal pertama yang perlu dicoba                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Agent Inspector tidak dapat terhubung               | Pastikan port `8088` tersedia dan `Run Agent HTTP Server` tugas sedang berjalan.               |
| Debugger gagal terpasang                     | Periksa apakah port `5679` tersedia; mulai ulang VS Code jika `debugpy` sudah digunakan.                           |
| `azd up` gagal dengan kesalahan autentikasi               | Jalankan `az login` dan `azd auth login`, pastikan tenant yang benar dipilih.                              |
| Deployment macet saat push ACR                 | Pastikan Docker Desktop berjalan dan pengguna memiliki `AcrPush` izin pada registry.                              |
| Model menampilkan 404 / deployment-not-found     | Nama deployment model di `agent.yaml` harus sama dengan deployment di proyek Foundry.              |
| Hosted agent macet di `Provisioning`         | Pastikan wilayah proyek [mendukung hosted agents](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) dan kuota tersedia. |
| Playground menampilkan 401                       | Autentikasi ulang ekstensi Foundry dari bilah aktivitas VS Code.                                     |

Untuk panduan lebih mendalam, setiap lab menyertakan `08-troubleshooting.md` dokumennya sendiri - arahkan peserta ke sana:

- Lab 01: [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- Lab 02: [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## Menyesuaikan sesi ini

Anda dapat menyesuaikan lokakarya untuk peserta Anda. Beberapa variasi umum:

- **Peserta dengan latar belakang backend:** luangkan lebih banyak waktu untuk `agent.yaml`, Docker, dan ACR; persingkat demo playground.
- **Peserta pengembang tanpa kode:** tetap gunakan UI ekstensi Foundry untuk scaffold; kurangi langkah CLI.
- **Sesi 60 menit dalam satu jalur:** sampaikan pengantar, demo, dan Lab 01 saja.
- **Khusus lokakarya (tanpa slide) format:** buka kedua README lab dan gunakan keduanya sebagai panduan utama.

Jika Anda memperluas lab, harap kontribusikan kembali perubahan tersebut melalui PR agar pelatih lain mendapat manfaat.

---

## Sumber daya tambahan

- [Dokumentasi Microsoft Foundry](https://learn.microsoft.com/azure/ai-foundry/)
- [Gambaran umum agen ter-host](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [Mulai cepat: terapkan agen ter-host pertama Anda (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [Menerapkan agen ter-host (panduan cara)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [Microsoft Foundry Toolkit for VS Code](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## Kontak

Jika Anda memiliki pertanyaan tentang penyelenggaraan sesi ini, silakan buat issue di [repositori lokakarya](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) dan tandai pengelolanya.

| Peran                | Nama           | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| Pengelola / kontak| Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Penafian**:
Dokumen ini telah diterjemahkan menggunakan layanan terjemahan AI [Co-op Translator](https://github.com/Azure/co-op-translator). Meskipun kami berupaya untuk mencapai akurasi, harap diketahui bahwa terjemahan otomatis mungkin mengandung kesalahan atau ketidakakuratan. Dokumen asli dalam bahasa aslinya harus dianggap sebagai sumber yang sah. Untuk informasi penting, disarankan menggunakan terjemahan profesional oleh manusia. Kami tidak bertanggung jawab atas kesalahpahaman atau penafsiran yang keliru yang timbul dari penggunaan terjemahan ini.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->