# 3. Module 3 — Security for AI Journey

> **Bab 4. Certified AI Security Practitioner** · Course e-learning Cyera AI Security School, 2 item (halaman bacaan 36 section + quiz)

## Daftar Lesson
| # | Lesson | Tipe | Inti |
|---|---|---|---|
| 1 | [Module 3: Security for AI Journey](#lesson-1) | Bacaan (36 section) | 5 stage journey; per stage: definisi, risiko, per-path, kontrol teknis & governance; peta teknologi/vendor; tabel ringkasan; MedSecure & BrightTech |
| 2 | Module 3 Quiz \| Security for AI Journey | Online Quiz | ⏳ |

## Ringkasan Satu Kalimat
> *AI security isn't a project, it's a discipline*: **Discover & Classify → Govern → Protect & Control → Detect & Recover → Assure** (= *Visibility → Policy → Safeguards → Oversight/Response → Confidence*), tiap stage bergantung pada stage sebelumnya, dengan kontrol teknis + governance yang dipetakan ke NIST AI RMF, ISO/IEC 42001, OWASP, dan EU AI Act.

---

<a id="lesson-1"></a>

## Lesson 1 — Module 3: Security for AI Journey
> **Sumber:** Cyera Certification → Certified AI Security Practitioner → Security for AI Journey → Module 3
> **Tipe:** Bacaan, 36 section, terkunci berurutan (sumber catatan: teks halaman, termasuk semua tabel)

### Outcome: Journey · Alignment · Maturity
*"You can't scale what you haven't structured."* — Sol Rashidi.

### Kenapa journey, bukan checklist
- **Problem:** risiko AI muncul di tahap berbeda (development, training, deployment, production); model drift, agent makin otonom, user cari jalan pintas.
- **Gaps:** policy point-in-time tidak skalabel; kontrol beda per tim; **tidak ada bahasa bersama atau benchmark maturity**. Daftar pertanyaan ≠ strategi.
- **Solution:** struktur berulang: **visibility**, **ownership lintas fungsi**, **fondasi maturity** (bukan checkbox).

**Responsible AI Security Framework** (tujuan: **trust**) membantu: transparency → control → protect → **assurance** (monitoring & validasi berkelanjutan) → **resilience**. Hasilnya pemimpin bisa bilang **"yes" ke AI dengan percaya diri**. *Trust is a competitive advantage.*

### ⭐ 5 stage
| # | Stage | Inti | Kata footer |
|---|---|---|---|
| 1 | **Discover & Classify** | Di mana AI dipakai, data apa yang disentuh, klasifikasi berdasar sensitivitas & risiko | **Visibility** |
| 2 | **Govern** | Ownership, usage policy, approval workflow | **Policy** |
| 3 | **Protect & Control** | Safeguard teknis: batasi akses model, perilaku, tools eksternal | **Safeguards** |
| 4 | **Detect & Recover** | Pantau drift, abuse, insiden; respond, **roll back**, eskalasi | **Oversight / Response** |
| 5 | **Assure** | Validasi aman, sesuai policy, **siap audit** (testing, dokumentasi) | **Confidence** |

**Ketergantungan antar stage ("you can't…"):**
1. *You can't govern what you haven't found.*
2. *You can't control what isn't owned or approved.*
3. *You can't secure what hasn't been scoped.*
4. *You can't respond to what isn't observable or monitored.* (pivot dari preventif ke responsif)
5. *You can't trust what you haven't verified.*

### ⭐ Tabel tujuan, risiko, biaya, stakeholder
| Stage | Purpose | Risiko contoh | Implikasi finansial | Stakeholder |
|---|---|---|---|---|
| Discover & Classify | Identifikasi AI tools & data | **Shadow AI**, aliran data tak terlacak | Pemborosan API & SaaS billing tak terkelola | **Data Owners, IT, DSPM Admins** |
| Govern | Policy, ownership, oversight | IP misuse, policy gap, pemakaian tanpa owner | Denda / spend terbuang karena term tak jelas | **Legal, Risk, Compliance, AI Review Boards** |
| Protect & Control | Batas teknis & prosedural | **Prompt injection, agent overreach, data leakage** | **Compute spike** dari agent tak aman | **Security Engineering, DevSecOps, Platform** |
| Detect & Recover | Pantau drift/misuse, picu recovery | **Hallucination, drift**, perilaku tak terpantau | Overrun dari **runaway tasks** / silent failure | **ML Engineers, Security Analysts, IR Teams** |
| Assure | Verifikasi trust, compliance, readiness | **Black-box models**, safety failure, audit gap | Spend ganda karena AI tak dipercaya | **GRC, Compliance, Product & Security Strategy** |

### 8 kapabilitas → peta teknologi & vendor per stage
| Stage | Kategori teknologi | Contoh vendor/tool |
|---|---|---|
| Discover & Classify | **DSPM** | Cyera, BigID, Securiti, Spirion |
| | **AISPM** | Cyera, Wiz (Google), Microsoft |
| Govern | **IAM** | Okta, Microsoft Entra, Ping |
| | **DSPM & AISPM** | Cyera, Microsoft Purview, Wiz |
| Protect & Control | **AI DLP, Firewalls & Gateways** | Cyera, Zscaler, Netskope, Palo Alto Networks |
| | **AI Model, Agent, Supply Chain Security** | Palo Alto (Protect AI), HiddenLayer, Microsoft, AWS |
| Detect & Recover | **AI Detection & Response** | Check Point (**Lakera**), Cisco AI Defense, Cyera |
| | **Data Lineage / Audit Trail** | Collibra, OpenLineage, Snowflake (TruEra), Cyera |
| Assure | **AI Red Teaming** | Internal red team, Microsoft (**PyRIT**), HiddenLayer |
| | **Data Integrity & Provenance** | Palo Alto (Protect AI), Microsoft, Google, Cyera |

---

### Stage 1 — Discover & Classify (*Visibility is the foundation*)
**Definisi:** identifikasi di mana AI dipakai, tools & agent apa, data apa yang disentuh; katalog AI internal & pihak ketiga; klasifikasi data di prompt/training; lacak aliran.
**Risiko:** **Shadow AI** · **Data blindness** (dataset tak dikenal di prompt, fine-tuning, indexing) · **Untracked access** (tanpa owner/visibilitas).

| Path | Teknologi | Cara discovery |
|---|---|---|
| **BYOAI** | AISPM, DSPM, Data Integrity | Log **SWG / CASB / proxy** + browser telemetry ke domain AI; DSPM untuk data sensitif di datastore yang disambungkan AI; seberapa tepercaya datanya |
| **Embedded** | AISPM, DSPM, Data Integrity | **SaaS inventory + SSO log**; **admin console & release notes vendor** (fitur auto-enabled); DSPM memetakan objek (CRM, EHR, data lake) yang memberi makan fitur AI |
| **Built & Blended** | AISPM, DSPM | **Scan repo, CI/CD, cloud account** untuk AI SDK, endpoint, framework agent, model self-hosted; **wajib registrasi** lewat change management/katalog; DSPM memetakan sumber agent, RAG, training set |

**Kontrol teknis:** **DSPM** (*classify data*: tag PII/PHI/source code/IP di dataset, log, prompt) · **AISPM** (*AI tool & flow inventory* → katalog sistem AI) · **Data Integrity & Provenance** (*trace data origins*: sumber training/RAG/prompt corpus, deteksi kontaminasi & IP misuse).

**⭐ Inventory to action:** overlay **DSPM Data Map** (Emails, IP High Risk, PCI, IP Low Risk) × **AISPM AI Map** (ChatGPT/BYOAI, Salesforce/Embedded, agent Built & Blended). **Irisan** (data sensitif bertemu AI) = sistem **high-risk** yang didahulukan untuk owner, policy, kontrol.

**Governance:**
| Framework | Kontrol |
|---|---|
| **NIST AI RMF – Map** | Inventory & contextual understanding |
| **ISO/IEC 42001 – Clause 4** | Define organizational scope & roles (context of the organization) |
| **Internal policy** | **AI Tool Registry & Approval Workflow** (semua AI dicatat, direview, punya owner sebelum dipakai) |
Metrik maturity: **% sistem AI terdaftar**, % pakai sumber data yang disetujui.

---

### Stage 2 — Govern (*Policy, ownership, and oversight bring AI security to life*)
**Definisi:** oversight & akuntabilitas: approval, tanggung jawab, usage policy, **risk tiers**.
**Risiko:** **Unowned AI use** · **Policy gaps** · **Misaligned risk** (tanpa review terpusat).
Pola untuk semua path: **register → approve → constrain**.

| Path | Yang dibutuhkan governance |
|---|---|
| **BYOAI** | **GenAI Acceptable Use Policy (AUP)**; approval tim/departemen + tipe data yang didukung; SSO/RBAC + kontrol plugin, upload, export |
| **Embedded** | **Register SaaS dengan fitur AI & agent aktif**; enablement terhubung ke **change/risk review** & standar konfigurasi; AI masuk **vendor due diligence** & runbook |
| **Built & Blended** | Register tiap model/agent + use case + owner; **approved model list** (API & self-hosted) + lacak akses & kredensial; tentukan **tools yang boleh dipanggil agent** + batas runtime, data scope, permission |

**Kontrol teknis:** **AISPM** (*AI usage approval & tracking* = **system of record**) · **IAM** (*RBAC*: siapa boleh pakai tool/model/aksi apa) · **AISPM** (***Policy-as-code governance***: approved model, aturan data, batas runtime sebagai konfigurasi reusable).

**Governance:**
| Framework | Kontrol |
|---|---|
| **NIST AI RMF – Govern** | Assign governance roles & responsibilities (owner, approver, eskalasi) |
| **ISO/IEC 42001 – Clause 5.3** | **Leadership & commitment** to AIMS (executive buy-in) |
| **EU AI Act – Article 9** | **Risk management system** untuk AI **high-risk** |
| **NIST AI RMF – Measure** | Oversight & auditability (log, audit trail) |

---

### Stage 3 — Protect & Control (*Boundaries turn AI from a wildcard into a trusted tool*)
**Definisi:** AI berperilaku sesuai guardrail; enforce policy, isolasi operasi sensitif, mitigasi prompt injection, leakage, tool overreach.
**Risiko:** **Prompt injection** (langsung atau tersembunyi di konten, file, hasil tool) · **Agent / tool overreach** (agent, plugin, MCP tool di luar scope) · **Data leakage via outputs**.

| Path | Teknologi | Enforcement |
|---|---|---|
| **BYOAI** | AI Gateway/DLP, IAM | Traffic lewat **AI-aware gateway** (filter, redaksi, log); RBAC/SSO, **blok akun pribadi**; kontrol **clipboard, upload, extension** |
| **Embedded** | AI Gateway/DLP, IAM | Batasi **objek/field data** yang bisa diakses agent; policy prompt/output via API; connector & secret **as code** dengan approval |
| **Built & Blended** | AI Gateway/DLP, IAM | Scope tool/API **per identitas agent**; harden runtime self-hosted; policy atas prompt, konteks, output, tool call; **allowlist, parameter rules, approval, budget** |
*Makin besar kepemilikan, makin dalam enforcement*: BYOAI = **edge**, Embedded = **konfigurasi**, Built & Blended = **semuanya**.

**Kontrol teknis:** **AI Gateway/DLP** (*prompt filtering, redaction, logging*) · **IAM** (*boundaries & runtime isolation*: SSO/RBAC, service identity least privilege, **short-lived token**, prod vs non-prod, conditional access) · **AI Gateway/DLP** (*constrain tool calls*: allowlist, validasi parameter, approval, budget, rate limit, **safe mode dry-run/reversible**; sandboxing, pin versi, vetting package pihak ketiga).

**Governance:**
| Framework | Kontrol |
|---|---|
| **OWASP LLM01, LLM05** | Prompt injection & **output handling** |
| **NIST AI RMF – Manage** | **Operational boundary definition** |
| **ISO/IEC 42001 – Annex A.6.2 & A.9** | **Model & agent role definition** (asisten, recommender, decision support, automation) → cegah ***role creep*** |
| **Internal policy** | **Token & action scoping** (least privilege token, tools, aksi; read vs write, internal vs eksternal) |

---

### Stage 4 — Detect & Recover (*You can't respond to risk without real-time signals*)
**Definisi:** identifikasi & reaksi terhadap perilaku AI yang tidak aman/terdegradasi: **monitoring + alerting + response playbook**.
**Risiko:** **Hallucinations** · **Output drift** (data upstream berubah, update model vendor, pola prompt baru) · **Agent misuse** (termasuk **agent-to-agent calls**).
Tiga lapis: **observability** (log prompt, tool call, konteks, output) → **detection** (threshold anomali) → **recovery** (pause integrasi, **roll back versi model**, matikan plugin, eskalasi).

**AIDR (AI Detection & Response)** per path, ritme *discover → detect → respond*:
| Path | Discover | Detect | Respond |
|---|---|---|---|
| **BYOAI** | SWG/CASB/proxy, **DNS**, browser telemetry, **SSO events** | Sinyal prompt/output, tujuan tak biasa, indikator data sensitif | **Blok domain/app**, cabut sesi/token, isolasi user/endpoint |
| **Embedded** | **SaaS audit log**, admin console, feature telemetry (siapa mengaktifkan apa) | Anomali (lonjakan, aksi tak biasa, workflow berisiko) | **Feature flags / kill switch**, rollback permission, perketat policy |
| **Built & Blended** | Telemetry agent/service + **trace tool call** (prompt → retrieval → tool → action) | Urutan tool aneh, retry berulang, pelanggaran policy, akses data tak terduga | **Session containment**, matikan connector, cabut token, **automated rollback** |

**Kontrol teknis (semua AIDR):** **End-to-end visibility** (trace + timeline investigasi) · **Active enforcement** (⭐ urutan **observe → warn + HITL → block & restrict**; risk-tier: approval, budget, rate limit, safe mode) · **Restore stability** (kill switch, karantina sesi, cabut token, **rollback ke baseline known-good**, perketat kontrol pasca-insiden).
Titik enforcement: BYOAI = **gateway**; Embedded = **feature flag & permission vendor**; Built & Blended = **runtime agent sendiri**.

**Governance:**
| Framework | Kontrol |
|---|---|
| **NIST AI RMF – Manage** | **AI Incident Response Playbooks** (definisi insiden, siapa diberi tahu, kapan rollback/suspend agent) |
| **ISO/IEC 42001 – Clause 10** | **AI-specific business continuity** (restorasi layanan AI, terhubung ke BC/DR & SLA) |
| **Internal policy** | **Escalation paths & ownership** (siapa approve rollback, siapa lapor ke pelanggan/regulator; otomatis vs manual) |
*Tanpa ini, observability cuma menghasilkan alert yang tidak dimiliki siapa pun.*

---

### Stage 5 — Assure (*Trust is earned through transparency, testing, and continuous oversight*)
**Definisi:** membuktikan AI tepercaya, patuh, berperilaku sesuai harapan: evaluasi terstruktur, dokumentasi, audit (safety, fairness, explainability), sebelum & sesudah deploy.
**Risiko:** **Unmonitored model behavior** · **Stale or weak evidence** (dites sekali saat launch, lalu berubah) · **Unowned attestations** (tak ada yang menandatangani readiness / menjawab regulator).
Bentuk: conformance & red-team test sebelum launch, evaluasi berkala (kualitas, safety, bias, robustness), logging, **model cards**, audit periodik.

| Path | Red Team | Data Trust | Audit Trail |
|---|---|---|---|
| **BYOAI** | Drill jailbreak/prompt injection pada use case yang disetujui | **"Approved inputs"** + redaksi/tolak paste & upload sensitif | Log user, tool, **keputusan policy (allow/block)** → *gateway logs = bukti* |
| **Embedded** | Uji copilot/agent **setiap update vendor** (injection, unsafe retrieval) | Verifikasi **tenant scope, permission, sensitivity label** dihormati | Pemakaian AI + akses data + approval terkait **change event**; bukti disclosure **Article 50** |
| **Built & Blended** | Tes agent **kontinu** (tool abuse, exfil, privilege escalation) + **regresi** | Lineage **source → chunk → retrieval → output/action**; deteksi poisoning & drift | **End-to-end chain evidence** + findings, exceptions, approvals |
*Kedalaman bukti tumbuh seiring kepemilikan.*

**Kontrol teknis:** **AI Red Team** (*continuous testing & regression*, re-run saat model/tools/data/prompt berubah) · **Data Integrity & Provenance** (*verified sources & lineage*, allowlist sumber) · **Audit Trail** (*evidence*: trace end-to-end, keputusan policy, laporan coverage/violation/regression).

**Governance:**
| Framework | Kontrol |
|---|---|
| **NIST AI RMF – Measure** | **Ongoing evaluation & testing** (red team, monitoring evidence) |
| **ISO/IEC 42001 – Clause 9** | **Internal audit & management review** |
| **Internal policy** | **Readiness sign-off & evidence ownership** |

---

### ⭐ Tabel ringkasan 5 stage
| Stage | Risiko kunci | Cost exposure | Kontrol teknis | Framework |
|---|---|---|---|---|
| **Discover & Classify** | Shadow AI, tool tak terlacak, data tak dikenal | SaaS/API tak dianggarkan | **DSPM, AISPM, Data Integrity** | **NIST Map**, **ISO Clause 4** |
| **Govern** | Tanpa policy, owner ambigu, IP misuse | Penalti, over-licensing | **AISPM, IAM** | **NIST Govern**, **ISO Clause 5**, **EU AI Act risk classification** |
| **Protect & Control** | Prompt injection, tool tak aman, leakage | Plugin misuse, compute overrun, **cloud egress** | **AI Gateway/DLP, IAM** | **OWASP LLM01, LLM05, LLM06**, **NIST Manage**, **ISO Annex A.6.2 & A.9** |
| **Detect & Recover** | Drift, misuse, tanpa rollback | Deteksi telat → tagihan model/API membengkak | **AIDR** | **NIST Measure & Manage**, **ISO Clause 9 & 10** |
| **Assure** | Black-box, gagal audit, kurang kepercayaan | Waste dari output tak tepercaya | **Data Integrity/Provenance, AI Red Team, Audit Trail** | **NIST Govern/Measure**, **ISO Clause 9.1** |

### Studi kasus
| Stage | **MedSecure** (Built & Blended: RAG agent di API pihak ketiga + model klinis di private VPC) | **BrightTech** (Embedded: BrightBot di Agentforce + Zendesk AI + M365 Copilot) |
|---|---|---|
| Discover & Classify | DSPM, AISPM, Data Integrity · **NIST Map** (inventaris AI & lineage) | AISPM, DSPM · **NIST Map** (fitur & agent aktif + data yang dijangkau) |
| Govern | AISPM, IAM · **ISO Clause 5** (scope, roles, approval) | IAM, AISPM · **ISO Clause 5.3** (owner & approval mengaktifkan fitur) |
| Protect & Control | AI Firewall/DLP, IAM · **OWASP LLM01/LLM05** | AI Firewall/DLP, IAM · **OWASP LLM06** (permission agent **di bawah admin** yang mengaktifkan) |
| Detect & Recover | AIDR · **NIST Manage** (playbook drift/misuse; pause model API, rollback, **failover ke model in-house**) | AIDR · **Internal policy** (**feature kill switch** + jalur eskalasi) |
| Assure | Data Integrity, Red Team, Audit Trail · **ISO Clause 9** | Audit Trail, Red Team · **EU AI Act Art. 50 + ISO Clause 9** (disclosure AI; bukti dari log vendor; red team **setiap rilis vendor**) |
*You can govern what you did not build, if you treat vendor agents like production systems.*

### Menuju Module 4
Tidak bisa mengamankan semua sistem sama dalamnya → perlu posisi sekarang per stage & per path → prioritas berdasarkan dampak bisnis, risiko, sumber daya. *The journey tells you what good looks like; the maturity model tells you where you stand and what to do next.*

### Catatan Senior Engineer (di luar materi)
1. **Peta framework per stage = bahan soal paling padat.** Hafalan cepat:
   - **NIST AI RMF:** Map → D&C · Govern → Govern · Manage → P&C dan D&R · Measure → Govern (auditability), D&R, Assure.
   - **ISO/IEC 42001:** **Clause 4** (konteks/scope) → D&C · **Clause 5 / 5.3** (leadership, roles) → Govern · **Annex A.6.2 & A.9** (life cycle, role model/agent) → P&C · **Clause 9** (audit & review) → Assure (dan D&R) · **Clause 10** (improvement/continuity) → D&R.
   - **OWASP:** LLM01 + LLM05 → P&C; LLM06 → P&C (BrightTech).
   - **EU AI Act:** **Art. 9** (risk management system, high-risk) → Govern · **Art. 50** (transparansi) → Assure (BrightTech).
2. **Jangan tertukar dengan course DSPM:** di DSPM, stage ke-4 "Monitor & Respond" dan ke-5 "Destroy". Di AI: **Detect & Recover** dan **Assure**. Dan "Assure" ≠ "Audit Trail" saja; ia gabungan red team + provenance + audit trail.
3. **Urutan enforcement AIDR (observe → warn/HITL → block)** adalah praktik bagus yang sama dengan tuning rule SIEM/SOAR di SOC lo: jalankan mode detect dulu, ukur false positive, baru blok. Ini juga jawaban kalau soal menanyakan "langkah pertama active enforcement".
4. **Untuk bank:** "AI incident" perlu definisi formal di playbook IR (harmful output, agent overreach, data exposure, unsafe autonomy) dan terhubung ke **BC/DR** (ISO Clause 10): kalau chatbot nasabah dimatikan, proses manual cadangannya apa? Itu sering terlupa dan ditanya auditor.
5. **Daftar vendor = materi marketing**, tapi bisa muncul di soal sebagai "kategori teknologi untuk stage X". Pegang **kategori**, bukan nama vendor. (Catatan: Lakera kini milik Check Point, Protect AI milik Palo Alto, sesuai materi.)

### Cek Pemahaman
1. Urutkan 5 stage dan sebutkan kata kunci footer masing-masing.
2. Stage mana yang dipetakan ke **ISO 42001 Clause 4**, dan mana ke **Clause 10**?
3. Apa urutan **active enforcement** di AIDR?
4. Untuk Embedded AI, di mana titik enforcement Detect & Recover?
5. Kenapa BrightTech dipetakan ke **OWASP LLM06** di Protect & Control?

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-2"></a>

## Lesson 2 — Module 3 Quiz | Security for AI Journey
> ⏳ Belum dikerjakan. Skor & catatan soal yang tidak ada di materi akan ditambahkan di sini.

[⬆ Kembali ke daftar lesson](#daftar-lesson)
