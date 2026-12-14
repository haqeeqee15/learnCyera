# 5. Module 5 — Protect and Control

> **Bab 2. Certified DSPM Architect (Practitioner Bridge)** · Course e-learning Cyera AI Security School, 2 item (halaman bacaan 42 section + video, quiz)

## Daftar Lesson
| # | Lesson | Tipe | Inti |
|---|---|---|---|
| 1 | [Protect and Control Content](#lesson-1) | Bacaan 42 section (+ video pengantar) | Data protection vs data control, legacy vs AI (Zero Trust, JIT, contextual DLP), PPT, current/target level, actionable steps L1–L5 |
| 2 | [Protect and Control Quiz](#lesson-2) | Online Quiz | 📝 Passed **100%** |

## Ringkasan Satu Kalimat
> Setelah tahu data apa (Discover) dan aturannya (Govern), **Protect** membuat data tak terbaca/tak berguna bagi yang tak berhak (enkripsi, tokenisasi, masking), dan **Control** memastikan **orang yang tepat, data yang tepat, waktu yang tepat**: dari review akses manual (L1) → RBAC (L2) → akses berbasis data & otomatis (L3) → Zero Trust + adaptive MFA (L4) → kebijakan akses yang dioptimasi AI (L5).

---

<a id="lesson-1"></a>

## Lesson 1 — Protect and Control Content
> **Sumber:** Cyera Certification → Certified DSPM Architect (Practitioner Bridge) → Module 5 → Protect and Control Content
> **Tipe:** Bacaan 42 section, terkunci berurutan. Section 2 berisi video pengantar (tidak ditranskrip; catatan dari teks halaman + slide).

### Kenapa modul ini penting
- **Access controls** mencegah eksposur ke pihak tak berwenang.
- **Zero-trust** = validasi terus-menerus terhadap user & sistem yang berinteraksi dengan data.
- Mengurangi **insider & third-party risk** (akun terkompromi, privilege berlebih).

**3 area belajar:** **Protect** (enkripsi, tokenisasi, ancaman umum) · **Control** (evolusi model akses dari RBAC ke kebijakan adaptif berbasis AI) · **Advance** (menyelaraskan dengan maturity model).

### Opening Thought
Suku tidak membiarkan sembarang orang masuk ke lingkaran dalam. Prinsip akses modern dijelaskan dengan gua:
| Prinsip | Analogi gua |
|---|---|
| **Least privilege** | Hanya boleh masuk ke bagian gua yang saya izinkan |
| **MFA** | Beberapa bentuk cek identitas sebelum masuk gua |
| **Continuous monitoring** | Mengawasi perilaku tak sah (api & penjaga di luar gua = lapisan pertahanan) |

*Security bukan cuma menjauhkan orang, tapi memastikan **the right people have access to the right data at the right time**.*

### Data Protection
**Tujuan:** menjaga **CIA** (Confidentiality = hanya yang berwenang; Integrity = cegah perubahan tak sah; Availability = tersedia saat dibutuhkan) · cegah akses/eksposur/tampering · patuh GDPR, HIPAA, PCI DSS.

| Fokus | Isi | Contoh materi |
|---|---|---|
| **Encryption & Tokenization** | Enkripsi data **at rest, in transit, in use**; tokenisasi mengganti data sensitif dengan padanan non-sensitif | RS mengenkripsi rekam pasien sebelum disimpan di cloud |
| **Data Masking & Anonymization** | Masking menyembunyikan data asli tapi tetap fungsional (analitik/dev); anonimisasi menghapus PII | Lembaga keuangan menganonimkan data nasabah untuk model AI fraud detection |
| **Access Controls & RBAC** | Akses sesuai jabatan; least privilege | Data gaji hanya untuk HR & finance |
| **Real-time Threat Monitoring & AI** | Deteksi pola akses tak wajar, respons otomatis | DSPM menandai karyawan mengunduh data sensitif besar di luar jam kerja |

**Legacy protection:** enkripsi manual, access review berkala; **firewall & VPN** menjaga perimeter tapi **tidak mencegah insider threat, kebocoran dari SaaS, atau misconfig**.
**Modern protection (AI):** continuous encryption & policy enforcement, automated classification & monitoring, AI-driven threat detection (behavioral analytics).

### Data Control
**Tujuan:** akses dibatasi ke yang berwenang · akses berdasar **konteks** (jabatan, kebutuhan, kondisi real-time) · deteksi ancaman proaktif & respons otomatis.

| Fokus | Isi |
|---|---|
| **Access Control Policies** | **RBAC** dan **ABAC** (attribute-based); finance hanya data finance, HR hanya data karyawan |
| **MFA** | Password saja tidak cukup; biometrik/OTP |
| **Behavioral analytics & AI monitoring** | Unduhan besar di luar jam kerja → alert atau cabut akses otomatis |

**Threat matrix — 3 kegagalan data control:** **Over-permissioned users** · **Misconfigured cloud storage** · **Insider threats**.

| Legacy data control | Kelemahan | Contoh |
|---|---|---|
| **Static RBAC** | Tidak adaptif; pindah jabatan tapi akses lama tetap | Karyawan pindah dari Finance ke Marketing masih bisa buka laporan keuangan |
| **Manual access reviews** | Berkala, berbasis checklist, rawan lupa | Akses vendor tidak dicabut setelah proyek selesai |
| **Over-permissioned users & poor visibility** | Privilege menumpuk (*privilege creep*) | Ex-developer masih full access ke DB produksi |

| Modern data control (AI) | Isi | Contoh |
|---|---|---|
| **AI-driven DLP & Zero Trust access** | Tidak ada yang dipercaya otomatis; akses diverifikasi terus berdasar perilaku, device, risiko | Akses dari lokasi/device asing → blokir atau minta autentikasi tambahan |
| **Just-in-Time (JIT) access** | Akses **sementara & berbatas waktu**, bukan permanen | Kontraktor dapat akses DB sementara, otomatis dicabut saat proyek selesai |
| **Zero Trust contextual DLP** | Menilai **isi data, niat user, pola historis**, bukan hanya keyword → false positive lebih sedikit | Email daftar pelanggan ke eksternal → AI menilai wajar/tidak → block, allow, atau flag |

### People, Process, Technology — Protect & Control
- **People:** karyawan paham tanggung jawab? tim security paham least privilege & zero trust? ada personel khusus access control?
- **Process:** prosedur access control, **privileged access management**, kepatuhan policy terdokumentasi? seberapa sering review akses? ada **incident response plan** untuk upaya akses tak sah?
- **Technology:** RBAC/MFA/Zero Trust konsisten di semua lingkungan? enkripsi/masking/tokenisasi terintegrasi? pakai AI untuk mendeteksi insider threat?

### Current & target level
- Pertanyaan: *"On a scale of 1–5, how well does your organization manage access control, enforce least privilege and protect sensitive data from unauthorized access?"*
- **MedSecure: current L2** (kontrol dasar, **MFA sebagian**, enkripsi hanya di storage, tanpa masking) → **target L4**.
- **BrightTech: current L1** (tanpa framework, akses berlebih, hanya fitur cloud dasar, tanpa monitoring) → **target L3** (Defined).
- Contoh perhitungan di modul ini **berbeda**: Industry **4**, Budget 3, Risk 5 → (4+3+5)÷3 = **4.0 → Level 4**.

### Maturity Protect & Control — ringkasan per level
![Maturity model Protect & Control](img/05-19_maturity-model-protect-control.jpg)

| Level | Ciri | **Actionable steps** |
|---|---|---|
| **1 Initial** | Kontrol minim & tidak konsisten, **privileged access tidak dikelola**, privilege creep, tanpa IAM | **Implement basic access controls** (login, tutup folder publik, MFA bila bisa) · **Identify over-permissive access** (file publik, shared drive terbuka, data ke pihak ketiga tanpa kontrol) · **Conduct manual access reviews** (fokus **crown jewel**; cabut akses kontraktor/ex-karyawan) |
| **2 Developing** | **RBAC** diterapkan, review akses terjadwal, IAM mulai ada, provisioning dasar | **Automatically scan & correlate data access** (siapa akses data terklasifikasi apa) · **Define the data perimeter** (*data is the new perimeter*; zona Public/Restricted/Confidential) · **Conduct regular access reviews** (berbasis risiko, terjadwal) |
| **3 Defined** | Proses standar, **provisioning/de-provisioning otomatis**, **PAM**, kebijakan context-aware | **Implement data-based access control** (role + atribut terikat ke datanya) · **Enable data-aware access provisioning** · **Automatically detect risky access** |
| **4 Managed** | Metrik akses, **behavior analytics**, **Zero Trust**, **adaptive MFA**, **JIT** | **Quantify access trends** (frekuensi privilege escalation, jumlah anomali, volume request) · **Leverage adaptive MFA** (step-up berdasar risiko) · **Apply data-based Zero Trust principles** (keputusan di **data layer**) |
| **5 Optimized** | AI menyesuaikan akses otomatis, keamanan "frictionless" | **Optimize access policies with AI** · **Identity anomaly detection** (di teks) / **Enable self-adapting permissions** (di slide & contoh) · **Align access with business objectives** (slide: *Conduct access trend simulations*) |

**Contoh angka & kasus:**
- L2: analis keuangan otomatis dapat **read-only** laporan; review **kuartalan** menemukan ex-kontraktor IT masih admin.
- L3: user finance hanya dapat data bertag "Finance – Internal Use"; onboarding HR otomatis menolak akses rekam medis kecuali tim benefits; login dari negara baru → verifikasi tambahan.
- L4: **20%** request akses elevated ternyata tidak dipakai; akun privileged login dari IP asing → MFA tambahan/blokir; developer dapat **JIT 1 jam** ke DB produksi lalu otomatis dicabut; AI menolak akses data Confidential tanpa **project tag**.
- L5: AI menurunkan privilege user yang lama tidak menyentuh data sensitif; kredensial eksekutif diblokir saat akses jam **3 pagi** dari device asing; akses finance diselaraskan dengan jadwal audit.

### Closing Reflection
Manusia gua hanya membiarkan anggota tepercaya masuk gua; sekarang lewat zero trust, least privilege, verifikasi identitas, kontrol berlapis. Modul berikutnya: **Monitor & Respond**.

### Catatan Senior Engineer (di luar materi)
1. **Pasangan yang sering tertukar:** **RBAC** (berdasar jabatan) vs **ABAC** (berdasar atribut: lokasi, device, label data, project) · **encryption** (bisa dikembalikan dengan kunci) vs **tokenization** (diganti token, mapping disimpan di vault) vs **masking** (disembunyikan sebagian, mis. `**** 1234`) vs **anonymization** (identitas dibuang permanen). Di soal, cari kata kunci "reversible/kunci" (enkripsi), "non-sensitive equivalent" (tokenisasi), "functional for dev/analytics" (masking), "removes PII" (anonimisasi).
2. **Urutan maturity akses yang konsisten:** L2 = **RBAC**, L3 = **otomasi provisioning + PAM + context-aware**, L4 = **Zero Trust + adaptive MFA + behavior analytics + JIT**, L5 = **AI self-adapting**. Walau JIT disebut di bagian "modern methods", contoh eksekusinya ada di L4.
3. **Klaim "DSPM memblok / mencabut akses" itu overclaim lagi.** Yang menegakkan akses biasanya **IAM/IGA, PAM, DLP, CASB**; DSPM memberi konteks "data ini sensitif dan siapa yang bisa akses". Di arsitektur bank, DSPM paling berguna untuk **memprioritaskan access review** (mulai dari yang punya akses ke data Restricted).
4. **Konteks bank Indonesia:** review akses berkala, pemisahan tugas (SoD), dan PAM untuk akun privileged sudah jadi tuntutan regulator/auditor TI. Kontrol L2–L3 di materi ini kira-kira "baseline audit"; L4 (Zero Trust, adaptive MFA, JIT) baru pembeda.
5. **Use case SOC yang langsung bisa ditulis dari modul ini:** akses data Restricted di luar jam kerja; lonjakan volume unduhan per user; akun privileged login dari IP/negara baru; akun kontraktor/ex-karyawan masih aktif; privilege escalation tanpa tiket JIT. Semuanya butuh **feed IAM + label data** masuk ke SIEM.

### Cek Pemahaman
1. Beda **tokenization** dan **masking**?
2. Di level berapa **RBAC** diperkenalkan, dan di level berapa **adaptive MFA + Zero Trust** jadi actionable step?
3. Apa maksud *"data is the new perimeter"* dan di actionable step mana muncul?
4. Sebutkan 3 kegagalan data control di threat matrix.

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-2"></a>

## Lesson 2 — Protect and Control Quiz
> 📝 **Passed 100%** (passing grade 80%)

[⬆ Kembali ke daftar lesson](#daftar-lesson)
