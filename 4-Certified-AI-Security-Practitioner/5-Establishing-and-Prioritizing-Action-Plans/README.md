# 5. Module 5 — Establishing and Prioritizing Action Plans

> **Bab 4. Certified AI Security Practitioner** · Course e-learning Cyera AI Security School, 1 item (halaman bacaan 22 section, tanpa quiz)

## Daftar Lesson
| # | Lesson | Tipe | Inti |
|---|---|---|---|
| 1 | [Module 5: Establishing and Prioritizing Action Plans](#lesson-1) | Bacaan (22 section) | Assess–Plan–Execute, cohesion (IBM 79%), contoh current/target, **Action Planning Table 4 langkah**, actionable steps Near/Mid/Long, roadmap 5 fase, MedSecure & BrightTech |

## Ringkasan Satu Kalimat
> Gap dari Module 4 diubah jadi rencana: petakan **Current & Target** per stage di **Action Planning Table**, **angkat stage terendah dulu sampai sejajar yang tertinggi (Near-Term, 0–6 bln)**, jembatani sisa gap (**Mid-Term, 6–12 bln**), lalu capai target (**Long-Term, 12–24 bln**). Tidak ada stage yang lompat dua level dalam satu fase.

---

<a id="lesson-1"></a>

## Lesson 1 — Module 5: Establishing and Prioritizing Action Plans
> **Sumber:** Cyera Certification → Certified AI Security Practitioner → Establish and Prioritize Action Plans → Module 5
> **Tipe:** Bacaan, 22 section, tanpa quiz (sumber catatan: teks halaman, termasuk semua tabel)

### Assess → Plan → Execute
| Area | Isi | Contoh materi |
|---|---|---|
| **Assess** | Nilai maturity, temukan high-risk area, gap compliance, inefisiensi | Kebijakan akses tidak konsisten antar cloud |
| **Plan** | Target + roadmap bertahap | Lembaga keuangan dahulukan **risk-based access control otomatis** sebelum AI monitoring |
| **Execute** | Jalankan short/mid/long-term, lacak, optimasi | Enterprise global ganti model legacy dengan mitigasi prediktif |
Prinsip: investasi security harus **data-driven, risk-aware, business-aligned**.

### Kenapa prioritas & kohesi
**IBM 2023 Cost of a Data Breach Report: 79%** organisasi yang dibobol punya gap karena **peningkatan maturity yang tidak lengkap/tidak selaras**.
| Alasan | Contoh |
|---|---|
| **Prevents critical security gaps** | AI incident response canggih tanpa klasifikasi data → alert atas data tak dikenal |
| **Maximize risk reduction** | Beli threat detection, akun over-permissioned dibiarkan |
| **Aligns compliance & operational goals** | Enkripsi ada, policy retensi tidak ada → tetap melanggar GDPR/HIPAA |
| **Logical & scalable roadmap** | **D&C di L1 sementara D&R di L4** → tim tak punya visibilitas untuk deteksi |
(Isi slide ini identik dengan Module 8 course DSPM, dengan "Monitor & Respond" diganti "Detect & Recover".)

### ⭐ Contoh perhitungan (organisasi contoh di slide)
| Stage | Current | Faktor (Industry / Budget / Risk) | Jumlah → rata-rata | Target |
|---|---|---|---|---|
| Discover & Classify | **2** | 5 / 3 / 5 | 13 → 4.3 | **4** |
| Govern | 1 | 5 / 3 / 4 | 12 → 4.0 | **4** |
| Protect & Control | 1 | 5 / **1** / 3 | 9 → 3.0 | **3** |
| Detect & Recover | 1 | 5 / 3 / 5 | 13 → 4.3 | **4** |
| Assure | 1 | 5 / **1** / 3 | 9 → 3.0 | **3** |
Polanya: Industry 5 di semua baris → semua terdorong naik; beda target 3 vs 4 datang dari **budget & risk appetite**. *A target is a constraint-aware judgment, not a wish list.* (Catatan: faktor bisa dinilai **per stage**, dan skor 4 dipakai walau skala resminya 1/3/5.)

### ⭐ Security for AI Action Planning Table — 4 langkah
Grid: **kolom = 5 stage**, **baris = Level 1–5**.
| Langkah | Aturan | Hasil di contoh |
|---|---|---|
| **Step 1: Map your levels** | Tandai **Current** & **Target** per stage | D&C Current L2; lainnya Current L1. Target L4: D&C, Govern, D&R; Target L3: P&C, Assure |
| **Step 2: Near-term goals** | ⭐ **Angkat current terendah sampai sejajar current tertinggi** sebelum maju | Govern, P&C, D&R, Assure → **Near-Term di L2**; D&C tidak (sudah di baseline) |
| **Step 3: Mid-term goals (6–12 bln)** | Sel kosong antara Near-Term & Target = **Mid-Term** | D&C, Govern, D&R → **Mid-Term di L3**; P&C & Assure tidak (target langsung di atasnya) |
| **Step 4: Long-term targets (12–24 bln)** | Ganti label **Target → Long-Term Target** | P&C & Assure LT di L3; D&C, Govern, D&R LT di L4 |
*No stage is asked to jump two levels in a single phase.*

### ⭐ Actionable steps per fase (contoh di materi)
| Stage | **Near-Term (0–6 bln)** | **Mid-Term (6–12 bln)** | **Long-Term (12–24 bln)** |
|---|---|---|---|
| **Discover & Classify** | *Not applicable* (sudah di baseline) | Klasifikasi **DSPM + AISPM** terstandar; scan **konten yang di-index AI**; **otomasi deteksi shadow AI di browser/EDR** | Lacak **coverage klasifikasi** via metrik; **data flow map otomatis**; risk score masuk tooling governance |
| **Govern** | **Draft AI Use Policy** (tool yang disetujui); dokumentasikan **owner AI per tim**; mulai **risk register** | **Intake process** proyek AI baru; approver untuk model internal vs pihak ketiga; **policy-as-code** (model allowlist) | **AISPM** menegakkan update policy dari pemakaian; approval mengikuti **model risk score**; KPI turnaround & pelanggaran |
| **Protect & Control** | **RBAC untuk AI tools**; mulai **scoping plugin**; **prompt filtering dasar** untuk konten ofensif | *Not applicable* (target L3 sudah langsung di atas) | **AI firewall/DLP** untuk prompt & respons; **sandboxing** model/agent berisiko tinggi; **runtime isolation** |
| **Detect & Recover** | **Formal IR plan**; **SIEM untuk sentralisasi log**; **tabletop exercises** | **Observability** untuk AI services; korelasi log dengan incident management; **jalur rollback** agent/model | Lacak **hallucination rate & waktu respons anomali**; KPI terkait **rollback event**; **SIEM ingest anomali perilaku AI** |
| **Assure** | **QA testing output** sebelum launch; catat **dataset fine-tuning**; dokumentasi **batas model** | *Not applicable* | **Model cards** & skor evaluasi; **risk tier → level evaluasi**; validasi **training lineage & output attribution** |
Contoh tambahan (notes): Mid-Term Govern = standardisasi enforcement & otomasi compliance tracking; Mid-Term P&C = **Just-in-Time access**.
Tema Long-Term: **measurement** + **automation that closes the loop**.

### ⭐ Roadmap 5 fase
| Fase | Waktu | Fokus |
|---|---|---|
| **Phase 1** (Near) | **0–3 bln** | Quick wins: deploy DSPM untuk visibilitas & klasifikasi, policy governance dasar, risk assessment |
| **Phase 2** (Near) | **3–6 bln** | Struktur, policy, **verifikasi manual**; RBAC + access review berkala |
| **Phase 3** (Mid) | **6–12 bln** | Otomasi gantikan manual; SIEM & security analytics; standardisasi |
| **Phase 4** (Long) | **12–18 bln** | Otomasi penuh, AI-driven insight, **adaptive access control**, validasi compliance real time |
| **Phase 5** (Long) | **18–24 bln** | Minimal intervensi manusia, self-sustaining, business-aligned |
*Security is a continuous journey, not a destination.*

### ⭐ Studi kasus
**MedSecure Health** (Healthcare, USA, HIPAA + CCPA, **Built & Blended**)
- **Current L2 di semua stage → Target L4 di semua stage** (lompatan seragam 2 level).
| Fase | Rencana (versi teks) |
|---|---|
| **Near (0–6 bln)** | **D&C, Govern, P&C: L2 → L3** (fondasi visibilitas, kontrol, governance) |
| **Mid (6–12 bln)** | **D&R & Assure: L2 → L3**; **D&C: L3 → L4** (klasifikasi lebih akurat & terukur) |
| **Long (12–24 bln)** | **Govern, P&C, D&R, Assure → L4** |
⚠️ Tabel slide menyederhanakan: seluruh baris L3 = "Near-Term Goals", seluruh baris L4 = "Mid-Term Goals". Untuk soal, pegang **versi teks** (sama seperti di course DSPM).

**BrightTech Solutions** (Startup tech, Australia, Australian Privacy Act, **Embedded**)
- **Current L1 di semua stage**. Target: **L3** untuk **D&C, Govern, P&C**; **L2** untuk **D&R & Assure**.
| Fase | Rencana |
|---|---|
| **Near (0–6 bln)** | **D&C, Govern, P&C: L1 → L2** (kriteria klasifikasi, owner data, kontrol akses dasar; *early wins*) |
| **Mid (6–12 bln)** | **D&R & Assure: L1 → L2** (logging sederhana, IR playbook, prosedur hapus manual & review retensi) |
| **Long (12–24 bln)** | **D&C, Govern, P&C: L2 → L3** (*circle back to the foundation*) |
*The same method producing a very different plan.*

### Penutup
Langkah berikutnya: **Final Exam Certified AI Security Practitioner**. Slide terakhir = promosi "Dummies guide to AI security" (QR code).

### Catatan Senior Engineer (di luar materi)
1. **Aturan Near-Term = soal favorit.** "Angkat current terendah sampai sejajar yang tertinggi dulu" (kohesi). Jadi kalau satu stage sudah L2 dan lainnya L1, Near-Term **bukan** menaikkan stage yang sudah L2.
2. **Horizon vs fase**: 3 horizon (0–6 / 6–12 / 12–24 bln) vs 5 fase (0–3 / 3–6 / 6–12 / 12–18 / 18–24). Sama dengan course DSPM.
3. **Roadmap BrightTech di course ini = persis roadmap BrightTech di Bridge course DSPM** (yang hilang di course Architect gabungan). Kalau keluar di exam AI, jawabannya sama.
4. **Contoh actionable steps D&R near-term = IR plan + SIEM + tabletop**, sama dengan level 2 Monitor & Respond di DSPM. Untuk SOC bank lo, ini titik masuk paling cepat: masukkan log gateway AI/CASB/Copilot ke ArcSight sebelum beli tool AI-specific.
5. **Untuk proposal kantor:** tabel near/mid/long ini bisa langsung dipakai sebagai kerangka roadmap AI security bank (contoh: Phase 1 = inventaris shadow AI dari proxy + AUP; Phase 2 = RBAC Copilot + DSPM untuk oversharing; Phase 3 = SIEM correlation + rollback agent; Phase 4–5 = AI firewall, model cards, KPI).

### Cek Pemahaman
1. Current: D&C L3, Govern L1, P&C L2, D&R L1, Assure L1. Stage mana saja yang masuk Near-Term, dan ke level berapa?
2. Kenapa P&C dan Assure di contoh tidak punya Mid-Term goal?
3. Urutan roadmap MedSecure: stage mana yang naik duluan, dan stage mana yang naik ke L4 paling awal?
4. Target BrightTech untuk D&R dan Assure berapa?

[⬆ Kembali ke daftar lesson](#daftar-lesson)
