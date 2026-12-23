# Git Workflow Practice with PowerShell

Latihan Git dengan PowerShell, mulai dari membuat branch dan commit hingga mengirim perubahan ke GitHub melalui pull request.

## Mulai latihan

Clone repo, masuk ke foldernya, lalu buat branch untuk perubahanmu.

```powershell
git clone https://github.com/Fhynn/latihan-alur-git.git
cd latihan-alur-git
git switch -c latihan-pertama
git status --short --branch
```

`git status` menampilkan branch aktif dan file yang berubah.

Lanjutkan ke [panduan pull request](pull-request.md).
