# 2. Module 2 — Common AI Adoption Paths, Risks and Controls

> **Bab 4. Certified AI Security Practitioner** · Course e-learning Cyera AI Security School, 2 item (halaman bacaan 34 section + quiz)

## Daftar Lesson
| # | Lesson | Tipe | Inti |
|---|---|---|---|
| 1 | [Module 2: Common AI Adoption Paths, Risks and Controls](#lesson-1) | Bacaan (34 section) | Tes 2 pertanyaan, 4 risk theme, 8 kapabilitas security, 4 framework, risiko & kontrol per path, tabel ringkasan, MedSecure & BrightTech |
| 2 | Module 2 Quiz \| Common AI Adoption Paths | Online Quiz | ⏳ |

## Ringkasan Satu Kalimat
> **Cara AI masuk ke organisasi menentukan apa yang bisa lo lihat, kontrol, dan buktikan.** Klasifikasikan tiap sistem AI ke satu path (BYOAI / Embedded / Built & Blended) dengan **tes 2 pertanyaan**, lalu pakai **3 kontrol teknis utama** milik path itu. **Tidak ada path yang low risk**, hanya beda jenis risikonya.

---

<a id="lesson-1"></a>

## Lesson 1 — Module 2: Common AI Adoption Paths, Risks and Controls
> **Sumber:** Cyera Certification → Certified AI Security Practitioner → Common AI Adoption Paths → Module 2
> **Tipe:** Bacaan, 34 section, 5 bagian (Intro · BYOAI · Embedded · Built & Blended · Recap)

### Learning objectives: Understand → Analyze → Control
**Understand** 3 path · **Analyze** kerentanan di layer **input, output, orchestration** · **Control** teknis & governance (selaras NIST AI RMF, ISO/IEC 42001, EU AI Act, OWASP).

### Inventory dulu
*Visibility is the foundation of every AI security strategy.* Inventaris harus mencatat **Tools & Models**, **Data Flows** (data sensitif di prompt, training, fine-tuning, RAG), **Behaviors & Risk** (cuma menjawab, atau mengakses/memutuskan/bertindak?).
**Atribut pertama yang dicatat = adoption path**, karena menentukan di mana mencari:
| Path | Terlihat di |
|---|---|
| BYOAI | **Proxy & browser telemetry** |
| Embedded AI | **SaaS admin consoles** |
| Built & Blended | **Repo, pipeline, cloud account** sendiri |

### ⭐ 3 adoption path (Gartner)
| Path | Definisi | Siapa memiliki apa | Contoh |
|---|---|---|---|
| **BYOAI** | Tool AI **standalone** yang dibawa departemen/individu | Vendor menjalankan semuanya; lo cuma kontrol **identity & acceptable use** | ChatGPT Enterprise untuk sales, HeyGen marketing, Perplexity akun pribadi, Claude, Gemini, Cursor |
| **Embedded AI** | Fitur AI & agent bawaan vendor di platform bisnis yang **sudah dipakai**; **admin menyalakan** | Lo: **konfigurasi, koneksi data, role**; vendor: **model & runtime** | Salesforce Agentforce, M365 Copilot, ServiceNow Now Assist, Snowflake Cortex AI |
| **Built and Blended AI** | **Organisasi menulis kode AI sendiri**. **Blended** = app/RAG/agent di atas API foundation model (Bedrock, Azure OpenAI, Vertex). **Built** = model di-fine-tune/train/self-host | Lo memiliki **arsitektur, prompt, routing data, dan tanggung jawab** | Bedrock AgentCore support agent, LangGraph + MCP, Llama fine-tuned di private VPC |

### ⭐ Tes 2 pertanyaan ("Which path is it?")
1. **Orang lo menulis kode, atau mengonfigurasi produk vendor?** Menulis & deploy kode → **Built and Blended, full stop.** *Configuring is not coding.*
2. Kalau dikonfigurasi: **AI-nya tinggal di mana?** Produk AI standalone → **BYOAI**. Di dalam platform bisnis yang dipakai untuk tujuan lain (CRM, ticketing, productivity, data) → **Embedded**.

**Contoh satu vendor, empat posisi (Claude):**
| Situasi | Path |
|---|---|
| claude.ai akun pribadi | **BYOAI** (unsanctioned) |
| IT beli Claude for Enterprise + SSO | **Tetap BYOAI** (sanctioned) |
| User sambungkan ke Google Drive lewat connector Anthropic | **Tetap BYOAI** (blast radius lebih luas; connector jadi titik kontrol) |
| Engineer bikin agent dengan Claude Agent SDK di AWS sendiri, panggil Claude API | **Blended** |
| Fine-tune/self-host model open-weight untuk agent itu | **Built** |

**Agent builder vendor** (Agentforce Agent Builder, **Copilot Studio**, Zendesk) di runtime & model vendor = **Embedded** (Microsoft menyebutnya *SaaS agent*). Kode lo di API model mereka = **Blended** (*PaaS agent*). Kode + model lo = **Built**.

**3 aturan edge case:**
1. **Sanctioning does not change the path** (yang berubah visibilitas, bukan path).
2. **Classify systems, not companies** (setiap perusahaan ada di ketiga path sekaligus).
3. **Chains: name the system by the part you own most.**

### 4 risk theme lintas stack
| Theme | Isi |
|---|---|
| **Unclassified data** | Prompt, training set, index berisi data sensitif tanpa label |
| **No data lineage** | Tidak bisa melacak data apa dipakai, kapan, oleh siapa, untuk output apa |
| **No runtime control** | AI bertindak saat inference tanpa batas, approval gate, atau visibilitas |
| **Regulatory blind spots** | Gap retensi, consent, explainability |

### ⭐ 8 kapabilitas security AI (control plane)
| Kelompok | Kapabilitas | Fungsi |
|---|---|---|
| **Discover & govern** | **DSPM** | Temukan, klasifikasi, kontrol data sensitif di pipeline, prompt, training set, RAG, memory |
| | **AISPM** (AI Security & Posture Mgmt) | **Inventaris** model, copilot, agent, plugin, connector + pemakainya; terapkan policy |
| **Monitor & protect** | **IAM** | Siapa (manusia **atau agent**) boleh akses/query/ubah AI |
| | **AI Firewalls, DLP & Gateways** | Di jalur traffic: blok prompt injection, kebocoran output, completion tidak aman |
| | **AI Detection & Response** | Pantau rantai **prompt-to-action**, deteksi & containment |
| **Recover & trust** | **Audit Trail / Lineage** | Bukti audit: apa terjadi, dengan data apa, disetujui siapa |
| | **Data Integrity & Provenance** | Lacak asal sumber, deteksi **poisoning** / risiko IP |
| | **AI Red Team** | Uji terus terhadap jailbreak, prompt injection, tool abuse |

### ⭐ 4 framework
| Framework | Inti di materi |
|---|---|
| **NIST AI RMF** | Framework AS, **4 fungsi: Map, Measure, Manage, Govern** |
| **ISO/IEC 42001** | Standar internasional **pertama** untuk **AI management system** (leadership, training data, monitoring, incident response) |
| **OWASP Top 10 for LLMs** | Daftar risiko praktis (prompt injection, sensitive info disclosure, excessive agency…), kini berpasangan dengan **OWASP Top 10 for Agentic Applications** |
| **EU AI Act** | Regulasi **berbasis tier risiko** (dokumentasi, oversight, explainability), berlaku untuk AI yang berdampak ke warga EU. **Transparansi berlaku 2 Agustus 2026**; kewajiban **high-risk mundur ke Desember 2027** (Digital Omnibus) |

### Tiga pertanyaan yang ditanyakan ke setiap path
**Visibility** (bisa lihat data ke mana?) · **Access** (bisa kontrol siapa akses?) · **Auditability** (bisa audit apa yang diberikan/diputuskan?)

---

### Path 1 — BYOAI
- Akses lewat browser, desktop/mobile app, **extension**, **agentic browser**; akun pribadi atau korporat. Alur: user → dokumen sensitif → copy/paste prompt → **model eksternal**.
- Dua rasa: **sanctioned enterprise tier** (SSO, retensi, connector) vs **unsanctioned personal account** (= **shadow AI**; ±**sepertiga** pengguna AI hanya pakai akun pribadi).
- 3 pertanyaan: visibility **jarang** · access **unlikely** · audit **tidak** (consumer tier tanpa log; enterprise tier sebagian di console vendor).
- **2026: BYOAI sekarang bertindak**: agentic browser & coding agent desktop jalan dengan kredensial karyawan (*copy-paste problem → act-on-my-behalf problem*).

| 4 risiko BYOAI | Isi |
|---|---|
| 01 **Shadow input & memory retention** | Data sensitif ditempel ke chat publik; consumer tier bisa menyimpan/melatih dari prompt |
| 02 **Lack of RBAC/ABAC or access control** | Akun pribadi melewati IAM/SSO |
| 03 **Unverifiable or untrusted output** | Tanpa jejak sumber: hallucination, IP misuse, bias |
| 04 **Data loss via shadow AI** | Melewati DLP, klasifikasi, redaksi; tanpa log/forensik |

| Kontrol teknis BYOAI | Kapabilitas | How |
|---|---|---|
| **Prompt & response filtering** | **AI Gateway** | Arahkan traffic lewat gateway/proxy, inspeksi, log, **redact** data sensitif |
| **Corporate instance control** | **IAM** | SSO/RBAC untuk app yang disetujui, arahkan ke instance korporat, **blok akun pribadi**, log akses |
| **Plugin inventory & scoping** | **AISPM** | Inventaris & **allowlist** plugin/connector, batasi upload/export per grup |

| Governance BYOAI | Mapping |
|---|---|
| **OWASP LLM** | **LLM01** Prompt Injection (guardrail policy) · **LLM06** Excessive Agency (user paham batasan, terutama mode agent) · **LLM02** Sensitive Information Disclosure (edukasi apa yang boleh ditempel) |
| **NIST AI RMF** | **Govern** function: peran, acceptable use, akuntabilitas |
| **ISO/IEC 42001** | **Clause 5.3**: tanggung jawab evaluasi pemakaian, oversight, dokumentasi |
Artefak praktis: **GenAI acceptable use policy + daftar pendek tool sanctioned dengan instance korporat**. *Give people a safe yes and shadow use drops.*

---

### Path 2 — Embedded AI (path **BrightTech**)
- *Hides in plain sight*: aktif lewat **admin toggle atau default**. Alur: Internal App → **Embedded Engine** → **model pihak ketiga vendor**.
- 3 pertanyaan: visibility **parsial** · access **kadang** (fitur AI tidak selalu ikut RBAC/SSO) · audit **terbatas** (log prompt jarang; "explanation" = ringkasan, bukan traceability).
- **2026: agency**: dulu menyarankan, kini **menutup case, update record, memicu workflow**.
- ⚠️ ***Treat a vendor agent like a new user with the permissions of everyone who enabled it.***

| 3 risiko Embedded | Isi |
|---|---|
| **Invisible AI features = data exposure** | Auto-enabled, agent vendor membaca/bertindak tanpa oversight |
| **No auditability of AI actions** | Keputusan di "black box" SaaS |
| **Model supply chain & shadow AI** | Bergantung pada provenance model vendor; tim bisnis bisa mengaktifkan tanpa review |

| Kontrol teknis Embedded | Kapabilitas | How |
|---|---|---|
| **Data classification & risk tagging** | **DSPM** | Label data kritis, alirkan tag ke konfigurasi SaaS, DLP, IAM (agent mewarisi permission user) |
| **AI feature, model & config inventory** | **AISPM** | Inventaris fitur AI, endpoint, agent, plugin, konfigurasi; pantau posture |
| **AI action & data-flow traceability** | **Audit Trail / Lineage** | Tangkap prompt, output, model, sumber data, user, histori konfigurasi dari **audit API vendor** |

| Governance Embedded | Mapping |
|---|---|
| **ISO/IEC 42001** | **Annex A.6.2 (AI system life cycle)**: prosedur mengaktifkan, memantau, update fitur; *menyalakan agent = deploy sistem produksi baru* |
| **NIST AI RMF** | **Manage** function |
| **EU AI Act** | Klasifikasi **high-risk** + **Article 50** (asisten customer-facing **wajib mengungkap bahwa ia AI**; berlaku 2 Agustus 2026) → kasus **BrightBot** |

---

### Path 3 — Built and Blended AI (path **MedSecure**)
**Built (model sendiri)** — fine-tuned/open-weight di cloud/on-prem sendiri (Llama, Mistral, **Ollama di laptop engineer**). Alur: Internal App → **Self-Hosted Model Runtime** → Internal App. 3 pertanyaan: visibility **sering tidak** · access **unlikely** · audit **tidak** (kecuali lo bikin logging sendiri). Versi course lama menyebutnya *Embedded AI on IaaS*: **salah**, sekarang Built.

| 3 risiko Built | Isi |
|---|---|
| **Training set contamination** | Data sensitif tertanam di bobot, tak bisa dihapus |
| **Unhardened runtimes** | Tanpa enkripsi, segmentasi, RBAC |
| **No lifecycle or rollback controls** | Perilaku bergeser tanpa sinyal; tanpa QA/rollback |

**Blended (agent lo, model mereka)** — app/RAG/copilot/agent di atas API (Bedrock, Azure OpenAI, Vertex): workflow multi-langkah, akses tools, **emergent behavior**, memori persisten. Contoh workflow agent: Connect to Source → Retrieve Record → Transform Record → Connect to Target → Upload. 3 pertanyaan: visibility **sering tidak** · access **sulit tanpa guardrail** · audit **jarang end-to-end**.

| 3 risiko Blended | OWASP |
|---|---|
| **Untrusted context & sensitive synthesis** | **ASI06** memory & context poisoning + **LLM08** vector & embedding weaknesses |
| **Excessive agency & tool overreach** | **ASI02** tool misuse + **LLM06** excessive agency |
| **Untraceable action chains & cascade failures** | **ASI08** cascading failures |

| Kontrol teknis Built & Blended | Kapabilitas | How |
|---|---|---|
| **Trusted context & source lineage** | **Data Integrity & Provenance** | Lacak lineage training, RAG, prompt, konteks, output; allowlist sumber |
| **Tool & action scope control** | **IAM** | **Identitas sendiri per agent**, RBAC granular, token ter-scope, **approval untuk aksi berisiko** |
| **Prompt-to-action chain monitoring** | **AI Detection & Response** | Pantau prompt, retrieval, tool call, output, aksi; siap **karantina sesi / cabut token** |

| Governance Built & Blended | Mapping |
|---|---|
| **OWASP** | **LLM04** Data & Model Poisoning + **ASI02** Tool Misuse |
| **ISO/IEC 42001** | **Clause 5.3**: siapa akuntabel atas desain, validasi, monitoring perilaku agent |
| **NIST AI RMF** | **Manage** (risk review sebelum deploy) + **Govern** (peran oversight) |
Artefak: **register setiap agent & model dengan owner bisnis & teknis**, **approved model list**, **scope tool & aksi tertulis per agent**.

---

### ⭐ Tabel ringkasan 1 — tingkat risiko
| Path | Visibility | Access control | Auditability |
|---|---|---|---|
| **BYOAI** | High | High | High |
| **Embedded** | High | **Moderate–high** | **Moderate** |
| **Built** | High | **Moderate** | High |
| **Blended** | High | **Very high** | **Very high** |
*No path is low risk. They are differently risky.*

### ⭐ Tabel ringkasan 2 — 3 risiko khas
| Path | Risk 1 | Risk 2 | Risk 3 |
|---|---|---|---|
| BYOAI | Shadow input & memory retention | Lack of RBAC / access control | Untrusted/unverifiable output |
| Embedded | Invisible AI features = data exposure | No auditability of AI actions | Shadow AI & model supply chain |
| Built | Training set contamination | Unhardened runtimes | No lifecycle/rollback controls |
| Blended | Untrusted context & sensitive synthesis | Excessive agency & tool overreach | Untraceable action chains & cascade failures |
Sumber risiko: BYOAI = **user & akun pribadi** · Embedded = **platform vendor** · Built = **memiliki model** · Blended = **otonomi & akses tools**.

### ⭐ Tabel ringkasan 3 — 3 kontrol teknis utama
| Path | Control 1 | Control 2 | Control 3 | Dipakai oleh |
|---|---|---|---|---|
| **BYOAI** | **AI Gateway** | **IAM** | **AISPM** | Organisasi lo sendiri |
| **Embedded** | **DSPM** | **AISPM** | **Audit Trail / Lineage** | **BrightTech** |
| **Built & Blended** | **Data Integrity & Provenance** | **IAM** | **AI Detection & Response** | **MedSecure** |

### Studi kasus
| | **MedSecure Health** | **BrightTech Solutions** |
|---|---|---|
| Path | **Built & Blended** (RAG agent di API pihak ketiga = Blended; model klinis fine-tuned di private VPC untuk PHI & failover = Built) | **Embedded** (BrightBot di Agentforce, Zendesk AI, M365 Copilot) |
| Risiko utama | PHI lewat prompt, RAG, fine-tuning, API; agent over-scoped ke tools EHR; **drift antar dua model** | **Silent enablement** pada data pelanggan; agent mewarisi permission CRM; log prompt & aksi terbatas |
| Prioritas kontrol | **DSPM** (tag PHI dulu) → Data Integrity & Provenance → IAM → AI D&R | DSPM → AISPM → Audit Trail / Lineage |

### Recap
Diagram 3 lingkaran **AI Type × Risk × Controls = AI Sec**. Risk theme lintas path: **prompt injection, sensitive data leakage, shadow AI, model/supply-chain risk, ungoverned autonomy**. Kontrol harus **purpose-built** per arsitektur. Modul berikutnya: **Security for AI Journey** (5 stage).

### Catatan Senior Engineer (di luar materi)
1. **Soal klasifikasi path pasti keluar.** Pegang kalimat **"Configuring is not coding"** dan **"Sanctioning does not change the path"**. Pengecoh: "IT membeli enterprise tier + SSO" (tetap BYOAI), "admin bikin agent di Copilot Studio" (tetap Embedded), "developer memanggil API model" (Blended).
2. **Kode OWASP yang disebut materi:** LLM01 Prompt Injection · LLM02 Sensitive Information Disclosure · LLM04 Data & Model Poisoning · LLM06 Excessive Agency · LLM08 Vector & Embedding Weaknesses · ASI01, ASI02 Tool Misuse · ASI04 · ASI06 Memory & Context Poisoning · ASI08 Cascading Failures. Klausul: **ISO 42001 Clause 5.3** (BYOAI & Built/Blended) vs **Annex A.6.2** (Embedded). **NIST:** Govern (BYOAI), Manage (Embedded), Manage + Govern (Built/Blended).
3. **Pemetaan ke bank lo:** BYOAI = deteksi upload ke chatgpt.com/claude.ai dari proxy/CASB + blok akun pribadi; Embedded = **M365 Copilot** (risiko #1: oversharing SharePoint/OneDrive → DSPM sebelum rollout; audit lewat **Purview audit log**); Built/Blended = chatbot internal di Azure OpenAI (identitas agent terpisah, scope tools, log prompt-to-action ke SIEM).
4. **AISPM vs DSPM:** DSPM = **datanya** (sensitif apa, di mana); AISPM = **sistem AI-nya** (model/agent/plugin/connector apa yang aktif, konfigurasinya). Gampang tertukar di soal.
5. **Detail tanggal EU AI Act** (Article 50 dari 2 Agustus 2026; high-risk mundur ke Desember 2027 via Digital Omnibus) itu versi materi per 2026. Untuk ujian ikuti materi; untuk kerjaan selalu cek status regulasi terbaru.

### Cek Pemahaman
1. Tim marketing beli **ChatGPT Enterprise** dengan SSO dan menyambungkannya ke Google Drive. Path apa?
2. Admin CRM membuat agent di **Agentforce Agent Builder**. Path apa, dan kenapa bukan Blended?
3. Tiga kontrol teknis utama untuk Embedded AI apa saja?
4. Path mana yang risiko access control & auditability-nya **very high**, dan kenapa?
5. Apa beda AISPM dan DSPM?

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-2"></a>

## Lesson 2 — Module 2 Quiz | Common AI Adoption Paths
> ⏳ Belum dikerjakan. Skor & catatan soal yang tidak ada di materi akan ditambahkan di sini.

[⬆ Kembali ke daftar lesson](#daftar-lesson)
