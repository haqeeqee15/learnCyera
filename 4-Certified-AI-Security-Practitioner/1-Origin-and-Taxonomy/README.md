# 1. Module 1 — Origin and Taxonomy

> **Bab 4. Certified AI Security Practitioner** · Course e-learning Cyera AI Security School, 2 item (halaman bacaan 30 section + quiz)

## Daftar Lesson
| # | Lesson | Tipe | Inti |
|---|---|---|---|
| 1 | [Module 1: Origin and Taxonomy](#lesson-1) | Bacaan (30 section) | Kenapa AI, sejarah AI, istilah kunci, **anatomi "robot"** (brain, agent, backpack, skeleton, nervous system), alur deterministik → probabilistik → agentic, data loop, peran tim, 2 studi kasus |
| 2 | Module 1 Quiz \| Origin and Taxonomy | Online Quiz | ⏳ |

## Ringkasan Satu Kalimat
> Sistem AI bukan cuma model: ia adalah **robot** dengan **otak** (foundation model + inference), **mata/telinga/mulut** (agent), **ransel pengetahuan** (RAG/grounding), **kerangka** (AI service), dan **saraf + tangan** (MCP + tools); risikonya tersebar di seluruh rantai itu, dan karena perilakunya **probabilistik**, security harus **shift left**.

---

<a id="lesson-1"></a>

## Lesson 1 — Module 1: Origin and Taxonomy
> **Sumber:** Cyera Certification → Certified AI Security Practitioner → Origin and Taxonomy → Module 1 | Origin and Taxonomy
> **Tipe:** Bacaan, 30 section, terkunci berurutan (sumber catatan: teks halaman + diagram)

### 3 area belajar
| Area | Isi |
|---|---|
| **Foundation** | Struktur sistem AI modern: model & engine → agent → index, tools, services |
| **Adoption** | 3 jalur masuk AI (istilah **Gartner**): **BYOAI**, **Embedded AI**, **Built and Blended AI** |
| **Implication** | Perilaku **probabilistik**, **supply chain** kompleks, dan **pola akses baru** mengubah cara mengamankan data & sistem |

### 1. Kenapa AI?
Bukan karena mesin lebih pintar, tapi karena **pekerjaan melampaui kapasitas manusia**:
| Kolom | Isi |
|---|---|
| **Modern challenges** | Tim & data global, kerja multimodal, keputusan dalam detik (1 keputusan bisa butuh input dari 8 sistem, 3 tim, belasan sinyal) |
| **Increased demands** | Operasi 24/7, technology overload, context switching |
| **Human limits** | Perhatian sadar ±**120 bit/detik** (Csikszentmihalyi, 1990); working memory hanya beberapa item (Cowan, 2001) |

### 2. Sejarah AI (timeline)
| Era | Tonggak |
|---|---|
| **1950s** | **Turing test** |
| **1960s–70s** | **Symbolic AI / GOFAI**: rule-based, bagus di domain sempit |
| **1980s–90s** | **Expert systems** (if-then + pakar) + eksperimen neural network awal |
| **2000s** | Big data & ML; statistik mengalahkan symbolic |
| **2018+** | **Transformer era** (BERT, GPT): attention + pretraining |
| **2022** | **ChatGPT** → boom AI publik |
| **2022–kini** | **Autonomous AI-native organizations**: copilot, agent internal, unit bisnis AI-native |
Konsekuensi security: **perimeter sekarang "berpori" (porous)**.

### 3. Akselerasi AI di enterprise
| Angka | Sumber |
|---|---|
| **6x** prompt ke GenAI app/organisasi (±3.000 → 18.000/bulan) | Netskope 2026 |
| **82%** dari 100 GenAI app teratas berisiko medium–critical | Cyberhaven 2026 (222 perusahaan) |
| **39,7%** interaksi AI melibatkan data sensitif | Cyberhaven 2026 |
| **47%** pengguna GenAI di kantor masih pakai **akun pribadi tak terkelola** (turun dari **78%**) | Netskope 2026 |
Pendorong: tekanan produktivitas, Copilot di setiap tool, **no-code AI builder**, SaaS AI-native freemium. Hasilnya: adopsi mendahului security. **Shadow AI** = versi modern Shadow IT; tugas pertama program AI security adalah menemukannya. *You don't just have one AI project.*

### 4. The Promise of AI — 6 outcome
Accelerated decisions · Scale through efficiency · Precision & personalization · **Always on** · Business & decision enablement · **Trusted transformation**.

### 5. Kenapa AI berperilaku begitu
| Konsep | Inti |
|---|---|
| **Training** | Foundation model dilatih untuk **memprediksi token berikutnya**; teknik utama **self-supervised**, lalu supervised fine-tuning & reinforcement learning. Apa pun yang ada di data bisa masuk ke model |
| **Tokens** | Unit terkecil (potongan kata); tiap model tokenizer-nya beda. **±1.000 token ≈ 750 kata** bahasa Inggris |
| **Hallucination** | Jawaban **yakin tapi tak berdasar** saat model kurang konteks. **Bukan bug, tapi efek samping prediksi probabilistik** |

### 6. ⭐ 10 istilah kunci
| Istilah | Arti |
|---|---|
| **Prompt** | Input ke model, sering berisi instruksi/konteks |
| **Inference** | Model berjalan: prompt → respons (via API atau runtime sendiri) |
| **Agent** | Yang kita ajak bicara: terima tujuan, rencanakan langkah, panggil model & tools |
| **Skills** | Instruksi/prosedur reusable yang dimuat agent (*runbook*, bukan hasil training) |
| **MCP (Model Context Protocol)** | Standar terbuka menghubungkan agent ke tools & data lewat connector |
| **RAG** | Mengambil konten relevan ke prompt agar jawaban **grounded** pada data sendiri |
| **Vector Database** | Menyimpan **embeddings**, mencari konten berdasarkan **makna** |
| **Fine-Tuning** | Menyesuaikan model pretrained dengan data domain (data lo bisa masuk ke model) |
| **Model Drift** | Penurunan akurasi/perilaku seiring perubahan data |
| **Prompt Injection** | Serangan menyisipkan instruksi tersembunyi di input (bisa lewat user, dokumen, atau hasil tool) |

### 7. ⭐ Anatomi sistem AI = robot
| Bagian robot | Komponen | Inti | Kenapa penting untuk security |
|---|---|---|---|
| **Brain (otak)** | **Foundation model + inference layer** (satu komponen) | Bobot terlatih yang dilayani API/runtime. **Tidak punya tujuan, memori, atau tools sendiri** | Provenance data training; bisa menyimpan data sensitif/bias; serving layer bisa menambah instruksi/moderasi/logging yang tak terlihat. Contoh: GPT-5, Claude, Gemini (hosted), **Llama (open weights, bisa di-host sendiri)** |
| **Eyes, ears & mouth** | **AI agent** | Yang kita ajak bicara lewat aplikasi; menambah system prompt, konteks, memanggil otak/tools, menyimpan memori. **Bukan relay netral** | **Attack surface utama** (prompt injection, kebocoran, penyalahgunaan memori); tools & permission agent menentukan **blast radius** (OWASP Agentic **ASI01, ASI02**). Contoh: ChatGPT, Claude.ai/Claude Code, M365 Copilot, agent sendiri (Bedrock AgentCore, LangGraph, Claude Agent SDK) |
| **Knowledge backpack** | **RAG index / grounding data** | Konten sendiri yang diambil saat menjawab: folder file, connector, search tool, atau RAG (chunk → embed → semantic search). **RAG bukan default**, hanya salah satu cara | **Security follows the data**: index/connector yang salah scope bisa memunculkan data sensitif; grounding **tidak otomatis mewarisi** kebijakan akses (harus diintegrasikan ke IAM). Contoh: Bedrock KB, Azure AI Search, Vertex AI Search, Pinecone, Weaviate, pgvector, Snowflake Cortex Search |
| **Nervous system (+ hands)** | **MCP** (+ tools) | Standar terbuka (Anthropic, **Nov 2024**; diserahkan ke **Agentic AI Foundation / Linux Foundation, Des 2025**; diadopsi OpenAI, Google, Microsoft). Server mengekspos **tools, resources, prompts**. Komponen: **Host/Client, Server, Protocol (JSON-RPC)**. **Tidak menegakkan policy** | **Tool poisoning** & injection lewat deskripsi/hasil tool (ASI02, **ASI04**); server over-privileged/tanpa autentikasi; butuh access control, **allowlist server**, log tiap tool call. Remote MCP **+250% dalam 10 minggu** (Netskope 2026) |
| **Skeleton** | **AI service** | Platform penyalur (model + agent + access control) dalam API/on-prem/SaaS/PaaS | **Policy gateway**: retensi, logging, enkripsi, **yurisdiksi**; cek terms vendor |

**Tiga "rasa" AI service ↔ adoption path:**
| Flavor | Contoh | Path | Shared responsibility |
|---|---|---|---|
| **SaaS** | Agentforce, Cortex | **Embedded AI** | Paling tertutup |
| **PaaS** | Azure OpenAI, Bedrock | **Blended AI** | Bisa konfigurasi, tak bisa kontrol semua |
| **IaaS** | Llama di EKS / private VPC | **Built AI** | Fleksibel penuh, tanggung jawab penuh |

### 8. AI infrastructure overview
![Diagram infrastruktur aplikasi LLM](img/01-16_ai-infrastructure-overview.jpg)

User → **Core application service** → **AI Agent (orchestration)** ↔ **LLM model**; agent ↔ **RAG index (Vector DB dari datastore)**; agent → **server-side functions (MCP servers, functions, plugins)** → **downstream services** (database, webapp, app services). Di bawah: **training data & fine-tuning data** (dari sumber eksternal & internal, lewat cleansing/anonymizing) → model. Kontrol klasifikasi, masking, anonimisasi paling kritis di jalur data training.

### 9. Contoh alur: MedSecure Clinical Assistant (langkah 00–12)
Prompt klinisi → agent menggabungkan **system prompt** ("pakai fungsi Test Results & RAG knowledge base") → model minta hasil lab → agent panggil fungsi via **MCP** ke web app tes darah → hasil lab masuk konteks → model query **RAG** (dari catatan klinis yang dianonimkan & protokol) → dapat "Sepsis Treatment Protocol v5.0" → rekomendasi: *treat for early sepsis*.

**6 titik eksposur data:** user prompt · system prompt · tool call & hasilnya · RAG index & sumbernya · data training · output. Semuanya bisa bocor atau diracuni (**PHI**). *The model is one part; the risk lives across the whole chain.*

Prinsip desain: model, agent, index bisa di-host **terpisah oleh vendor berbeda** → tanggung jawab harus dipetakan. Goal: ***scaling intelligence without scaling risk.***

### 10. ⭐ Legacy → GenAI → Agentic
| Flow | Rantai | Output |
|---|---|---|
| **Legacy** | User → App → Datastore | **Controlled** (logika tetap, deterministik) |
| **GenAI** | User → Prompt → Model → Datastore | **Freeform / probabilistic** |
| **Agentic AI** | AI Agent → Task Scheduler (tanpa manusia di antara langkah) | **Unknown** uploads, outputs, decisions |
Risiko baru GenAI: **prompt injection**, **sensitive content leaks** (regurgitasi data training), **model unpredictability** (prompt sama, hasil beda → audit sulit).

### 11. Intersection of AI and Data
Aliran data **melingkar**: data → model → output → disimpan/dibagikan/di-index/dipakai melatih lagi → data. ***Contaminated input = compromised model = risky output.*** Amankan pipeline masuk & keluar: data apa yang masuk (terklasifikasi? asalnya?), bagaimana diklasifikasi, di mana muncul lagi.

**Prinsip keamanan data AI = CIA + T:**
| Prinsip | Arti |
|---|---|
| Confidentiality | Tidak bocor lewat prompt, index, output |
| Integrity | Data training & retrieval akurat, tidak dimanipulasi |
| Availability | Model andal & bisa dilatih ulang |
| **Traceability** (tambahan) | Tahu data apa yang memengaruhi output |
Contoh kegagalan: GPT dilatih PII → bocor; GitHub Copilot → kode tidak aman/berhak cipta; data bias → diskriminasi kredit & rekrutmen.

### 12. Peran baru security & kenapa harus lebih awal
- **Legacy:** security = rem, datang di akhir. **Present:** risiko cepat, tak terlihat, sistemik; data yang sudah masuk training **tidak bisa di-"untrain"**. **Future:** security, privacy, compliance = **mitra pendorong bisnis** (dari "no" ke **"yes, safely"**).
- **AI pipeline:** Data Preparation → Model Preparation → Model Optimization → Model Evaluation → Fitness Check → Model Maintenance (melingkar). Pertanyaan kunci: *di tahap mana kegagalan terjadi?* Kerentanan software bisa di-patch; pola dari data bias/sensitif **tertanam permanen di bobot** → **shift left**.
- Libatkan sejak awal: privacy-preserving data practices sebelum fine-tuning, secure-by-design, batas pemakaian & toleransi risiko, cegah pelanggaran (GDPR, HIPAA, EU AI Act).

### 13. ⭐ Siapa melakukan apa
| Fungsi | Peran | Concern utama | Peran strategis |
|---|---|---|---|
| Security | **CISO / Security Infrastructure** | Visibility, governance, risk posture, incident readiness | *Soundness of technology consumption* |
| Security | **SecDevOps, AppSec** | Deployment safety, sandboxing, CI/CD, observability | Integrasi security ke DevOps |
| Security | **Security Engineering, SecOps** | **Plugin sprawl, endpoint exposure, shadow AI** | *Risk containment & real-time defense* |
| Privacy | **CDO, DPO** | Sensitivitas data, compliance, **keamanan sumber RAG** | *Appropriate use & data minimization* |
| Compliance | **Legal & GRC** | Eksposur regulasi, audit trail, **approval pemakaian AI**, third-party risk | Oversight & keselarasan policy/regulasi |

### 14. ⭐ Dua studi kasus
| | **MedSecure Health** | **BrightTech Solutions** |
|---|---|---|
| Industri / region | Healthcare, **USA**, 8.500 karyawan, 12 negara bagian | Startup B2B (CRM & marketing automation), **Australia** |
| Compliance | **HIPAA + CCPA** (+ GDPR untuk riset EU, regulasi AI mendatang) | **Australian Privacy Act**; SOC 2, ISO 27001; menjajaki **EU AI Act** |
| Budget / risk appetite | Ada alokasi upgrade / **rendah** | Moderat / **moderat** |
| Proyek AI | Chatbot internal untuk **EHR** (riwayat pasien, panduan obat, akurasi billing code) | **BrightBot** support Tier 1 & bantu sales |
| Teknologi | **RAG di atas API model pihak ketiga (Blended)** + **model klinis fine-tuned di private VPC (Built)** | **Salesforce Agentforce** (Service Cloud) + **Zendesk AI agents** + **Microsoft 365 Copilot** |
| **Adoption path** | **Built and Blended AI** (mereka **memiliki** arsitektur & pipeline) | **Embedded AI** ("*they did not build; they switched on*") — memiliki konfigurasi, koneksi data, role, lisensi; **bukan** model/runtime |
| Risk flag | PHI di RAG, data fine-tuning, prompt; akses agent ke tools EHR harus di-scope | Agent vendor **mewarisi permission CRM & ticketing**; fitur bisa diaktifkan tanpa review; asisten customer-facing **wajib mengungkap bahwa ia AI** |
**BYOAI** tidak punya studi kasus fiktif: pakai organisasi sendiri (ChatGPT, Claude, Cursor yang dibawa departemen).

### Catatan Senior Engineer (di luar materi)
1. **Analogi robot = kunci ujian.** Hafalkan pasangannya: **brain = foundation model + inference**, **eyes/ears/mouth = agent**, **knowledge backpack = RAG/grounding**, **skeleton = AI service**, **nervous system = MCP** (+ **hands = tools**). Pengecoh paling mungkin: menukar agent dengan brain ("yang kita ajak bicara" = **agent**, bukan model).
2. **Pasangan yang gampang tertukar:** RAG (konten diambil saat jawab, **bobot tidak berubah**) vs **fine-tuning** (data masuk ke bobot); **model drift** (akurasi turun pelan) vs **hallucination** (jawaban yakin tak berdasar) vs **data poisoning** (data sengaja diracuni); **prompt injection** langsung (user) vs **tidak langsung** (lewat dokumen/hasil tool).
3. **Peta ke kerjaan SOC lo:** "Security Engineering, SecOps" di tabel peran = posisi lo, dengan concern **shadow AI, plugin sprawl, endpoint exposure**. Use case SIEM yang realistis: upload ke domain GenAI publik dari endpoint (proxy/CASB log), akun pribadi vs tenant korporat, lonjakan volume data ke API AI, MCP/tool call dari agent internal yang tidak tercatat.
4. **Untuk bank:** pola MedSecure (Built & Blended + RAG atas data sensitif) mirip chatbot internal berbasis dokumen SOP/nasabah; pola BrightTech (Embedded) mirip Copilot M365 + fitur AI di CRM. Risiko utama embedded: **Copilot mewarisi permission user**, jadi file share yang **over-shared** langsung jadi kebocoran lewat jawaban AI. Di sinilah DSPM (Bab 1–3) jadi prasyarat.
5. **Konsistensi angka:** statistik dipakai berulang di Module 0 & 1 (6x, 82%, 39,7%) plus yang baru: **47%** akun pribadi (dari 78%) dan **MCP +250% dalam 10 minggu**.

### Cek Pemahaman
1. Di analogi robot, komponen apa yang menjadi **attack surface utama** dan kenapa?
2. Apa beda **RAG** dan **fine-tuning** dari sisi data masuk ke bobot model?
3. Tiga flavor AI service (SaaS/PaaS/IaaS) dipetakan ke adoption path mana?
4. Sebutkan 6 titik eksposur data di alur MedSecure clinical assistant.
5. Prinsip apa yang ditambahkan ke CIA untuk data AI?

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-2"></a>

## Lesson 2 — Module 1 Quiz | Origin and Taxonomy
> ⏳ Belum dikerjakan. Skor & catatan soal yang tidak ada di materi akan ditambahkan di sini.

[⬆ Kembali ke daftar lesson](#daftar-lesson)
