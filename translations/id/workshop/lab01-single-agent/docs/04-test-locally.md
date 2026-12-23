# Modul 4 - Uji Secara Lokal

⏱️ ~10 menit

Dalam modul ini, Anda menjalankan agen secara lokal dan memvalidasi bahwa agen berfungsi dengan benar menggunakan **pengujian fungsional jalur normal**. Anda akan menggunakan Agent Inspector (UI visual) atau panggilan HTTP langsung untuk memastikan agen menghasilkan respons yang terstruktur dan akurat.

### Alur pengujian lokal

```mermaid
flowchart TD
    A["Start agent server"] --> B["Open Agent Inspector"]
    B --> C["Send test input"]
    C --> D["Agent produces 
    structured output"]
    D --> E["Validate output 
    against expected behavior"]
    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## Opsi 1: Tekan F5 - Debug dengan Agent Inspector (disarankan)

### Mulai debugger

1. Buka folder **executive-summary-agent/** secara langsung di VS Code (`File → Open Folder`).
2. Buka panel **Run and Debug** (Jalankan dan Debug) (`Ctrl+Shift+D`).
3. Pilih **Debug Local Agent HTTP Server** dari menu tarik-turun.
4. Tekan **F5** (atau klik ▶ Mulai Debugging).

> ⚠️ **Penting: Pilih Interpreter Python Anda**
> Jika Anda mendapatkan "ModuleNotFoundError" atau debugger gagal dimulai, Anda harus memberi tahu VS Code agar menggunakan lingkungan virtual Anda:
  > 1. Tekan `Ctrl+Shift+P` $\rightarrow$ ketik **Python: Select Interpreter**.
  > 2. Pilih interpreter yang berada di folder `.venv` proyek Anda (misalnya, `.\.venv\Scripts\python.exe` di Windows).
  > 3. Mulai ulang sesi debug.
> Jika Anda masih mendapatkan kesalahan, perbarui file Anda secara manual `tasks.json` sebagai berikut:
  > 1. Buka `.vscode/tasks.json` file
  > 2. Buka tugas berlabel: `Run Agent HTTP Server`
  > 3. Perbarui nilai perintah sebagai berikut:
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### Yang terjadi

1. Server HTTP dimulai pada `http://localhost:8088/responses`.
2. Panel **Agent Inspector** terbuka secara otomatis - antarmuka obrolan visual untuk pengujian.
3. Titik henti diaktifkan di `main.py`.

Perhatikan Terminal untuk melihat:
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **Jika Agent Inspector tidak terbuka:** Tekan `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

![Agent Inspector terhubung ke localhost:8088 dan menampilkan respons Ringkasan Eksekutif](../../../../../translated_images/id/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *Tangkapan layar mungkin menampilkan merek 'AI TOOLKIT' lama dari versi ekstensi sebelumnya.*

---

## Opsi 2: Uji melalui Terminal (alternatif)

Mulai agen di satu terminal, lalu kirim permintaan dari terminal lain:

```bash
# Terminal 1: Start agent
cd executive-summary-agent/
source .venv/bin/activate
python main.py
```

```bash
# Terminal 2: Send test (curl)
curl -sS -X POST http://localhost:8088/responses \
  -H "Content-Type: application/json" \
  -d '{"input": "The API latency increased due to thread pool exhaustion caused by sync calls in v3.2.", "stream": false}'
```

---

## Pengujian skenario: Validasi fungsional jalur normal

Jalankan **ketiga** skenario di bawah ini. Skenario ini memvalidasi bahwa agen Anda menghasilkan keluaran yang benar dan terstruktur untuk masukan yang realistis.

![Panel Run and Debug VS Code menampilkan Agent Inspector yang berjalan dengan respons ringkasan eksekutif](../../../../../translated_images/id/04-local-testing.0c9b1b37b14b0b25.webp)

### Skenario 1: Insiden TI - Lonjakan latensi API

**Masukan:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**Perilaku yang diharapkan:**
- ✅ Mengikuti struktur "Ringkasan Eksekutif" (Apa yang terjadi / Dampak bisnis / Langkah berikutnya)
- ✅ Tanpa jargon teknis (tanpa "thread pool", tanpa "/orders", tanpa "v3.2")
- ✅ Menyatakan dampak bisnis dengan jelas (misalnya, pengguna mengalami keterlambatan)
- ✅ Menyertakan langkah berikutnya (misalnya, perbaikan telah diterapkan, pemantauan sudah dilakukan)

---

### Skenario 2: Pipeline Data - Kegagalan ETL

**Masukan:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**Perilaku yang diharapkan:**
- ✅ Merangkum kegagalan penyegaran data dengan bahasa sederhana
- ✅ Menyebutkan dampak pada dasbor APAC
- ✅ Menyertakan langkah berikutnya untuk perbaikan
- ✅ TIDAK menyebutkan "ETL", "schema", atau istilah teknis lainnya

---

### Skenario 3: Keamanan - Kredensial Terpapar

**Masukan:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**Perilaku yang diharapkan:**
- ✅ Menjelaskan masalah/keamanan kredensial dengan bahasa yang mudah dipahami eksekutif
- ✅ Menyebutkan potensi risiko (akses tanpa izin)
- ✅ Menyatakan tindakan perbaikan (rotasi kredensial, audit)
- ✅ TIDAK menyertakan istilah seperti "static analysis", "commit history", atau "hardcoded"

---

## Kriteria validasi

Untuk setiap skenario, periksa:

| # | Kriteria | Kondisi lulus |
|---|----------|---------------|
| 1 | **Struktur** | Respons menggunakan format "Ringkasan Eksekutif" dengan ketiga butir |
| 2 | **Bahasa sederhana** | Tanpa jargon teknis yang tidak akan dipahami eksekutif |
| 3 | **Akurasi** | Ringkasan mencerminkan masukan - tanpa detail yang direkayasa |
| 4 | **Ringkas** | Respons kurang dari 100 kata |
| 5 | **Langkah berikutnya** | Tindakan atau mitigasi yang jelas dinyatakan |

---

## Tips debugging

| Masalah | Perbaikan |
|-------|-----|
| Agen tidak dapat dimulai | Periksa `.env` nilainya, pastikan venv diaktifkan, jalankan `pip install -r requirements.txt` |
| Respons kosong atau generik | Tinjau instruksi di `main.py` - pastikan format keluaran ditentukan |
| Respons menyertakan jargon | Perkuat aturan "hapus istilah teknis" dalam instruksi |
| Agent Inspector tidak terbuka | `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector** |
| Kesalahan model di Terminal | Pastikan `AZURE_AI_MODEL_DEPLOYMENT_NAME` cocok persis (peka huruf besar-kecil) |

---

### ✅ Titik pemeriksaan

- [ ] Agen dimulai secara lokal tanpa kesalahan
- [ ] Agent Inspector terbuka dan menampilkan antarmuka obrolan (jika menggunakan F5)
- [ ] **Skenario 1** (insiden TI) - Ringkasan Eksekutif terstruktur, tanpa jargon
- [ ] **Skenario 2** (pipeline data) - ringkasan relevan dengan dampak bisnis
- [ ] **Skenario 3** (peringatan keamanan) - komunikasi risiko yang sesuai
- [ ] Semua respons mengikuti struktur keluaran yang ditetapkan

> **Simpan respons Anda** (salin atau ambil tangkapan layar) - Anda akan membandingkannya dengan hasil cloud di Modul 06.

---

**Sebelumnya:** [03 - Konfigurasi & Kode](03-configure-and-code.md) · **Berikutnya:** [05 - Deploy ke Foundry →](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Penafian**:
Dokumen ini telah diterjemahkan menggunakan layanan terjemahan AI [Co-op Translator](https://github.com/Azure/co-op-translator). Meskipun kami berupaya untuk mencapai akurasi, harap diketahui bahwa terjemahan otomatis mungkin mengandung kesalahan atau ketidakakuratan. Dokumen asli dalam bahasa aslinya harus dianggap sebagai sumber yang sah. Untuk informasi penting, disarankan menggunakan terjemahan profesional oleh manusia. Kami tidak bertanggung jawab atas kesalahpahaman atau penafsiran yang keliru yang timbul dari penggunaan terjemahan ini.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->