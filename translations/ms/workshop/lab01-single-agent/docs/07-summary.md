# Modul 7 - Ringkasan & Langkah Seterusnya

⏱️ ~5 min

**Tahniah!** Anda telah membina, menguji dan (jika dalam Laluan A) melancarkan ejen AI terhos menggunakan Microsoft Foundry dan Foundry Toolkit untuk VS Code.

---

## Perkara yang anda bina

Ejen **"Terangkan Seolah-olah Saya Seorang Eksekutif"** yang:
- Menerima laporan insiden teknikal atau kemas kini operasi melalui HTTP (`POST /responses`)
- Menterjemahkannya kepada ringkasan eksekutif dalam bahasa mudah
- Mengikuti format output berstruktur (Perkara yang berlaku / Kesan terhadap perniagaan / Langkah seterusnya)
- Menolak permintaan di luar topik dan percubaan suntikan prompt
- Berjalan sebagai ejen terhos berbekas dalam Microsoft Foundry Agent Service

---

## Konsep utama yang dipelajari

| Konsep | Perkara yang anda praktikkan |
|---------|-------------------|
| **Seni bina Agent Framework** | `FoundryChatClient` → `Agent` → `ResponsesHostServer` saluran paip |
| **Kitar hayat Ejen Terhos** | Rangka → Konfigurasikan → Uji secara setempat → Sebarkan → Sahkan dalam awan |
| **Kejuruteraan prompt sistem** | Peranan, khalayak, format output, peraturan, kekangan keselamatan dan contoh |
| **Perbezaan setempat dengan terhos** | Identiti (kelayakan peribadi berbanding identiti terurus), titik akhir, laluan rangkaian |
| **Sempadan keselamatan** | Pertahanan terhadap suntikan prompt, pematuhan peranan dan pengendalian kes pinggir secara berhemah |
| **Aliran kerja Foundry Toolkit** | Penciptaan projek, penggunaan model, rangka ejen, Agent Inspector, penyebaran dengan satu klik |

---

## Perkara yang telah anda selesaikan

### Laluan A (Langganan Foundry)

- [x] Menyediakan Foundry Toolkit dan mencipta projek Foundry dengan model yang telah digunakan
- [x] Membina rangka ejen terhos dengan struktur projek yang dijana secara automatik
- [x] Menulis arahan ejen berstruktur dengan peraturan keselamatan
- [x] Menguji secara setempat dengan 3 senario berfungsi (Agent Inspector)
- [x] Menyebarkan ke Foundry Agent Service (berbekas)
- [x] Mengesahkan dalam taman permainan awan dengan 4 ujian keselamatan/kes pinggir

### Laluan B (Foundry Local)

- [x] Menyediakan Foundry Toolkit dengan titik akhir model setempat
- [x] Membina rangka projek ejen terhos
- [x] Menulis arahan ejen berstruktur dengan peraturan keselamatan
- [x] Menguji secara setempat dengan 3 senario berfungsi
- [x] Mengesahkan tingkah laku ejen tanpa memerlukan sumber awan

---

## Langkah seterusnya

### Teruskan pembelajaran

| Sumber | Penerangan |
|----------|-------------|
| **[Makmal 02 - Orkestrasi Berbilang Ejen](../../lab02-multi-agent/docs/README.md)** | Bina aliran kerja 4 ejen (Resume → Penilai Kesesuaian Kerja) dengan corak orkestrasi |
| **[Tambahkan alat pada ejen anda](https://learn.microsoft.com/azure/foundry/agents/concepts/tool-catalog)** | Sambungkan API, pangkalan data atau fungsi tersuai melalui Tool Catalog |
| **[Tambahkan pengetahuan (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Asaskan ejen anda dengan dokumen, stor vektor atau carian Bing |
| **[Dokumentasi Microsoft Foundry](https://learn.microsoft.com/azure/foundry/)** | Rujukan platform penuh |
| **[Rujukan SDK Agent Framework](https://learn.microsoft.com/agent-framework/)** | Dokumentasi API untuk `agent-framework` pakej |
| **[Foundry Toolkit - Apa yang Baharu](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Nota keluaran sambungan dan log perubahan |

### Idea untuk mengembangkan ejen anda

- **Tambahkan alat tarikh** - Benarkan ejen menyertakan konteks "setakat hari ini" dalam ringkasan
- **Sambungkan ke pangkalan data insiden** - Dapatkan butiran insiden sebenar melalui fungsi alat
- **Tambahkan alat pembumian Bing** - Benarkan ejen mencari berita terkini untuk konteks tambahan
- **Cuba model yang berbeza** - Bandingkan `gpt-4.1` dengan `gpt-4.1-mini` kualiti output
- **Nilai dengan Foundry** - Gunakan ciri Penilaian untuk mengukur kualiti ejen pada skala besar

### Untuk pengguna Laluan B: Naik taraf kepada penyebaran awan

Apabila anda bersedia untuk menyebarkan ke awan:
1. Dapatkan langganan Azure ([azure.microsoft.com/percuma](https://azure.microsoft.com/free/))
2. Selesaikan [Modul 01, Persediaan](01-setup.md#step-2-set-up-based-on-your-access) (cipta projek, gunakan model, tetapkan RBAC)
3. Kemas kini `.env` dengan titik akhir projek Foundry dan nama penggunaan model
4. Teruskan dari [Modul 05 - Sebarkan ke Foundry](05-deploy-to-foundry.md)

---

## Bersihkan sumber (pilihan)

Jika anda ingin mengalih keluar sumber Azure yang dicipta semasa bengkel ini:

### Pilihan 1: Padamkan kumpulan sumber (mengalih keluar semuanya)

```bash
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### Pilihan 2: Padamkan ejen terhos sahaja

1. Buka [ai.azure.com](https://ai.azure.com) → projek anda → **Bina** → **Ejen**.
2. Klik ejen anda → klik **Padam**.

### Pilihan 3: Padamkan penggunaan model

1. Dalam bar sisi Foundry, kembangkan projek anda → **Model**.
2. Klik kanan penggunaan model → **Padam**.

> **Nota kos:** Ejen terhos hanya dikenakan kos semasa berjalan. Jika anda menghentikan atau memadamkan ejen, tiada caj berterusan. Penggunaan model mungkin dikenakan sedikit caj untuk kapasiti terpelihara - padamkannya jika anda sudah selesai.

---

**Sebelumnya:** [06 - Sahkan dalam Playground](06-verify-in-playground.md) · **Seterusnya:** [08 - Penyelesaian masalah (Rujukan) →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Penafian**:
Dokumen ini telah diterjemahkan menggunakan perkhidmatan terjemahan AI [Co-op Translator](https://github.com/Azure/co-op-translator). Walaupun kami berusaha untuk ketepatan, sila ambil maklum bahawa terjemahan automatik mungkin mengandungi kesilapan atau ketidaktepatan. Dokumen asal dalam bahasa asalnya harus dianggap sebagai sumber yang sahih. Untuk maklumat penting, terjemahan oleh manusia profesional adalah disyorkan. Kami tidak bertanggungjawab terhadap sebarang salah faham atau salah tafsir yang timbul daripada penggunaan terjemahan ini.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->