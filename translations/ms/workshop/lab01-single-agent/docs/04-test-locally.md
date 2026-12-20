# Modul 4 - Uji Secara Tempatan

⏱️ ~10 minit

Dalam modul ini, anda menjalankan ejen anda secara tempatan dan mengesahkan bahawa ia berfungsi dengan betul menggunakan **ujian fungsian laluan biasa**. Anda akan menggunakan Agent Inspector (UI visual) atau panggilan HTTP terus untuk mengesahkan bahawa ejen menghasilkan respons yang berstruktur dan tepat.

### Aliran pengujian tempatan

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

## Pilihan 1: Tekan F5 - Nyahpepijat dengan Agent Inspector (disyorkan)

### Mulakan penyahpepijat

1. Buka **executive-summary-agent/** folder secara terus dalam VS Code (`File → Open Folder`).
2. Buka **Run and Debug** panel (`Ctrl+Shift+D`).
3. Pilih **Debug Local Agent HTTP Server** daripada menu lungsur.
4. Tekan **F5** (atau klik ▶ Start Debugging).

> ⚠️ **Penting: Pilih Jurubahasa Python anda**
> Jika anda mendapat "ModuleNotFoundError" atau penyahpepijat gagal dimulakan, anda mesti menetapkan VS Code supaya menggunakan persekitaran maya anda:
  > 1. Tekan `Ctrl+Shift+P` $\anak panah kanan$ taip **Python: Select Interpreter**.
  > 2. Pilih jurubahasa yang terletak dalam folder `.venv` projek anda (contohnya, `.\.venv\Scripts\python.exe` pada Windows).
  > 3. Mulakan semula sesi penyahpepijatan.
> Jika anda masih mendapat ralat, kemas kini fail anda secara manual `tasks.json` seperti berikut:
  > 1. Pergi ke `.vscode/tasks.json` fail
  > 2. Pergi ke tugas berlabel: `Run Agent HTTP Server`
  > 3. Kemas kini nilai arahan seperti berikut:
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### Perkara yang berlaku

1. Pelayan HTTP bermula pada `http://localhost:8088/responses`.
2. Panel **Agent Inspector** dibuka secara automatik - antara muka sembang visual untuk pengujian.
3. Titik henti didayakan dalam `main.py`.

Perhatikan Terminal untuk melihat:
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **Jika Agent Inspector tidak dibuka:** Tekan `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

![Agent Inspector disambungkan ke localhost:8088 dan memaparkan respons Ringkasan Eksekutif](../../../../../translated_images/ms/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *Tangkapan skrin mungkin menunjukkan penjenamaan 'AI TOOLKIT' yang lebih lama daripada versi sambungan terdahulu.*

---

## Pilihan 2: Uji melalui Terminal (alternatif)

Mulakan ejen dalam satu terminal, hantar permintaan dari terminal yang lain:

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

## Ujian senario: Pengesahan fungsian laluan biasa

Jalankan **ketiga-tiga** senario di bawah. Senario ini mengesahkan bahawa ejen anda menghasilkan output yang betul dan berstruktur untuk input yang realistik.

![Panel Run and Debug VS Code menunjukkan Agent Inspector sedang berjalan dengan respons ringkasan eksekutif](../../../../../translated_images/ms/04-local-testing.0c9b1b37b14b0b25.webp)

### Senario 1: Insiden IT - Lonjakan kependaman API

**Input:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**Tingkah laku yang dijangka:**
- ✅ Mengikuti struktur "Ringkasan Eksekutif" (Perkara yang berlaku / Impak terhadap perniagaan / Langkah seterusnya)
- ✅ Tiada jargon teknikal (tiada "thread pool", tiada "/orders", tiada "v3.2")
- ✅ Menyatakan impak terhadap perniagaan dengan jelas (contohnya, pengguna mengalami kelewatan)
- ✅ Menyertakan langkah seterusnya (contohnya, pembetulan telah dilaksanakan, pemantauan sedang dijalankan)

---

### Senario 2: Saluran Paip Data - Kegagalan ETL

**Input:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**Tingkah laku yang dijangka:**
- ✅ Merumuskan kegagalan penyegaran data dalam bahasa yang mudah difahami
- ✅ Menyebut impak terhadap papan pemuka APAC
- ✅ Menyertakan langkah seterusnya untuk membetulkan masalah
- ✅ TIDAK menyebut "ETL", "schema" atau istilah teknikal lain

---

### Senario 3: Keselamatan - Kredensial terdedah

**Input:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**Tingkah laku yang dijangka:**
- ✅ Menerangkan isu keselamatan/kredensial dalam bahasa yang mudah difahami oleh eksekutif
- ✅ Menyebut kemungkinan risiko (akses tanpa kebenaran)
- ✅ Menyatakan tindakan pembetulan (penggiliran kredensial, audit)
- ✅ TIDAK menyertakan istilah seperti "static analysis", "commit history" atau "hardcoded"

---

## Kriteria pengesahan

Bagi setiap senario, semak:

| # | Kriteria | Syarat lulus |
|---|----------|---------------|
| 1 | **Struktur** | Respons menggunakan format "Ringkasan Eksekutif" dengan ketiga-tiga poin |
| 2 | **Bahasa mudah** | Tiada jargon teknikal yang tidak akan difahami oleh eksekutif |
| 3 | **Ketepatan** | Ringkasan mencerminkan input - tiada butiran yang direka-reka |
| 4 | **Ringkas** | Respons mengandungi kurang daripada 100 perkataan |
| 5 | **Langkah seterusnya** | Tindakan atau langkah mitigasi yang jelas dinyatakan |

---

## Petua penyahpepijatan

| Isu | Penyelesaian |
|-------|-----|
| Ejen tidak bermula | Semak `.env` nilai, pastikan venv diaktifkan, jalankan `pip install -r requirements.txt` |
| Respons kosong atau umum | Semak arahan dalam `main.py` - pastikan format output dinyatakan |
| Respons mengandungi jargon | Perkukuh peraturan "buang istilah teknikal" dalam arahan |
| Agent Inspector tidak dibuka | `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector** |
| Ralat model dalam Terminal | Sahkan bahawa `AZURE_AI_MODEL_DEPLOYMENT_NAME` sepadan dengan tepat (peka huruf besar dan kecil) |

---

### ✅ Titik semakan

- [ ] Ejen bermula secara tempatan tanpa ralat
- [ ] Agent Inspector dibuka dan memaparkan antara muka sembang (jika menggunakan F5)
- [ ] **Senario 1** (insiden IT) - Ringkasan Eksekutif berstruktur, tanpa jargon
- [ ] **Senario 2** (saluran paip data) - ringkasan yang relevan dengan impak terhadap perniagaan
- [ ] **Senario 3** (amaran keselamatan) - komunikasi risiko yang sesuai
- [ ] Semua respons mengikuti struktur output yang ditetapkan

> **Simpan respons anda** (salin atau tangkap layar) - anda akan membandingkannya dengan hasil awan dalam Modul 06.

---

**Sebelumnya:** [03 - Konfigurasi & Pengekodan](03-configure-and-code.md) · **Seterusnya:** [05 - Sebarkan ke Foundry →](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Penafian**:
Dokumen ini telah diterjemahkan menggunakan perkhidmatan terjemahan AI [Co-op Translator](https://github.com/Azure/co-op-translator). Walaupun kami berusaha untuk ketepatan, sila ambil maklum bahawa terjemahan automatik mungkin mengandungi kesilapan atau ketidaktepatan. Dokumen asal dalam bahasa asalnya harus dianggap sebagai sumber yang sahih. Untuk maklumat penting, terjemahan oleh manusia profesional adalah disyorkan. Kami tidak bertanggungjawab terhadap sebarang salah faham atau salah tafsir yang timbul daripada penggunaan terjemahan ini.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->