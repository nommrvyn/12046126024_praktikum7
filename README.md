# Praktikum 7 – Dasar Pemrograman (Bahasa C)

Repositori ini berisi kumpulan kode program C untuk **Praktikum 7** mata kuliah Dasar Pemrograman. Fokus utama praktikum ini adalah **manipulasi dan pengolahan string** menggunakan pustaka standar `<string.h>` dan `<ctype.h>`, termasuk operasi dasar string, analisis karakter, validasi *password*, serta pengurutan array string.

## Identitas Mahasiswa

| Keterangan | Detail |
| :--- | :--- |
| **Nama** | Billy Arliansyah |
| **NIM** | 12046126024 |
| **Program Studi** | S1 Sistem Informasi |
| **Fakultas / Kampus** | Fakultas Teknologi dan Bisnis, Universitas Bakti Tunas Husada (BTH) Tasikmalaya |
| **Mata Kuliah** | Dasar Pemrograman (Daspro) |

## Daftar Kasus

| Kasus | Nama Program | File | Konsep Utama |
| :---: | :--- | :--- | :--- |
| 1 | Biodata Mahasiswa & Operasi String | `kasus1.c` | `fgets`, `strcspn`, `strcpy`, `strcat`, `strlen`, `toupper`, `strrev` |
| 2 | Hitung Vokal & Konsonan | `kasus2.c` | Iterasi string, `tolower`, percabangan kondisi karakter |
| 3 | Validasi Password | `kasus3.c` | `strlen`, `isupper`, `islower`, `isdigit`, *flag* validasi (`valid`) |
| 4 | Daftar Nama Mahasiswa + *Sorting* | `kasus4.c` | Array 2D string (`nama[5][50]`), *Bubble Sort*, `strcmp`, `strcpy` |

## Ringkasan Tiap Kasus

### 1. Biodata Mahasiswa & Operasi String (`kasus1.c`)
- Menerima input nama lengkap (dengan `fgets`), NIM, dan program studi.
- Menghapus karakter *newline* (`\n`) dari input `fgets` menggunakan `strcspn`.
- Mengubah seluruh huruf nama menjadi kapital menggunakan perulangan dan fungsi `toupper`.
- Membalik urutan karakter NIM dengan `strrev`, lalu menggabungkan nama dan NIM menjadi format `Nama (NIM)` memakai `strcpy` dan `strcat`.
- Menampilkan seluruh hasil operasi string termasuk panjang karakter nama dengan `strlen`.

### 2. Hitung Vokal & Konsonan (`kasus2.c`)
- Menerima input satu baris kalimat ke dalam array `char kalimat[200]`.
- Menghitung total seluruh karakter termasuk spasi dan tanda baca menggunakan variabel `total`.
- Menyeragamkan setiap karakter ke huruf kecil dengan `tolower` sebelum dilakukan pengecekan.
- Memisahkan perhitungan huruf vokal (`a, i, u, e, o`) dan konsonan (`a–z` selain vokal), serta mengabaikan karakter non-huruf.

### 3. Validasi Password (`kasus3.c`)
- Menerima input *password* dan menghitung panjangnya menggunakan `strlen`.
- Memeriksa setiap karakter di dalam string untuk menghitung jumlah huruf besar (`isupper`), huruf kecil (`islower`), dan angka (`isdigit`).
- Memvalidasi *password* berdasarkan 4 aturan: minimal 8 karakter, memiliki minimal 1 huruf besar, 1 huruf kecil, dan 1 angka.
- Menampilkan rincian jumlah masing-masing kategori karakter beserta status kelayakan (*valid* / belum memenuhi syarat).

### 4. Daftar Nama Mahasiswa + *Sorting* (`kasus4.c`)
- Menggunakan array 2 dimensi `char nama[5][50]` untuk menyimpan 5 nama lengkap mahasiswa.
- Menampilkan daftar nama sebelum diurutkan.
- Mengurutkan nama secara alfabetis (A–Z) menggunakan algoritma *Bubble Sort* dengan perbandingan string `strcmp(nama[j], nama[j + 1]) > 0` dan pertukaran memakai `strcpy`.
- Menampilkan kembali daftar nama yang sudah terurut dari A sampai Z.

## Struktur Direktori

```text
praktikum_7/
├── kasus1.c
├── kasus2.c
├── kasus3.c
├── kasus4.c
└── README.md
```

## Prasyarat & Cara Menjalankan

Program menggunakan pustaka standar `<stdio.h>`, `<string.h>`, dan `<ctype.h>`, sehingga dapat dikompilasi dengan **GCC** (termasuk MinGW di Windows).

1. **Clone repositori**
   
```bash
   git clone [https://github.com/nommrvyn/praktikum_7.git](https://github.com/nommrvyn/praktikum_7.git)
   cd praktikum_7
   
```

2. **Kompilasi program** (contoh untuk Kasus 1)
   
```bash
   gcc kasus1.c -o kasus1
   
```
   Untuk kasus lainnya, cukup ganti `kasus1` menjadi `kasus2`, `kasus3`, atau `kasus4`.

3. **Jalankan program**
   - **Windows (Command Prompt / PowerShell):**
     
```cmd
     kasus1.exe
     
```
   - **Linux / macOS / Git Bash:**
     
```bash
     ./kasus1
     
```

## Catatan

- Seluruh kode ditulis menggunakan bahasa C untuk kebutuhan praktikum Dasar Pemrograman.
- Khusus pada **Kasus 1**, fungsi `strrev()` merupakan ekstensi compiler (tersedia bawaan di MinGW/Windows). Jika dikompilasi di Linux/macOS dan muncul *error* terkait `strrev`, fungsi tersebut bisa diganti dengan perulangan manual untuk membalik string.
