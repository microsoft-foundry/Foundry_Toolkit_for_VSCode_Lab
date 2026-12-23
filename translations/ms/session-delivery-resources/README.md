# Cara menyampaikan sesi ini

Terima kasih kerana menyampaikan sesi ini!

Sebelum menyampaikan bengkel, sila:

1. Baca keseluruhan dokumen ini dan semua sumber yang disertakan.
2. Tonton rakaman penyampaian sesi dan panduan menyeluruh bengkel dari awal hingga akhir.
3. Ikuti kedua-dua makmal praktikal dari awal hingga akhir pada mesin anda sendiri **sekurang-kurangnya sekali** sebelum acara.
4. Sahkan projek Microsoft Foundry, penggunaan model dan kuota anda.
5. Hubungi penyelenggara jika ada perkara yang tidak jelas.

---

## Ringkasan fail

| Sumber                      | Pautan                                                                             | Perihalan                                                                                |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| Dek slaid bengkel           | [Dek Bengkel](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                               | Slaid pembentangan untuk bengkel ini, berserta nota pembentang dan video demo terbenam        |
| Rakaman penyampaian sesi    | _Akan disediakan oleh penyelenggara_                                               | Rakaman pengenalan bengkel dan ulasan slaid                                              |
| Rakaman bengkel dari awal hingga akhir | _Akan disediakan oleh penyelenggara_                                               | Rakaman kedua-dua makmal dari awal hingga akhir, dari perspektif peserta                              |
| Dokumentasi bengkel        | [Repositori](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab) | Repositori sumber, README makmal dan modul langkah demi langkah                                       |
| Makmal 01 - ejen tunggal         | [Makmal 01](../workshop/lab01-single-agent/README.md)                               | Makmal praktikal: bina, uji dan gunakan *Jelaskan Seperti Saya Seorang Eksekutif* ejen terhos     |
| Makmal 02 - aliran kerja berbilang ejen | [Makmal 02](../workshop/lab02-multi-agent/README.md)                                | Makmal praktikal: bina aliran kerja 4 ejen *Penilai Padanan Resume dengan Pekerjaan* berbilang ejen                     |
| Demo 1: Ejen Eksekutif             | [Ejen Lab01](../../../workshop/lab01-single-agent/agent)                                              | Demo Makmal 01: terjemahkan jargon teknikal kepada ringkasan eksekutif                          |
| Demo 2: Penilai Padanan Resume dengan Pekerjaan | [PersonalCareerCopilot](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | Demo Makmal 02: aliran kerja 4 ejen yang menilai padanan resume-pekerjaan dan menjana cadangan     |

> **Nota untuk jurulatih:** Pautan dek slaid dan video akan ditambahkan sebaik sahaja rakaman diterbitkan. Sementara itu, hubungi penyelenggara (lihat [Kenalan](#contacts)) untuk mendapatkan aset terkini.

---

## Bermula

Bengkel ini mengajar pembangun cara membina, menguji dan menggunakan ejen AI kepada **Microsoft Foundry Agent Service** sebagai **Hosted Agents** sepenuhnya daripada VS Code, menggunakan sambungan **Microsoft Foundry Toolkit** .

Bengkel ini dibahagikan kepada beberapa bahagian, termasuk slaid, **2 demo langsung**, dan **2 makmal praktikal**.

### Tempoh

#### Penyampaian penuh (kira-kira 2 jam)

| Masa            | Perihalan                                                          |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | Pengenalan: ejen terhos, Foundry Agent Service dan kit alat         |
| 10:00 - 20:00   | Demo: Ejen Eksekutif dari awal hingga akhir                                     |
| 20:00 - 60:00   | Makmal 01 - ejen tunggal (bina, uji secara setempat, gunakan, taman permainan)     |
| 60:00 - 110:00  | Makmal 02 - aliran kerja berbilang ejen (Penilai Padanan Resume dengan Pekerjaan)         |
| 110:00 - 120:00 | Rumusan, soal jawab dan sumber pembelajaran lanjutan                       |

#### Penyampaian ringkas (kira-kira 75 minit)

| Masa          | Perihalan                                                  |
|---------------|--------------------------------------------------------------|
| 0:00 - 10:00  | Pengenalan dan gambaran keseluruhan                                           |
| 10:00 - 20:00 | Demo: Ejen Eksekutif                                        |
| 20:00 - 70:00 | Makmal 01 sahaja (arahkan peserta ke Makmal 02 untuk pembelajaran kendiri)        |
| 70:00 - 75:00 | Rumusan dan soal jawab                                              |

### Persediaan

| Sumber                       | Pautan                                                                                          | Perihalan                                       |
|--------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| Dokumentasi bengkel         | [Repositori](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)             | Dokumentasi dan sumber bengkel                 |
| Arahan Makmal 01            | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                | Makmal praktikal: ejen terhos tunggal                 |
| Arahan Makmal 02            | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                  | Makmal praktikal: aliran kerja berbilang ejen                |
| Senarai semak prasyarat        | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                | Alat, akaun dan akses Azure yang diperlukan        |
| Panduan mula pantas ejen terhos (azd) | [Ketahui](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | Panduan mula pantas rasmi untuk menggunakan ejen terhos dengan `azd` |
| Ketersediaan rantau ejen terhos | [Ketahui](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | Rantau yang disokong untuk ejen terhos (pratonton)     |

### Prasyarat jurulatih

Sebelum menyampaikan sesi, pastikan anda mempunyai:

- Langganan **Azure** dengan kebenaran untuk mencipta sumber (Pemilik atau Penyumbang pada kumpulan sumber).
- Akses kepada projek **Microsoft Foundry** di [rantau yang menyokong ejen terhos](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- Kuota untuk **gpt-4.1** (atau **gpt-4.1-mini**) dalam projek Foundry anda.
- Alat berikut telah dipasang:
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [Sambungan Microsoft Foundry Toolkit](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (Pilihan)
  - Python 3.12 atau lebih baharu

Jalankan [Panduan mula pantas ejen terhos dengan `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) sekurang-kurangnya sekali sebelum penyampaian supaya anda mempunyai projek Foundry, penggunaan model dan Azure Container Registry yang telah disahkan untuk dirujuk jika peserta menghadapi masalah.

---

## Ulasan slaid

Dek ini mengikut aliran yang sama seperti makmal. Cadangan perkara untuk dibincangkan bagi setiap bahagian:

| Bahagian                     | Mesej utama                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| Tajuk dan agenda            | Bentangkan bengkel ini sebagai *VS Code ke Foundry* tanpa perlu bertukar portal.                                |
| Mengapa ejen terhos?          | Persekitaran masa jalan terurus, penggunaan berasaskan ACR, `/responses` API serasi OpenAI, dengan skop kepada projek Foundry.        |
| Rajah seni bina        | Telusuri [seni bina README](../README.md#architecture): rangka, Inspector, ACR, Agent Service.   |
| Anatomi ejen terhos   | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` - fungsi setiap fail.                              |
| Demo langsung: Ejen Eksekutif  | Beralih ke VS Code dan jalankan [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) demo dari awal hingga akhir (lihat [Demo 1](#demo-1-executive-agent)). |
| Demo langsung: Penilai Padanan Resume dengan Pekerjaan | Beralih ke VS Code dan jalankan [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) demo 4 ejen (lihat [Demo 2](#demo-2-resume-to-job-fit-evaluator)). |
| Penerangan ringkas Makmal 01                | Serahkan kepada peserta. Tunjukkan [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md). |
| Corak berbilang ejen        | Berjujukan berbanding serentak berbanding serah tugas - gambaran awal sebelum Makmal 02 bermula.                                           |
| Penerangan ringkas Makmal 02                | Serahkan kepada peserta. Tunjukkan [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md). |
| Rumusan dan sumber       | Pautan pembelajaran lanjutan daripada bahagian [Sumber tambahan](#additional-resources) .                      |

---

## Demo

Dua demo langsung disertakan dalam penyampaian. Peruntukkan 10 minit untuk setiap satu.

| Demo | Makmal | Fail | Perkara untuk ditunjukkan |
|------|-----|-------|--------------|
| Ejen Eksekutif | Makmal 01 | [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | Ejen terhos tunggal; terjemahkan jargon teknikal kepada ringkasan eksekutif |
| Penilai Padanan Resume dengan Pekerjaan | Makmal 02 | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | Orkestrasi 4 ejen; nilai padanan resume-pekerjaan dan jana cadangan |

### Demo 1: Ejen Eksekutif

Ejen kendiri dalam [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent). Gunakan ini sebagai demo 10 minit sebelum Makmal 01.

1. Buka [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) dan telusuri takrif ejen (gesaan sistem, model, rangka kerja).
2. Tekan `F5` untuk melancarkan **Agent Inspector** secara setempat.
3. Tampal gesaan contoh daripada [README](../README.md#see-it-in-action) dan tunjukkan respons ringkasan eksekutif.
4. Tunjukkan [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) dan [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) untuk menerangkan artifak penggunaan.
5. Tunjukkan aliran penggunaan (binaan Docker, tolakan ACR, penciptaan ejen terhos) tanpa menunggu sehingga selesai.

### Demo 2: Penilai Padanan Resume dengan Pekerjaan

Aliran kerja 4 ejen dalam [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot). Gunakan ini sebagai demo 10 minit sebelum Makmal 02.

1. Buka [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) dan tunjukkan cara keempat-empat ejen disambungkan dalam orkestrasi berjujukan.
2. Tekan `F5` untuk melancarkan **Agent Inspector** bagi aliran kerja berbilang ejen.
3. Tampal huraian kerja ringkas dan resume contoh dalam sembang Inspector.
4. Telusuri saluran paip empat ejen: penghuraian resume, pengekstrak keperluan kerja, pemarkah kesesuaian dan penulis cadangan.
5. Tunjukkan cara output setiap subejen menjadi konteks bagi ejen seterusnya, sambil menyerlahkan corak serah tugas.
6. Tunjukkan [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) untuk membandingkannya dengan versi ejen tunggal yang setara daripada Demo 1.

---

## Petua penyampaian

- **Tetapkan jangkaan lebih awal.** Ejen terhos masih dalam pratonton - maklumkan had rantau dan kuota lebih awal supaya peserta tidak terkejut di tengah-tengah makmal.
- **Jalankan tugasan prasyarat dahulu.** Kedua-dua makmal disertakan dengan tugasan `Validate prerequisites` VS Code - minta peserta menjalankannya sebelum menulis sebarang kod.
- **Pastikan Agent Inspector sentiasa kelihatan.** Kebanyakan detik "aha" berlaku apabila peserta melihat `/responses` perjalanan pergi balik setempat berfungsi.
- **Sediakan projek sandaran.** Jika projek Foundry peserta mencapai had kuota, kongsikan projek yang telah disediakan terlebih dahulu untuk langkah penggunaan dan bukannya menghalang seluruh kumpulan.
- **Pasangkan peserta.** Makmal 02 (berbilang ejen) jauh lebih mudah apabila peserta boleh membincangkan orkestrasi dengan rakan.
- **Gunakan modul dokumen sebagai titik semakan.** Folder `docs/` bagi setiap makmal dibahagikan kepada modul bernombor - gunakan modul tersebut sebagai titik jeda yang sesuai.
- **Tarik imej Docker asas lebih awal** pada mesin makmal yang dikongsi untuk mengelakkan had kadar registry.

---

## Penyelesaian masalah semasa penyampaian

| Gejala                                      | Perkara pertama untuk dicuba                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Agent Inspector tidak dapat menyambung               | Pastikan port `8088` tersedia dan `Run Agent HTTP Server` tugasan sedang berjalan.               |
| Penyahpepijat gagal dilampirkan                     | Pastikan port `5679` tersedia; mulakan semula VS Code jika `debugpy` sudah terikat.                           |
| `azd up` gagal dengan ralat pengesahan               | Jalankan `az login` dan `azd auth login`, pastikan penyewa yang betul dipilih.                              |
| Penggunaan tersekat pada tolakan ACR                 | Pastikan Docker Desktop berjalan dan pengguna mempunyai `AcrPush` pada registry.                              |
| Model memulangkan 404 / deployment-not-found     | Nama penggunaan model dalam `agent.yaml` mesti sepadan dengan penggunaan dalam projek Foundry.              |
| Ejen terhos tersekat dalam `Provisioning`         | Sahkan rantau projek [menyokong ejen terhos](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) dan kuota tersedia. |
| Taman permainan memulangkan 401                       | Sahkan semula sambungan Foundry daripada bar aktiviti VS Code.                                     |

Untuk panduan yang lebih mendalam, setiap makmal disertakan dengan `08-troubleshooting.md` dokumennya sendiri - arahkan peserta ke sana:

- Makmal 01: [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- Makmal 02: [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## Menyesuaikan sesi ini

Anda dialu-alukan untuk menyesuaikan bengkel ini mengikut peserta anda. Variasi yang lazim:

- **Peserta bahagian belakang:** luangkan lebih banyak masa pada `agent.yaml`, Docker dan ACR; pendekkan demo taman permainan.
- **Peserta pembangun rakyat:** kekal dalam UI sambungan Foundry untuk penjanaan rangka; kurangkan langkah CLI.
- **Slot 60 minit satu sesi:** sampaikan pengenalan, demo dan Makmal 01 sahaja.
- **Khusus bengkel (tanpa slaid) format:** buka kedua-dua README makmal dan gunakannya sebagai skrip utama.

Jika anda mengembangkan makmal, sila sumbangkan perubahan tersebut semula melalui PR supaya jurulatih lain turut mendapat manfaat.

---

## Sumber tambahan

- [Dokumentasi Microsoft Foundry](https://learn.microsoft.com/azure/ai-foundry/)
- [Gambaran keseluruhan ejen yang dihoskan](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [Panduan ringkas: sebarkan ejen dihoskan pertama anda (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [Sebarkan ejen yang dihoskan (panduan)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [Microsoft Foundry Toolkit untuk VS Code](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## Kenalan

Jika anda mempunyai soalan tentang penyampaian sesi ini, sila buka isu dalam [repositori bengkel](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) dan tandakan penyelenggara.

| Peranan                | Nama           | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| Penyelenggara / kenalan| Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Penafian**:
Dokumen ini telah diterjemahkan menggunakan perkhidmatan terjemahan AI [Co-op Translator](https://github.com/Azure/co-op-translator). Walaupun kami berusaha untuk ketepatan, sila ambil maklum bahawa terjemahan automatik mungkin mengandungi kesilapan atau ketidaktepatan. Dokumen asal dalam bahasa asalnya harus dianggap sebagai sumber yang sahih. Untuk maklumat penting, terjemahan oleh manusia profesional adalah disyorkan. Kami tidak bertanggungjawab terhadap sebarang salah faham atau salah tafsir yang timbul daripada penggunaan terjemahan ini.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->