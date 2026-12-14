# 8. Module 8 — Establishing and Prioritizing Action Plans

> **Bab 2. Certified DSPM Architect (Practitioner Bridge)** · Course e-learning Cyera AI Security School, 2 item (halaman bacaan 22 section, quiz)

## Daftar Lesson
| # | Lesson | Tipe | Inti |
|---|---|---|---|
| 1 | [Establishing & Prioritizing Action Plans Content](#lesson-1) | Bacaan 22 section | Prioritas & kohesi, current/target per komponen, Action Planning Table, aturan Near/Mid/Long-term, roadmap 5 fase, contoh MedSecure & BrightTech |
| 2 | [Establishing and Prioritizing Action Plans Quiz](#lesson-2) | Online Quiz | 📝 Passed **100%** |

## Ringkasan Satu Kalimat
> Jangan majukan satu komponen jauh di depan yang lain: petakan **current & target level per komponen** di **Action Planning Table**, angkat dulu komponen yang **paling tertinggal** (Near-Term 0–6 bln), lalu otomasi & standarisasi (Mid-Term 6–12 bln), baru AI & optimasi (Long-Term 12–24 bln), dengan **Discover & Classify** sebagai prioritas karena semua komponen lain bergantung padanya.

---

<a id="lesson-1"></a>

## Lesson 1 — Establishing & Prioritizing Action Plans Content
> **Sumber:** Cyera Certification → Certified DSPM Architect (Practitioner Bridge) → Module 8 → Establishing & Prioritizing Action Plans Content
> **Tipe:** Bacaan 22 section, terkunci berurutan (sumber catatan: teks halaman + slide)

### Kenapa modul ini penting
- Investasi security harus **selaras dengan prioritas bisnis**.
- **Maturity balance is key**: tidak semua area harus Level 5.
- Menutup gap secara strategis tanpa kompleksitas/biaya berlebih.

**3 area belajar:**
| Area | Isi | Contoh materi |
|---|---|---|
| **Assess** | Nilai maturity & gap | Kebijakan akses tidak konsisten antar cloud |
| **Plan** | Roadmap bertahap | Lembaga keuangan mendahulukan **risk-based access control otomatis** sebelum AI monitoring |
| **Execute** | Implementasi & pantau | Enterprise global menghapus model legacy demi mitigasi risiko prediktif |

### Prioritas & kohesi
- **Contoh fragmentasi:** investasi AI monitoring tapi access review masih manual → data kritis tetap terekspos.
- **Statistik:** IBM **2023 Cost of a Data Breach Report** → **79%** organisasi yang dibobol punya gap karena **peningkatan maturity yang tidak lengkap/tidak selaras** (investasi canggih, kontrol dasar diabaikan).

**4 alasan prioritas & kohesi penting:**
| Alasan | Contoh di materi |
|---|---|
| **Mencegah gap kritis** | AI incident response tanpa klasifikasi data → alert atas data yang tidak dikenal/salah kategori |
| **Investasi memberi pengurangan risiko maksimal** | Beli threat detection tapi akun over-permissioned dibiarkan |
| **Menyelaraskan compliance & operasional** | Enkripsi ada, tapi policy retensi tidak ada → tetap melanggar GDPR/HIPAA |
| **Roadmap logis & skalabel** | Discover & Classify di **L1** sementara Monitor & Respond di **L4** → tim tidak punya visibilitas untuk deteksi & containment |

### Proses perencanaan
1. Ingat **5 komponen**: Discover & Classify · Govern · Protect & Control · Monitor & Respond · Destroy.
2. **Set current level per komponen** (pertanyaan panduan, bandingkan dengan ciri level, pertimbangkan People-Process-Technology).
3. **Hitung target level per komponen** (Industry & Region, Budget, Risk Appetite). Contoh: Discover & Classify → target **4**; Destroy (prioritas budget lebih rendah, tetap butuh compliance) → target **3**.
4. Isi **DSPM Action Planning Table** (disebut juga *AI Security School Action Planning Table* / *DSPM Priority Planning Table*): **kolom = 5 komponen**, **baris = Level 1–5**.

### ⭐ 4 langkah mengisi tabel
| Langkah | Aturan |
|---|---|
| **Step 1: Map your levels** | Tandai sel **Current** dan **Target** untuk tiap komponen |
| **Step 2: Near-Term goals** | **Angkat level Current terendah sampai menyamai level Current tertinggi** sebelum maju lebih jauh; fokus fondasi, minimal **Level 2** |
| **Step 3: Mid-Term goals** | Dari Level 2 ke minimal **Level 3**: enforcement otomatis, workflow terstruktur, prioritas berbasis risiko |
| **Step 4: Long-Term goals** | Menuju **Level 4 & 5**: otomasi prediktif, AI compliance, enforcement penuh; butuh **12–24 bulan** (integrasi teknologi, regulasi, **executive buy-in**) |

Sumber isi tiap sel = **actionable steps** dari modul 3–7 (*guides, not mandates*; *technology-forward, not technology-only*; ambil yang cocok).

### Horizon waktu & contoh langkah
| Horizon | Durasi | Contoh dari materi |
|---|---|---|
| **Near-Term** | **0–6 bulan** | Discover & Classify: deploy DSPM untuk menemukan data sensitif; Monitor & Respond: deploy **SIEM** |
| **Mid-Term** | **6–12 bulan** | Govern: standarisasi enforcement & otomasi compliance tracking; Protect & Control: **Just-in-Time access** |
| **Long-Term** | **12–24 bulan** | Monitor & Respond: IR otonom; Destroy: lifecycle enforcement berbasis AI |

### ⭐ Strategic Roadmap — 5 fase
| Fase | Horizon | Waktu | Fokus |
|---|---|---|---|
| **Phase 1** | Near | **0–3 bln** | *Foundational / quick wins*: deploy DSPM untuk visibilitas & klasifikasi, policy governance dasar, risk assessment |
| **Phase 2** | Near | **3–6 bln** | *Structure, define policies & manual verification*: **RBAC** + access review berkala, verifikasi manual klasifikasi & destruction, selaraskan policy dengan regulasi |
| **Phase 3** | Mid | **6–12 bln** | *Automation & standardization*: otomasi klasifikasi & retensi, **SIEM & security analytics**, standarisasi policy lintas departemen |
| **Phase 4** | Long | **12–18 bln** | *Full AI-driven automation*: AI threat detection, **adaptive access control**, validasi compliance otomatis |
| **Phase 5** | Long | **18–24 bln** | *Continuous optimization*: self-sustaining, AI-driven, business-aligned |

*Security is a continuous journey, not a destination.*

### Contoh 1 — MedSecure Health (Healthcare, USA, HIPAA + CCPA)
![Action plan MedSecure](img/08-19_action-plan-medsecure.jpg)

- **Current: Level 2 di semua 5 komponen** · **Target: Level 4 di semua komponen**.
| Horizon | Rencana (versi teks) |
|---|---|
| **Near (0–6 bln)** | **Discover & Classify, Govern, Protect & Control**: L2 → L3 |
| **Mid (6–12 bln)** | **Monitor & Respond, Destroy**: L2 → L3; **Discover & Classify**: L3 → **L4** (terus diprioritaskan: *you can't protect what you can't see*) |
| **Long (12–24 bln)** | Govern, Protect & Control, Monitor & Respond, Destroy → **L4** |

### Contoh 2 — BrightTech Solutions (Startup tech, Australia, Australian Privacy Act)
- **Current: Level 1 di semua komponen**.
- **Target:** **Level 3** untuk Discover & Classify, Govern, Protect & Control; **Level 2** untuk Monitor & Respond dan Destroy.
| Horizon | Rencana |
|---|---|
| **Near (0–6 bln)** | Discover & Classify, Govern, Protect & Control: L1 → L2 (*temukan dulu datanya sebelum menerapkan policy & kontrol*) |
| **Mid (6–12 bln)** | Monitor & Respond, Destroy: L1 → L2 |
| **Long (12–24 bln)** | Discover & Classify, Govern, Protect & Control: L2 → **L3** |

### Penutup course
Perjalanan dari **Caveman** (reaktif, kacau, tak terstruktur) ke **Spaceman** (proses terstruktur, otomasi, AI). Langkah berikutnya: **Certified DSPM Architect Exam**.

### Catatan Senior Engineer (di luar materi)
1. **Tiga horizon vs lima fase:** jangan tertukar. Horizon: **Near 0–6, Mid 6–12, Long 12–24 bulan**. Fase: **1 = 0–3, 2 = 3–6, 3 = 6–12, 4 = 12–18, 5 = 18–24**. Fase 1–2 = Near, Fase 3 = Mid, Fase 4–5 = Long.
2. **Aturan inti yang paling mungkin diuji:** Near-Term = **angkat komponen paling rendah dulu** supaya seimbang (*cohesion*), dan **Discover & Classify duluan** karena jadi fondasi semua komponen lain.
3. **Slide vs teks MedSecure tidak cocok.** Di slide tabel, kelima komponen sama-sama punya "Near-Term Goals" di Level 3 dan "Mid-Term Goals Target" di Level 4, sedangkan teks bilang hanya 3 komponen di Near-Term dan Monitor & Respond/Destroy baru di Mid-Term. Untuk soal, ikuti **versi teks** (lebih rinci & konsisten dengan narasinya).
4. **Nama tabel tiga versi:** *DSPM Action Planning Table* = *DSPM Priority Planning Table* = *AI Security School Action Planning Table*. Barang yang sama.
5. **Kalau dipakai di bank lo:** roadmap ini cocok jadi kerangka proposal ke manajemen. Fase 1–2 (DSPM discovery + klasifikasi + RBAC/access review) sekaligus menutup temuan audit yang paling umum. Taruh integrasi DSPM → SIEM (konteks data di alert) di Fase 3, karena butuh klasifikasi yang sudah dipercaya. Tanpa executive buy-in (disebut materi untuk Long-Term), Fase 4–5 biasanya mandek di anggaran.

### Cek Pemahaman
1. Apa aturan utama Near-Term goals?
2. Sebutkan rentang waktu Phase 1 sampai Phase 5.
3. Kenapa Discover & Classify terus diprioritaskan di rencana MedSecure?
4. Target level BrightTech untuk Monitor & Respond dan Destroy berapa?

[⬆ Kembali ke daftar lesson](#daftar-lesson)

---

<a id="lesson-2"></a>

## Lesson 2 — Establishing and Prioritizing Action Plans Quiz
> 📝 **Passed 100%** (passing grade 80%)

[⬆ Kembali ke daftar lesson](#daftar-lesson)
