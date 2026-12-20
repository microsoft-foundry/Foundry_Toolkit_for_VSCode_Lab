# Modul 7 - Ringkasan & Langkah Berikutnya

⏱️ ~5 menit

**Selamat!** Anda telah membangun, menguji, dan (jika di Jalur A) men-deploy agen AI ter-host menggunakan Microsoft Foundry dan Foundry Toolkit untuk VS Code.

---

## Yang Anda bangun

Sebuah **"Jelaskan Seolah-olah Saya Seorang Eksekutif"** agen yang:
- Menerima laporan insiden teknis atau pembaruan operasional melalui HTTP (`POST /responses`)
- Menerjemahkannya menjadi ringkasan eksekutif dalam bahasa sederhana
- Mengikuti format keluaran terstruktur (Apa yang terjadi / Dampak bisnis / Langkah berikutnya)
- Menolak permintaan di luar topik dan upaya injeksi prompt
- Berjalan sebagai agen ter-host dalam kontainer di Microsoft Foundry Agent Service

---

## Konsep utama yang dipelajari

| Konsep | Yang Anda praktikkan |
|---------|-------------------|
| **Arsitektur Agent Framework** | `FoundryChatClient` → `Agent` → `ResponsesHostServer` alur |
| **Siklus hidup Hosted Agent** | Kerangka → Konfigurasi → Uji secara lokal → Deploy → Verifikasi di cloud |
| **Rekayasa prompt sistem** | Peran, audiens, format keluaran, aturan, batasan keselamatan, dan contoh |
| **Perbedaan lokal vs. ter-host** | Identitas (kredensial pribadi vs. identitas terkelola), titik akhir, jalur jaringan |
| **Batas keselamatan** | Pertahanan terhadap injeksi prompt, kepatuhan pada peran, penanganan kasus tepi secara tepat |
| **Alur kerja Foundry Toolkit** | Pembuatan proyek, deployment model, kerangka agen, Agent Inspector, deployment sekali klik |

---

## Yang telah Anda selesaikan

### Jalur A (Langganan Foundry)

- [x] Menyiapkan Foundry Toolkit dan membuat proyek Foundry dengan model yang telah di-deploy
- [x] Membuat kerangka agen ter-host dengan struktur proyek yang dibuat otomatis
- [x] Menulis instruksi agen terstruktur dengan aturan keselamatan
- [x] Menguji secara lokal dengan 3 skenario fungsional (Agent Inspector)
- [x] Men-deploy ke Foundry Agent Service (dalam kontainer)
- [x] Memverifikasi di playground cloud dengan 4 pengujian kasus tepi/keselamatan

### Jalur B (Foundry Local)

- [x] Menyiapkan Foundry Toolkit dengan titik akhir model lokal
- [x] Membuat kerangka proyek agen ter-host
- [x] Menulis instruksi agen terstruktur dengan aturan keselamatan
- [x] Menguji secara lokal dengan 3 skenario fungsional
- [x] Memvalidasi perilaku agen tanpa memerlukan sumber daya cloud

---

## Langkah berikutnya

### Lanjutkan belajar

| Sumber daya | Deskripsi |
|----------|-------------|
| **[Lab 02 - Orkestrasi Multi-Agen](../../lab02-multi-agent/docs/README.md)** | Bangun alur kerja 4 agen (Resume → Evaluator Kesesuaian Pekerjaan) dengan pola orkestrasi |
| **[Tambahkan alat ke agen Anda](https://learn.microsoft.com/azure/foundry/agents/concepts/tool-catalog)** | Hubungkan API, basis data, atau fungsi kustom melalui Tool Catalog |
| **[Tambahkan pengetahuan (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Berikan landasan pada agen Anda dengan dokumen, penyimpanan vektor, atau pencarian Bing |
| **[Dokumentasi Microsoft Foundry](https://learn.microsoft.com/azure/foundry/)** | Referensi platform lengkap |
| **[Referensi SDK Agent Framework](https://learn.microsoft.com/agent-framework/)** | Dokumentasi API untuk `agent-framework` paket |
| **[Foundry Toolkit - Yang Baru](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Catatan rilis ekstensi dan changelog |

### Ide untuk mengembangkan agen Anda

- **Tambahkan alat tanggal** - Biarkan agen menyertakan konteks "per hari ini" dalam ringkasan
- **Hubungkan ke basis data insiden** - Ambil detail insiden nyata melalui fungsi alat
- **Tambahkan alat grounding Bing** - Biarkan agen mencari berita terbaru untuk konteks tambahan
- **Coba model yang berbeda** - Bandingkan `gpt-4.1` dengan `gpt-4.1-mini` kualitas keluaran
- **Evaluasi dengan Foundry** - Gunakan fitur Evaluations untuk mengukur kualitas agen dalam skala besar

### Untuk pengguna Jalur B: Tingkatkan ke deployment cloud

Jika Anda siap men-deploy ke cloud:
1. Dapatkan langganan Azure ([azure.microsoft.com/gratis](https://azure.microsoft.com/free/))
2. Selesaikan [Modul 01, Penyiapan](01-setup.md#step-2-set-up-based-on-your-access) (buat proyek, deploy model, tetapkan RBAC)
3. Perbarui `.env` dengan titik akhir proyek Foundry dan nama deployment model
4. Lanjutkan dari [Modul 05 - Deploy ke Foundry](05-deploy-to-foundry.md)

---

## Bersihkan sumber daya (opsional)

Jika Anda ingin menghapus sumber daya Azure yang dibuat selama lokakarya ini:

### Opsi 1: Hapus grup sumber daya (menghapus semuanya)

```bash
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### Opsi 2: Hapus hanya agen ter-host

1. Buka [ai.azure.com](https://ai.azure.com) → proyek Anda → **Build** → **Agents**.
2. Klik agen Anda → klik **Delete**.

### Opsi 3: Hapus deployment model

1. Di bilah sisi Foundry, perluas proyek Anda → **Models**.
2. Klik kanan deployment model → **Delete**.

> **Catatan biaya:** Agen ter-host hanya dikenai biaya saat berjalan. Jika Anda menghentikan atau menghapus agen, tidak ada biaya berkelanjutan. Deployment model mungkin dikenai sedikit biaya untuk kapasitas yang dicadangkan — hapus jika sudah tidak digunakan.

---

**Sebelumnya:** [06 - Verifikasi di Playground](06-verify-in-playground.md) · **Berikutnya:** [08 - Pemecahan Masalah (Referensi) →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Penafian**:
Dokumen ini telah diterjemahkan menggunakan layanan terjemahan AI [Co-op Translator](https://github.com/Azure/co-op-translator). Meskipun kami berupaya untuk mencapai akurasi, harap diketahui bahwa terjemahan otomatis mungkin mengandung kesalahan atau ketidakakuratan. Dokumen asli dalam bahasa aslinya harus dianggap sebagai sumber yang sah. Untuk informasi penting, disarankan menggunakan terjemahan profesional oleh manusia. Kami tidak bertanggung jawab atas kesalahpahaman atau penafsiran yang keliru yang timbul dari penggunaan terjemahan ini.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->