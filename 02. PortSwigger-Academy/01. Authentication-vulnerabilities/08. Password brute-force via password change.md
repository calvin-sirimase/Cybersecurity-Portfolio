# PortSwigger Web Security Academy

# Lab Write-up

## Password brute-force via password change

- **Category:** Authentication Vulnerabilities → Vulnerabilities in other authentication mechanisms
- **Difficulty:** Practitioner
- **Status:** ✅ Solved

---

# Objective

- Memahami bagaimana fitur **change password** dapat disalahgunakan untuk melakukan brute-force terhadap current password.
- Menemukan **password oracle** berdasarkan perbedaan response aplikasi.
- Menggunakan Burp Intruder untuk menguji candidate passwords.
- Menggunakan **Grep Match** untuk mengidentifikasi response yang menunjukkan current password benar.
- Mendapatkan akses ke akun `carlos` pada lab.

---

# Konsep

## Password Oracle

Masalah utama pada lab ini bukan sekadar password yang mudah ditebak.

Aplikasi memberikan response yang berbeda berdasarkan apakah `current-password` benar atau salah.

### Current password salah

Jika dua password baru sengaja dibuat berbeda:

```text
current-password = salah
new-password-1   = 123
new-password-2   = abc
```

Response:

```text
Current password is incorrect
```

### Current password benar

Dengan dua password baru yang tetap berbeda:

```text
current-password = benar
new-password-1   = 123
new-password-2   = abc
```

Response:

```text
New passwords do not match
```

Perbedaan response tersebut menjadi **oracle** yang memungkinkan attacker mengetahui kapan candidate password yang diuji adalah password yang benar.

---

## Attack Flow

```text
Candidate Password List
          ↓
POST /my-account/change-password
          ↓
current-password
          ↓
Application
     ↙           ↘
  Wrong         Correct
    ↓              ↓
Current       New passwords
password      do not match
incorrect
                   ↓
            Password identified
                   ↓
             Login as Carlos
                   ↓
             Account Takeover
```

---

# Tools

- Burp Suite
- Burp Proxy
- Burp HTTP History
- Burp Repeater
- Burp Intruder
- Burp Grep Match
- Browser
- PortSwigger Web Security Academy

---

# Langkah Penyelesaian

## 1. Login ke akun sendiri

Gunakan credential yang diberikan oleh lab:

```text
username: wiener
password: peter
```

Setelah login, buka:

```text
My account → Change password
```

## 2. Investigasi fungsi Change Password

Amati request password change menggunakan Burp Suite.

Endpoint:

```http
POST /my-account/change-password
```

Parameter yang relevan:

```text
username
current-password
new-password-1
new-password-2
```

Perhatikan bahwa `username` dikirim sebagai parameter tersembunyi pada request.

## 3. Mencari Password Oracle

Kirim current password yang salah dan gunakan dua password baru yang berbeda:

```text
current-password=wrong
new-password-1=123
new-password-2=abc
```

Response:

```text
Current password is incorrect
```

Kemudian gunakan current password yang benar dari akun sendiri:

```text
current-password=peter
new-password-1=123
new-password-2=abc
```

Response berubah menjadi:

```text
New passwords do not match
```

Perbedaan tersebut merupakan indikator bahwa `current-password` benar.

## 4. Kirim Request ke Burp Intruder

Kirim request password change ke **Burp Intruder**.

Ubah username menjadi:

```text
username=carlos
```

Jadikan `current-password` sebagai payload position:

```text
username=carlos&current-password=§candidate-password§&new-password-1=123&new-password-2=abc
```

Pastikan:

```text
new-password-1 != new-password-2
```

## 5. Masukkan Candidate Passwords

Pada Burp Intruder:

```text
Payloads
→ Payload type: Simple list
```

Masukkan candidate passwords yang disediakan oleh PortSwigger.

## 6. Konfigurasi Grep Match

Masuk ke:

```text
Settings → Grep - Match
```

Tambahkan string:

```text
New passwords do not match
```

Tujuannya agar Burp menandai response yang mengandung pesan tersebut.

## 7. Jalankan Intruder Attack

Klik:

```text
Start attack
```

Setelah attack selesai, perhatikan hasil **Grep Match**.

Sebagian besar candidate password menghasilkan:

```text
Current password is incorrect
```

Satu candidate menghasilkan:

```text
New passwords do not match
```

Candidate tersebut adalah password yang benar untuk akun `carlos`.

## 8. Login sebagai Carlos

Gunakan:

```text
username: carlos
password: [password yang ditemukan]
```

Setelah berhasil login, buka:

```text
My account
```

Lab kemudian berstatus:

```text
Solved
```

---

# Evidence

## Burp Intruder

Payload position:

```text
username=carlos
current-password=§candidate-password§
new-password-1=123
new-password-2=abc
```

Grep Match:

```text
New passwords do not match
```

Response tersebut menjadi indikator bahwa candidate password benar.

## PortSwigger Academy

Progress Authentication Vulnerabilities berhasil mencapai:

```text
55 / 55
```

Status:

```text
Authentication vulnerabilities — Completed
```

---

# Hal yang Dipelajari

- Password brute-force
- Authentication logic flaw
- Password oracle
- Burp Intruder
- Payload position
- Simple List payload
- Grep Match
- Response analysis
- Password change functionality
- Hidden username parameter
- Authentication mechanism testing
- Account Takeover (ATO)

---

# Kendala yang Ditemui

- Pada awalnya vulnerability terlihat seperti brute-force password biasa.
- Hal yang sebenarnya penting adalah **perbedaan response** antara current password yang salah dan benar.
- Candidate password tidak perlu langsung menghasilkan login berhasil.
- Response `New passwords do not match` digunakan sebagai **oracle** untuk mengetahui bahwa current password benar.
- Analisis response secara manual akan kurang efisien ketika candidate password cukup banyak, sehingga Burp Intruder + Grep Match digunakan untuk filtering otomatis.

---

# Insight

## 1. Jangan hanya mencari "brute-force"

Hal terpenting dari lab ini bukan:

> "Password bisa di-brute-force."

Tetapi:

> **Aplikasi memberikan informasi yang dapat digunakan untuk mengetahui apakah password yang diuji benar.**

Ini adalah **password oracle**.

## 2. Perbedaan response dapat menjadi vulnerability

Aplikasi mungkin terlihat aman jika hanya melihat HTTP status code.

Namun:

```text
Response A:
Current password is incorrect
```

berbeda dengan:

```text
Response B:
New passwords do not match
```

Perbedaan tersebut membocorkan informasi mengenai validitas current password.

## 3. Authentication vulnerability dapat membentuk attack chain

```text
Response Difference
        ↓
Password Oracle
        ↓
Brute Force
        ↓
Valid Credential
        ↓
Authentication
        ↓
Account Takeover
```

Jika akun yang berhasil diambil memiliki privilege tinggi, impact dapat meningkat secara signifikan.

## 4. Bedakan password guessing dengan system vulnerability

Jika attacker hanya menemukan password user melalui OSINT atau menebak password yang lemah:

```text
OSINT
 ↓
Guess Password
 ↓
Login
```

itu sendiri belum tentu merupakan vulnerability aplikasi.

Namun pada lab ini:

```text
Application
 ↓
Response Oracle
 ↓
Attacker can determine correct password
 ↓
Brute Force
 ↓
Login
```

terdapat kelemahan pada **authentication mechanism** aplikasi.

---

# Checklist

- [x] Login sebagai `wiener`
- [x] Membuka Change Password
- [x] Mengamati request dengan Burp
- [x] Menguji current password salah
- [x] Menguji current password benar
- [x] Menemukan response oracle
- [x] Mengubah username menjadi `carlos`
- [x] Mengirim request ke Burp Intruder
- [x] Menempatkan payload pada `current-password`
- [x] Menambahkan candidate passwords
- [x] Menggunakan Grep Match
- [x] Menemukan password yang benar
- [x] Login sebagai `carlos`
- [x] Membuka My account
- [x] Lab berhasil diselesaikan

---

# Result

```text
Lab: Password brute-force via password change
Status: ✅ Solved

Authentication Vulnerabilities:
55 / 55 completed
```

---

# Key Takeaway

> **Jangan hanya mencari apakah sebuah password dapat ditebak. Cari apakah aplikasi memberikan oracle yang membantu attacker mengetahui kapan tebakan tersebut benar.**

Authentication vulnerability sering muncul dari **perbedaan response, error message, timing, workflow, dan business logic** yang secara tidak sengaja membocorkan informasi.

Lab ini memperkuat kemampuan menggunakan:

```text
Burp Repeater
      ↓
Burp Intruder
      ↓
Grep Match
      ↓
Response Analysis
      ↓
Authentication Testing
```
