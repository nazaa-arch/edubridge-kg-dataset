# EduBridge-KG Dataset

Dataset mandiri hasil *scraping*, *cleaning*, normalisasi taksonomi skill, dan *archiving* untuk proyek UAS **Graf Sains Data** (S1 Sains Data, FMIPA UNESA, Gasal 2026/2027).
Menghubungkan **kurikulum S1 Sains Data di 12 kampus Indonesia** dengan **lowongan kerja Data/AI Indonesia** lewat taksonomi **115 skill**, dan disajikan sebagai graf pengetahuan heterogen (PyTorch Geometric `HeteroData`).

- Kode, notebook, dan model: <https://github.com/nazaa-arch/uas-gsd-edubridge-kg> (repo ini dipasang di sana sebagai submodule `data/`)
- Pengambilan data: 1 Desember 2026. Dataset adalah *snapshot* satu waktu.
- **Kontributor data mentah:** Sandi Ardi Prayitno (CSV kurikulum 6 kampus dan berkas lowongan gabungan awal) dan Muhammad Naza Firmansyah (scraping lowongan lanjutan, 6 kampus tambahan, silabus/RPS, pembersihan, kamus skill, graf). Rinciannya ada di bagian **Atribusi kontributor**.

## Isi

```
raw/
  sandi/        # mentah APA ADANYA dari Sandi (tidak diubah): kurikulum_*.csv 6 kampus + lowongan_data_ai_indonesia_gabungan.csv
  naza/         # mentah milik Naza: jobs/ (Indeed, JobStreet), kurikulum/ (silabus, RPS, API, halaman 6 kampus tambahan) + CATATAN_SUMBER.md
  final/        # lapisan mentah GABUNGAN yang dibaca pipeline (dibuat scripts/consolidate_raw.py) + MANIFEST.csv (asal tiap berkas)
processed/      # 7 CSV bersih + berkas audit
graph/          # hetero_graph.pt + graph_stats.json
```

Pipeline hanya membaca `raw/final/`; `raw/sandi/` dan `raw/naza/` tidak pernah diubah. `raw/final/MANIFEST.csv` mencatat untuk tiap berkas siapa kontributornya, dari mana asalnya, dan apakah dipakai. PDF dan halaman web mentah (±54 MB) tidak ada di GitHub; lihat bagian **Berkas besar**.

### Tujuh tabel bersih (`processed/`)

| Berkas | Baris | Kolom utama |
|---|---|---|
| `nodes_university.csv` | 12 | `univ_id`, `univ_name`, `prodi_name`, `curriculum_year`, `univ_short` |
| `nodes_course.csv` | 533 | `course_id`, `univ_id`, `course_code`, `course_name`, `name_en`, `semester`, `sks`, `category`, `description_text`, `description_source`, `data_contributor` |
| `nodes_job.csv` | 294 | `job_id`, `job_title`, `role_cluster`, `company`, `location`, `seniority_level`, `source_portal`, `scraped_date`, `seniority_source`, `job_url`, `data_contributor`, `description_text` |
| `nodes_skill.csv` | 115 | `skill_id`, `skill_name`, `skill_category`, `skill_kind` |
| `edges_course_skill.csv` | 674 | `course_id`, `skill_id`, `relation_type` (`teaches_skill`), `confidence_weight`, `match_source` |
| `edges_job_skill.csv` | 3.101 | `job_id`, `skill_id`, `relation_type` (`requires_skill`), `is_mandatory`, `mention_count` |
| `edges_course_prereq.csv` | 36 | `source_course_id`, `target_course_id`, `relation_type` (`prerequisite_of`) |

Berkas audit: `courses_excluded.csv` (MK yang dibuang beserta alasan), `jobs_rejected.csv` (lowongan yang ditolak beserta alasan), `skill_audit_demand.csv`.
Relasi `memiliki_mk` diturunkan dari `univ_id` di `nodes_course.csv`; `co_occurs_with` dihitung dari `edges_job_skill.csv` dengan PMI (PMI > 0, ≥ 5 lowongan) saat graf dibangun.

### Graf (`graph/hetero_graph.pt`)

PyG `HeteroData`: 12 Program_Studi (fitur = embedding ID yang dilatih), 533 Mata_Kuliah (388-d), 294 Job_Role (394-d), 115 Skill (390-d); 9 tipe relasi (5 relasi + 4 `rev_*`).
Teks di-embed dengan `paraphrase-multilingual-MiniLM-L12-v2`. Dibuat dengan PyG 2.8.1 / torch 2.14. Statistik validasi ada di `graph_stats.json`.

## Atribusi kontributor

Kolom `data_contributor` pada `nodes_course.csv` dan `nodes_job.csv` menandai asal tiap baris: `sandi`, `naza`, atau `sandi+naza` (ditemukan di keduanya).

**Sandi Ardi Prayitno** (akuisisi data): CSV kurikulum UNESA, ITS, UNAIR, IPB, UPN Jatim, dan ITERA, serta berkas lowongan gabungan awal (398 baris; Indeed, LinkedIn, Glassdoor).
**Muhammad Naza Firmansyah** (data tambahan dan wrangling): scraping lowongan lanjutan (1.472 baris mentah dari Indeed dan JobStreet), 6 kampus tambahan (UNS, UT, UIN Salatiga, Brawijaya, Telkom Surabaya, Telkom Bandung), silabus ITS, RPS UPN Jatim, API ITERA, deskripsi UNS; pembersihan, kamus 115 skill, ekstraksi, dan graf.

| Data final | Jumlah | `sandi` | `sandi+naza` | `naza` |
|---|---|---|---|---|
| Mata kuliah (`nodes_course`) | 533 | 236 (UNESA, ITS, UNAIR, IPB, UPN) | 46 (ITERA) | 251 (6 kampus tambahan) |
| Lowongan (`nodes_job`) | 294 | 0 | 53 (juga ada di berkas Sandi) | 241 |
| Baris lowongan mentah | 1.870 | 398 | – | 1.472 |

Catatan penting agar atribusi jujur:
- Daftar MK lima kampus (UNESA, ITS, UNAIR, IPB, UPN) berasal dari CSV Sandi. Deskripsi MK untuk ITS (silabus), UPN (RPS), dan ITERA (CPMK) ditambahkan Naza (`description_source`).
- ITERA: CSV Sandi (header rusak, delimiter titik koma) disimpan di `raw/sandi/` tetapi tidak dipakai; datanya diambil dari API publik ITERA oleh Naza, jadi barisnya diberi `sandi+naza`.
- Dari 294 lowongan final, tidak ada yang hanya berasal dari berkas Sandi: banyak barisnya berdeskripsi kosong (LinkedIn, Glassdoor) sehingga tersaring, dan lowongan Indeed yang sama juga muncul lebih lengkap pada scraping lanjutan. 53 lowongan yang juga ada di berkas Sandi (cocok via URL atau judul+perusahaan) ditandai `sandi+naza`. Ini tidak mengurangi nilai berkas Sandi sebagai titik awal pengumpulan.
- Tahap pembersihan, ekstraksi skill, dan graf (`processed/`, `graph/`) adalah hasil olahan gabungan.

## Sumber dan proses

### Kurikulum (12 kampus, 533 MK dipakai)

| Kampus | MK dipakai | Sumber | Tahun kurikulum |
|---|---|---|---|
| UNESA | 58 | sindig.unesa.ac.id | 2026 |
| ITS | 42 | its.ac.id/statistika (kurikulum 2023–2028) + silabus PDF | 2023 |
| UNAIR | 46 | smart.unair.ac.id | 2025 |
| IPB | 33 | panduansupport.ipb.ac.id (K2025) | 2025 |
| UPN Veteran Jatim | 57 | sada.upnjatim.ac.id + dokumen & RPS publik | 2022 |
| ITERA | 46 | sd.itera.ac.id (API publik) | 2025 |
| UNS | 30 | sd.fatisda.uns.ac.id/kurikulum | 2023 |
| Universitas Terbuka | 34 | Katalog Non-Pendas UT 2024/2025 (PDF) | 2024 |
| UIN Salatiga | 43 | Dokumen Kurikulum Sains Data 2023 (PDF) | 2023 |
| Brawijaya | 58 | statistika.ub.ac.id/s1-sainsdata/kurikulum | tidak tertera |
| Telkom Surabaya | 47 | bds-sby.telkomuniversity.ac.id/kurikulum | tidak tertera |
| Telkom Bandung | 39 | bds.telkomuniversity.ac.id/kurikulum-reguler | tidak tertera |

Beberapa halaman dilindungi pemeriksaan anti-bot (Cloudflare) atau memblokir skrip. Halaman-halaman itu **tidak ditembus**; berkasnya disimpan manual oleh anggota tim lewat browser (UIN Salatiga, Brawijaya, Telkom). Catatan verifikasi per kampus: `raw/kurikulum/CATATAN_SUMBER.md`.

### Lowongan kerja (294 dipakai dari 1.870 baris mentah)

Sumber: Indeed (python-jobspy), JobStreet Indonesia (Playwright), ditambah berkas gabungan awal tim (Indeed, LinkedIn, Glassdoor). LinkedIn dan Glassdoor praktis tidak memberi deskripsi lengkap. Paginasi JobStreet dibatasi 2 halaman per pencarian karena pemeriksaan anti-bot mulai halaman 3.

Penyaringan: 912 judul tidak relevan, 495 duplikat (judul + perusahaan + kota), 139 deskripsi < 300 karakter, 30 di luar Indonesia → **294** lolos. Klaster peran diturunkan dari judul (DS 31, DA 117, DE 39, MLE 15, AIE 75, BI 17); `seniority_level` diturunkan dari judul/deskripsi atau default "Mid" (lihat `seniority_source`).

### Pembersihan kurikulum

MK umum (agama, bahasa, kewarganegaraan, dan sejenisnya; 164), administratif/tugas akhir/praktik (48), dan *placeholder* (44) dibuang (**256** dibuang, daftar di `courses_excluded.csv`). SKS dan semester diseragamkan; prasyarat dicocokkan berdasarkan nama (kecocokan kabur ≥ 0,88). Hanya 76 MK punya silabus/RPS/deskripsi asli (`description_source`).

### Ekstraksi skill

Kamus 115 skill (alias Indonesia–Inggris) dengan regex pada nama MK, deskripsi MK, dan deskripsi lowongan. `confidence_weight`: 1,0 bila cocok di nama MK, 0,6/0,8 bila hanya di silabus (≥ 2/≥ 4 sebutan). `is_mandatory` diturunkan dari struktur deskripsi (heading *nice to have* → 0). Kamus diperiksa manual pada sampel; **ketepatan ekstraksi belum diukur secara formal**.

## Keterbatasan

- Label `teaches_skill` banyak berasal dari nama MK saja (rata-rata ±1,3 skill/MK); 78 MK tidak punya skill terdeteksi.
- Telkom Bandung dan Surabaya hampir identik (37 dari 39 nama MK sama). Jaga agar tidak bocor antara data latih dan uji.
- UNAIR: SKS kosong sejak semester 4 dan tidak ada kategori wajib/pilihan di sumbernya. UNESA: sebagian MK pilihan tanpa semester.
- 294 lowongan relevan, jauh dari target awal 500–800. Satu waktu pengambilan; tidak cocok untuk klaim tren.
- Klaster BI (17) dan MLE (15) kecil.

## Hak dan penggunaan

Data berasal dari halaman publik kampus dan portal lowongan, dikumpulkan untuk **keperluan akademik (tugas kuliah)**. Hak atas isi asli (kurikulum, teks lowongan) tetap pada kampus dan portal terkait. Repositori ini **belum memilih lisensi**; hingga ada keputusan tim, gunakan hanya untuk keperluan akademik dan cantumkan sumber aslinya. Jangan menganggap dataset ini mewakili kurikulum resmi yang berlaku saat ini.

## Berkas besar

PDF dan halaman web kurikulum mentah milik Naza (dokumen UPN Jatim, RPS, katalog UT, silabus ITS, dan lainnya, ±54 MB) tidak disimpan di GitHub. Berkasnya dikumpulkan dalam satu zip di Google Drive tim, **di folder terpisah dari data Sandi**: **(tautan ditambahkan setelah folder dibuat)**.
