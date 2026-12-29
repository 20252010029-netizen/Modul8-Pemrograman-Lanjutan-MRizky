# Modul 8 - Enkapsulasi dan Access Modifier

Repository ini berisi contoh program Python untuk mempelajari **enkapsulasi** dan **access modifier** pada Object-Oriented Programming (OOP). Materi ini cocok untuk pemula yang baru belajar membatasi akses terhadap data di dalam class.

## Materi yang Dipelajari

- Konsep dasar enkapsulasi
- Public attribute
- Protected attribute menggunakan satu underscore (`_`)
- Private attribute menggunakan dua underscore (`__`)
- Name mangling pada private attribute
- Penggunaan `getter` dan `setter`
- Decorator `@property`
- Validasi data sebelum nilai diubah
- Pewarisan class atau inheritance
- Pembuatan program interaktif menggunakan `input()`

## Struktur File

| File | Isi Pembelajaran |
| --- | --- |
| `KonsepEnkapsulasi.py` | Contoh dasar penggabungan data dan method dalam class |
| `AccessModifiers.py` | Perbedaan public, protected, dan private attribute |
| `SingleDoubleUnderscore.py` | Penggunaan satu atau dua underscore serta name mangling |
| `PropertyDecorators.py` | Membaca dan mengubah nilai menggunakan `@property` |
| `StudiKasusEnkapsulasi.py` | Contoh getter dan setter untuk menyimpan nomor telepon |
| `LatihanAccessModifiers.py` | Program rekening bank dengan deposit dan penarikan |
| `TugasAccessModifiers.py` | Contoh validasi nilai dan pewarisan class |

## Persyaratan

- Python versi 3
- Terminal atau Command Prompt
- Teks editor, misalnya Visual Studio Code

Tidak diperlukan instalasi library tambahan karena seluruh program hanya menggunakan fitur bawaan Python.

## Cara Menjalankan

1. Buka terminal atau Command Prompt.
2. Masuk ke folder project:

```bash
cd "Modul8_M_Rizky_Daemawan"
```

3. Jalankan salah satu file Python menggunakan perintah berikut:

```bash
python NamaFile.py
```

Contoh:

```bash
python KonsepEnkapsulasi.py
python PropertyDecorators.py
python LatihanAccessModifiers.py
python TugasAccessModifiers.py
```

Jika pada komputer Anda perintah Python adalah `py`, gunakan:

```bash
py NamaFile.py
```

## Penjelasan Singkat Access Modifier

### Public

Attribute public dapat diakses langsung dari luar class.

```python
class Mahasiswa:
    def __init__(self):
        self.nama = "Rina"
```

Contoh akses: `mahasiswa.nama`

### Protected

Attribute protected ditulis dengan satu underscore.

```python
self._nilai = 90
```

Pada praktiknya protected tetap dapat diakses dari luar class, tetapi sebaiknya hanya digunakan oleh class itu sendiri dan class turunannya.

### Private

Attribute private ditulis dengan dua underscore.

```python
self.__jurusan = "TI"
```

Attribute ini tidak dapat diakses langsung dengan nama aslinya dari luar class. Satu cara untuk mengaksesnya adalah melalui method pada class.

Python juga menggunakan name mangling sehingga private attribute dapat ditemukan sebagai `_NamaClass__namaAttribute`. Cara ini tidak dianjurkan untuk penggunaan biasa.

## Penggunaan Property

Property digunakan untuk mengatur cara membaca atau mengubah attribute private.

```python
@property
def nilai(self):
    return self.__nilai

@nilai.setter
def nilai(self, nilai_baru):
    if 0 <= nilai_baru <= 100:
        self.__nilai = nilai_baru
    else:
        raise ValueError("Nilai harus di antara 0 dan 100")
```

- `getter` digunakan untuk membaca nilai.
- `setter` digunakan untuk mengubah nilai sekaligus melakukan validasi.

## Contoh Output

Program `LatihanAccessModifiers.py` meminta nama pemilik, saldo awal, lalu menyediakan menu:

```text
Pilih aksi (deposit/withdraw/keluar):
```

Program `TugasAccessModifiers.py` menyediakan data untuk mahasiswa biasa atau mahasiswa S2 dan menampilkan nama, nilai, serta judul tesis untuk mahasiswa S2.

## Tujuan Pembelajaran

Dengan memahami program pada repository ini, diharapkan pembaca dapat:

1. Membuat class dengan attribute public, protected, dan private.
2. Melindungi data dari perubahan yang tidak sesuai.
3. Menggunakan getter dan setter dengan validasi.
4. Memahami dasar pewarisan class.
5. Membuat program sederhana yang menerima input pengguna.

## Pengembang

- Nama: M. Rizky Daemawan
