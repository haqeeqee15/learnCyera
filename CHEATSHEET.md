# Cheat Sheet — Certified DSPM Practitioner + Architect (Cyera)

> Ringkasan satu halaman per bab + jebakan yang sering muncul. Detail lengkap ada di README tiap sub-bab.
> Status: Practitioner ✅ · Bridge semua quiz 100% · **Final Exam 82%** (passing 80%).

---

## 1. Inti per modul (satu kalimat)

| Modul | Inti |
|---|---|
| **Intro** | Security harus dibangun **di sekitar data**, bukan perimeter. DSPM = alat; **mindset dulu** |
| **M1 Origin & Evolution** | Prinsip abadi **Assets–Risks–Controls**; yang berubah skala & lokasi data. **Data Risk Profiling**: Identify → Assess value → Apply controls |
| **M2 DSPM & DLM** | DSPM = discover → classify → assess risk, terus-menerus. 5 komponen lifecycle + maturity 5 level + rumus target |
| **M3 Discover & Classify** | *You can't protect what you don't know exists*. Fondasi semua komponen |
| **M4 Govern** | Ubah visibilitas jadi aturan, owner, remediasi → kecilkan **data attack surface** (versi Cyera ≈ vulnerability management) |
| **M5 Protect & Control** | Right people · right data · right time. RBAC → data-aware → Zero Trust/adaptive MFA/JIT → AI |
| **M6 Monitor & Respond** | *Not if, but when*. SIEM (L2) → SOAR + auto-containment (L3) → MTTD/MTTR + AI (L4). *Hope is not a strategy* |
| **M7 Destroy** | Delete ≠ destroy. **Identify → Flag → Verify → Destroy → Audit**. ROT data |
| **M8 Action Plans** | Angkat komponen **paling tertinggal** dulu; Discover & Classify jadi prioritas; Near/Mid/Long |

---

## 2. Lifecycle: 5 komponen → outcome
| Komponen | Outcome DSPM |
|---|---|
| Discover & Classify | **Visibility & Risk Awareness** |
| Govern | **Data Governance & Compliance** |
| Protect & Control | **Access Control** |
| Monitor & Respond | **Incident Readiness** |
| Destroy | **Data Minimization & Compliance** |

Versi 8 tahap: Discover, Classify, Govern, Protect, Control, Monitor, Respond, Destroy (slide intro M2 bilang "7 stages" padahal 8 ⚠️).

---

## 3. ⚠️ Nama level — JEBAKAN NO. 1
| No. | Versi slide/tabel | Versi teks / CMMI | Ciri kunci (pegang ini!) |
|---|---|---|---|
| **1** | Initial | Initial / Ad-Hoc | Manual, reaktif, *heroic efforts*, tanpa owner |
| **2** | **Developing** | **Defined** | Policy terdokumentasi, penegakan tidak konsisten, tool dasar |
| **3** | **Defined** | **Managed** | Standar organisasi-wide, **otomasi**, terintegrasi workflow |
| **4** | **Managed** | **Quantitatively Managed** | **Metrik/KPI**, AI/ML, data-driven |
| **5** | Optimized | Optimizing | AI prediktif, self-learning/self-healing, business-aligned |

> "Defined" bisa berarti L2 **atau** L3; "Managed" bisa L3 **atau** L4. Baca **nomor + deskripsi** di soal. Kata "KPI/metrics/quantitative" = **L4**; "standardized/automated/organization-wide" = **L3**.

Tipikal industri (slide M2): L1 bisnis kecil · L3 manufaktur/pendidikan/non-profit · **L4 healthcare & finance** · **L5 defense & government**.

---

## 4. Rumus target level
**(Industry & Region + Budget + Risk Appetite) ÷ 3**, skor tiap faktor 1 / 3 / 5.

| Skor | Industry | Budget | Risk Appetite ⚠️ |
|---|---|---|---|
| 1 | Regulasi minim | Terbatas | **Toleransi TINGGI** (utamakan speed) |
| 3 | Moderat (mis. **PCI DSS** e-commerce) | Moderat | Seimbang |
| 5 | Ketat (finance, healthcare, gov) | Besar | **Toleransi RENDAH** |

| Rata-rata | Target |
|---|---|
| 1.0–1.5 | L1 |
| 1.6–2.9 | L2 |
| 3.0–3.9 | L3 |
| 4.0–4.5 | L4 |
| 4.6–5.0 | L5 |

Contoh di materi: 5+3+5 → **4.33 → L4** (M2–M4) · 4+3+5 → **4.0 → L4** (M5, M7) · 3+5+1 → **3.0 → L3** (M6) · 3+3+3 → **3.0 → L3** (BrightTech, M4).
Target boleh **berbeda per departemen** dan per komponen.

---

## 5. ⭐ Actionable steps per komponen × level
| | **L1 Initial** | **L2 Developing** | **L3 Defined** | **L4 Managed** | **L5 Optimized** |
|---|---|---|---|---|---|
| **Discover & Classify** | Inventory known data locations · Check basic data types (PII/PCI/PHI) · Manual data inventory (wawancara) | Define classifications (Public/Restricted/Confidential + crown jewel) · Formalize ownership · Integrate DSPM | Full coverage (DBaaS/IaaS/SaaS/on-prem) · **Data zoning** · Real-time alerts (DSPM/SIEM) | Track classification accuracy · Monitor compliance trends · Tie metrics to business outcomes | AI-powered classification · **Democratize** (BI, data catalog) · Continuously improve policies |
| **Govern** | Establish baseline · Document known vulnerabilities · Address critical vulns | Scanning schedules · Remediation plan · **Ownership + SLAs** | Automate scanning · Integrate scans with workflows (DSPM↔SIEM↔Jira/ServiceNow) · Risk-based prioritization | Track vuln metrics (**MTTR = Remediate**) · DSPM in DevOps/CI-CD · Automated remediation/playbooks | Predictive vuln mgmt · **Self-healing** · Align metrics with business |
| **Protect & Control** | Basic access controls · Identify over-permissive access · Manual access reviews | Scan & correlate data access · **Define the data perimeter** · Regular access reviews (+ **RBAC**) | Data-based access control · Data-aware provisioning · Auto-detect risky access (+ PAM) | Quantify access trends · **Adaptive MFA** · Data-based **Zero Trust** (+ JIT) | Optimize policies with AI · Identity anomaly detection / self-adapting permissions · Align access with business |
| **Monitor & Respond** | Assign IR roles · Manual log reviews · Ad-hoc response plans | Formal IR plan · **SIEM** log centralization · **Tabletop exercises** | Automate detection · Automated triage (**SOAR**) · Real-time containment | Deploy AI/ML tools · Measure incident trends (**MTTD, MTTR = Respond**) · Automate playbooks | Predictive analytics · Continuous data threat modeling · Self-learning playbooks |
| **Destroy** | Inventory destruction practices · Manual deletion guidelines · Assess retention & risk exposure | Define destruction policies · **Manual verification** · Basic DSPM classification | Automate expiration & disposal · DSPM + compliance tracking · **RBAC for deletion authorization** | Track destruction KPIs · DSPM + governance tools · Automate regulatory erasure compliance | AI destruction optimization · Continuous risk monitoring · Fully autonomous lifecycle |

Pola umum: **L1 = inventaris & manual · L2 = policy + owner + tool dasar · L3 = otomasi + integrasi · L4 = metrik + AI · L5 = prediktif/otonom**.

---

## 6. Roadmap (M2 & M8)
| Horizon | Waktu | Fase |
|---|---|---|
| **Near-Term** | 0–6 bln | Phase 1 (0–3): quick wins (DSPM discovery, policy dasar, risk assessment) · Phase 2 (3–6): RBAC, access review, verifikasi manual |
| **Mid-Term** | 6–12 bln | Phase 3: otomasi klasifikasi & retensi, SIEM/analytics, standarisasi |
| **Long-Term** | 12–24 bln | Phase 4 (12–18): AI threat detection, adaptive access, compliance otomatis · Phase 5 (18–24): self-sustaining |

**Aturan Near-Term:** angkat level **current terendah** sampai menyamai yang **tertinggi** (kohesi), minimal L2. Mid-Term → minimal L3. Long-Term → L4–L5.
**Action Planning Table** = Priority Planning Table = AI Security School Action Planning Table: kolom 5 komponen, baris L1–L5.
**3 tools course:** Maturity Model (current & target) · Maturity Actionable Steps (langkah per level per stage) · Action Planning Table (Near/Mid/Long).

---

## 7. Contoh organisasi
| | **MedSecure Health** | **BrightTech Solutions** |
|---|---|---|
| Profil | Healthcare menengah, **USA** | Startup B2B SaaS, **Australia** |
| Regulasi | **HIPAA, HITECH, CCPA** | **Australian Privacy Act, NDB Scheme, GDPR** |
| Risk appetite / budget | Rendah / moderat | Moderat–tinggi / terbatas |
| Tech | Legacy on-prem + AWS & Azure | Full cloud: Google Workspace, AWS, GitHub |
| Current (umumnya) | **L2** | **L1** |
| Target (M8, versi akhir) | **L4 semua komponen** | **L3** D&C/Govern/P&C · **L2** M&R/Destroy |

⚠️ Target BrightTech berubah antar modul (M2: L2 · M3–M5: L3 · M6–M7: L2), dan di contoh L5 kadang dipakai BrightTech. Jangan jadikan pegangan tetap.

---

## 8. Pasangan yang gampang tertukar
| Pasangan | Bedanya |
|---|---|
| **DSPM vs CSPM** | DSPM lihat **isi** data (sensitif apa, siapa akses); CSPM lihat **konfigurasi** wadah |
| **DSPM vs DLP vs DAM vs CASB** | Posture data at rest · blok data keluar · monitor query DB · kontrol pemakaian SaaS |
| **Discovery vs Classification** | Temukan & pahami data (structured + unstructured, termasuk *ghost data*) · kategorikan berdasar sensitivity, business value, regulasi |
| **Over- vs under-classification** | Buang sumber daya · data sensitif terekspos |
| **RBAC vs ABAC** | Berdasar jabatan · berdasar atribut (lokasi, device, label, project) |
| **Encryption / Tokenization / Masking / Anonymization** | Reversible dengan kunci · diganti token non-sensitif · disembunyikan tapi tetap fungsional · PII dibuang permanen |
| **Delete / Overwrite / Degauss / Crypto-erasure** | Masih bisa dipulihkan · legacy · legacy, gagal di SSD · hancurkan kunci (modern, cloud) |
| **MTTR M4 vs M6** | **Remediate** (Govern) vs **Respond** (Monitor & Respond); **MTTD** = Detect |
| **SIEM vs SOAR** | Sentralisasi log & alert (**L2**) · orkestrasi/triage/respons otomatis (**L3**) |
| **Horizon vs Phase** | 3 horizon (0–6/6–12/12–24) vs 5 fase (0–3/3–6/6–12/12–18/18–24) |

---

## 9. Angka & fakta yang dikutip materi
| Fakta | Angka |
|---|---|
| Data global "tahun ini" → proyeksi 2025 | **147 ZB → 181 ZB** |
| Kekurangan profesional cyber | **> 4 juta** |
| IT leader: kurang training data = penyebab utama breach / skills gap naikkan risiko | **58% / 70%** |
| Pro security lebih stres vs 5 th lalu / tim understaffed | **81% / ~60%** |
| Tidak bisa pelihara inventaris data detail | **59%** |
| Tidak bisa identifikasi pelanggaran compliance data | **61%** |
| (Forrester) kesulitan mengaktifkan pemakaian data secara aman | **70%** |
| (IBM 2023) breach karena maturity tidak selaras | **79%** |
| Denda GDPR contoh (data karyawan lewat retensi) | **$500.000** |
| Arsip data keuangan setelah | **7 tahun** |
| Equifax 2017 | **76 hari**, **147 juta** record |
| Marriott 2018 | **500 juta** record, **4 tahun**, denda **$23,8 juta** |
| Colonial Pipeline 2021 | Berawal dari **1 password** |
| MTTR contoh Govern L4 | **20 → 5 hari** |
| Misconfig high-risk dibenahi (Govern L2) | **≤ 24 jam** |
| Akurasi klasifikasi naik → penalti turun | **+20% → −30%** |
| Request akses elevated tak dipakai (P&C L4) | **20%** |
| JIT ke DB produksi | **1 jam** |

---

## 10. Istilah & framework kunci
- **Data attack surface** = jumlah semua titik data sensitif bisa diakses/terekspos. 3 elemen: **overexposed cloud storage, unused accounts with access, misconfigured permissions**.
- **Threat matrix (P&C):** over-permissioned users · misconfigured cloud storage · insider threats.
- **Data monitoring:** at rest (enkripsi, access log) · in motion (API, transmisi) · in use (behavior, insider).
- **IR lifecycle (versi Cyera):** Detection & Identification → Containment & Mitigation → Investigation & Remediation → Post-Incident Learning.
- **Data ownership:** Business Owner (arah policy) · Data Owner (klasifikasi & akses) · IT/Asset Owner (infra).
- **Data zoning:** lokasi boleh vs tidak boleh per level klasifikasi.
- **ROT:** Redundant, Obsolete, Trivial.
- **Stakeholder (M1):** CPO "PII dipakai untuk apa?" · CDO "data saling terkait, insight apa?" · CCO "sudah compliant?" · CISO "seaman apa, siapa akses?" — dihubungkan **metadata**.
- **4 pertanyaan (video M3):** where · what · what classification · who has access.
- **4 pilar governance (video M4):** clearly written policies · consistently followed · clear access rights · defined responsibilities.
- **Deployment DSPM:** Pure Cloud · **Hybrid (portal cloud, scanning on-prem)** · On-Prem (regulasi ketat, sovereignty).

---

## 11. Exam Notes
- Final Exam **82%** (batas 80%). Semua quiz modul 100%, jadi selisih kemungkinan di soal lintas modul / nama level / angka.
- Istilah quiz yang tidak ada di teks: **dry cave** (era awal: secrecy/location/trust), **castle & moat** (keamanan perimeter).
- **Course Certified DSPM Architect (gabungan) punya 2 error konten**, jadi materi ini hanya ada di catatan Bab 2:
  - Module 4: pertanyaan PPT Govern (**peran GRC, training regulasi, executive sponsorship**, review policy) dan governance sebagai penghubung lifecycle.
  - Module 8: **roadmap BrightTech** (Near: D&C/Govern/P&C L1→L2 · Mid: M&R/Destroy L1→L2 · Long: D&C/Govern/P&C → L3).
- _(Tambahkan soal ujian lain di sini bila teringat.)_
