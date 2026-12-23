# Modul 5 - Uji Secara Tempatan

⏱️ ~15 minit

Dalam modul ini, anda menjalankan aliran kerja berbilang ejen secara tempatan, mengujinya dengan Agent Inspector dan mengesahkan bahawa keempat-empat ejen serta alat MCP berfungsi dengan betul sebelum penggunaan.

---

## Langkah 1: Mulakan pelayan ejen

### Pilihan A: Menggunakan tugas VS Code (disyorkan)

1. Buka `workshop/lab02-multi-agent/PersonalCareerCopilot/` sebagai folder VS Code anda.
2. Tekan `Ctrl+Shift+P` → taip **Tasks: Run Task** → pilih **Run Agent HTTP Server**.
3. Tugas ini memulakan pelayan dengan debugpy dipautkan pada port `5679` dan ejen pada port `8088`.
4. Tunggu sehingga output memaparkan mesej permulaan, diikuti mesej sedia daripada pelayan itu sendiri (baris log lain akan muncul di antaranya):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### Pilihan B: Menggunakan F5 (mod nyahpepijat)

1. Tekan `F5` → pilih **Debug Local Agent HTTP Server**.
2. Pelayan bermula dengan sokongan titik henti sepenuhnya - berguna untuk memeriksa respons MCP atau output ejen.

---

## Langkah 2: Buka Agent Inspector

1. Tekan `Ctrl+Shift+P` → taip **Foundry Toolkit: Open Agent Inspector**.
2. Agent Inspector dibuka sebagai panel VS Code yang disambungkan kepada `http://localhost:8088`.
3. Anda sepatutnya melihat antara muka ejen yang sedia menerima mesej.

![Agent Inspector dibuka dan sedia - Playground memaparkan gesaan alu-aluan](../../../../../translated_images/ms/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **Jika Agent Inspector tidak dibuka:** Pastikan pelayan telah dimulakan sepenuhnya (anda melihat `Running on http://0.0.0.0:8088` log). Jika port 5679 sedang digunakan, lihat [Modul 8 - Penyelesaian Masalah](08-troubleshooting.md).

---

## Langkah 2b: (Pilihan) Buka Workflow Visualizer

Foundry Toolkit merangkumi **Workflow Visualizer** masa nyata yang menunjukkan cara ejen berinteraksi semasa graf dijalankan. Ini amat berguna untuk penyahpepijatan berbilang ejen.

1. Tekan `Ctrl+Shift+P` → taip **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. Tab VS Code baharu dibuka dan memaparkan graf pelaksanaan secara langsung.
3. Semasa anda menghantar mesej dalam Agent Inspector, visualizer dikemas kini secara automatik - nod hijau menandakan ejen yang telah selesai, manakala tepi beranimasi menunjukkan data mengalir antaranya.

> **Konflik port:** Jika port visualizer sudah digunakan, ubahnya dalam VS Code Settings → **Extensions** → **Microsoft Foundry Configuration** → **Hosted Agents: Visualizer Port**.

---

## Langkah 3: Jalankan ujian asap

Jalankan dua ujian ini mengikut urutan. Setiap ujian merangkumi bahagian aliran kerja yang semakin banyak.

### Ujian 1: Resume asas + huraian kerja

Tampal yang berikut dalam Agent Inspector:

```
Resume:
Jane Doe
Senior Software Engineer with 5 years of experience in Python, Django, and AWS.
Built microservices handling 10K+ requests/second. Led a team of 4 developers.
Certifications: AWS Solutions Architect Associate.
Education: B.S. Computer Science, State University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**Struktur output yang dijangka:**

Respons sepatutnya mengandungi output daripada keempat-empat ejen mengikut urutan:

1. **Output Resume Parser** - Dua bahagian berlabel: `[PARSED RESUME]` (profil calon dengan kemahiran yang dikumpulkan) dan `[JOB DESCRIPTION PASS-THROUGH]` (teks JD verbatim yang disalurkan kepada JD Agent)
2. **Output JD Agent** - Keperluan berstruktur dengan kemahiran wajib dan pilihan diasingkan
3. **Output Matching Agent** - Skor kesepadanan (0-100) dengan pecahan, kemahiran sepadan, kemahiran yang tiada dan jurang
4. **Output Gap Analyzer** - Kad jurang individu bagi setiap kemahiran yang tiada, setiap satunya dengan URL Microsoft Learn

![Agent Inspector memaparkan respons lengkap dengan skor kesepadanan, kad jurang dan URL Microsoft Learn](../../../../../translated_images/ms/05-inspector-test1-complete-response.8c63a52995899333.webp)

![Panel respons Agent Inspector memaparkan sumber pembelajaran dengan pautan Microsoft Learn](../../../../../translated_images/ms/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### Perkara yang perlu disahkan dalam Ujian 1

| Semakan | Jangkaan | Lulus? |
|-------|----------|-------|
| Respons mengandungi skor kesepadanan | Nombor antara 0-100 berserta pecahan | |
| Kemahiran yang sepadan disenaraikan | Python, CI/CD (separa), dan sebagainya. | |
| Kemahiran yang tiada disenaraikan | Azure, Kubernetes, Terraform dan sebagainya. | |
| Kad jurang tersedia bagi setiap kemahiran yang tiada | Satu kad bagi setiap kemahiran | |
| URL Microsoft Learn disertakan | Pautan `learn.microsoft.com` sebenar | |
| Tiada mesej ralat dalam respons | Output berstruktur yang kemas | |

### Ujian 2: Kes pinggir - calon dengan kesepadanan tinggi

Tampal resume yang hampir sepadan dengan JD untuk mengesahkan GapAnalyzer mengendalikan senario kesepadanan tinggi:

```
Resume:
Alex Chen
Senior Cloud Engineer with 7 years of experience.
Skills: Python, Azure (AKS, Functions, DevOps), Kubernetes, Terraform, CI/CD (GitHub Actions, Azure Pipelines), Go, Prometheus, Grafana, cost optimization.
Certifications: Azure Solutions Architect Expert, Azure DevOps Engineer Expert.
Led infrastructure migration to Azure for 3 enterprise clients.
Education: M.S. Computer Science, Tech University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**Tingkah laku yang dijangka:**
- Skor kesepadanan sepatutnya **80+** (kebanyakan kemahiran sepadan)
- Kad jurang sepatutnya menumpukan pada penggilapan/kesediaan menghadapi temu duga, bukannya pembelajaran asas
- Arahan GapAnalyzer menyatakan: "Jika kesepadanan >= 80, fokus pada penggilapan/kesediaan menghadapi temu duga"

---

## Langkah 4: Uji dengan data anda sendiri (pilihan)

Cuba tampal resume anda sendiri dan huraian kerja sebenar. Ini membantu mengesahkan:

- Ejen mengendalikan format resume yang berbeza (kronologi, fungsian, hibrid)
- JD Agent mengendalikan gaya JD yang berbeza (senarai berbulet, perenggan, berstruktur)
- Alat MCP mengembalikan sumber yang berkaitan untuk kemahiran sebenar
- Kad jurang diperibadikan mengikut latar belakang khusus anda

> **Privasi - Laluan A (Foundry cloud):** Teks resume dan JD dihantar kepada penggunaan Azure OpenAI anda untuk inferens. Teks itu tidak direkodkan atau disimpan oleh infrastruktur bengkel. Gunakan nama rekaan (contohnya, "Jane Doe") jika anda mahu.
>
> **Privasi - Laluan B (Foundry Local):** Inferens keempat-empat ejen dijalankan sepenuhnya pada peranti anda. Teks resume dan huraian kerja anda **tidak pernah meninggalkan mesin anda**. Satu-satunya panggilan keluar ialah alat MCP mendapatkan sumber daripada `https://learn.microsoft.com/api/mcp`; pertanyaan itu hanya mengandungi nama kemahiran, bukan data peribadi anda.

---

### Pusat pemeriksaan

- [ ] Pelayan berjaya dimulakan pada port `8088` (log menunjukkan `Running on http://0.0.0.0:8088`)
- [ ] Agent Inspector dibuka dan disambungkan kepada ejen
- [ ] Ujian 1: Respons lengkap dengan skor kesepadanan, kemahiran sepadan/dan kemahiran yang tiada, kad jurang serta URL Microsoft Learn
- [ ] Ujian 2: Calon dengan kesepadanan tinggi mendapat skor 80+ dengan saranan yang menumpukan pada penggilapan
- [ ] Semua kad jurang tersedia (satu bagi setiap kemahiran yang tiada, tiada pemotongan)
- [ ] Tiada ralat atau surihan tindanan dalam terminal pelayan

---

**Sebelumnya:** [04 - Corak Orkestrasi](04-orchestration-patterns.md) · **Seterusnya:** [06 - Gunakan pada Foundry →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Penafian**:
Dokumen ini telah diterjemahkan menggunakan perkhidmatan terjemahan AI [Co-op Translator](https://github.com/Azure/co-op-translator). Walaupun kami berusaha untuk ketepatan, sila ambil maklum bahawa terjemahan automatik mungkin mengandungi kesilapan atau ketidaktepatan. Dokumen asal dalam bahasa asalnya harus dianggap sebagai sumber yang sahih. Untuk maklumat penting, terjemahan oleh manusia profesional adalah disyorkan. Kami tidak bertanggungjawab terhadap sebarang salah faham atau salah tafsir yang timbul daripada penggunaan terjemahan ini.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->