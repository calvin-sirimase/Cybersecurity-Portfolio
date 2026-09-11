# PortSwigger Web Security Academy

## Lab: Unprotected admin functionality with unpredictable URL

- **Category:** Access Control → Vertical Privilege Escalation
- **Difficulty:** Apprentice
- **Status:** ✅ Solved

### Objective

Mengakses admin panel yang menggunakan URL tidak mudah ditebak, kemudian menghapus user `carlos`.

### Konsep

**Unprotected functionality** terjadi ketika functionality sensitif tidak memiliki authorization check yang memadai.

Pada lab ini, URL admin memang dibuat tidak predictable, tetapi URL tersebut tetap dibocorkan oleh application melalui **JavaScript pada page source**.

```text
Unpredictable URL
        ↓
Inspect Page Source
        ↓
Find admin endpoint
        ↓
Access as normal user
        ↓
Delete carlos
        ↓
Lab Solved
```

### Tools

- Browser
- View Page Source / Developer Tools
- PortSwigger Web Security Academy

### Langkah Penyelesaian

**1. Access the Lab**

Buka instance lab dan akses halaman utama sebagai normal user.

**2. Inspect Page Source**

Lakukan:

```text
Right Click
→ View Page Source
```

Cari JavaScript yang berhubungan dengan `isAdmin` dan `adminPanel`.

Ditemukan path admin:

```text
/admin-fgvz4s
```

> Path dapat berbeda pada setiap instance lab.

**3. Akses Admin Panel**

Buka endpoint yang ditemukan:

```text
/admin-fgvz4s
```

Admin panel dapat diakses tanpa validasi privilege admin.

**4. Delete `carlos`**

Pada halaman **Users**, pilih:

```text
carlos → Delete
```

Hasil:

```text
User deleted successfully!
```

**5. Verifikasi**

PortSwigger menampilkan:

```text
Congratulations, you solved the lab!
```

### Key Takeaway

> **URL yang sulit ditebak bukan access control.**

Menyembunyikan admin link menggunakan JavaScript juga bukan security boundary. Jika URL dikirim ke browser, user dapat melihatnya melalui page source.

Authorization harus tetap dilakukan **server-side pada setiap request**.

### Checklist

- [x] Access lab
- [x] Inspect page source
- [x] Menemukan admin endpoint
- [x] Mengakses admin panel sebagai normal user
- [x] Menghapus `carlos`
- [x] Lab solved

### Result

```text
Lab: Unprotected admin functionality with unpredictable URL
Type: Unprotected Functionality
Impact: Vertical Privilege Escalation
Difficulty: Apprentice
Status: ✅ Solved
```

### Next Lab

**Parameter-based access control methods**

Fokus berikutnya:

```text
User-controlled parameter
        ↓
Application trusts parameter
        ↓
Access control bypass
        ↓
Privilege escalation
```
