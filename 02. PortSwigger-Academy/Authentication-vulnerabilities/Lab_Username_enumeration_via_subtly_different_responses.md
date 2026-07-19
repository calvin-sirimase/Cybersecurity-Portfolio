# PortSwigger Web Security Academy

# Lab Write-up

## Username enumeration via subtly different responses

-   **Category:** Authentication Vulnerabilities
-   **Difficulty:** Apprentice
-   **Status:** ✅ Solved

------------------------------------------------------------------------

# Objective

-   Menemukan username yang valid.
-   Melakukan brute-force password.
-   Login dan menyelesaikan lab.

------------------------------------------------------------------------

# Konsep

Aplikasi menampilkan pesan login gagal yang terlihat sama, namun
sebenarnya memiliki perbedaan yang sangat kecil.

Contoh:

    Invalid username or password.

dan

    Invalid username or password.␠

Perbedaan hanya berupa **trailing space** setelah tanda titik. Kebocoran
informasi sekecil ini dapat dimanfaatkan untuk melakukan **username
enumeration**.

------------------------------------------------------------------------

# Tools

-   Burp Suite Community Edition
-   Proxy
-   HTTP History
-   Intruder (Sniper Attack)
-   Grep - Extract

------------------------------------------------------------------------

# Langkah Penyelesaian

## 1. Tangkap Request Login

Login menggunakan username dan password sembarang.

    Proxy
    → HTTP History
    → POST /login

Klik kanan:

    Send to Intruder

------------------------------------------------------------------------

## 2. Enumerasi Username

Gunakan payload hanya pada parameter username.

    username=§invalid-user§&password=invalid-password

Konfigurasi:

-   Attack Type: Sniper
-   Payload Type: Simple List
-   Payload: Candidate Usernames

------------------------------------------------------------------------

## 3. Konfigurasi Grep - Extract

Masuk ke:

    Settings
    → Grep - Extract
    → Add

Highlight teks berikut pada response:

    Invalid username or password.

Burp akan membuat extractor otomatis.

------------------------------------------------------------------------

## 4. Jalankan Attack

Klik **Start Attack**.

Perhatikan kolom hasil **Grep Extract**.

Satu username akan menghasilkan response yang sedikit berbeda karena
memiliki **trailing space**.

Username tersebut merupakan username yang valid.

------------------------------------------------------------------------

## 5. Enumerasi Password

Kembali ke Intruder.

Ubah request menjadi:

    username=valid-user&password=§password§

Masukkan daftar candidate passwords.

Jalankan attack kembali.

------------------------------------------------------------------------

## 6. Temukan Password

Cari request dengan:

    Status Code = 302

Status **302 Found** menunjukkan login berhasil.

------------------------------------------------------------------------

## 7. Login

Login menggunakan username dan password yang telah ditemukan.

Lab selesai.

------------------------------------------------------------------------

# Hal yang Dipelajari

-   Username Enumeration
-   Information Leakage
-   Burp Intruder
-   Sniper Attack
-   Payload Position
-   Simple List Payload
-   Grep - Extract
-   Response Comparison
-   HTTP Status Code 302

------------------------------------------------------------------------

# Kendala yang Ditemui

-   Analisis berdasarkan Length tidak berhasil.
-   Response HTML tampak sama.
-   Solusi diperoleh menggunakan **Grep - Extract** untuk mendeteksi
    perbedaan kecil pada pesan error.

------------------------------------------------------------------------

# Insight

Dalam pengujian keamanan, kebocoran informasi tidak selalu berupa data
sensitif. Perbedaan sekecil satu karakter, seperti trailing space pada
pesan error, sudah cukup untuk membantu penyerang mengidentifikasi
username yang valid sebelum melakukan brute-force password.

------------------------------------------------------------------------

# Checklist

-   [x] Capture request
-   [x] Send to Intruder
-   [x] Configure Sniper Attack
-   [x] Load candidate usernames
-   [x] Configure Grep - Extract
-   [x] Identifikasi username valid
-   [x] Brute-force password
-   [x] Temukan HTTP 302
-   [x] Login
-   [x] Lab Solved
