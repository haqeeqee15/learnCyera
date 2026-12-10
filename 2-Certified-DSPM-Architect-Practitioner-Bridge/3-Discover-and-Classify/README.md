# 3. Module 3 — Discover and Classify

> **Bab 2. Certified DSPM Architect (Practitioner Bridge)** · Course e-learning Cyera AI Security School, 2 item (halaman bacaan 43 section + 1 video, quiz)

## Daftar Lesson
| # | Lesson | Tipe | Inti |
|---|---|---|---|
| 1 | [Discover and Classify Content](#lesson-1) | Bacaan 43 section + video 2:15 tanpa subtitle | Definisi discovery & classification, legacy vs AI, konteks bisnis, current/target level, actionable steps L1–L5 |
| 2 | [Discover and Classify Quiz](#lesson-2) | Online Quiz | 📝 Passed **100%** (passing 80%) |

## Ringkasan Satu Kalimat
> *You can't protect what you don't know exists*: discovery menjawab **di mana & apa** datanya, classification menjawab **seberapa sensitif & siapa yang boleh akses**, dan kematangannya naik dari inventaris manual (L1) ke klasifikasi AI yang dipakai seluruh bisnis (L5).

---

<a id="lesson-1"></a>

## Lesson 1 — Discover and Classify Content
> **Sumber:** Cyera Certification → Certified DSPM Architect (Practitioner Bridge) → Module 3 → Discover and Classify Content
> **Tipe:** Bacaan 43 section, terkunci berurutan; section 2 berisi **video 2:15 tanpa subtitle** (sumber catatan: teks halaman + slide; video dibaca lewat frame)

### Kenapa modul ini penting
- ✅ **Visibility** = langkah pertama mengamankan data.
- ✅ **Classification** membantu memprioritaskan risiko.
- ✅ **Compliance** bergantung pada klasifikasi yang akurat (GDPR, HIPAA, PCI-DSS).

**3 area belajar:**
| Area | Fokus |
|---|---|
| **Understand** | Visibilitas & kontrol: discovery lintas hybrid, framework klasifikasi, otomasi DSPM |
| **Align** | Menjembatani IT & bisnis: kaitkan klasifikasi dengan compliance, operasional, risk assessment nyata; data tetap aset, bukan liabilitas |
| **Advance** | Naik maturity: dari manual ke AI, real-time monitoring, kontrol akses berbasis risiko |

### Video — Why Discover and Classify at All? (2:15, tanpa subtitle)
| Frame | Isi |
|---|---|
| ![Rumah dijaga CCTV & pagar tapi isinya tanda tanya](img/03-02_video-house-unknown-contents.jpg) | Analogi: rumah dijaga **CCTV & pagar**, tapi **isinya tidak diketahui** (tanda tanya). Mengamankan perimeter tanpa tahu isinya. |
| ![4 pertanyaan dasar](img/03-02_video-4-questions.jpg) | 4 pertanyaan dasar: **1. Where your data is? 2. What your data is? 3. What classification does it have? 4. Who has access to it?** |

Akhir video: *Real-World Benefits*, peta harta karun (peti → titik lokasi). Discovery & classification = peta menuju "harta" organisasi.
> Narasi tidak tersedia; catatan berdasarkan slide di video.

### Opening Thought — gua penuh gambar
Manusia gua pulang dan mencari peta lokasi berburu, tapi dinding guanya penuh ratusan gambar (sebagian penting, sebagian dekorasi). Tanpa organisasi, info penting hilang di keramaian → itulah masalah **data tak terklasifikasi**. Klasifikasi bukan cuma soal compliance, tapi soal **kontrol**: *chaos → clarity*.

### Statistik yang dikutip
| Angka | Isi |
|---|---|
| **59%** | Organisasi tidak bisa memelihara **inventaris data yang detail** |
| **61%** | Organisasi tidak punya cara **mengidentifikasi pelanggaran compliance data** |
| **70%** | (Forrester) masih kesulitan **mengaktifkan pemakaian data secara aman** |

### Konteks bisnis data
- Data = aset strategis: financial data → laporan, budgeting, compliance; **PII** → marketing & personalisasi; **R&D files** → inovasi & keunggulan kompetitif.
- **Dual nature:** bernilai sekaligus rentan (PII mendorong marketing, tapi jika bocor = mimpi buruk GDPR).
- Prioritaskan dengan 3 pertanyaan: data mana yang mendukung **revenue/inovasi**? mana yang **diatur ketat**? mana yang paling **merugikan jika bocor**?

### Data Discovery
- **Definisi:** proses **menemukan, mengidentifikasi, dan memahami** aset data di seluruh ekosistem digital, baik **structured** (database, spreadsheet) maupun **unstructured** (dokumen, email, gambar).
- Termasuk mendeteksi data **"ghost"/terlupakan**: file lama yang masih berisiko.
- **Scope 4 lingkungan:** on-prem (legacy DB, file server), cloud (AWS, Azure, GCP), SaaS (Google Drive, SharePoint, Slack, Dropbox), **endpoint** (laptop, mobile, workstation).

### Data Classification
- **Definisi:** mengorganisasi data ke kategori berdasarkan **sensitivity, business value, regulatory requirements**.
- **Tujuan:** menentukan cara data ditangani, disimpan, diakses; proteksi berbasis risiko nyata, bukan kontrol generik.
- **Scope:** structured (DB, CRM, financial records) dan unstructured (dokumen, email, collaboration tools, gambar).

| Level klasifikasi umum | Contoh | Kontrol |
|---|---|---|
| **Public** | Materi marketing | Risiko rendah, terbuka |
| **Confidential** | Dokumen internal, riset proprietary, info karyawan | Akses dibatasi |
| **Restricted** | Financial records, data kesehatan pasien (teregulasi) | Enkripsi, akses ketat, monitoring berkelanjutan |

### 3 tantangan discovery & classification
| Tantangan | Isi |
|---|---|
| **Complexity of modern environments** | Data tersebar di cloud, on-prem, SaaS; tiap unit kelola repositori sendiri → **silo** & data sprawl |
| **Limitations of manual processes** | Review manual, spreadsheet, audit berkala → lambat, tidak konsisten, tidak skalabel |
| **Risk of misclassification** | **Over-classification** = buang sumber daya; **under-classification** = data sensitif terekspos |

### Legacy vs AI-powered
| | Legacy | Next-gen AI-powered |
|---|---|---|
| Discovery | Inventaris manual + **regex scripts** (oke untuk structured, gagal di unstructured) | **Real-time discovery**: scan terus dataset baru |
| Classification | Tagging manual oleh data owner, **hierarki folder** kaku → kategori kasar | **Context-aware**: berdasar konten, pola pemakaian, framework regulasi (bukan keyword/pattern statis) |
| Skala | Tidak mengikuti pertumbuhan data | **Scalability**: structured & unstructured dalam volume besar |
| Contoh | RS menandai rekam medis "Confidential" di spreadsheet, tapi data billing di cloud backup terlewat | — |

Manfaat AI: **continuous monitoring** (label menyesuaikan dinamis), **improved accuracy** (kurangi false positive/negative), **reduced manual effort**.

### Menilai lingkungan bisnis
| Faktor | Contoh |
|---|---|
| **Data Flows** | Data karyawan di DB internal HR, tapi payroll mengirimnya ke vendor pihak ketiga |
| **Regulations** | Perusahaan kesehatan wajib HIPAA (US) **dan** GDPR jika memproses pasien EU |
| **Geography** | Pembatasan menyimpan data pelanggan Eropa di cloud berbasis US (data sovereignty, transfer lintas negara) |

Tantangan umum: **Legacy systems** (sulit dipantau/diintegrasi), **Silos** (kepemilikan terfragmentasi → klasifikasi tidak konsisten), **Shadow IT** (aplikasi tidak resmi → data sensitif di lokasi tak terpantau).

### People, Process, Technology (pertanyaan penilaian)
- **People:** ada skill gap? sudah dilatih DSPM & teknik klasifikasi? personel cukup?
- **Process:** prosedur discovery/klasifikasi terdokumentasi atau ad-hoc? dipatuhi? pengecualian ditangani? tahan terhadap deviasi?
- **Technology:** mencakup cloud, on-prem, SaaS? terintegrasi dengan sistem security/compliance? ada gap skalabilitas/akurasi/otomasi?

### Current & target level
- Pertanyaan self-assessment: *"On a scale of 1–5, how well does your organization identify and classify sensitive data across all environments?"*
- 3 area refleksi: **visibility into sensitive data**, **classification policy enforcement**, **automation & efficiency**.
- Rumus target sama dengan Module 2: (Industry + Budget + Risk Appetite) ÷ 3; contoh 5+3+5 → 4.33 → **Level 4**.
- Penekanan khusus modul ini: budget untuk klasifikasi sering sulit dijustifikasi, padahal **keberhasilan semua area security bergantung pada discovery & classification yang baik**.
- Contoh: MedSecure current **L2** → target **L4**; BrightTech current **L1** → target **L3** di modul ini (di Module 2 targetnya L2 ⚠️).

### Maturity Discover & Classify — ringkasan per level
![Ringkasan actionable steps per level](img/03-41_actionable-steps-review.jpg)

| Level | Ciri | **Actionable steps** |
|---|---|---|
| **1 Initial** | Discovery manual & reaktif, spreadsheet, tanpa policy/owner, blind spot | **Inventory known data locations** (SaaS, S3, shared drive) · **Check for basic data types** (PII, **PCI**, **PHI**; label tim seperti "Confidential – HR only") · **Create manual data inventory** (wawancara kepala departemen/system owner: owner, sensitivitas, tipe & konteks) |
| **2 Developing** | Policy formal mulai ada, **tool bawaan cloud/SaaS**, DSPM level dasar, masih ada gap | **Define data classifications** (mulai 3 tier: Public, Restricted, Confidential; tandai **"crown jewel"**) · **Formalize data ownership** · **Integrate DSPM** (scan otomatis, klasifikasi dasar, deteksi pelanggaran awal) |
| **3 Defined** | Standar lintas departemen, **data lineage tracking**, alert otomatis | **Full discovery & classification coverage** (DBaaS: Snowflake/BigQuery; IaaS: AWS/Azure; SaaS: Google Workspace/Salesforce; on-prem) · **Create data zoning** · **Integrate real-time alerts** (di DSPM **atau SIEM**) |
| **4 Managed** | Berbasis **metrik/KPI**, dashboard real-time | **Track classification accuracy** · **Monitor compliance trends** · **Tie metrics to business outcomes** |
| **5 Optimized** | AI/ML, behavioral analytics, policy menyesuaikan diri | **Implement AI-powered classification** · **Democratize classification consumption** (BI: Tableau/Power BI; data catalog: Collibra/Alation; privacy tools, SDLC, dashboard compliance) · **Continuously improve policies** (masukan data owner, alert, perubahan regulasi) |

**Model kepemilikan data (Level 2):**
| Peran | Tanggung jawab |
|---|---|
| **Business Owner** | Menentukan use case & arah policy |
| **Data Owner** | Mengimplementasikan klasifikasi & kontrol akses |
| **IT/Asset Owner** | Keamanan di level infrastruktur |
Tujuannya mencegah **orphaned data**: *security jadi tugas seseorang, bukan tugas tak seorang pun*.

**Data zoning (Level 3):** tentukan lokasi yang **boleh vs tidak boleh** untuk tiap level klasifikasi (contoh: Confidential tidak boleh di cloud share publik atau platform messaging), lalu deteksi & remediasi otomatis.

**Real-time alerts (Level 3)** untuk: **classification mismatch** (confidential dilabel public), **tipe data baru** yang belum pernah di-scan, **aset tanpa owner**.

**KPI Level 4:** **Classification Accuracy (%)**, **Compliance Rates (%)**, **Risk Trend Analysis**, **Time to Identify / Time to Classify**. Contoh: akurasi klasifikasi naik 20% → penalti compliance turun 30%.

**Contoh perjalanan organisasi:**
- **BrightTech L1 → L2:** inventaris repositori, satu orang IT ditunjuk sementara, survei tim, audit visibility gap dengan **AWS Macie & Google DLP**, temukan dataset yatim (orphaned), cek sistem klasifikasi yang ada, tim diminta self-tag.
- **MedSecure L2:** sudah pakai **AWS Macie & Microsoft Purview**, tapi penegakan masih manual dan belum ada real-time monitoring → perlu kaitkan klasifikasi ke pemakaian, monitor data flow, real-time alert.
- **BrightTech L3** (Australian Privacy Act): alert sudah ada tapi banyak **false positive** → korelasikan klasifikasi dengan pemakaian (HR, Finance, R&D), **metadata tagging**, threshold risiko, notifikasi berbasis risiko.
- **MedSecure L4 → L5:** KPI akurasi, audit bulanan, dashboard error klasifikasi per departemen, laporan ke leadership → lalu AI-powered classification, policy self-adjusting, behavioral analytics.

### Closing reflection
Manusia gua menaruh informasi paling penting **di dalam gua**, jauh dari ancaman: bentuk awal klasifikasi. Sekarang sama: tentukan mana yang butuh enkripsi, kontrol akses, monitoring. Modul berikutnya: **Govern** (mengurangi attack surface data, kerentanan, kontrol governance).

### Catatan Senior Engineer (di luar materi)
1. **Nama level makin kacau di modul ini.** Judul section pakai *Initial–Developing–Defined–Managed–Optimized*, tapi teks di dalamnya menyebut L2 "Defined", L3 "Managed", L4 "Quantitatively Managed". Bahkan ada kalimat "advancing from **Developing to Defined**" untuk naik ke **Level 3**. Untuk ujian: **pegang nomor level + actionable steps-nya**, itu yang konsisten di slide ringkasan.
2. **Target BrightTech berubah:** Module 2 bilang L1 → **L2**, Module 3 bilang L1 → **L3**. Contoh organisasi di modul ini juga "naik level" demi alur cerita (BrightTech tiba-tiba L3, MedSecure L4 lalu L5). Jangan dipakai sebagai fakta tetap.
3. **Regex itu bukan musuh.** Materi menyebut regex sebagai cara "legacy", tapi untuk data bank (NIK 16 digit, nomor kartu dengan **Luhn check**, nomor rekening) regex + validator masih sangat akurat. Kelemahan regex ada di data tanpa pola (kontrak, memo, kode sumber). AI/ML unggul di situ, tapi wajib diukur **precision/recall**-nya (itulah KPI *Classification Accuracy* di L4).
4. **Klasifikasi bank Indonesia** biasanya 4 tingkat (mis. Rahasia, Terbatas, Internal, Publik), bukan 3. Materi menyarankan mulai 3 tier; yang penting labelnya **satu bahasa** di seluruh organisasi, dipetakan ke UU PDP (data pribadi umum vs spesifik).
5. **Nyambung langsung ke SOC:** actionable step L3 bilang alert klasifikasi bisa dikirim ke **SIEM**. Use case realistis di ArcSight: data berlabel Restricted muncul di zona terlarang (share publik, email ke domain eksternal), aset sensitif tanpa owner, lonjakan akses ke repositori crown jewel. Tanpa klasifikasi, rule seperti ini gak bisa ditulis.
6. **Ownership itu yang paling susah, bukan tool.** Temuan DSPM tanpa data owner = tiket yatim. Model Business Owner / Data Owner / IT Owner itu yang bikin remediasi benar-benar jalan.

### Cek Pemahaman
1. Sebutkan 3 actionable steps di **Level 2 Developing** dan 3 di **Level 3 Defined**.
2. Apa beda **over-classification** dan **under-classification**, dan risiko masing-masing?
3. Apa itu **data zoning**? Kasih satu contoh di bank.
4. Sebutkan 4 KPI di Level 4.

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-2"></a>

## Lesson 2 — Discover and Classify Quiz
> 📝 **Passed 100%** (passing grade 80%) · 2026-12-10

[⬆ Kembali ke daftar lesson](#daftar-lesson)
