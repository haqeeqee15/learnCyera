# 6. Module 6 — Monitor and Respond

> **Bab 2. Certified DSPM Architect (Practitioner Bridge)** · Course e-learning Cyera AI Security School, 2 item (halaman bacaan 43 section + video, quiz)

## Daftar Lesson
| # | Lesson | Tipe | Inti |
|---|---|---|---|
| 1 | [Monitor and Respond Content](#lesson-1) | Bacaan 43 section (+ video pengantar) | Kenapa kecepatan penting (Equifax, Marriott, Colonial), data monitoring at rest/motion/use, IR lifecycle, legacy vs AI, current/target level, actionable steps L1–L5 |
| 2 | [Monitor and Respond Quiz](#lesson-2) | Online Quiz | 📝 Passed **100%** |

## Ringkasan Satu Kalimat
> Insiden pasti terjadi (*not if, but when*), jadi yang menentukan dampak adalah **seberapa cepat & tepat** deteksi, analisis, dan containment: dari log review manual (L1) → IR plan + SIEM + tabletop (L2) → deteksi, triage & containment otomatis/SOAR (L3) → AI/ML + metrik MTTD/MTTR + playbook otomatis (L4) → prediktif & self-learning (L5). *Hope is not a strategy.*

---

<a id="lesson-1"></a>

## Lesson 1 — Monitor and Respond Content
> **Sumber:** Cyera Certification → Certified DSPM Architect (Practitioner Bridge) → Module 6 → Monitor and Respond Content
> **Tipe:** Bacaan 43 section, terkunci berurutan. Section 2 berisi video pengantar (tidak ditranskrip; pesan utamanya: *"Hope is not a strategy"*).

### Kenapa modul ini penting
- **Threat detection** = security proaktif; tanpa monitoring real-time, akses tak sah terlambat diketahui.
- **Incident response** meminimalkan kerusakan & downtime.
- **Compliance** mewajibkan monitoring & audit trail (GDPR, HIPAA, **SOC 2**).

**3 area belajar:** **Respond** (deteksi & containment cepat: alert otomatis, playbook, remediasi) · **Analyze** (threat intel, AI risk scoring, behavior analytics) · **Advance** (dari respons manual ke containment AI otomatis).

### Opening Thought
Gambar berburu di dinding gua bisa hilang terbakar jika itu satu-satunya salinan. Suku punya *early warning*: api untuk mengusir ancaman, **pengintai (scouts)**, dan **cadangan pengetahuan** (lisan / diukir di tempat lain). Padanan modern: **deteksi ancaman real-time (SOC)**, **incident response plan**, **backup & recovery**.

### Why Speed and Precision Matter — studi kasus (rawan keluar di soal)
| Kasus | Fakta di materi | Pelajaran |
|---|---|---|
| **Equifax (2017)** | Kerentanan dieksploitasi **76 hari** sebelum terdeteksi → **147 juta** record terekspos | Kerusakan tumbuh seiring waktu (lateral movement) |
| **Marriott (2018)** | **500 juta** record pelanggan terekspos selama **4 tahun** → denda **$23,8 juta** | Keterlambatan = kerugian finansial & reputasi |
| **Lembaga keuangan (contoh)** | Transfer data tak wajar dari akun internal → otomatis diblok | Deteksi dini membatasi dampak ke satu sistem |
| **Colonial Pipeline (2021)** | Berawal dari **satu password terkompromi** → pasokan BBM Pantai Timur AS berhenti | Ancaman yang dibiarkan menyebar cepat |

### Data Monitoring
- *You can't protect what you can't see.* Monitor sepanjang lifecycle:
| State | Yang dipantau |
|---|---|
| **Data at Rest** | Enkripsi & access log |
| **Data in Motion** | Interaksi API & keamanan transmisi |
| **Data in Use** | Aktivitas perilaku → insider threat |
- **3 fokus:** **Data Activity Monitoring (DAM)** (anomali berbasis AI) · **Network & API Monitoring** (akses tak sah, integrasi misconfig) · **Behavioral Analytics & Insider Threat Detection** (contoh: sales rep membuka blueprint engineering → alert).

| Tanpa monitoring efektif | Dengan monitoring berbasis AI |
|---|---|
| Breach tak terdeteksi berminggu/berbulan | Deteksi dini & mitigasi |
| Non-compliance (tidak ada **audit trail siapa akses apa, kapan, kenapa**) | Log & laporan siap audit |
| IR lambat karena review log manual | Respons cepat & aksi otomatis (cabut akses, workflow remediasi) |

**Legacy monitoring** (dan legacy IR — teks di materi identik): **manual log analysis** (akses tak sah ketahuan berminggu-minggu kemudian) · **periodic audits** (audit kuartalan → ex-karyawan masih punya akses DB berbulan-bulan) · **limited visibility** (fokus jaringan/sistem, bukan data; bucket publik berbulan-bulan).
**Modern:** AI anomaly detection & risk-based alerts · continuous real-time monitoring lintas cloud/SaaS/on-prem · automated compliance enforcement & policy adjustment.

### Data Security Incident Response
**Definisi:** proses **mendeteksi, menganalisis, mengandung (contain), dan belajar** dari insiden.

**IR lifecycle versi materi (4 fase):**
1. **Detection & Identification**
2. **Containment & Mitigation**
3. **Investigation & Remediation**
4. **Post-Incident Learning & Prevention**

(Di Level 2 disebut juga alur: **detection → analysis → containment → recovery → lessons learned**.)

| Weak IR | Strong AI-powered IR |
|---|---|
| Lambat identifikasi & contain → eskalasi | Deteksi & containment segera |
| Melanggar **batas waktu pelaporan breach** GDPR/HIPAA → denda | Compliance tracking otomatis untuk pelaporan |
| Downtime & kerugian finansial | Automasi IR mengurangi downtime |

**Next-gen IR dengan AI:** AI-driven threat detection & anomaly response · **automated containment & IR playbooks** · continuous compliance monitoring & reporting. Tim fokus ke **oversight & strategi**.

### People, Process, Technology — Monitor & Respond
- **People:** peran IR jelas, terlatih; punya **SOC** atau tim respons khusus.
- **Process:** IR plan terdokumentasi; **simulasi & security drill** rutin.
- **Technology:** tools AI untuk monitoring, deteksi, containment; **ekosistem terpadu SIEM + DSPM**.

### Current & target level
- Pertanyaan: *"How well does our organization detect, monitor, and respond to security threats?"*
- **MedSecure: current L2** (IR plan terdokumentasi, sebagian tools, tetap manual, drill berkala) → **target L4** (deteksi real-time, containment otomatis, pelaporan compliance terintegrasi).
- **BrightTech: current L1** (tanpa workflow, IT umum yang menangani) → **target L2** (budget terbatas; fokus alerting & proses respons dasar).
- Contoh perhitungan modul ini: Industry **3**, Budget **5**, Risk Appetite **1** (toleransi tinggi) → (3+5+1)÷3 = **3.0 → Level 3**.

### Maturity Monitor & Respond — ringkasan per level
| Level | Ciri | **Actionable steps** |
|---|---|---|
| **1 Initial / Ad Hoc** | Respons case-by-case, log direview manual setelah kejadian, tanpa peran, deteksi terlambat | **Assign incident response roles** · **Perform manual log reviews** · **Develop ad-hoc response plans** |
| **2 Developing / Defined** | IR plan terdokumentasi, peran jelas, **SIEM** untuk log terpusat, latihan dimulai | **Create a formal incident response plan** · **Implement SIEM for log centralization** · **Conduct tabletop exercises** |
| **3 Defined / Managed** | Deteksi & triage otomatis, containment real-time, threat intel terintegrasi, playbook digital | **Automate incident detection** · **Enable automated triage workflows** (DSPM ↔ **SOAR**) · **Implement real-time containment** |
| **4 Managed / Quantitatively Managed** | Berbasis metrik (**MTTD, MTTR**, frekuensi insiden), AI/ML, playbook otomatis yang disempurnakan | **Deploy AI/ML-powered tools** · **Measure incident trends** · **Automate incident playbooks** |
| **5 Optimized / Optimizing** | Prediktif, self-learning, otonom & self-correcting | **Deploy predictive analytics** · **Implement continuous data threat modeling** (contoh MedSecure: *continuous threat hunting*) · **Enable self-learning playbooks** |

**Contoh kasus per level:**
- L1 (BrightTech): IT lead jadi responder utama + proses eskalasi; **log review mingguan** + checklist; workflow respons dasar untuk insiden umum. Contoh temuan: akun ex-karyawan masih aktif.
- L2 (MedSecure): IR plan dengan peran, jalur eskalasi; SIEM agregasi log cloud/on-prem/SaaS + alert otomatis; **tabletop ransomware simulation** (contoh retail).
- L3 (BrightTech): SIEM real-time + **SOAR** untuk triage otomatis berdasarkan severity; containment = **lockdown sesi user, isolasi endpoint, cabut akses**. Manfaat: kurangi **alert fatigue** dan **MTTR (Mean Time to Respond)**.
- L4 (MedSecure): dashboard MTTD/MTTR; ternyata **misconfig cloud** penyebab alert terbanyak → policy diubah; SOC AI otomatis **mengkarantina email phishing**.
- L5: blok login dari lokasi atipikal secara prediktif; model pola fraud pembayaran (e-commerce); playbook self-learning otomatis membatasi bucket misconfig & memberi tahu tim.

### Closing Reflection
Suku butuh *early warning* untuk serangan suku lain atau kebakaran; sekarang SIEM, AI threat detection, playbook otomatis. Kuncinya: **constant vigilance + strategi respons yang kuat** dan **berbagi threat intelligence**. Modul berikutnya: **Destroy** (kebijakan pemusnahan, risiko retensi, **ROT data: Redundant, Obsolete, Trivial**).

### Catatan Senior Engineer (di luar materi)
1. **Singkatan MTTR punya dua arti di course ini.** Module 4 (Govern): *Mean Time to **Remediate***. Module 6: *Mean Time to **Respond***. **MTTD** = *Mean Time to Detect*. Baca konteks soalnya.
2. **IR lifecycle materi ≠ NIST.** NIST SP 800-61: *Preparation → Detection & Analysis → Containment, Eradication & Recovery → Post-Incident Activity*. Course ini pakai 4 fase versinya sendiri tanpa "Preparation" eksplisit (Preparation ada di actionable steps: peran, IR plan, tabletop). Untuk soal Cyera, pakai versi Cyera.
3. **Penomoran level makin acak:** di modul ini **L2 disebut "Defined", L3 "Managed", L4 "Quantitatively Managed"**, sementara judul section "Developing/Defined/Managed". Ringkasan akhir modul memakai nama CMMI. Hafalkan isinya: **SIEM = L2, SOAR + containment otomatis = L3, MTTD/MTTR + AI/ML = L4**.
4. **Ini domain lo.** Kalau dipetakan ke SOC bank: ArcSight + IR plan + tabletop = L2; korelasi otomatis + SOAR + auto-containment = L3; dashboard MTTD/MTTR per use case + tuning berbasis data = L4. Hal yang DSPM tambahkan ke SOC: **konteks data** (alert ini menyentuh data Restricted atau tidak) untuk prioritas triage, dan deteksi eksposur data (bucket publik, share terbuka) yang tidak terlihat dari log jaringan.
5. **"Autonomous security tanpa intervensi manusia" (L5) itu marketing.** Di bank, containment otomatis yang berdampak ke nasabah (blok akun, isolasi server produksi) tetap butuh guardrail & approval. Batas pelaporan insiden ke regulator (mis. OJK, dan kewajiban notifikasi di UU PDP) membuat **detection-to-notification time** sama pentingnya dengan MTTR.

### Cek Pemahaman
1. Sebutkan 4 fase IR lifecycle versi materi.
2. Di level berapa SIEM diperkenalkan, dan di level berapa SOAR + real-time containment?
3. Equifax: berapa hari sampai terdeteksi dan berapa record terekspos?
4. Apa beda MTTR di Module 4 dan di Module 6?

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-2"></a>

## Lesson 2 — Monitor and Respond Quiz
> 📝 **Passed 100%** (passing grade 80%)

[⬆ Kembali ke daftar lesson](#daftar-lesson)
