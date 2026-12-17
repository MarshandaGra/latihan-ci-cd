# Latihan CI/CD — Standarisasi Kode

Repository ini berisi latihan implementasi standarisasi kode, *pre-commit hooks*,
*unit testing* dengan *code coverage*, *branch protection*, dan *Continuous
Integration* (CI) menggunakan GitHub Actions pada proyek Python.

## Menjalankan Pemeriksaan Secara Lokal

Aktifkan *virtual environment* (`venv`) di direktori proyek terlebih dahulu.

### PowerShell

```powershell
.\venv\Scripts\Activate.ps1
```

### Git Bash

```bash
source venv/Scripts/activate
```

Setelah `(venv)` aktif, jalankan pemeriksaan berikut.

### Linting dengan Ruff

```bash
ruff check .
```

### Pemeriksaan format dengan Black

```bash
black --check .
```

### Unit test dan coverage gate

Coverage minimal yang diwajibkan adalah 80%.

```bash
pytest --cov=. --cov-report=term-missing --cov-fail-under=80
```

### Menjalankan pre-commit secara manual (opsional)

```bash
pre-commit run --all-files
```

## Ringkasan Pipeline CI

Pipeline CI dikonfigurasi di `.github/workflows/ci.yml` dan berjalan otomatis
saat terjadi `push` maupun `pull_request` ke branch `main`.

Tahapan utama dalam workflow:

1. Mengambil kode sumber (*checkout*) dan menyiapkan lingkungan Python.
2. Menginstal dependensi dari `requirements.txt`.
3. Menjalankan pemeriksaan linting menggunakan `ruff check .`.
4. Memeriksa format kode menggunakan `black --check .`.
5. Menjalankan unit test dengan `pytest` dan menghitung coverage menggunakan
   `pytest-cov`.

## Coverage Threshold dan Branch Protection

- **Coverage gate (>= 80%):** Pengujian menggunakan `--cov-fail-under=80`.
  Pipeline akan gagal jika total coverage berada di bawah 80%.
- **Branch protection (`main`):** Perubahan ke branch `main` dilakukan melalui
  Pull Request dan harus memenuhi *required status checks* dari workflow CI
  sebelum dapat di-merge. *Direct push* ke `main` juga ditolak sesuai aturan
  yang diaktifkan.
