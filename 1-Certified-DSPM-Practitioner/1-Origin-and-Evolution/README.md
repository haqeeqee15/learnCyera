# 1. Module 1 — Origin and Evolution

> **Bab 1. Certified DSPM Practitioner** · Course e-learning Cyera AI Security School, 2 item (halaman bacaan 13 section + quiz)

## Daftar Lesson
| # | Lesson | Tipe | Inti |
|---|---|---|---|
| 1 | [Origin and Evolution Content](#lesson-1) | Bacaan (13 section) | Origin → Purpose → Evolution; Assets-Risks-Controls; Data Risk Profiling; stakeholder data; 2 organisasi studi kasus |
| 2 | [Origin and Evolution Quiz](#lesson-2) | Online Quiz | 📝 Passed **100%** (passing 80%) |

## Ringkasan Satu Kalimat
> Prinsip keamanan gak pernah berubah (lindungi aset bernilai sesuai risikonya). Yang berubah adalah **skala dan lokasi data**, jadi kontrolnya harus otomatis, berbasis risiko, dan diprioritaskan. Di situ posisi DSPM.

---

<a id="lesson-1"></a>

## Lesson 1 — Origin and Evolution Content
> **Sumber:** Cyera Certification → Certified DSPM Practitioner → Module 1 - Origin and Evolution → Origin and Evolution Content
> **Tipe:** Bacaan, 13 section (sumber catatan: teks halaman + diagram)

### Learning Objectives
Modul dibagi tiga area: **Origin, Purpose, Evolution**.
| Area | Isi |
|---|---|
| **Origin** | Asal mula security: segel, kunci, rahasia dagang pertama yang terdokumentasi |
| **Purpose** | Tujuan abadi security: **trust, privacy, competitive advantage** |
| **Evolution** | Dari kontrol manual ke solusi berbasis AI seperti DSPM, lalu implementasi & perencanaan |

### 1. Why Start at the Beginning?
- Ini bukan soal data atau tools, tapi kebutuhan abadi: **melindungi apa yang membuat "suku" kita bertahan**.
- "The Thinking Ape": begitu manusia menciptakan sesuatu yang bernilai (rahasia, peta, rute dagang, perjanjian tertulis), saat itu juga muncul kebutuhan melindunginya.
- Sekarang "ciptaan" kita ada di cloud, shared drive, API, data lake → lingkungan lebih kacau, tujuan tetap sama.
- Slogan: ***"If it's valuable, we should protect it."*** Dari *data caveman* ke *data astronaut*.

### 2. Timeless Principles — Assets, Risks, Controls
| Prinsip | Dulu | Sekarang |
|---|---|---|
| **Assets** (apa yang dilindungi) | Makanan, tempat tinggal, pengetahuan, barang fisik | **Data**: aset paling bernilai, penggerak keputusan, inovasi, AI |
| **Risks** (ancaman ke aset) | Penjarah, bencana alam | Breach, insider threat, pelanggaran compliance, serangan berbasis AI. Risiko harus dipahami **di tiap tahap lifecycle** (disimpan, diakses, dibagikan, dimusnahkan) |
| **Controls** (mitigasi) | Kunci, gerbang, orang kepercayaan | Enkripsi, MFA, data classification, real-time monitoring |

Prinsip inti: **terapkan kontrol yang tepat sesuai risiko asetnya**. Security bukan soal menambah kompleksitas, tapi strategi yang tepat.

### 3. The Essence of Security: Then and Now (evolusi)
| Era | Cara melindungi |
|---|---|
| Suku awal | **Secrecy, location, trust**: hanya tetua yang tahu letak sumber air/lumbung → versi pertama *data classification & access control* |
| Kastel | **Castles & moats**: pertahanan fisik mengelilingi yang paling penting |
| Era jaringan | Firewall, password, enkripsi |
| Era cloud | Data terdistribusi di ratusan SaaS, API, bucket tak terkelola. **Cloud Security** mencoba mengejar, tapi *policy & configuration check saja tidak cukup* |
| **DSPM** | Menemukan yang penting, mengklasifikasi, memprioritaskan & melindungi **berdasarkan risiko** |

### 4. The Scale of the Challenge
![Pertumbuhan data dunia (zettabyte) 2017–2025, sumber Statista](img/01-06_data-growth-zettabytes.jpg)

- Dari kilobyte di kertas → database → **petabyte** tersebar di cloud & on-prem.
- Dulu data mayoritas **terstruktur** (database). Sekarang **unstructured & semi-structured** di banyak repositori (cloud, SaaS).
- Kompleksitasnya: **di mana** data disimpan, **siapa** yang akses, **bagaimana** dipakai/dibagikan, dan bagaimana melindungi yang penting **tanpa mengorbankan agility**.
- Enterprise besar bisa punya ribuan repositori → mencari data sensitif seperti cari jarum di tumpukan jerami.
- **Risk of inaction:** eksposur breach/akses tak sah, denda regulasi, inefisiensi operasional.

### 5. Not All Data is Created Equal
![Timbangan: data bernilai tinggi vs rendah](img/01-07_not-all-data-equal.jpg)

| High-value data | Low-value data |
|---|---|
| **PII** (nama, alamat, nomor identitas) | Email generik |
| **IP** (desain produk, rahasia dagang) | Catatan rapat rutin |
| **Financial records** | |

**Data Risk Profiling — 3 langkah:**
1. **Identify Critical Data**: data apa yang dimiliki & di mana (pakai DSPM untuk klasifikasi & lokasi).
2. **Assess Its Value**: tidak semua data sensitif sama kritisnya; ukur terhadap bisnis, compliance, risk profile.
3. **Apply Appropriate Controls**: high-value → enkripsi, akses terbatas, monitoring berkelanjutan; low-value → proteksi dasar.

Intinya: **kontrol proporsional**, bukan semua kontrol ke semua data.

### 6. From Barrier to Business Enabler
- Mindset bergeser dari *protection* ke ***enablement***. Security = fondasi supaya bisnis bisa tumbuh.
- Tantangannya: menyeimbangkan **risk management** dengan **business agility**.
- *"Secure businesses are more successful businesses."* Contoh: perusahaan yang yakin IP-nya aman bisa masuk pasar baru & bermitra tanpa takut bocor.

### 7. Governance for Survival
- Sebelum ada policy, label data, dan audit → ada **tetua desa** yang memutuskan bersama: bagaimana informasi dibagikan, siapa akses sumber daya apa, apa sanksinya kalau aturan dilanggar.
- Sekarang sama: **governance yang selaras dengan business outcome** memberi struktur, menyatukan orang pada aturan & tanggung jawab, dan memastikan keputusan diambil **dengan konteks, bukan kekacauan**.

### 8. I.T. Takes A Village — stakeholder data
![Diagram stakeholder: CPO, CDO, CCO, CISO dihubungkan metadata](img/01-10_it-takes-a-village.jpg)

| Sisi | Stakeholder | Domain | Pertanyaan utamanya |
|---|---|---|---|
| Kiri | **Chief Privacy Officer (CPO)** | Privacy | *How is PII data being used?* |
| Kiri | **Chief Data Officer / IT Infrastructure (CDO)** | Data Strategy | *How does this data relate to each other? What insights can I gain?* |
| Kanan | **Chief Compliance Officer (CCO)** | Governance | *Are we compliant with policies & regulations?* |
| Kanan | **CISO** | Security | *How secure is our data? Who has access?* |

- Pusat kiri: **Data** → *What data exists?* · Pusat kanan: **Identities** → *What identities exist?*
- **Metadata** = jembatan antar stakeholder. Tool data security berbasis AI jadi *hub* yang membentuk ***natural coalition of allies***, bukan silo. Tiap stakeholder ikut memperkaya metadata.

### 9. Caveman Chaos to Structured Strategy (apa yang akan dikuasai)
1. Melihat data sebagai **makhluk hidup** yang punya **lifecycle**; tiap tahap beda risiko & kebutuhan proteksinya.
2. Memberi struktur lewat **Cyera DSPM Maturity Model**: posisi sekarang & cara tumbuh secara *cohesive, not chaotic*.
3. Bertindak lewat **DSPM Priority Planning Table**: Near-Term actions, Mid-Term goals, Long-Term strategic success, **di seluruh lifecycle**.

### 10. Dua organisasi fiktif (dipakai sepanjang course)
| Aspek | **MedSecure Health** | **BrightTech Solutions** |
|---|---|---|
| Profil | Provider kesehatan menengah, **USA** | Startup B2B SaaS yang tumbuh cepat, **Australia** |
| Compliance | **HIPAA** (+ HITECH), **CCPA** | **Australian Privacy Act**, **Notifiable Data Breaches (NDB) Scheme**, **GDPR** (pelanggan Eropa) |
| Risk appetite | **Rendah** (tidak boleh breach: denda, gugatan, reputasi) | Lebih tinggi; fokus **kecepatan & inovasi** |
| Budget | **Moderat**, ada dana perbaikan security | **Terbatas**; prioritas scaling produk & akuisisi pelanggan |
| People | Tim IT & security mapan, keahlian DSPM terbatas, training tidak konsisten | Tim IT kecil multifungsi, tanpa keahlian DSPM khusus |
| Process | Policy semi-terdokumentasi, diterapkan tidak konsisten; discovery & klasifikasi **hanya saat audit** (reaktif) | Governance **informal/tidak ada**; security reaktif |
| Technology | Campuran **legacy on-prem + AWS & Azure**; ada tools tapi tanpa integrasi/otomasi DSPM | **Full cloud**: Google Workspace, AWS, GitHub; kontrol bawaan platform saja |

### Catatan Senior Engineer (di luar materi)
1. **CSPM vs DSPM: ini pasangan yang paling sering tertukar.** CSPM melihat *konfigurasi* wadahnya ("bucket ini public?"). DSPM melihat *isinya* ("bucket ini berisi 2 juta NIK + nomor rekening?"). Kalimat "policy & configuration check saja tidak cukup" di slide itu sindiran ke CSPM. Prioritas sebenarnya muncul dari gabungan keduanya: public **dan** berisi data sensitif = kebakaran.
2. **"Low-value data" itu asumsi berbahaya.** Catatan rapat dan email generik di lapangan sering berisi password, screenshot data nasabah, atau export Excel. Klasifikasi harus berdasarkan **isi**, bukan jenis wadah. Ada juga *aggregation risk*: banyak data "biasa" yang digabung bisa jadi sensitif.
3. **Klaim "real time" perlu dicek.** Kebanyakan DSPM bekerja lewat scan berkala dan *sampling* isi data, bukan inspeksi tiap transaksi. Saat evaluasi vendor, tanya interval scan, cara sampling, dan apakah datanya keluar dari environment lo (isu **data residency**, penting buat bank).
4. **Padanan Indonesia.** PII di slide (nama, alamat, SSN) = NIK, CIF, nomor rekening, data kartu di konteks bank. UU PDP memasukkan data keuangan pribadi ke **data pribadi yang bersifat spesifik**, jadi masuk kolom "high-value". Bank lo profilnya mirip **MedSecure**: sangat teregulasi, risk appetite rendah, hybrid legacy + cloud.
5. **Slide stakeholder = slide jualan.** "AI-powered tool sebagai hub" itu posisi produk Cyera. Konsep yang tetap berguna: DSPM bukan cuma mainan CISO; output-nya dipakai DPO/privacy, compliance, dan data owner. Di SOC, temuan DSPM tanpa *owner* data yang jelas cuma jadi tiket yang gak pernah ditutup.
6. **Inkonsistensi materi:** Intro menyebut *DSPM Action Planning Table*, modul ini *DSPM Priority Planning Table*: itu barang yang sama. MedSecure disebut wajib HIPAA & **HITECH**, tapi di Key Details yang muncul HIPAA & **CCPA**. Hafalkan ketiganya untuk MedSecure.

### Cek Pemahaman
1. Sebutkan 3 langkah **Data Risk Profiling** secara berurutan.
2. Di diagram stakeholder, siapa yang bertanya *"Who has access?"* dan siapa yang bertanya *"How is PII data being used?"*
3. Kenapa DSPM disebut melampaui Cloud Security (CSPM)? Jelaskan pakai contoh bucket S3.
4. Satu organisasi punya governance informal, full cloud, dan wajib GDPR. MedSecure atau BrightTech?

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-2"></a>

## Lesson 2 — Origin and Evolution Quiz
> 📝 **Passed 100%** (passing grade 80%) · 2026-12-09

### Exam Notes (istilah di quiz yang tidak ada di teks materi)
| Istilah | Makna | Era / padanan |
|---|---|---|
| **Dry cave** | Menyimpan barang berharga (makanan, alat) di tempat tersembunyi & terlindung dari alam; hanya orang tertentu yang tahu | Era awal: *secrecy, location, trust* → cikal bakal klasifikasi & access control |
| **Castle & moat** | Tembok + parit mengelilingi aset; masuk hanya lewat jembatan yang dijaga | Keamanan perimeter (firewall, VPN); lemah karena data sudah di luar "kastil" |

[⬆ Kembali ke daftar lesson](#daftar-lesson)
