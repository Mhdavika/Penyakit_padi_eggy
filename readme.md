# Penyakit Daun Padi Detection

Aplikasi deteksi penyakit daun padi berbasis Flask dan TensorFlow untuk mengidentifikasi penyakit pada daun padi melalui gambar yang diunggah pengguna.

## Prasyarat

Pastikan telah menginstal:

* Python 3.10.x
* Git
* Pip

> **Catatan:** TensorFlow belum mendukung Python 3.14, sehingga aplikasi harus dijalankan menggunakan Python 3.10.

---

## Clone Repository

```bash
git clone <repository-url>
cd "Penyakit daun padi"
```

---

## Membuat Virtual Environment

Hapus virtual environment lama (jika ada):

### Git Bash

```bash
rm -rf venv
```

### CMD

```cmd
rmdir /s /q venv
```

Buat virtual environment baru menggunakan Python 3.10:

```bash
py -3.10 -m venv venv
```

---

## Mengaktifkan Virtual Environment

### Git Bash

```bash
source venv/Scripts/activate
```

### CMD

```cmd
venv\Scripts\activate
```

Jika berhasil, akan muncul:

```bash
(venv)
```

---

## Verifikasi Versi Python

Pastikan Python yang digunakan adalah versi 3.10:

```bash
python --version
```

Output:

```bash
Python 3.10.x
```

---

## Upgrade Pip

```bash
python -m pip install --upgrade pip
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

Tunggu hingga seluruh package berhasil terinstall.

---

## Menjalankan Aplikasi

Jalankan aplikasi Flask:

```bash
python app.py
```

Jika berhasil, terminal akan menampilkan:

```bash
* Running on http://127.0.0.1:5000
```

---

## Akses Aplikasi

Buka browser dan akses:

```text
http://127.0.0.1:5000
```

atau

```text
http://localhost:5000
```

---

## Struktur Proyek

```text
Penyakit daun padi/
│
├── app.py
├── requirements.txt
├── static/
├── templates/
├── model/
├── uploads/
└── README.md
```

---

## Troubleshooting

### Error TensorFlow

```bash
ERROR: No matching distribution found for tensorflow
```

Penyebab:

* Menggunakan Python 3.14 atau versi yang belum didukung TensorFlow.

Solusi:

1. Install Python 3.10.
2. Buat ulang virtual environment.
3. Install ulang dependencies.

### Cek Versi Python yang Terinstal

```bash
py -0
```

Contoh:

```bash
Installed Pythons found by py Launcher:
 -3.14
 -3.10
```

Pastikan virtual environment dibuat menggunakan Python 3.10.

```
```
