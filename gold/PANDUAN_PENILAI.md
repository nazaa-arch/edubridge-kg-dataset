# Panduan penilai gold set

Tujuan: menilai apakah skill yang dipasangkan ke sebuah mata kuliah (MK) memang diajarkan di MK itu. Hasilnya dipakai untuk mengukur ketepatan label.

## Cara mengisi
1. Buka berkas Excel milik sendiri: `gold_set_penilai_1.xlsx` (Naza), `gold_set_penilai_2.xlsx` (Sandi), atau `gold_set_penilai_3.xlsx` (Arif). Panduan yang sama ada di sheet **Panduan**.
2. Di sheet **Penilaian**, klik sel kolom **Penilaian (pilih)** lalu pilih dari daftar:
   - **Ya (diajarkan)**: wajar mahasiswa mempelajari skill itu di MK ini.
   - **Tidak (bukan bagian MK)**: skill itu bukan bagian MK ini.
   - **Tidak yakin**: ragu (tidak ikut dihitung; usahakan jarang dipakai).
   Sel berubah warna (hijau, merah, abu-abu) setelah dipilih. Kolom skill yang dinilai dicetak tebal.
3. Jangan mengubah kolom lain, jangan menghapus atau mengurutkan ulang baris. Baris 1 dan dua kolom pertama terkunci saat digulir.
4. Kerjakan sendiri. Jangan berdiskusi atau membandingkan jawaban sebelum ketiganya selesai.
5. Setelah selesai, kirim berkas Excel ke Naza. Naza menjalankan `python scripts/gold_set.py merge` lalu `score`.

## Aturan penilaian
- Nilai hanya dari **nama MK dan deskripsi** di lembar. Jangan mencari di internet atau melihat berkas lain.
- Jika deskripsi kosong, nilai dari apa yang lazim dipelajari di MK dengan nama itu pada S1 Sains Data.
- Skill yang sama dengan nama MK (misal MK "Machine Learning" dan skill Machine Learning) tetap dinilai: pilih Ya bila memang itu isi MK-nya.
- Skill luas (Statistika, Kecerdasan Buatan) pilih Ya bila MK itu memang membahasnya sebagai materi, bukan sekadar menyinggung.
- Skill alat (Python, SQL, R) pilih Ya hanya bila MK itu jelas memakainya atau mengajarkannya. Bila ragu, pilih Tidak yakin.
- Jangan menebak maksud sistem. Nilai kebenaran pasangannya saja.

Perkiraan waktu: 30–45 menit untuk 150 baris.
