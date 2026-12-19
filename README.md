# Website Resmi RA Az-Zahro

Repositori ini berisi file statis website resmi **RA Az-Zahro** (Dsn. Sumberingin, Ds. Segunung, Kec. Dlanggu, Kab. Mojokerto) yang siap dipublikasikan secara gratis menggunakan **GitHub Pages**.

## Isi File

- `index.html` — Halaman utama website (HTML, Tailwind CSS CDN, Lucide Icons CDN, JavaScript, dan gambar bawaan dalam satu file mandiri).
- `.nojekyll` — File penanda agar GitHub Pages menyajikan website langsung tanpa proses Jekyll.
- `README.md` — Panduan ini.

## Cara Deploy ke GitHub Pages (Paling Mudah, Tanpa Install Git)

1. Login ke [github.com](https://github.com) lalu klik **New** untuk membuat repositori baru.
2. Isi nama repositori (misalnya `ra-az-zahro`), pilih **Public**, lalu klik **Create repository**.
3. Di halaman repositori baru, klik **uploading an existing file** (atau **Add file → Upload files**).
4. Tarik dan lepas (drag & drop) **ketiga file** hasil ekstrak ZIP ke kotak upload:
   - `index.html`
   - `.nojekyll`
   - `README.md`
5. Gulir ke bawah lalu klik **Commit changes**.
6. Buka tab **Settings → Pages** di repositori tersebut.
7. Pada bagian **Build and deployment**:
   - **Source**: `Deploy from a branch`
   - **Branch**: pilih `main` dan folder `/ (root)`
   - Klik **Save**.
8. Tunggu sekitar 1–2 menit, lalu segarkan (refresh) halaman **Settings → Pages**. Alamat website online akan muncul di bagian atas dengan format:
   `https://<username-github>.github.io/ra-az-zahro/`

## (Opsional) Menghubungkan Domain Kustom `.sch.id`

Jika nanti sudah memiliki domain resmi (misalnya `raazzahro.sch.id`):
1. Di pengaturan DNS penyedia domain, tambahkan 4 **A Record** mengarah ke IP GitHub Pages:
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
2. Di GitHub repositori: **Settings → Pages → Custom domain**, masukkan nama domain lalu klik **Save** dan aktifkan **Enforce HTTPS**.

## Catatan Penting (Versi Statis)

- **Penyimpanan `localStorage`**: Formulir PPDB, upload foto kegiatan, dan perubahan profil madrasah saat ini disimpan di `localStorage` browser masing-masing perangkat (`ra_azzahro_state_v2`), sehingga belum tersinkronisasi otomatis antar perangkat/pengunjung.
- **Akun Login Demo**: Kredensial login bawaan (`admin` / `123`, `aisyah` / `123`, dll.) tersimpan langsung di sisi klien (`index.html`) sehingga dapat dilihat siapa saja melalui *View Source* / *Inspect Element*. Sebelum dipakai penuh untuk data nyata atau publikasi permanen, pertimbangkan menghapus/mengamankan fitur login atau menghubungkannya ke backend cloud (seperti Supabase / Firebase).
- **Dependensi Eksternal**: Website memuat Tailwind CSS (`cdn.tailwindcss.com/3.4.17`) dan Lucide Icons (`unpkg.com/lucide@0.460.0`) dari internet saat dibuka.
