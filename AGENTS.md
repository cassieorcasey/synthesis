# AGENTS.md: synthesis

## Proyek

Peta materi belajar (graf D3). Seluruh aplikasi ada di `index.html` tanpa build step; data di Supabase. Cara pakai dan model data ada di `README.md`.

- `schema.sql`: tabel `peta_kategori`, `peta_materi`, `peta_sumber`, RLS, bucket `peta-berkas`
- `tests/`: pytest dengan Playwright (aplikasi) dan Postgres (skema)

## Menjalankan

```bash
python3 -m http.server 8000     # lalu buka http://localhost:8000/?demo
```

Selalu pakai `?demo` saat mencoba: data hanya di browser. `?demo&testfiles` menambah penyimpanan file tiruan untuk tes.

## Tes

```bash
pytest tests                          # semua
pytest tests/test_reader.py           # satu file
```

Tes memakai lingkungan Linux tertentu (lihat `tests/conftest.py` dan `tests/test_schema.py`) dan **tidak jalan apa adanya di Windows**:

- paket Python `pytest` dan `playwright`
- Chrome di `/usr/bin/google-chrome`
- `d3`, `marked`, `dompurify` di `/opt/npm-tools/node_modules`
- tes skema: Postgres berjalan di port `5499` (atau `PGPORT_TEST`), user `postgres` yang bisa dipakai lewat `su`
- tes upgrade skema: riwayat git yang memuat commit `00804b6` (shallow clone: `git fetch --depth=100 origin main`)

Bila prasyarat tidak ada, sebutkan tes mana yang tidak dijalankan.

## Aturan mengubah

- `schema.sql` harus tetap aman dijalankan ulang di atas versi lama tanpa kehilangan data. Awalan `peta_` mencegah bentrok dengan tabel aplikasi lain di project yang sama.
- Pustaka CDN diberi versi di URL. Bila versinya diubah, samakan paket lokal yang dipakai tes.
- Antarmuka, komentar, dan README (selain ringkasan Inggris) berbahasa Indonesia.

## Deploy dan keamanan

GitHub Pages dari branch `main` folder root, jadi push langsung tayang. SQL dijalankan oleh pengguna. Publishable key Supabase boleh ada di kode selama RLS aktif. Jangan pernah memasukkan `service_role`/secret key, kata sandi, atau token.

## Git: commit & push (wajib)

Berlaku untuk semua agent dan semua perubahan, sekecil apa pun.

1. **Sebelum commit & push, tanya dulu** ke pengguna: mau commit & push sendiri, atau agent yang melakukannya? Tunggu jawabannya.
2. Bila pengguna memilih sendiri: jangan jalankan `git commit` atau `git push`. Cukup sebutkan file yang berubah.
3. Bila agent yang melakukannya: **tanya lagi mau diisi apa pesan commit-nya**, lalu pakai pesan itu persis. Jangan mengarang pesan, dan jangan commit sebelum dijawab.
4. Persetujuan hanya berlaku untuk commit & push saat itu. Untuk perubahan berikutnya, tanya lagi.

### Identitas (bila agent yang commit & push)

Author **dan** committer harus `cassieorcasey <sheishirorakki@gmail.com>`. Atur di repo ini (tanpa `--global`):

```bash
git config user.name "cassieorcasey"
git config user.email "sheishirorakki@gmail.com"
git commit -m "<pesan dari pengguna>"
git log -1 --format='%an <%ae> | %cn <%ce>'
```

Variabel lingkungan `GIT_AUTHOR_*` dan `GIT_COMMITTER_*` mengalahkan `git config`. Bila `git log` menampilkan identitas lain, hapus variabel itu, jalankan `git commit --amend --reset-author --no-edit` pada commit yang belum di-push, lalu periksa lagi sebelum push.

### Verifikasi lewat API GitHub (wajib, setelah push)

Jalankan untuk setiap commit yang baru di-push (ganti `HEAD` dengan SHA lain bila lebih dari satu):

```bash
gh api "repos/cassieorcasey/synthesis/commits/$(git rev-parse HEAD)" --jq '[.author.login, .committer.login, .commit.author.email, .commit.committer.email]'
```

Hasil yang benar:

```json
["cassieorcasey","cassieorcasey","sheishirorakki@gmail.com","sheishirorakki@gmail.com"]
```

`author.login` harus `cassieorcasey` (id akun 217584528). Tanpa `gh`, pakai `GET https://api.github.com/repos/cassieorcasey/synthesis/commits/<sha>` (repo privat perlu autentikasi) atau tool `get_commit` bila tersedia.

Laporkan hasilnya ke pengguna. Bila tidak cocok, atau API tidak bisa diakses, katakan apa adanya dan jangan menyebutnya terverifikasi. Jangan rewrite history atau force push tanpa izin.
