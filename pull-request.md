# Mengirim perubahan lewat pull request

Setelah mengubah file di branch latihan, tinjau dan kirim perubahan dari PowerShell.

```powershell
git status --short --branch
git diff -- README.md
git add README.md
git commit -m "Perbarui README latihan"
git push -u origin HEAD
```

Di GitHub, klik **Compare & pull request**. Pilih `main` sebagai base, pilih branch latihan sebagai compare, lalu cek **Files changed** sebelum membuat pull request.

## Memastikan PR sudah di-merge

Di GitHub, cek apakah halaman PR berstatus **Merged**. Di laptop, perbarui branch `main` dan periksa riwayatnya.

```powershell
git switch main
git pull --ff-only
git log --oneline -5
```

Kalau tim memakai squash merge, riwayat `main` akan menampilkan commit hasil squash dengan judul yang bisa berbeda dari commit awal.
