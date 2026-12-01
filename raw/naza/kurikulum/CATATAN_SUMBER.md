# Catatan verifikasi sumber kurikulum (diperiksa 1 Des 2026)

Hasil pengecekan ulang ke situs resmi tiap kampus untuk data yang kosong di CSV awal.

| Kampus | Yang kosong di CSV | Hasil cek situs resmi | Status |
|---|---|---|---|
| UNAIR | SKS (semester 4–8), kategori wajib/pilihan, prasyarat, deskripsi | Situs `smart.unair.ac.id` sendiri menampilkan SKS 0 mulai semester 4 (ringkasan semester: 2, 0, 0, 0, 0 SKS). Tabel hanya berkolom Kode, MK, Tahun, SKS: tidak ada kategori, prasyarat, atau deskripsi MK. Tab "Matriks mata kuliah" memberi bobot MK terhadap CPL-0..CPL-7 (78 MK) dan tab "Profil lulusan dan CPL" memuat teks CPL. | Kosong di sumber (terkonfirmasi). CPL bisa jadi sinyal tambahan. |
| UPN Jatim | tahun kurikulum, prasyarat, deskripsi | Situs menyebut **Kurikulum 2022** (dokumen, daftar MK, ekuivalensi). Dokumen kurikulum 127 hlm dan RPS tersedia di folder Drive publik (tautan bit.ly/LinkRPS_ProdiSD). Folder itu juga berisi subfolder **"Kurikulum 2026"** yang belum diperiksa. 20 RPS MK teknis sudah diunduh. | Ditemukan. Perlu cek apakah kurikulum berlaku sudah 2026. |
| IPB | prasyarat | Kolom "Prasyarat" ada di tabel resmi, tetapi bernilai "-" pada semua baris yang tampil (halaman 1: baris 1-25 dari 59). Tab "Capaian Pembelajaran" belum dibaca. | Kosong di sumber untuk halaman yang diperiksa. |
| ITERA | deskripsi (61 dari 63 MK) | API publik `/api/courses` menandai `hasPage: false` untuk 61 MK; hanya 2 MK punya halaman detail (CPMK, prasyarat). | Kosong di sumber (terkonfirmasi). |
| ITS | 3 silabus tanpa teks | PDF silabus 3 MK tidak mengandung teks (kemungkinan hasil pindai). | Belum di-OCR. |
| UNESA | semester MK pilihan, prasyarat, deskripsi | Halaman `sindig.unesa.ac.id` sebelumnya hanya menampilkan kontrol login Google, dan pada pengecekan terakhir koneksi di-reset oleh server (ERR_CONNECTION_RESET). | **Belum terkonfirmasi.** Diulang nanti; jangan dibombardir. |

## Gelombang 1 kampus tambahan (1 Des 2026)

| Kampus | Hasil | Sumber / catatan |
|---|---|---|
| **UNS** | **Berhasil**: 50 MK wajib per semester + prasyarat (23 terisi) + deskripsi 28 MK | sd.fatisda.uns.ac.id/kurikulum (kurikulum berlaku 2023/2024; 27 SKS pilihan tidak dirinci di situs) |
| **UT** | **Berhasil**: 43 MK (kode, SKS, semester dari posisi kolom, tanda * = pilihan) | Katalog Non-Pendas 2024/2025 (PDF publik di ut.ac.id). Ruang baca pustaka.ut.ac.id menolak permintaan skrip (WAF), tidak diakses |
| UIN Salatiga | Tidak diambil | Dokumen kurikulum 2023 dilindungi pemeriksaan anti-bot Cloudflare; perlu diunduh manual lewat browser |
| UNESA | Belum terkonfirmasi | Koneksi diputus server (juga untuk halaman RPS per MK) |
| UNNES, UNM, Brawijaya, Andalas, Jember, Siliwangi, Tadulako, UPN Jakarta, Telkom (3 kampus), Nusa Mandiri, UIN lain | Tidak ditemukan lewat pencarian web | Bukan bukti tidak ada; perlu dicek langsung di situs masing-masing. UNNES menamai prodi "Statistika dan Sains Data" (hanya profil di halaman yang terindeks) |

## Pengumpulan manual gelombang 1 (1 Des 2026)

| Kampus | Hasil |
|---|---|
| **UIN Salatiga** | **Berhasil** dari PDF yang diunduh manual (50 hlm): 62 MK per semester (kode, nama, SKS) dari bab "Sebaran Mata Kuliah". Dokumen tidak memuat RPS, deskripsi MK, maupun prasyarat. Parser memperbaiki judul tabel yang berulang di pergantian halaman; 2 baris pilihan yang tercampur diselamatkan, satu SKS kosong. |
| **UNESA (situs FMIPA baru)** | Halaman `datascience.fmipa.unesa.ac.id/page/kurikulum` terbuka tanpa proteksi, tetapi **tidak memuat tabel/teks kurikulum** (hanya menu dan thumbnail berita; submenu "Struktur Kurikulum" bertautan `#`). Data UNESA tetap dari CSV tim (84 baris, berasal dari sindig.unesa.ac.id). |

## Putaran 2: domain resmi kampus tersisa (1 Des 2026)

| Kampus | URL kurikulum yang ditemukan | Status |
|---|---|---|
| Brawijaya | https://statistika.ub.ac.id/s1-sainsdata/kurikulum/ (juga /kurikulum-mbkm/) | **Butuh tindakan manusia**: Cloudflare "Just a moment" (403) |
| Telkom University Bandung | https://bds.telkomuniversity.ac.id/rencana-studi/ (dan /en/rencana-studi-2/) | **Butuh tindakan manusia**: 403 untuk skrip |
| Telkom University Surabaya | https://bds-sby.telkomuniversity.ac.id/kurikulum | **Butuh tindakan manusia**: 403 untuk skrip |
| Telkom University Purwokerto | belum ditemukan halaman kurikulum prodi (hanya halaman promosi smb.telkomuniversity.ac.id) | belum |
| UNM | prodi baru (SK 2026, mahasiswa perdana jalur mandiri 2026) | kurikulum lengkap belum terbit |
| Univ. Siliwangi | prodi baru (SK 1035/B/O/2025, 17 Nov 2025) | kurikulum lengkap belum terbit |
| UNNES | prodi "Statistika dan Sains Data" (kode 415240); halaman kurikulum S1 tidak ditemukan | belum |
| Tadulako, Jember, UPN Jakarta, Andalas, Nusa Mandiri | tidak ditemukan di domain resmi | belum |

## Berkas manual putaran 2 (1 Des 2026)

| Kampus | Hasil |
|---|---|
| **UB (Brawijaya)** | **Berhasil** dari PDF halaman statistika.ub.ac.id/s1-sainsdata/kurikulum (15 hlm): 68 MK (41 wajib + 27 pilihan prodi) dengan SKS teori+praktikum dan semester. MK pilihan lintas fakultas (Statistika/FILKOM/FTP dst.) tidak dipakai karena bukan MK prodi. Tahun kurikulum tidak tertera. |
| **Telkom Surabaya** | **Berhasil** dari PDF bds-sby.telkomuniversity.ac.id/kurikulum (7 hlm): 65 MK (51 semester 1-8 + 14 pilihan). Tahun kurikulum tidak tertera. Catatan: situs yang dikirim adalah **kampus Surabaya**; Telkom Bandung (bds.telkomuniversity.ac.id) dan Purwokerto belum diambil. |

| **Telkom Bandung** | **Berhasil** dari HTML yang disimpan manual (bds.telkomuniversity.ac.id/kurikulum-reguler): 57 MK (51 wajib sem 1-8 + 6 pilihan) dengan kode MK dan SKS asli. Tahun kurikulum tidak tertera. **Hampir identik dengan Telkom Surabaya** (lihat tumpang tindih di laporan). |
