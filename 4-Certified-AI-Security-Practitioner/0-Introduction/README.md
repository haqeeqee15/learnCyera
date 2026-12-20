# 0. Module 0 — Introduction to the Certification

> **Bab 4. Certified AI Security Practitioner** · Course e-learning Cyera AI Security School, 1 item (halaman bacaan, 16 section)

## Daftar Lesson
| # | Lesson | Tipe | Inti |
|---|---|---|---|
| 1 | [Module 0: Introduction to Certification](#lesson-1) | Bacaan (16 section) | Latar belakang, 4 framework acuan, statistik adopsi AI 2026, 3 adoption path, 5-stage Security for AI Journey, 3 tools, 2 studi kasus |

## Ringkasan Satu Kalimat
> **AI security is not a tool, it's a lifecycle discipline**, dan **data is the fuel** yang menggerakkan AI: integritas AI bergantung pada integritas datanya.

---

<a id="lesson-1"></a>

## Lesson 1 — Module 0: Introduction to Certification
> **Sumber:** Cyera Certification → Certified AI Security Practitioner → Introduction → Module 0 | Introduction to the Certification
> **Tipe:** Bacaan, 16 section (sumber catatan: teks halaman, termasuk isi kartu/bullet slide)

### 1. Latar belakang sertifikasi
- **Author:** Michael Ferguson (principal strategist for security services).
- **Expert advisors:** **Sol Rashidi** (ex-Chief AI Officer, eksekutif Fortune 100) · **Kayla Williams** (CISO, transformasi security) · **Michael Mahar** (advisor AI governance & risk global).
- Berbasis framework Cyera, dan **dipetakan ke 4 framework yang bisa ditegakkan**:

| Framework | Fungsi menurut materi |
|---|---|
| **NIST AI RMF** | Risk mapping, measurement, response |
| **ISO/IEC 42001** | Standar ISO **pertama** untuk **AI management system** |
| **EU AI Act** | Nada regulasi global untuk **risk tiering** & assurance AI |
| **OWASP Top 10 for LLMs** (kini *for LLM and Agentic Applications*) | Kontrol security praktis berbasis perilaku |

### 2. Kenapa sertifikasi ini dibuat
- *AI risk is growing faster than our ability to govern it.*
- **Cyberhaven 2026 AI Adoption & Risk Report** (data dari **222 perusahaan**): **82%** dari 100 GenAI app paling banyak dipakai berisiko **medium–critical**.
- 3 tekanan: adopsi AI cepat di semua fungsi (marketing, sales, HR, finance, CS: copilot, RAG assistant, autonomous agent) · security & governance tertinggal · tool tak terkelola, kebocoran data, akses tak jelas, **hallucinated content**, **over-permissioned agents** tanpa playbook.
- Berlaku baik tim yang **membangun** AI, **menyalakan** AI di platform yang sudah dipakai, atau **mengatur** tool yang dibawa sendiri oleh karyawan.

### 3. Apa yang bukan & apa yang menjadi fokus
| Bukan cuma soal | Fokusnya |
|---|---|
| Mengamankan satu model / satu app AI | Memahami **pemakaian AI di seluruh bisnis**: tools, pipelines, agents (copilot, chatbot, plug-in, RAG, API, fitur embedded) |
| Memilih GenAI tool yang tepat | Mengidentifikasi **di mana risiko muncul, sebelum & sesudah deploy** (data prep, indexing, tuning, deployment, dan setelah live) |
| Mencegah satu hallucination / satu prompt injection | Menstrukturkan **maturity lintas People, Process, Technology** dalam skala |

⭐ **Key message (akan diulang terus):** ***AI security is not a tool, it's a lifecycle discipline.*** AI security dibangun bertahap, bukan dinyalakan.

### 4. Course goals (3)
| # | Goal | Isi |
|---|---|---|
| 1 | **Understand** | Cara kerja AI, di mana risiko muncul, kenapa model security tradisional kurang; risiko baru seperti **model drift, data poisoning, hallucination** |
| 2 | **Navigate** | Pakai **5-stage Security for AI Journey** untuk memetakan ancaman ke kontrol, framework, ownership |
| 3 | **Mature** | Nilai posture sekarang, susun jalan maju dengan maturity model Cyera + NIST AI RMF, ISO 42001 |

### 5. Untuk siapa
- **Data, Security & DevOps professionals** (data sensitif yang dipakai AI, cloud pipeline, akses fine-tuning)
- **AI/ML Engineers & Platform Owners** (model, pipeline, copilot, sistem RAG)
- **Compliance, Risk & Governance Leads** (transparansi, dokumentasi, eksposur regulasi AI)
- **Business Leaders** (trust & akuntabilitas dalam adopsi AI)
- *If AI touches your data, systems or customers, this certification is for you.*

### 6. The AI Boom — statistik 2026 (rawan keluar)
| Angka | Sumber | Isi |
|---|---|---|
| **83%** | Zscaler ThreatLabz 2026 AI Security Report | Lonjakan aktivitas AI enterprise year-over-year (hampir 1 triliun transaksi, >3.400 aplikasi) |
| **39,7%** | Cyberhaven 2026 | Interaksi dengan AI tool yang melibatkan **data sensitif**; rata-rata karyawan memasukkan info proprietary ke AI **±1x tiap 3 hari** |
| **6x** | Netskope Cloud and Threat Report 2026 | Pertumbuhan prompt ke GenAI app per organisasi dalam setahun (**±3.000 → 18.000/bulan**) |

GenAI sudah tertanam di: customer service, HR & talent, marketing/finance/legal tools. *AI is not a future initiative. It is already everywhere in your business.*

### 7. The Skills Gap
| Angka | Sumber |
|---|---|
| **4 juta+** profesional cybersecurity dibutuhkan global | ISC² Cybersecurity Workforce Study 2023 |
| **57%** tim mengaku **understaffed** | — |
| **58%** IT leader: kurang training/skill = penyebab utama breach | Fortinet 2024 Cybersecurity Skills Gap Report |

Kebanyakan organisasi security belum punya yang **spesifik AI**: kontrol untuk **prompt injection / over-permissioned agents** · **maturity model** · **ownership framework** (approval pemakaian AI, evaluasi model, klasifikasi konten yang di-index).

### 8. ⭐ Data Is the Fuel
*AI doesn't think. It predicts* — berdasarkan data yang diberikan. **3 jalur data masuk ke AI:**
| Jalur | Arti |
|---|---|
| **Trained on** | Data untuk membangun model |
| **Prompted with** | Data yang diberikan saat run time |
| **Given through its tools** | **Files, search, RAG, MCP**: menentukan apa yang bisa dilihat & dilakukan sistem |

Data **salah/hilang, tak terklasifikasi, toxic/bias, terekspos tanpa guardrail** → AI mewarisi & **memperbesar** risikonya. Contoh: chatbot dilatih data rekrutmen bias → diskriminasi; RAG mengindeks kontrak tanpa klasifikasi → bocor term finansial; agent CS diberi data privat → bocor ke user lain. **Missing data sama berbahayanya**: agent akan **menebak** dengan percaya diri tanpa dasar.

### 9. Bekal yang dibutuhkan
- Dasar **data protection, cloud security, IAM, DevSecOps**.
- Pernah memakai/mengamati GenAI (ChatGPT, Copilot, Gemini, asisten internal).
- **Curiosity & learning mindset** (*yang paling penting*). Pertanyaan baru: apa itu "identity" kalau agent bertindak otonom? "boundary" kalau model memutuskan di luar kontrol? "governance" kalau tim bisa bypass lewat prompt?

### 10. 6 outcome
Lead with clarity · **Understand common AI adoption paths** · Apply the AI security journey · **Map to known frameworks** (NIST AI RMF, ISO/IEC 42001, OWASP LLM Top 10, EU AI Act) · Guide towards AI maturity · Earn certification (badge + certificate).

### 11. ⭐ Struktur course (5 modul)
![Lima modul course](img/00-12_five-modules.jpg)

| Modul | Isi |
|---|---|
| **1 Origin & Taxonomy** | Evolusi AI dari symbolic/expert systems → LLM → agents; anatomi sistem AI; kenapa perilaku **probabilistik** mengubah security |
| **2 Common AI Adoption Paths** | 3 path (istilah **Gartner**): **BYOAI** (departemen bawa tool sendiri) · **Embedded AI** (vendor menambahkan fitur AI & agent ke aplikasi yang sudah dipakai) · **Built and Blended AI** (tim sendiri membangun di atas API foundation model atau model yang di-tune & di-host sendiri) |
| **3 Security for AI Journey** | **5 stage: Discover & Classify → Govern → Protect & Control → Detect & Recover → Assure** |
| **4 Security for AI Maturity Model** | Posture dari reaktif ke optimized dengan **Cyera AI Maturity Model**; target per stage |
| **5 Establish & Prioritize Action Plans** | Gap → langkah **near / mid / long-term** |

### 12. 3 tools + 2 studi kasus
| Tool | Dipakai di |
|---|---|
| **AI Security Maturity Model** (current & target per stage, lihat gap) | Module 4 |
| **Maturity Actionable Steps** (teknis, proses, governance; dipetakan ke NIST AI RMF, ISO/IEC 42001, OWASP Top 10, EU AI Act) | Module 4 |
| **Action Planning Table** (near/mid/long-term per 5 stage) | Module 5 |

| Studi kasus | Adoption path |
|---|---|
| **MedSecure Health** | **Built and Blended AI** |
| **BrightTech Solutions** | **Embedded AI** |
| (organisasi lo sendiri) | **BYOAI** — *setiap perusahaan pasti punya* |

### 13. Sertifikasi lanjutan di AI Security School
| Topik | Sertifikasi |
|---|---|
| Data itu sendiri | **DSPM Practitioner → DSPM Architect** (✅ sudah lo selesaikan, Bab 1–3) |
| Trust pada data | AI Trust Practitioner → AI Data Trust Architect |
| Governance AI | AI Governance Practitioner |
| Agent | Agentic Security Practitioner (agents, tools, **MCP connectors**, skills) |

### 14. Ujian
Multiple choice; mencakup prinsip AI security, **3 adoption path**, **5-stage journey**, framework, dan manajemen risiko berbasis maturity. **Passing score 80%**, CPE points, certificate + LinkedIn badge.

### Catatan Senior Engineer (di luar materi)
1. **Ini course yang paling nyambung ke kerjaan lo sekarang.** Di bank, tiga path itu nyata: **BYOAI** = karyawan nempel data nasabah ke ChatGPT pribadi (shadow AI); **Embedded AI** = Copilot di M365, fitur AI di CRM/ticketing; **Built** = chatbot/RAG internal yang dibangun tim IT. Kontrol & owner-nya beda-beda; itu inti Module 2.
2. **Nama stage berubah dari course DSPM.** DSPM: Discover & Classify → Govern → Protect & Control → **Monitor & Respond → Destroy**. AI: Discover & Classify → Govern → Protect & Control → **Detect & Recover → Assure**. Jebakan klasik antar course; hafalkan yang AI.
3. **4 framework, beda fungsi:** NIST AI RMF = kerangka manajemen risiko (sukarela, US) · ISO/IEC 42001 = **sistem manajemen** yang bisa disertifikasi · EU AI Act = **regulasi/hukum** dengan **tier risiko** · OWASP LLM Top 10 = **daftar ancaman teknis** (prompt injection, data leakage, excessive agency, dll). Soal sering menukar "standar" vs "regulasi" vs "risk framework".
4. **Konteks Indonesia:** OJK sudah menerbitkan panduan tata kelola AI untuk perbankan (2025) dan UU PDP berlaku untuk data yang masuk ke AI. Konsep "data is the fuel" = data nasabah yang masuk prompt/RAG tetap tunduk PDP; DSPM (yang sudah lo pelajari) adalah fondasi stage Discover & Classify di sini.
5. **Statistik 2026 itu dari vendor security** (Cyberhaven, Zscaler, Netskope): berguna untuk ujian & slide manajemen, tapi bias ke arah "masalahnya besar". Pegang angkanya untuk exam, kutip dengan sumber kalau dipakai di kantor.

### Cek Pemahaman
1. Sebutkan 3 AI adoption path dan contohnya di kantor lo.
2. Sebutkan 5 stage Security for AI Journey secara berurutan. Apa bedanya dengan 5 komponen di course DSPM?
3. 3 jalur data masuk ke sistem AI apa saja?
4. Framework mana yang merupakan **regulasi** dan mana yang **standar sistem manajemen**?

[⬆ Kembali ke daftar lesson](#daftar-lesson)
