# PortSwigger Lab: CSRF where token is duplicated in cookie

- **Kategori:** Cross-Site Request Forgery (CSRF)
- **Status:** Solved
- **Kesulitan:** Practitioner
- **Platform:** PortSwigger Web Security Academy

## Ringkasan

Lab ini menggunakan pola *double-submit cookie* yang tidak aman. Aplikasi membandingkan token CSRF pada cookie `csrf` dengan parameter `csrf` pada body request POST. Jika nilainya sama, request diterima. Karena aplikasi tidak mengikat token secara kuat ke sesi pengguna, pemeriksaan ini dapat dilewati apabila penyerang mampu menanam cookie yang nilainya diketahui ke browser korban.

Pada lab ini, parameter pencarian direfleksikan ke header `Set-Cookie`. Penanganan CRLF yang tidak aman memungkinkan header cookie tambahan disuntikkan.

> Teknik ini didemonstrasikan hanya dalam lab PortSwigger yang memang disediakan untuk latihan.

## Analisis request

Request perubahan email yang sah berisi token di dua tempat:
- Cookie request: `csrf=TOKEN`
- Parameter body: `csrf=TOKEN`

Pengujian melalui Burp Repeater menunjukkan:
- Nilai cookie dan body yang sama diterima.
- Jika salah satu nilainya berbeda, server merespons `400 Invalid CSRF token`.
- Nilai yang sama-sama diganti menjadi nilai yang diketahui penguji juga diterima di lingkungan lab.

Ini mengindikasikan validasi hanya memeriksa kesamaan kedua nilai, bukan keterikatan token ke sesi pengguna.

## Cookie injection

Request pencarian normal menghasilkan header `Set-Cookie` untuk istilah pencarian. Dengan menyisipkan CRLF pada parameter pencarian, respons lab dapat menghasilkan cookie tambahan dengan nilai yang diketahui.

Payload pengujian menggunakan karakter CRLF yang di-URL-encode (`%0d%0a`) untuk memulai header baru, lalu menambahkan cookie `csrf` bernilai `fake` dengan atribut `SameSite=None`. Response Repeater yang berhasil menampilkan header setara dengan:

```http
Set-Cookie: csrf=fake; SameSite=None; Secure; HttpOnly
```

Urutan atribut dapat berbeda. `SameSite=None` diperlukan untuk konteks lintas situs dalam PoC ini, dan browser modern mensyaratkan `Secure` untuk cookie tersebut.

## Langkah penyelesaian

1. Login ke lab menggunakan kredensial yang disediakan PortSwigger (`wiener:peter`).
2. Kirim form **Update email**, lalu temukan `POST /my-account/change-email` di Burp Proxy → HTTP history.
3. Kirim request ke Repeater dan bandingkan token CSRF pada cookie dengan token di body.
4. Uji nilai yang cocok dan berbeda untuk memahami validasi server.
5. Kirim request pencarian ke Repeater dan amati bahwa istilah pencarian direfleksikan pada header `Set-Cookie`.
6. Uji injeksi CRLF dan pastikan respons memuat cookie `csrf=fake` dengan `SameSite=None`.
7. Buat HTML PoC di Exploit Server: form POST menuju endpoint perubahan email, dengan parameter CSRF bernilai `fake`; picu pengiriman form setelah browser memuat URL pencarian yang menyuntikkan cookie.
8. Ganti hostname target dengan hostname **instance lab yang sedang aktif** pada semua URL dalam PoC. Gunakan email yang berbeda dari email akun yang sedang digunakan.
9. Klik **Store**, lalu **Deliver exploit to victim**.
10. Verifikasi status lab berubah menjadi **Solved**.

## Konsep PoC (struktur)

PoC terdiri dari dua bagian:
- Form tersembunyi yang mengirim alamat email baru dan token `csrf=fake` ke endpoint perubahan email.
- Elemen gambar yang memuat endpoint pencarian dengan payload cookie injection; event `onerror` digunakan untuk mengirim form.

Jangan gunakan hostname instance sementara secara permanen dalam dokumentasi. Ganti placeholder dengan hostname lab aktif setiap kali instance dibuat ulang.

## Troubleshooting

### Hostname lab berubah

Penyebab kegagalan pada percobaan awal adalah URL PoC masih menunjuk ke hostname lab lama. Setelah hostname pada URL target dan URL injeksi disesuaikan dengan instance aktif, lab berhasil diselesaikan.

**Pelajaran:** setiap kali instance lab dibuat ulang, periksa hostname di address bar dan perbarui semua URL pada PoC.

### Error “Stream failed to close correctly”

Error ini muncul saat membuka **View exploit** di Burp Browser. Error tersebut sendiri bukan bukti bahwa validasi CSRF gagal. Dalam percobaan ini, penyebab yang akhirnya ditemukan adalah hostname target yang tidak sesuai dengan instance lab aktif.

### Memverifikasi hasil

Respons Repeater yang mengandung header cookie yang diharapkan membuktikan injeksi berhasil pada request pengujian, tetapi tidak membuktikan cookie sudah diterima browser korban. Gunakan HTTP history untuk memeriksa request GET injeksi dan POST perubahan email.

## Penyebab kerentanan

- Token CSRF hanya dibandingkan dengan cookie yang dapat dipengaruhi penyerang.
- Token tidak terikat kuat ke sesi pengguna.
- Input pencarian direfleksikan ke header HTTP tanpa penanganan CR/LF yang aman.

## Rekomendasi mitigasi

1. Gunakan token CSRF yang tidak dapat diprediksi dan terikat pada sesi pengguna di sisi server.
2. Hindari pola *double-submit cookie* tanpa pengikatan yang kuat; pertimbangkan validasi server-side atau token yang ditandatangani secara kriptografis.
3. Tolak atau encode karakter CR dan LF pada data yang digunakan untuk membentuk header HTTP.
4. Atur cookie sesi dengan atribut yang sesuai, termasuk `Secure`, `HttpOnly`, dan `SameSite`. Atribut cookie adalah pertahanan tambahan, bukan pengganti validasi CSRF yang benar.
5. Pertimbangkan validasi header `Origin` sebagai lapisan pertahanan tambahan.

## Tools dan teknik

- Burp Suite Proxy dan Repeater
- HTTP History
- CRLF / HTTP response header injection
- Manipulasi header `Set-Cookie`
- HTML proof of concept
- PortSwigger Exploit Server

## Status pembelajaran

- **Hasil:** Solved
- **Konsep:** double-submit cookie yang tidak aman, CRLF injection, cookie lintas situs, dan troubleshooting hostname.
- **Catatan:** jangan menganggap hostname instance sementara sebagai nilai permanen.
