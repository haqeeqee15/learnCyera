# 7. Module 7 — Destroy

> **Bab 2. Certified DSPM Architect (Practitioner Bridge)** · Course e-learning Cyera AI Security School, 2 item (halaman bacaan 39 section + video, quiz)

## Daftar Lesson
| # | Lesson | Tipe | Inti |
|---|---|---|---|
| 1 | [Destroy Content](#lesson-1) | Bacaan 39 section (+ video pengantar) | Kenapa delete ≠ destroy, ROT data, legacy vs AI (cryptographic erasure), proses 5 langkah DSPM, current/target level, actionable steps L1–L5 |
| 2 | [Destroy Quiz](#lesson-2) | Online Quiz | 📝 Passed **100%** |

## Ringkasan Satu Kalimat
> Data yang sudah habis masa pakainya **bukan aset, tapi liabilitas**: destruction yang aman (bukan sekadar delete) memperkecil attack surface, memenuhi kewajiban retensi/penghapusan, dan memotong biaya. Jalurnya: inventaris praktik + panduan manual (L1) → policy + verifikasi manual + klasifikasi DSPM dasar (L2) → workflow otomatis + audit trail + RBAC untuk otorisasi hapus (L3) → KPI + integrasi governance + erasure compliance otomatis (L4) → lifecycle otonom berbasis AI (L5).

---

<a id="lesson-1"></a>

## Lesson 1 — Destroy Content
> **Sumber:** Cyera Certification → Certified DSPM Architect (Practitioner Bridge) → Module 7 → Destroy Content
> **Tipe:** Bacaan 39 section, terkunci berurutan. Section 2 berisi video pengantar (tidak ditranskrip). Gambar di halaman hanya ikon dekoratif.

### Kenapa modul ini penting
- **Reduces data exposure risk**: data lama memperbesar attack surface.
- **Ensures regulatory compliance**: GDPR, CCPA, HIPAA mewajibkan pembuangan data yang tidak diperlukan.
- **Optimizes storage & efficiency**: membuang **ROT data (Redundant, Obsolete, Trivial)**.

**3 area belajar:**
| Area | Isi | Contoh materi |
|---|---|---|
| **Identify** | Risiko retensi berlebih | Rekam keuangan pelanggan yang seharusnya dihapus bertahun-tahun lalu |
| **Secure** | Destruction terkontrol & patuh, tidak bisa dipulihkan | RS menghapus rekam pasien kedaluwarsa via workflow otomatis (HIPAA) |
| **Advance** | Skala dengan otomasi | Multinasional menegakkan **GDPR "Right to Be Forgotten"** dengan policy AI |

### Opening Thought
Suku kuno tidak sekadar meninggalkan permukiman lama: mereka **menghapus jejak** supaya tidak dimanfaatkan rival. Data lama yang bocor **berisiko sama dengan data aktif**. Risiko tidak menghapus: eksposur lebih tinggi, pelanggaran compliance, inefisiensi operasional.

### Apa itu Data Destruction
- **Definisi:** proses menghapus informasi sensitif secara **aman & permanen** sehingga tidak bisa diambil, direkonstruksi, atau disalahgunakan. **Fase terakhir lifecycle**.
- **Delete ≠ destroy:** file terhapus sering bisa dipulihkan dari **backup, media penyimpanan, cache**.
- **Metode aman:** **wiping**, **cryptographic erasure**, **penghancuran fisik media**.

**Why Secure Data Destruction Matters:**
| Risiko jika diabaikan | Manfaat jika benar |
|---|---|
| Dipulihkan aktor jahat (hard drive, backup, cloud misconfig) | Regulatory compliance |
| Denda regulasi (GDPR, CCPA, HIPAA) | Attack surface berkurang |
| Kerusakan reputasi | *Peace of mind* (data tidak muncul lagi) |
- **Increased vulnerability timeline:** data yang ditahan tetap jadi risiko bertahun-tahun (backup tak terenkripsi, sistem lama).
- **Contoh nyata di materi:** lembaga keuangan menonaktifkan database lama **tanpa wipe** sebelum dibuang → pihak ketiga memulihkan data perbankan nasabah → denda, **class-action**, reputasi rusak.

### Legacy vs Next-gen
| Legacy | Masalah |
|---|---|
| **Simple file deletion** | Hanya menandai ruang kosong; bisa dipulihkan dengan **forensic tools** |
| **Basic shredding** dokumen fisik | Bisa tidak hancur sempurna |
| **Degaussing & overwriting** | Efektif untuk media lama, **gagal di SSD modern & cloud** |
Risiko: data mudah dipulihkan, denda (GDPR **right to erasure**, retensi HIPAA), insider risk dari data lama.

| Next-gen (AI-powered DSPM) | Isi |
|---|---|
| **AI-driven classification & lifecycle management** | Deteksi data yang sudah end-of-life & **ROT** |
| **Automated & cryptographic erasure** | Hancurkan kunci enkripsi → data tak terpulihkan; policy ditegakkan real-time |
| **Real-time compliance & audit logging** | Bukti terverifikasi untuk regulator (GDPR, HIPAA, PCI-DSS) |

### DSPM & secure destruction
**DSPM menandai data untuk dihapus:** file **lewat masa retensi**, **ROT data**, data terkait **kewajiban regulasi yang sudah kedaluwarsa**.
**Harus terverifikasi & bisa diaudit:** laporan kesesuaian policy + **audit trail**.

**⭐ The Five-Step DSPM Destruction Process:**
1. **Identify** — temukan data sensitif & tidak diperlukan
2. **Flag** — kategorikan data yang harus dihapus
3. **Verify** — pastikan data memenuhi syarat dihapus menurut policy compliance
4. **Destroy** — hapus permanen / wipe aman
5. **Audit** — simpan log & catatan bahwa pemusnahan dilakukan dengan benar

Contoh: lembaga keuangan menemukan **log transaksi pelanggan** yang seharusnya dihapus per retensi **CCPA** → identify, hapus otomatis, laporan compliance, audit trail untuk regulator.

### People, Process, Technology — Destroy
- **People:** peran jelas, training lifecycle data, kolaborasi security–compliance–IT.
- **Process:** policy ditinjau & ditegakkan rutin; aktivitas destruction diverifikasi & dilacak.
- **Technology:** DSPM otomatis mengidentifikasi data yang harus dihapus; **cryptographic erasure**; **audit log tiap event destruction**.

### Current & target level
- Pertanyaan: *"How well does your organization enforce structured, secure, and compliant data destruction policies?"*
- **MedSecure: current L2 Developing** (policy terdokumentasi, penegakan manual & tidak konsisten, tanpa bukti audit-ready) → **target L4 Managed**.
- **BrightTech: current L1 Initial** (karyawan hapus manual tanpa proses) → **target L2 Developing/Defined** (budget terbatas).
- Contoh perhitungan: Industry **4**, Budget 3, Risk **5** (toleransi rendah untuk menyimpan data tak perlu) → (4+3+5)÷3 = **4.0 → Level 4**.
- Di modul ini tabel scoring akhirnya memakai **nama slide**: L2 **Developing**, L3 **Defined**, L4 **Managed**, L5 **Optimized**, lengkap dengan deskripsi singkat.

### Maturity Destroy — ringkasan per level
| Level | Ciri | **Actionable steps** |
|---|---|---|
| **1 Initial / Ad Hoc** | Manual, tidak konsisten, tanpa dokumentasi & tanpa verifikasi; data masih ada di backup/arsip | **Inventory data destruction practices** · **Establish manual deletion guidelines** · **Assess data retention & risk exposure** |
| **2 Developing / Defined** | Policy terdokumentasi, owner ditunjuk, **verifikasi manual**, log dasar, review policy terjadwal | **Define data destruction policies** · **Implement manual verification of destruction** · **Integrate basic DSPM classification** |
| **3 Defined / Managed** | Workflow otomatis berbasis retensi, log real-time, **hanya personel berwenang yang bisa approve/eksekusi hapus** | **Automate data expiration & disposal workflows** · **Integrate DSPM with compliance tracking** · **Implement role-based access for deletion authorization** (approval multi-langkah) |
| **4 Managed / Quantitatively Managed** | **KPI destruction**, AI menyesuaikan policy, terintegrasi governance tools | **Track destruction metrics & KPIs** · **Integrate DSPM with data governance tools** · **Automate regulatory data erasure compliance** |
| **5 Optimized / Optimizing** | AI self-learning, lifecycle otonom tanpa intervensi manusia | **Deploy AI-driven data destruction optimization** · **Enable continuous data risk monitoring for secure disposal** · **Implement fully autonomous data lifecycle enforcement** |

**KPI destruction (L4):** **Data Deletion Success Rate**, **Time to Securely Dispose**, **Policy Adherence Trends / Compliance Alignment**, **exposure reduction**.

**Contoh per level:**
- L2 (MedSecure): data high-risk perlu **approval sebelum dihapus**, audit log manual, scan DSPM menandai data redundant/usang, kebijakan disesuaikan dengan label klasifikasi.
- L3 (MedSecure): jadwal retensi memicu penghapusan otomatis; **tim security dapat alert sebelum penghapusan** dan bisa override; laporan siap audit seketika.
- L4 (MedSecure): KPI real-time; DSPM terhubung ke platform governance; alert otomatis ke tim compliance saat destruction terjadi.
- L5 (**BrightTech**, bukan MedSecure!): AI mengelola lifecycle penuh tanpa approval workflow manusia.

### Closing Reflection
Suku yang meninggalkan lokasi berburu menghapus jejak kemah; masyarakat dulu membakar dokumen, menghapus tanda di gua, mengubur rahasia. Sekarang: **cryptographic erasure, automated lifecycle enforcement, AI disposal policy**. Modul berikutnya: **Establishing & Prioritizing Action Plans**.

### Catatan Senior Engineer (di luar materi)
1. **Pasangan yang gampang tertukar:**
   - **Delete** (tandai ruang kosong, bisa dipulihkan) vs **wipe/overwrite** (timpa data) vs **cryptographic erasure** (hancurkan kunci; cocok untuk SSD & cloud) vs **degaussing** (medan magnet; hanya media magnetik, **tidak efektif untuk SSD**) vs **physical destruction**.
   - **Archive** ≠ destroy. Arsip tetap data yang harus dilindungi.
   Rujukan industri yang tidak disebut materi: **NIST SP 800-88** (Clear / Purge / Destroy).
2. **Di cloud, cryptographic erasure praktis satu-satunya cara yang realistis**: hapus/rotasi **KMS key** milik dataset itu. Syaratnya data dienkripsi dengan kunci yang terpisah per dataset/tenant sejak awal. Ini keputusan arsitektur, bukan tombol di DSPM.
3. **Retensi di bank berlawanan arah dengan "hapus secepatnya".** Bank wajib menyimpan dokumen tertentu bertahun-tahun (UU Dokumen Perusahaan umumnya **10 tahun**, plus ketentuan APU-PPT dan perpajakan), sementara UU PDP menuntut data pribadi dihapus saat tujuan pemrosesan selesai. Jadi destruction policy harus berbasis **jadwal retensi per jenis data**, dengan **legal hold** sebagai pengecualian (sengketa, investigasi, audit). Auto-delete L5 tanpa cek legal hold = masalah hukum.
4. **Backup itu titik buta klasik.** Data "terhapus" di produksi sering tetap ada di backup, snapshot, replika DR, log, dan data lake. Proses Verify di 5 langkah harus menanyakan "salinan lainnya di mana?". DSPM yang bisa memetakan **data lineage** (Module 3, L3) membantu di sini.
5. **Ironi contoh L5:** BrightTech, startup dengan budget terbatas dan target **L2**, dijadikan contoh L5. Lagi-lagi contoh organisasi berubah demi alur cerita; jangan dijadikan pegangan untuk soal "level berapa organisasi X".

### Cek Pemahaman
1. Sebutkan **5 langkah DSPM destruction process** berurutan.
2. Kenapa degaussing dan overwriting dianggap legacy?
3. Kepanjangan ROT?
4. Actionable step mana di L3 yang memastikan penghapusan hanya bisa dilakukan orang berwenang?

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-2"></a>

## Lesson 2 — Destroy Quiz
> 📝 **Passed 100%** (passing grade 80%)

[⬆ Kembali ke daftar lesson](#daftar-lesson)
