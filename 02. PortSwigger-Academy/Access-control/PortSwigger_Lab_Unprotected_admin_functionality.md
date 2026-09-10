# PortSwigger Web Security Academy

## Lab: Unprotected admin functionality

- **Category:** Access Control → Vertical Privilege Escalation
- **Difficulty:** Apprentice
- **Status:** ✅ Solved

### Objective

Mengakses administrative panel sebagai user biasa dan menghapus user `carlos`.

### Konsep

**Unprotected functionality** terjadi ketika functionality sensitif seperti admin panel tidak memiliki authorization check yang memadai.

```text
Normal User
    ↓
Find admin functionality
    ↓
Access admin panel
    ↓
Authorization check missing
    ↓
Perform admin action
```

### Tools

- Browser
- PortSwigger Web Security Academy
- Burp Suite / HTTP inspection

### Langkah Penyelesaian

**1. Buka lab**

Akses lab **Unprotected admin functionality** dan klik **Access the lab**.

**2. Reconnaissance**

Setelah masuk ke application, cek resource yang dapat memberikan informasi mengenai endpoint tersembunyi.

Gunakan:

```text
/robots.txt
```

Ditemukan path administrative panel:

```text
/administrator-panel
```

**3. Akses admin panel**

Buka:

```text
/administrator-panel
```

Panel admin dapat diakses menggunakan session user biasa.

**4. Hapus user `carlos`**

Pada halaman **Users**, pilih:

```text
carlos → Delete
```

User berhasil dihapus.

**5. Verifikasi**

PortSwigger menampilkan:

```text
Congratulations, you solved the lab!
```

### Attack Flow

```text
/robots.txt
     ↓
Discover /administrator-panel
     ↓
Access as normal user
     ↓
Admin panel exposed
     ↓
Delete carlos
     ↓
Lab Solved ✅
```

### Key Takeaway

> **Menyembunyikan link admin bukan access control.** Endpoint sensitif tetap harus dilindungi dengan server-side authorization.

Dalam pentest, jangan hanya menguji functionality yang terlihat di UI. Cari juga endpoint, resource, dan functionality yang mungkin tidak ditampilkan kepada normal user.

### Checklist

- [x] Reconnaissance
- [x] Menemukan administrative endpoint
- [x] Mengakses admin panel sebagai normal user
- [x] Menghapus `carlos`
- [x] Lab solved

### Next

**Parameter-based access control**
