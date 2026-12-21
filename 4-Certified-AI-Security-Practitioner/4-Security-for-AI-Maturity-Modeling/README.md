# 4. Module 4 — Security for AI Maturity Modeling

> **Bab 4. Certified AI Security Practitioner** · Course e-learning Cyera AI Security School, 2 item (halaman bacaan 16 section + quiz)

## Daftar Lesson
| # | Lesson | Tipe | Inti |
|---|---|---|---|
| 1 | [Module 4: Security for AI Maturity Modeling](#lesson-1) | Bacaan (16 section) | 5 level maturity + bukti, matriks 5 stage × 5 level, self-assessment, PPT, rumus target (tabel **beda** dari DSPM), actionable steps = toolkit |
| 2 | Module 4 Quiz \| Security for AI Maturity Modeling | Online Quiz | ⏳ |

## Ringkasan Satu Kalimat
> Journey diberi **alat ukur**: 5 level (**Initial → Developing → Defined → Managed → Optimized**) untuk tiap 5 stage; tetapkan **current level** dengan self-assessment berbasis **bukti hari ini**, tetapkan **target** dengan skor Industry + Budget + Risk Appetite; **gap-nya adalah program lo**. Tujuannya bukan skor sempurna, tapi tahu posisi, tujuan, dan bisa menjelaskan gap-nya ke bisnis.

---

<a id="lesson-1"></a>

## Lesson 1 — Module 4: Security for AI Maturity Modeling
> **Sumber:** Cyera Certification → Certified AI Security Practitioner → Security for AI Maturity Modeling → Module 4
> **Tipe:** Bacaan, 16 section (sumber catatan: teks halaman, termasuk semua tabel)

### Tiga takeaway: Levels · Current · Target

### ⭐ 5 level maturity (tangga; makin tinggi, makin turun risiko)
| # | Level | Definisi | Contoh bukti | Hasil |
|---|---|---|---|---|
| 01 | **Initial** | Tidak ada kontrol formal, hanya ad hoc | **Proses lisan saja**, contoh terisolasi, **tanpa standar disetujui** | **Unmanaged Risk** |
| 02 | **Developing** | Sebagian diterapkan, eksekusi tak konsisten / scope terbatas | **Draft standard**, tracking **spreadsheet manual**, bukti hanya di satu area | |
| 03 | **Defined** | **Terdokumentasi & diterapkan** untuk scope-nya, tapi **belum diukur konsisten** | **Approved standard, assigned owner, repeatable execution**, KPI terbatas | |
| 04 | **Managed** | Berjalan konsisten, **diukur & direview**, ada bukti remediasi & oversight | **Dashboards, regular reviews, exception tracking, completed access reviews, change records** | |
| 05 | **Optimized** | **Otomatis/terintegrasi**, terus diperbaiki, terbukti efektif di seluruh enterprise | **Automation, continuous monitoring, trend metrics, risk-based tuning, lessons learned** | **Managed Risk** |
> *When you score a stage, ask which description is true **today**, not which one you aspire to.* Kolom bukti adalah tes praktisnya.

**Pola di semua baris matriks:** **L3 = terdokumentasi & standar** · **L4 = metrik/KPI yang mendorong kontrol** · **L5 = kontrol beradaptasi real time**.

### ⭐ Matriks Security for AI Maturity Model (5 stage × 5 level)
| Stage | L1 Initial | L2 Developing | L3 Defined | L4 Managed | L5 Optimized |
|---|---|---|---|---|---|
| **Discover & Classify** | Tanpa inventaris; **shadow AI & model tak terlacak** marak | Inventaris dimulai; tools & aliran data sebagian terdokumentasi; klasifikasi ad hoc | **Inventaris terpusat + klasifikasi standar**; data & tools sensitif di-tag; shadow AI berkurang | **Discovery otomatis**; metrik pemakaian data & model; **KPI kelengkapan inventaris & drift** | **Inventaris self-updating**; AI mendeteksi anomali & menyesuaikan klasifikasi |
| **Govern** | Tanpa AI usage policy; owner tak jelas | **AUP di-draft**; **risk register dimulai**; peran governance diidentifikasi | **Approval workflow termasuk AI pihak ketiga**; owner model internal/eksternal; risk register dipelihara | **Metrik risk posture** mengubah policy; sistem governance menegakkan review & threshold berbasis role | Keputusan governance diperbarui AI; risk tiering, routing policy, approval adaptif real time |
| **Protect & Control** | RBAC/enforcement minim; tanpa batas model | **RBAC didefinisikan**; sebagian prompt control & **sandboxing** | **IAM & plugin access control** diterapkan; **audit security terjadwal** | **Threat metrics** mendorong kontrol; RBAC & batas diperbarui dari insight perilaku & KPI insiden | Proteksi adaptif real time; AI menyesuaikan **token, tools, scope** saat runtime |
| **Detect & Recover** | **Tanpa logging atau rollback**; misuse tak terdeteksi | Logging & jalur rollback sebagian; alert reaktif | **Logging & QA baseline**; eskalasi & anomaly detection terkait misuse | **Metrik drift, bias, hallucination masuk SIEM**; KPI perilaku agent & kecepatan respons | **AI-assisted forensics & rollback**; **auto-freeze sesi tak aman**, retrain/redeploy otomatis |
| **Assure** | Tanpa QA/dokumentasi; **black-box** | **Safety testing didefinisikan**; sebagian baseline & evaluasi | **Protokol evaluasi standar**; **risk tier selaras syarat go-live** | **Conformance KPI** di semua deployment; metrik menegakkan baseline sebelum launch | **Continuous assurance loops**; AI melacak & memperbaiki gap real time |

### Cara memakai model: loop 3 langkah
**Current Level** (jujur pada kondisi hari ini) → **Target Level** (berdasar industri/region, regulasi, toleransi risiko, tujuan bisnis; **boleh beda per adoption path**: agent Built & Blended mungkin perlu **L4**, BYOAI sanctioned cukup **L3**) → **Actionable Steps** (detail per level ada di **Certified AI Security Architect**).

### Self-assessment current level (skala 1–5 per stage)
| Stage | Pertanyaan | Refleksi (bukti) |
|---|---|---|
| D&C | Seberapa baik menginventaris & mengklasifikasi AI tools, agent, dan datanya? | Visibilitas pemakaian & eksposur data sensitif? Otomatis? |
| Govern | Seberapa jelas peran, policy, approval? | **AUP ditegakkan? Risk register? Owner terdokumentasi?** |
| P&C | Seberapa baik menegakkan batas teknis & membatasi akses model/tool? | RBAC, sandboxing, kontrol plugin? Tahan prompt injection? |
| D&R | Seberapa kuat **observability**? Prompt, output, aksi agent di-log? | Bisa deteksi drift, hallucination, abuse? |
| Assure | Seberapa baik membuktikan AI aman & patuh? | **Red team? Evaluasi & lineage terdokumentasi? Siapa pemilik jawaban audit?** |
Aturan: bandingkan dengan prinsip level (**angka 3 harus berarti terdokumentasi, punya owner, repeatable**, bukan "lumayan"); nilai yang **benar hari ini**; pakai refleksi sebagai bukti; pertimbangkan PPT. Hasil: **5 angka current level**.

### People, Process, Technology (lensa kedua)
- **People:** skill gap AI security? training **DSPM & AISPM**? personel cukup untuk discovery, klasifikasi, governance?
- **Process:** prosedur terdokumentasi atau ad hoc? dipatuhi? menangani pengecualian?
- **Technology (tag AISPM):** cakupan semua lingkungan (cloud, on-prem, SaaS) & semua adoption path? integrasi? gap skalabilitas/otomasi?
Satu pilar lemah → seluruh postur ikut lemah.

### ⭐ Target level: 3 faktor
| Skor | Industry & Region | Budget | Risk Appetite ⚠️ |
|---|---|---|---|
| **1** | Regulasi minim (startup non-regulated) | Terbatas | **Toleransi risiko TINGGI** |
| **3** | Moderat (e-commerce **PCI DSS**) | Moderat | Seimbang |
| **5** | Ketat (**financial services, government, healthcare**) | Besar | **Toleransi risiko RENDAH** |
Pengecualian: startup toleran risiko tapi **pelanggannya risk-averse** → kepentingan pelanggan didahulukan. Framework ini **opsional**.

### ⭐ Tabel konversi skor → target (⚠️ BEDA dengan course DSPM!)
| Jumlah skor (3 faktor) | Rata-rata | Target |
|---|---|---|
| **3–4** | 1.0 – 1.4 | **L1 Initial** |
| **5–7** | 1.6 – 2.4 | **L2 Developing** |
| **8–10** | 2.6 – 3.4 | **L3 Defined** |
| **11–13** | 3.6 – 4.4 | **L4 Managed** |
| **14–15** | 4.6 – 5.0 | **L5 Optimized** |
Contoh: 5 + 3 + 5 = **13** → 4.3 → **Level 4 Managed**. Target boleh **beda per departemen** dan **per adoption path**.
Perkiraan materi: **MedSecure** (healthcare, risk appetite rendah) → target **tinggi**; **BrightTech** (startup, budget moderat) → lebih rendah, naik bertahap.

### Actionable steps = toolkit, bukan checklist
- **Bukan one-size-fits-all**: tiap organisasi punya culture, constraints, compliance, risk appetite sendiri.
- ***Technology-forward, but not technology-only***: selaraskan **People** (peran, ownership, culture), **Process** (workflow, policy, akuntabilitas), **Technology** (otomasi, integrasi, visibilitas).
- ***Take what works, leave what doesn't*** — progres harus realistis & berkelanjutan.

### Now What?
Tangga: **Current Level → Certified AI Security Practitioner → AI Security Maturity Model → Creating an Action Plan → Target Level**. *The gap between them is your program.* Module 5: gap → rencana near/mid/long-term, **stage maju bersama**.

### Catatan Senior Engineer (di luar materi)
1. **⚠️ Jebakan lintas course: nama level & tabel skor beda dari DSPM.**
   | | Course DSPM | Course AI (ini) |
   |---|---|---|
   | Nama level | Kacau (Developing/Defined/Managed vs Defined/Managed/Quantitatively Managed) | **Konsisten**: Initial, Developing, **Defined (L3)**, **Managed (L4)**, Optimized |
   | Rentang skor | 1.0–1.5 · 1.6–2.9 · 3.0–3.9 · 4.0–4.5 · 4.6–5.0 | **1.0–1.4 · 1.6–2.4 · 2.6–3.4 · 3.6–4.4 · 4.6–5.0** (+ versi jumlah 3–4 / 5–7 / 8–10 / 11–13 / 14–15) |
   Contoh beda nyata: skor rata-rata **3.0** di DSPM = L3, di AI juga L3; tapi skor **2.67 (jumlah 8)** di DSPM = **L2**, di AI = **L3**. Dan **4.33 (jumlah 13)** sama-sama L4. Untuk soal course ini, **pakai tabel AI**.
2. **Cara cepat membedakan L3 vs L4 vs L5** (kunci banyak soal): L3 = *documented, owner, repeatable, standardized*; L4 = *metrics, KPI, dashboards, reviews*; L5 = *automated, real-time, self-updating, AI-driven adaptation*. L2 = *draft, partial, ad hoc, spreadsheet*.
3. **Bank lo kalau dihitung:** Industry 5 (finansial), Budget 3–5, Risk Appetite 5 → jumlah **13–15** → target **L4–L5**. Tapi target boleh beda per path: BYOAI sanctioned mungkin cukup L3 (blok akun pribadi + gateway), Copilot (Embedded) dan chatbot internal (Built/Blended) yang menyentuh data nasabah kemungkinan butuh L4.
4. **Matriks D&R level 4 = "metrik drift, bias, hallucination masuk SIEM".** Itu jembatan langsung ke kerjaan SOC lo: sinyal AI (prompt blocked, tool call anomali, output DLP hit) jadi use case SIEM dengan KPI waktu respons.
5. **"Self-assessment jujur"** itu poin yang sering diuji secara tidak langsung: soal yang menggambarkan "policy sudah direncanakan tapi belum disetujui" levelnya **bukan** L3 (belum ada approved standard) → L2.

### Cek Pemahaman
1. Bukti apa yang membedakan **Defined** dan **Managed**?
2. Industry 3, Budget 3, Risk Appetite 5. Jumlah, rata-rata, dan target level-nya?
3. Di matriks, ciri **Detect & Recover Level 4** apa?
4. Kenapa target BYOAI dan Built & Blended di organisasi yang sama boleh berbeda?

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-2"></a>

## Lesson 2 — Module 4 Quiz | Security for AI Maturity Modeling
> ⏳ Belum dikerjakan. Skor & catatan soal yang tidak ada di materi akan ditambahkan di sini.

[⬆ Kembali ke daftar lesson](#daftar-lesson)
