# 4. Module 4 — Govern

> **Bab 2. Certified DSPM Architect (Practitioner Bridge)** · Course e-learning Cyera AI Security School, 2 item (halaman bacaan 38 section + 1 video, quiz)

## Daftar Lesson
| # | Lesson | Tipe | Inti |
|---|---|---|---|
| 1 | [Govern Content](#lesson-1) | Bacaan 38 section + video 1:43 tanpa subtitle | Data attack surface, 3 elemen eksposur, PPT governance, current/target level, actionable steps L1–L5 (vulnerability management → self-healing) |
| 2 | Govern Quiz | Online Quiz | ⏳ |

## Ringkasan Satu Kalimat
> Governance = mengubah **visibilitas** (hasil Discover & Classify) menjadi **aturan, kepemilikan, dan remediasi yang konsisten** untuk mengecilkan **data attack surface**, dari scan sporadis (L1) sampai remediasi prediktif yang *self-healing* (L5).

---

<a id="lesson-1"></a>

## Lesson 1 — Govern Content
> **Sumber:** Cyera Certification → Certified DSPM Architect (Practitioner Bridge) → Module 4 → Govern Content
> **Tipe:** Bacaan 38 section, terkunci berurutan; section 2 berisi **video 1:43 tanpa subtitle** (sumber catatan: teks halaman + slide; video dibaca lewat frame)

### Kenapa modul ini penting
- **Governance establishes structure**: policy & prosedur harus terdefinisi agar efektif.
- **Reduces data exposure risk**: akses dikelola dengan benar.
- **Ensures regulatory compliance**: GDPR, HIPAA, CCPA mewajibkan policy governance.

**3 area belajar:**
| Area | Fokus |
|---|---|
| **Identify** | Memetakan **data attack surface**: gap kontrol akses, misconfig, penegakan policy |
| **Reduce** | Mengurangi risiko lewat policy akses, proses remediasi, integrasi ke operasi security |
| **Advance** | Governance proaktif & terukur: otomasi, risk-based prioritization, penegakan berkelanjutan |

Tujuan modul: menjelaskan bagaimana governance meminimalkan risiko; membedakan **ad-hoc vs structured governance**; menerapkan **otomasi + risk-based prioritization**.

### Video — Introduction to Govern (1:43, tanpa subtitle)
| Frame | Isi |
|---|---|
| ![Security Decisions](img/04-02_video-security-decisions.jpg) | **Security Decisions**: *sets expectations, defines responsibilities, enables control* |
| ![4 pilar governance](img/04-02_video-governance-pillars.jpg) | **Clearly written policies · Consistently followed policies · Clear access rights · Defined responsibilities** |

Alur slide: Discover & Classify menjawab "what…" → *"Governance is taking that visibility to define: what should be done! and …"* → penutup: **Data awareness → Business-aligned; Protection meets Purpose.** Pertanyaan pembuka video: *siapa sebenarnya yang bertanggung jawab atas data, dan apa yang terjadi kalau tidak ada?*
> Narasi tidak tersedia; sebagian teks di slide muncul bertahap sehingga beberapa kalimat tidak lengkap.

### Opening Thought
Suku tanpa aturan → orang luar bisa mencuri peta berburu, makanan, senjata. Padanan modern: akses tak terbatas ke data pelanggan, keuangan, rahasia dagang. Governance = **hanya orang berwenang yang mengakses data kritis**, lewat **RBAC, audit trail, compliance policy**. *"Without governance, security is just guesswork."*

### Governance dalam lifecycle
- Governance menghubungkan discovery, protection, monitoring, sampai destruction.
- DSPM "menghidupkan" governance dengan mengotomasi discovery, klasifikasi, monitoring akses.
- Regulasi yang disebut: GDPR, HIPAA, **Australian Privacy Act**, CCPA.

### Data Attack Surface
- **Definisi:** *jumlah semua titik* di mana data sensitif bisa diakses, terekspos, atau dieksploitasi oleh pihak tak berwenang.
- *You can't govern what you can't see.* Pemetaan attack surface → policy yang membatasi eksposur:
  - **Least privilege access**
  - **Audit permission data secara berkala**
  - **Hilangkan misconfiguration** di cloud storage, database, SaaS

| Attack surface besar → risiko | Attack surface kecil → manfaat |
|---|---|
| Peluang breach lebih tinggi | **Reduced risk** |
| Kompleksitas & biaya proteksi naik | **Streamlined management** |
| Risiko non-compliance lebih tinggi | **Improved trust** (pelanggan, partner, regulator) |

**3 elemen umum yang memperbesar attack surface:**
| Elemen | Risiko |
|---|---|
| **Overexposed Cloud Storage** | Bucket/file share publik karena misconfig; attacker aktif memindai |
| **Unused Accounts with Access** | Akun user/**service account** dorman yang masih punya permission → pintu masuk |
| **Misconfigured Permissions** | Akses terlalu luas/salah → pihak tak berwenang bisa lihat, ubah, hapus |

### People, Process, Technology — Govern
| Pilar | Pertanyaan penilaian |
|---|---|
| **People** | Peran & tanggung jawab **GRC** jelas? Karyawan terlatih regulasi? Ada **executive sponsorship**? |
| **Process** | Policy & prosedur formal (risk assessment, enforcement)? Konsisten antar departemen? Ada proses review & update policy? |
| **Technology** | Visibilitas real-time atas gap governance? Integrasi dengan monitoring, klasifikasi, access management? Otomasi enforcement & tracking? |

### Current & target level
- Pertanyaan self-assessment: *"On a scale of 1–5, how well does your organization define, enforce and monitor governance policies for data security and compliance?"*
- Refleksi: selaras regulasi? policy terdefinisi & ditegakkan? **reaktif** (audit manual) atau **proaktif** (monitoring & enforcement otomatis)? tools terintegrasi?

| | **MedSecure** | **BrightTech** |
|---|---|---|
| Current | **Level 2 Developing**: ada policy dasar HIPAA/HITECH, tapi manual & reaktif, cek compliance hanya saat audit, remediasi belum otomatis | **Level 1 Initial**: tanpa framework governance, tanpa risk assessment, hanya default cloud settings |
| Skor faktor | Regulasi ketat, budget moderat, risk appetite rendah | **Industry 3, Budget 3, Risk 3** |
| Target | **Level 4** | (3+3+3)÷3 = 3.0 → **Level 3** |

### Maturity Govern — ringkasan per level
![Maturity model Govern](img/04-15_maturity-model-govern.jpg)

| Level | Ciri | **Actionable steps** |
|---|---|---|
| **1 Initial** | Scan kerentanan sporadis, tanpa proses remediasi, tanpa owner, tool usang | **Establish a baseline** (petakan attack surface) · **Document known data vulnerabilities** (log/inventaris terpusat) · **Address critical vulnerabilities** (case-by-case) |
| **2 Developing** | Scan **terjadwal**, proses remediasi formal tapi manual, prioritas risiko dasar, owner mulai ditunjuk | **Establish data scanning schedules** (mingguan/bulanan/kuartalan) · **Create a data remediation plan** · **Assign ownership and SLAs** |
| **3 Defined** | Standar organisasi-wide, tools otomatis, integrasi workflow, risk-based prioritization | **Automate data security scanning** · **Integrate scans with workflows** (DSPM ↔ **SIEM** ↔ **ticketing: Jira/ServiceNow**) · **Perform risk-based prioritization** (skor: sensitivitas data, permission, eksposur) |
| **4 Managed** | Metrik kuantitatif, **remediasi otomatis di DevOps/CI-CD**, efisiensi proses diukur | **Track vulnerability metrics** (MTTR, resolution rate, automated remediation success) · **Integrate DSPM with (DevOps) workflows** · **Measure organizational progress / optimize automated remediation** (playbook otomatis) |
| **5 Optimized** | AI/ML, prediktif, self-improving | **Implement predictive vulnerability management** · **Enable self-healing processes** · **Align metrics with business goals** |

**Contoh angka & kasus yang muncul:**
- L1: review cloud storage → **rekam HR ternyata publik**; buat **data vulnerability log**; cabut akses **akun privileged dorman**.
- L2: misconfig high-risk → workflow memastikan perbaikan **dalam 24 jam**; low-risk timeline lebih panjang. Security engineer jadi lead remediasi, compliance officer melacak progres.
- L3: temuan security **tidak boleh tinggal di spreadsheet** → masuk ticketing; metrik **MTTR (Mean Time to Remediate)** turun.
- L4: perusahaan keuangan menurunkan **MTTR dari 20 hari ke 5 hari**; DSPM di **GitHub Actions** menandai kredensial terekspos sebelum merge; skrip otomatis mencabut akses overprivileged.
  Industri yang biasa di L4: finance, healthcare, government (**SOX, HIPAA, GDPR**) dan tech company dengan postur security matang. Metrik yang dilacak: **policy adherence rate, access violation trends, compliance drift**.
- L5: lembaga keuangan memprediksi misconfig cloud sebelum auditor menemukannya; RS global mencabut permission otomatis saat user mengakses rekam pasien tanpa izin; retailer mengaitkan KPI security dengan metrik kepercayaan pelanggan.

### Closing Reflection — The Cave Governor
Manusia gua yang menjaga pintu gua bukan hanya mengontrol akses, tapi **menegakkan governance**: memutuskan siapa yang berhak melihat pengetahuan suku. Sekarang lewat access control, audit compliance, policy otomatis. Modul berikutnya: **Protect & Control** (least privilege, Zero Trust, RBAC, continuous verification).

### Catatan Senior Engineer (di luar materi)
1. **"Govern" di modul ini sebenarnya 80% vulnerability management.** Data governance klasik (data owner/steward, RACI, policy retensi, komite data) cuma disentuh tipis. Actionable steps-nya soal scan, remediasi, MTTR, CI/CD. Untuk ujian ikuti versi Cyera; di dunia kerja, ingat governance juga mencakup **siapa yang memutuskan** (data owner, komite, exception approval), bukan cuma alat scan.
2. **Nama level makin tidak konsisten.** Judul section pakai *Developing/Defined/Managed*, tabel scoring tetap *Defined/Managed/Quantitatively Managed*, dan BrightTech dengan skor 3.0 disebut target **"Level 3 (Defined)"**, padahal di tabel scoring 3.0–3.9 = "Level 3 (Managed)". Skor faktor BrightTech juga berubah (sebelumnya budget terbatas = 1, di sini 3). Pegang **nomor level**.
3. **Inkonsistensi actionable step L4:** heading ketiga di teks "Measure Organizational Progress", isinya tentang playbook remediasi otomatis, dan di contoh MedSecure namanya "Optimize Automated Remediation". Di slide gambar, L4 ditulis "Conduct Continuous Posture Monitoring". Kalau keluar di soal, cari opsi yang intinya **remediasi otomatis / metrik**.
4. **Self-healing di bank perlu rem.** Auto-revoke permission atau auto-fix konfigurasi di produksi tanpa change management bisa mematikan layanan (dan bertentangan dengan proses perubahan yang diawasi regulator). Pola yang aman: auto-fix untuk kasus jelas (bucket publik berisi data Restricted), sisanya **auto-ticket + approval owner**.
5. **Langsung bisa jadi use case SOC lo:** "Unused accounts with access" = rule klasik di SIEM (akun tidak login > 90 hari tapi masih punya akses ke repositori sensitif; service account yang tiba-tiba login interaktif). Integrasi DSPM → SIEM → ticket di L3 itu persis alur kerja SOC; **MTTR** di sini sama dengan metrik yang biasa lo laporkan.

### Cek Pemahaman
1. Sebutkan 3 elemen umum yang memperbesar data attack surface.
2. Actionable steps L2 vs L3: apa yang berubah dari "scan terjadwal" ke "scan otomatis"?
3. Apa itu MTTR, dan di level berapa metrik ini mulai dilacak secara kuantitatif?
4. Kenapa *self-healing* (L5) berisiko di lingkungan bank?

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-2"></a>

## Lesson 2 — Govern Quiz
> ⏳ Belum dikerjakan. Skor & catatan soal yang tidak ada di materi akan ditambahkan di sini.

[⬆ Kembali ke daftar lesson](#daftar-lesson)
