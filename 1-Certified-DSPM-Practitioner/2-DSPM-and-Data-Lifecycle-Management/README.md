# 2. Module 2 — DSPM and Data Lifecycle Management

> **Bab 1. Certified DSPM Practitioner** · Course e-learning Cyera AI Security School, 2 item (halaman bacaan 29 section + quiz)

## Daftar Lesson
| # | Lesson | Tipe | Inti |
|---|---|---|---|
| 1 | [DSPM and Data Lifecycle Management Content](#lesson-1) | Bacaan (29 section, terkunci berurutan) | Definisi & manfaat DSPM, 3 model deployment, 5 komponen lifecycle, 5 level maturity, rumus target level, People-Process-Technology |
| 2 | DSPM and Data Lifecycle Management Quiz | Online Quiz | ⏳ |

## Ringkasan Satu Kalimat
> DSPM mengamankan data **di setiap tahap lifecycle** (Discover & Classify → Govern → Protect & Control → Monitor & Respond → Destroy), dan kemajuannya diukur dengan **Maturity Model 5 level**: nilai posisi sekarang, hitung target dari Industry × Budget × Risk Appetite, lalu susun roadmap Near/Mid/Long-term.

---

<a id="lesson-1"></a>

## Lesson 1 — DSPM and Data Lifecycle Management Content
> **Sumber:** Cyera Certification → Certified DSPM Practitioner → Module 2 → DSPM and Data Lifecycle Management Content
> **Tipe:** Bacaan, 29 section; section berikutnya baru terbuka setelah klik *Continue* (sumber catatan: teks halaman + slide)

### Learning Objectives — 3 area
| Area | Isi |
|---|---|
| **01 DSPM** | Apa itu DSPM, kapabilitas & manfaatnya, bagaimana DSPM mengubah security dari reaktif ke proaktif |
| **02 Lifecycle** | Tahap-tahap lifecycle data, peran DSPM di tiap tahap, contoh nyata |
| **03 Modeling** | DSPM Maturity Model, bagaimana model ini menjembatani lifecycle & operasional, langkah naik level |

### 1. Opening Thought — The Tribe Analogy
- Suku yang bertahan bukan yang berburu asal-asalan, tapi yang **menstrukturkan pengetahuan**: lacak migrasi hewan, bagikan info ke orang yang tepat, rahasiakan sumber air.
- Organisasi = "suku modern" yang mengelola data. Tanpa struktur → data tak terlacak, tak terklasifikasi, tak terlindungi.
- **DLM** mengatur *alur* data (dibuat → dipakai → dihapus). **DSPM** memastikan kita tahu *data apa ada, di mana, siapa menyentuhnya, dan apakah terlindungi*.
- 3 ciri "suku modern" yang cerdas: tahu cara **memproses & memprioritaskan** data, **mengontrol akses**, tahu **kapan & bagaimana memusnahkan** dengan aman.

### 2. What is DSPM?
- **Data Security Posture Management** = pendekatan **data-centric** yang terus-menerus: **discover** data → **classify** berdasar sensitivitas → **assess risk** lintas environment → memberdayakan data risk management.
- Memberi visibilitas lifecycle end-to-end di **SaaS, cloud, on-prem**.
- Tool tradisional fokus ke **sistem & jaringan**; DSPM fokus ke **datanya**.

### 3. DSPM: A New Era — 4 manfaat & 3 fungsi inti
| 4 manfaat | Maksudnya |
|---|---|
| **Reduces risks & vulnerabilities proactively** | Misconfig, permission berlebih, data sensitif tak terlindungi dipantau terus |
| **Real-time insights for better decision-making** | Lihat data mana paling berisiko, bukan menunggu audit manual |
| **Optimizes resource allocation** | Sumber daya difokuskan ke aset paling kritis (PII, financial, trade secret) |
| **Long-term, continuously improving security** | Otomasi + AI → postur yang skalabel & adaptif |

| 3 fungsi inti | Isi |
|---|---|
| **Enabling Data Discovery & Classification** | Scan structured & unstructured, tag berdasar sensitivitas & mandat compliance |
| **Automating Governance & Protection** | Enkripsi, pembatasan akses, retensi tanpa pengawasan manual (GDPR, HIPAA, PCI-DSS) |
| **Streamlining Incident Response & Monitoring** | Deteksi anomali, pelanggaran akses, misconfig; alert real-time & remediasi otomatis |

### 4. Flexible Deployment Options
![Tiga model deployment DSPM](img/02-05_deployment-options.jpg)

| Model | Portal manajemen | Scanning | Cocok untuk |
|---|---|---|---|
| **Pure Cloud** | Cloud | Cloud | Organisasi **cloud-first**, infra cloud-native penuh, minim on-prem |
| **Hybrid** | **Cloud** | **On-prem / private cloud** | Data sensitif di on-prem/private cloud; regulasi yang mewajibkan data tertentu **tidak keluar** dari on-prem; organisasi dalam masa transisi |
| **On-Premises** | On-prem | On-prem | **Industri sangat teregulasi**, data sovereignty ketat, adopsi cloud rendah, data rahasia yang tidak boleh di-scan di luar infrastruktur sendiri |

Pemilihan berdasarkan: **compliance needs, cloud adoption strategy, operational security requirements**.

### 5. Data Lifecycle Management (DLM)
- Data tidak diam: dibuat, disimpan, diakses, diubah, lalu dipensiunkan/dimusnahkan. Tiap tahap punya risiko, tanggung jawab, dan peluang sendiri.
- Fokus security **hanya di akses** sambil mengabaikan governance, monitoring, atau penghapusan → attack surface, risiko compliance, dan inefisiensi naik.
- **3 fungsi kunci DLM:** (1) memandu bagaimana data dibuat, dipakai, disimpan; (2) mengurangi risiko & pelanggaran compliance; (3) mengoptimalkan relevansi & nilai bisnis data.

### 6. Tahap lifecycle & komponen DSPM
![8 tahap lifecycle data](img/02-08_lifecycle-stages.jpg)

Slide memakai **8 tahap** (01 Discover, 02 Classify, 03 Govern, 04 Protect, 05 Control, 06 Monitor, 07 Respond, 08 Destroy) yang dikelompokkan menjadi **5 komponen**:

| Komponen | Isi | **Outcome DSPM** |
|---|---|---|
| **Discover & Classify** | Data apa, di mana, seberapa sensitif; scan & klasifikasi otomatis lintas cloud/SaaS/on-prem | **Visibility & Risk Awareness** |
| **Govern** | Policy retensi, compliance, standar akses; mapping data ke policy; ownership & accountability | **Data Governance & Compliance** |
| **Protect & Control (Flow)** | Siapa boleh lihat; enkripsi, MFA, **tokenization**, **RMS labels**; cegah perpindahan data tak sah | **Access Control** |
| **Monitor & Respond** | Pantau pola pemakaian, alert anomali/pelanggaran; respons otomatis (cabut akses, karantina, eskalasi) | **Incident Readiness** |
| **Destroy** | Identifikasi data basi/kedaluwarsa, penghapusan aman & terverifikasi | **Data Minimization & Compliance** |

5 komponen ini = fokus **modul 03–07** di jalur Architect.

### 7. Tanpa DLM vs dengan DLM
| Tanpa DLM (3 tantangan) | Contoh di materi | Dengan DLM (3 manfaat) | Contoh di materi |
|---|---|---|---|
| **Data Sprawl** | PII nasabah tersebar di bucket AWS, Google Drive, Azure yang tidak semua diketahui tim security | **Proactive Security** | DSPM menemukan database terbengkalai berisi PII lama → dihapus sebelum jadi breach |
| **Compliance Gaps** | Simpan data karyawan (SSN) melewati masa retensi → denda GDPR **$500.000** | **Enhanced Compliance** | Lembaga keuangan otomatis flag & arsip data finansial nasabah setelah **7 tahun** |
| **High Risk** | Kredensial ex-karyawan tidak dicabut → bocorkan data ke kompetitor | **Better Business Agility** | Provider kesehatan mengadopsi analitik AI dengan data pasien yang sudah diklasifikasi, dienkripsi, dibatasi aksesnya |

### 8. Maturity Model — 5 level
![Overview 5 level maturity](img/02-14_maturity-levels-overview.jpg)

> ⚠️ **Nama level di materi tidak konsisten.** Hafalkan berdasarkan **nomor level** + cirinya.

| Level | Nama versi slide/tabel | Nama versi teks section 14 & contoh (gaya CMMI) | Ciri | Tipikal industri (slide) |
|---|---|---|---|---|
| **1** | Initial | Initial (Ad-Hoc) | Manual, tak terduga, reaktif, **heroic efforts** → *unmanaged risk* | Bisnis kecil, tidak teregulasi |
| **2** | **Developing** | **Defined** | Policy mulai didokumentasi, penegakan tidak konsisten, masih reaktif | Bisnis yang sedang tumbuh, operasi kecil |
| **3** | **Defined** | **Managed** | Proses terinstitusionalisasi & standar, proaktif, mulai otomasi | Manufaktur, pendidikan, non-profit, professional services |
| **4** | **Managed** | **Quantitatively Managed** | Diukur dengan **KPI/metrik**, prioritas berbasis risiko, monitoring AI | **Healthcare & Finance** |
| **5** | **Optimized/Optimizing** | Optimizing | Self-learning, AI-driven, prediktif, continuous improvement → *managed risk* | **Defense & Government** |

### 9. Data Security Maturity Model — tabel komponen × level
![Tabel maturity: 5 komponen x 5 level](img/02-16_maturity-model-table.jpg)

Cara pakai: roadmap progres, menunjukkan evolusi proses dari manual (L1) ke otomatis AI (L5), dan **menyelaraskan dengan kebutuhan bisnis**. Tidak semua harus ke L5. Tabel ini bisa diunduh di learning tool.

Contoh baris yang mudah diingat:
- **Monitor & Respond:** L1 respons insiden reaktif → L2 **basic SIEM**, prosedur terdokumentasi → L3 deteksi otomatis + threat intel → L4 analisis kuantitatif, **automated playbooks** → L5 **AI/ML threat hunting**, pencegahan prediktif.
- **Protect & Control:** L2 **RBAC** + review akses berkala → L4 **behavior analytics, zero-trust framework** → L5 keputusan akses berbasis AI.

### 10. Menggunakan model — 3 tahap
1. **Current Level** — nilai posisi sekarang secara jujur di **People, Process, Technology**.
2. **Target Level** — berdasar industri, compliance, prioritas bisnis, risk appetite.
3. **Actionable Steps** — langkah per level; susun roadmap **Near / Mid / Long-term**.

**Menilai current level:** nilai tiap komponen terpisah dengan pertanyaan panduan, bandingkan dengan ciri tiap level (discovery manual & tidak konsisten → L1; klasifikasi standar + discovery otomatis → L3+). *Tidak ada jawaban benar/salah.*

| Pilar | Pertanyaan | Contoh gap |
|---|---|---|
| **People** | Ada gap skill/training/sumber daya? Akuntabilitas jelas? | Tim simpan file sensitif di folder publik karena belum dilatih klasifikasi |
| **Process** | Prosedur terdokumentasi, diikuti, adaptif? Konsisten antar tim? | Policy retensi ada, tapi ditegakkan beda antara cloud dan on-prem |
| **Technology** | Visibilitas penuh cloud/SaaS/on-prem? Skalabel, otomatis, terintegrasi? | Tool legacy tidak mendeteksi data overexposed di cloud drive |

### 11. Menghitung Target Level
![Tabel rating 3 faktor](img/02-22_rating-factors.jpg)

| Skor | Industry & Region (Compliance) | Budget | Risk Appetite |
|---|---|---|---|
| **1** | Regulasi minim (startup sektor tak teregulasi) | Terbatas (startup kecil) | **Toleransi risiko tinggi** (utamakan speed) |
| **3** | Regulasi moderat (e-commerce dengan **PCI DSS**) | Moderat (perusahaan menengah) | Seimbang |
| **5** | Ketat (**financial services, healthcare, government**) | Besar (enterprise) | **Toleransi risiko rendah** (finance, healthcare, PII) |

> ⚠️ Perhatikan arah skor Risk Appetite: **toleransi tinggi = skor 1**, **toleransi rendah = skor 5**. Gampang kebalik.

**Rumus:** (Industry + Budget + Risk) ÷ 3 → petakan:
| Rata-rata | Target |
|---|---|
| 1.0 – 1.5 | Level 1 |
| 1.6 – 2.9 | Level 2 |
| 3.0 – 3.9 | Level 3 |
| 4.0 – 4.5 | Level 4 |
| 4.6 – 5.0 | Level 5 |

Contoh materi: (5 + 3 + 5) ÷ 3 = **4.33 → Level 4**.
Catatan slide: ada pengecualian, misalnya startup yang merasa toleran risiko tapi pelanggannya sangat risk-averse (bagian dari supply chain), jadi pilih sesuai kenyataan bisnis.

### 12. Contoh MedSecure vs BrightTech
| | **MedSecure Health** | **BrightTech Solutions** |
|---|---|---|
| Current | **Level 2** (governance ada, discovery manual & saat audit, legacy, policy tak konsisten) | **Level 1** (tanpa tim security khusus, discovery ad-hoc, tanpa policy terdokumentasi) |
| Target | **Level 4** (HIPAA, budget moderat, toleransi risiko rendah) | **Level 2** (dokumentasi policy, standar klasifikasi dasar, tool discovery entry-level) |
| Alasan | Regulasi ketat + low risk tolerance | Budget terbatas, risk appetite moderat–tinggi, antisipasi GDPR |

Target bisa **berbeda per departemen**.

### 13. Actionable Steps & roadmap
- Actionable steps **bukan checklist preskriptif**, tapi **toolkit**: ambil yang cocok, adaptasi sisanya (*building blocks, not blueprints*).
- *Technology-forward, but not technology-only*: tetap seimbangkan People, Process, Technology.
- **Module 8** nanti: susun roadmap bertahap dengan **DSPM Priority Planning Table**:
  - **Near-Term: 0–6 bulan**
  - **Mid-Term: 6–12 bulan**
  - **Long-Term: 1–2 tahun**
- Alur besar: Current Level → (Certified Data Security Architect + Maturity Model + Actionable Steps) → Target Level.
- Modul berikutnya (jalur Architect): **Data Discovery & Classification**.

### Catatan Senior Engineer (di luar materi)
1. **Jebakan terbesar modul ini: nama level.** Slide pakai *Initial–Developing–Defined–Managed–Optimized*; teks & contoh pakai *Initial–Defined–Managed–Quantitatively Managed–Optimizing* (gaya CMMI). Jadi "Defined" bisa berarti Level 2 **atau** Level 3 tergantung slide. Di soal, cari petunjuk nomor level atau deskripsinya (KPI/metrik = L4, institutionalized/standar = L3).
2. **Jumlah tahap juga tidak konsisten.** Slide intro bilang "7 stages" tapi mendaftar 8 (Discover, Classify, Govern, Protect, Control, Monitor, Respond, Destroy), lalu dikelompokkan jadi 5 komponen. Yang stabil: **5 komponen = 5 modul Architect (03–07)**.
3. **Kalau dihitung, bank lo kira-kira:** Industry 5, Risk Appetite 5, Budget 3–5 → rata-rata 4.33–5 → **target L4–L5**. Itu realistis untuk regulasi, tapi banyak bank Indonesia sebenarnya masih di L2 untuk data unstructured (file share, email, Excel export). Gap-nya biasanya di **People & Process**, bukan tool.
4. **Deployment untuk bank:** pilihan realistis biasanya **Hybrid atau On-prem**, karena isu penempatan data & data residency. Pertanyaan kunci ke vendor: di model hybrid, apa yang dikirim scanner ke portal cloud? Hanya metadata/hasil klasifikasi, atau potongan isi data (sample) juga? Itu yang menentukan aman atau tidaknya secara regulasi.
5. **Klaim "DSPM enforces encryption, revokes access, deletes data otomatis" itu berlebihan.** Kebanyakan DSPM menemukan & memprioritaskan, lalu remediasi lewat integrasi (IAM, DLP, ticketing, SOAR). Penghapusan otomatis data produksi di bank tanpa approval owner = resep insiden. Di SOC, output DSPM paling realistis masuk sebagai **alert/case** dan konteks prioritas.
6. **Link ke kerjaan SOC lo:** di tabel maturity, kolom *Monitor & Respond* L2 = "basic SIEM, documented procedures", L4 = "automated playbooks". Kalau tim lo udah pakai ArcSight + playbook tertulis tapi belum otomasi, itu kira-kira L2–L3.

### Cek Pemahaman
1. Organisasi dengan regulasi ketat (5), budget moderat (3), dan risk appetite seimbang (3). Berapa rata-ratanya dan target level-nya?
2. Model deployment mana yang punya **portal di cloud tapi scanning di on-prem**?
3. Komponen lifecycle mana yang outcome-nya **Incident Readiness**, dan mana yang **Data Minimization**?
4. Di tabel maturity, ciri "metrics-driven, KPI, quantitative" itu level berapa?

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-2"></a>

## Lesson 2 — DSPM and Data Lifecycle Management Quiz
> ⏳ Belum dikerjakan. Skor & catatan soal yang tidak ada di materi akan ditambahkan di sini.

[⬆ Kembali ke daftar lesson](#daftar-lesson)
