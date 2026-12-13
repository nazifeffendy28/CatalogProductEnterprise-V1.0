# Week 12 — Login dan Proteksi API dengan JWT

## Question 1: Mengapa JWT lebih baik daripada session-based authentication?

JWT bersifat **stateless**: semua informasi yang dibutuhkan untuk memverifikasi identitas (subject, waktu terbit, expiry) ada di dalam token dan dilindungi signature. Server cukup memeriksa signature dengan secret key, tanpa menyimpan data sesi di memori atau database. Akibatnya:

- Backend mudah di-*scale* horizontal: request boleh diterima instance server mana pun tanpa perlu *sticky session* atau penyimpanan sesi bersama (Redis, dsb.).
- Cocok untuk REST API yang dipakai frontend terpisah (origin berbeda) maupun aplikasi mobile, karena token dikirim lewat header `Authorization: Bearer ...`, bukan cookie sesi.
- Karena tidak bergantung pada cookie otomatis, risiko CSRF lebih kecil (di lab ini CSRF dinonaktifkan dan `SessionCreationPolicy.STATELESS`).

Catatan: "lebih baik" tergantung kebutuhan. Kelemahannya, JWT sulit dicabut sebelum expiry (lihat Question 5), sedangkan session bisa langsung dihapus di server.

## Question 2: Mengapa secret key harus disimpan di environment variable, bukan di application.properties?

`application.properties` ikut di-*commit* ke Git. Jika secret ditulis di sana, siapa pun yang bisa membaca repository (teman sekelas, repo publik, riwayat commit lama) dapat membuat JWT palsu yang dianggap sah oleh server, misalnya token dengan subject `admin`. Dengan `app.jwt.secret=${JWT_SECRET}`, file properties hanya menyebut **nama** konfigurasi, sedangkan **nilainya** diambil dari environment mesin yang menjalankan aplikasi. Keuntungannya:

- Secret tidak pernah masuk repository maupun riwayat Git.
- Setiap environment (laptop dev, staging, produksi) bisa memakai secret berbeda tanpa mengubah kode.
- Secret bisa diganti (rotasi) tanpa commit dan build ulang.

Base64 pada secret hanya encoding, bukan enkripsi, jadi tetap harus dirahasiakan.

## Question 3: Mengapa JwtAuthenticationFilter harus berjalan sebelum UsernamePasswordAuthenticationFilter?

Spring Security memeriksa aturan otorisasi (`/api/products/**` → `authenticated()`) berdasarkan `Authentication` yang ada di `SecurityContext`. `JwtAuthenticationFilter` adalah tempat token Bearer dibaca, divalidasi, lalu identitas pengguna disimpan ke `SecurityContext`. Karena itu filter ini harus jalan **lebih awal** di rantai filter, sebelum filter autentikasi bawaan dan sebelum pengecekan otorisasi. Jika dipasang belakangan, Spring akan menganggap request masih anonim dan menolaknya dengan `401`, padahal token yang dikirim valid. `UsernamePasswordAuthenticationFilter` dipakai sebagai titik acuan posisi karena itulah filter autentikasi standar (form login); dengan `addFilterBefore`, autentikasi JWT dipastikan sudah selesai sebelum mekanisme autentikasi lain dan aturan akses dijalankan.

## Question 4: Mengapa endpoint `/api/auth/**` harus public, sedangkan `/api/products/**` harus authenticated?

`/api/auth/login` adalah tempat pengguna **mendapatkan** token. Jika endpoint ini juga mewajibkan token, pengguna tidak akan pernah bisa login (masalah ayam-dan-telur), sehingga harus `permitAll()`. Endpoint ini sendiri sudah memeriksa username dan password sebelum menerbitkan token.

`/api/products/**` berisi data dan operasi bisnis (GET, POST, PUT, DELETE produk). Operasi ini hanya boleh dilakukan pengguna yang sudah terbukti identitasnya, sehingga diwajibkan `authenticated()`. Tanpa token yang valid, server membalas `401 Unauthorized`, seperti yang dibuktikan di screenshot Postman.

## Question 5: Mengapa token yang sudah dikirim dari browser masih valid setelah logout di frontend?

Logout di frontend hanya menjalankan `localStorage.removeItem('jwtToken')`, yaitu menghapus salinan token **di browser**. Server tidak menyimpan daftar token atau sesi apa pun (stateless); server hanya memeriksa signature dan `exp` di dalam token. Jadi jika token tersebut sudah tersalin di tempat lain (Postman, log, atau dicuri lewat XSS), token itu tetap diterima server sampai waktu kedaluwarsanya habis (24 jam di lab ini).

Untuk benar-benar mencabut token diperlukan mekanisme di server, misalnya: masa berlaku access token yang pendek ditambah refresh token, daftar hitam (*blacklist/denylist*) token di server, atau mengganti secret key (yang membatalkan semua token sekaligus).
