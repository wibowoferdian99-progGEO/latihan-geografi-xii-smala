# Geografi Kelas XII SMA Negeri 5 Madiun

Website pembelajaran ASAS Geografi Kelas XII, disusun berdasarkan dokumen **Kisi-Kisi Soal Asesmen Sumatif Akhir Semester (ASAS) Geografi XII** yang diberikan pengguna.

## Isi website
- Rangkuman 40 lingkup materi sesuai urutan kisi-kisi.
- Kunci Cepat Geografi: kata kunci dan jawaban yang dimaksud.
- 80 latihan pilihan ganda: dua soal per lingkup materi.
- Bentuk soal dipertahankan: 60 PG kompleks (tepat dua jawaban benar) dan 20 PG tunggal.
- Penjelasan per opsi setelah jawaban diperiksa.
- Visual konseptual berupa ilustrasi SVG untuk membantu memahami materi.

## Menjalankan secara lokal
Buka `index.html` di browser modern. Website tidak memerlukan build step atau framework.

## GitHub Pages
1. Buat repository publik bernama `geografi-kelas-xii-smala`.
2. Unggah seluruh isi folder ini ke root branch `main`.
3. Pastikan **Settings → Pages → Build and deployment** menggunakan **GitHub Actions**.
4. Workflow `.github/workflows/pages.yml` akan mengunggah website setiap kali ada commit ke `main`.

## Catatan penyusunan
Kisi-kisi sumber memuat 40 butir acuan, bukan 80 butir ujian. Website ini mengembangkan setiap lingkup menjadi dua latihan. Ringkasan materi, contoh, rumus, dan penjelasan opsi merupakan materi pendukung pembelajaran yang disusun untuk menjabarkan indikator. Untuk beberapa indikator numerik yang tidak menyebut formula pada dokumen, rumus yang dipakai dijelaskan secara eksplisit di rangkuman dan di dalam soal.
