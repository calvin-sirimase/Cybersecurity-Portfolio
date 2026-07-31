# Username Enumeration via Account Lock

## Lab Information

- **Platform:** PortSwigger Web Security Academy
- **Category:** Authentication Vulnerabilities
- **Lab:** Username Enumeration via Account Lock
- **Difficulty:** Apprentice
- **Status:** ✅ Solved

---

# Objective

Tujuan dari lab ini adalah:

1. Menemukan username yang valid menggunakan mekanisme **Account Lock**.
2. Menemukan password yang benar menggunakan username tersebut.
3. Login sebagai user yang valid.

---

# Skills Learned

- Authentication Testing
- Username Enumeration
- Account Lock Enumeration
- Burp Suite Intruder
- Cluster Bomb Attack
- Sniper Attack
- Response Analysis

---

# Tools Used

| Tool | Purpose |
|-------|----------|
| Burp Suite Professional | Intercept dan memodifikasi HTTP Request |
| Burp Intruder | Melakukan brute force secara otomatis |
| Browser | Mengakses aplikasi web |

---

# Lab Scenario

Website memiliki fitur proteksi:

- Setelah beberapa kali login gagal menggunakan **username yang valid**, akun akan dikunci sementara.
- Username yang tidak valid **tidak akan pernah masuk ke mekanisme account lock**.

Perbedaan perilaku inilah yang dimanfaatkan untuk menemukan username yang benar.

---

# Step 1 - Intercept Login Request

Masukkan sembarang username dan password.

Contoh:

```

username=test
password=test

```

Aktifkan Burp Proxy kemudian klik **Login**.

Request akan terlihat seperti berikut:

```

POST /login HTTP/2

username=test&password=test

```

Kirim request ke:

```

Intruder

```

---

---

# Step 2 - Menentukan Batas Account Lock

Sebelum melakukan Username Enumeration menggunakan Intruder, kita perlu mengetahui berapa kali aplikasi mengizinkan percobaan login gagal sebelum akun dikunci.

## Mengapa perlu dilakukan?

Karena setiap aplikasi memiliki kebijakan yang berbeda.

Contoh:

- 3 kali gagal
- 5 kali gagal
- 10 kali gagal

Jika kita tidak mengetahui batas tersebut, kita tidak tahu berapa banyak request yang harus dikirim oleh Intruder.

---

## Menggunakan Burp Repeater

Kirim request login ke:

```

Repeater

```

Gunakan username yang diketahui valid (pada lab biasanya dapat dicoba dengan contoh yang diberikan atau melalui observasi).

Klik:

```

Send

```

berulang kali menggunakan password yang salah.

Contoh:

Request 1

```

Invalid username or password

```

Request 2

```

Invalid username or password

```

Request 3

```

Invalid username or password

```

Request 4

```

Invalid username or password

```

Request 5

```

You have made too many incorrect login attempts.

```

Dari hasil tersebut dapat disimpulkan bahwa mekanisme Account Lock aktif setelah beberapa kali percobaan login gagal.

Nilai inilah yang nantinya digunakan sebagai acuan saat mengatur jumlah request pada Burp Intruder.

---

# Step 2 (1) - Enumerasi Username

## Tujuan

Menemukan username yang valid.

---

## Mengapa menggunakan Cluster Bomb?

Karena kita membutuhkan:

- satu payload untuk username
- satu payload kedua yang mengirim request berulang

Payload kedua digunakan agar setiap username dicoba beberapa kali hingga mencapai batas **Account Lock**.

Alur sederhananya:

```

username1 -> request 1
username1 -> request 2
username1 -> request 3
username1 -> request 4
username1 -> request 5

username2 -> request 1
...

```

Dengan cara ini setiap username memperoleh kesempatan mencapai batas lock.

---

## Intruder Configuration

Attack Type

```

Cluster Bomb

```

Position 1

```

username

```

Payload:

Gunakan daftar username.

Contoh:

```

carlos
admin
administrator
user
guest
mysql
root
...

```

---

Position 2

```

password

```

Gunakan:

```

Null Payload

```

Generate:

```

5 payload

```

Artinya setiap username akan dikirim sebanyak lima kali.

---

## Hasil

Perhatikan kolom:

```

Length

```

atau isi Response.

Mayoritas username menghasilkan ukuran response normal.

Namun terdapat satu username yang menghasilkan response berbeda.

Contoh:

```

username = as

```

Hal ini menunjukkan bahwa username tersebut telah mencapai batas login gagal sehingga account berhasil dikunci.

Berarti:

```

Username Valid = as

```

---

## Screenshot

![Username Enumeration](images/un-enum.png)

---

## Hasil Enumeration

![Username Found](images/un-enum-found.png)

---

# Mengapa Account Lock Bisa Digunakan?

Server hanya menghitung percobaan login terhadap username yang benar.

Misalnya:

```

admin + password salah

```

Counter:

```

1
2
3
4
5

```

Kemudian server mengembalikan:

```

Account Locked

```

Sedangkan:

```

abcdef + password salah

```

Tidak memiliki akun.

Server tidak pernah menaikkan counter sehingga respon selalu sama.

Perbedaan perilaku inilah yang dimanfaatkan untuk melakukan Username Enumeration.

---

# Step 3 - Enumerasi Password

Setelah username diketahui:

```

as

```

Lakukan brute force password.

---

## Mengapa menggunakan Sniper?

Sekarang hanya password yang berubah.

Username sudah diketahui.

Karena hanya ada satu parameter yang berubah, maka **Sniper Attack** adalah pilihan paling sederhana dan efisien.

---

## Intruder Configuration

Attack Type

```

Sniper

```

Payload Position

```

password

```

Username:

```

as

```

Payload:

Gunakan daftar password.

Contoh:

```

password
123456
12345678
qwerty
dragon
pass
...

```

---

## Jalankan Attack

Klik:

```

Start Attack

```

---

## Analisis Response

Mayoritas response memiliki ukuran yang sama.

Salah satu password menghasilkan response berbeda.

Contoh:

```

Password = pass

```

Hal tersebut menunjukkan login berhasil.

---

## Screenshot

![Password Enumeration](images/pw-enum.png)

---

## Password Ditemukan

![Password Found](images/pw-enum-found.png)

---

# Step 4 - Login

Gunakan credential yang ditemukan.

```

Username

as

Password

pass

```

Login berhasil.

---

## Screenshot

![Lab Solved](images/congratulations.png)

---

# Credential

| Username | Password |
|----------|----------|
| as | pass |

---

# Ringkasan Attack Flow

```

Intercept Login

↓

Send to Intruder

↓

Cluster Bomb

↓

Username Enumeration

↓

Valid Username Found

↓

Sniper Attack

↓

Password Enumeration

↓

Login Success

↓

Lab Solved

```

---

# Kenapa Memilih Attack Type Tersebut?

## Cluster Bomb

Digunakan ketika terdapat lebih dari satu payload.

Pada lab ini:

- Payload 1 = Username List
- Payload 2 = Null Payload (5 request)

Tujuannya agar setiap username memperoleh beberapa percobaan login hingga mencapai mekanisme account lock.

---

## Sniper

Digunakan ketika hanya satu parameter yang berubah.

Pada tahap ini:

```

username = tetap

password = berubah

```

Karena hanya password yang diuji, Sniper merupakan metode yang paling efisien.

---

# Vulnerability

Aplikasi membocorkan informasi melalui mekanisme **Account Lock**.

Walaupun pesan error terlihat sama, perilaku server berbeda antara:

- Username valid
- Username tidak valid

Perbedaan tersebut memungkinkan attacker melakukan Username Enumeration.

---

# Dampak

Apabila username berhasil diketahui, attacker dapat:

- Mengurangi ruang brute force password.
- Melakukan password spraying.
- Melakukan credential stuffing.
- Mempermudah serangan terhadap akun tertentu.

---

# Mitigation

Developer sebaiknya:

- Menggunakan response yang identik untuk seluruh kegagalan login.
- Menghindari perbedaan perilaku berdasarkan valid atau tidaknya username.
- Menerapkan rate limiting.
- Menambahkan CAPTCHA.
- Menggunakan MFA.
- Mencatat aktivitas login yang mencurigakan.

---

# Key Takeaways

- Tidak semua Username Enumeration berasal dari error message.
- Mekanisme Account Lock juga dapat menjadi sumber kebocoran informasi.
- Cluster Bomb sangat cocok ketika membutuhkan dua payload yang bekerja bersamaan.
- Sniper digunakan ketika hanya satu parameter yang diuji.
- Selalu analisis **Response Length**, **Status Code**, dan **Response Body**, karena ketiganya dapat menjadi indikator adanya kelemahan autentikasi.
