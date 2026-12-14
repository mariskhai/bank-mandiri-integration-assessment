# 1. Penjelasan Diagram

## Gambaran umum

PT XYZ ingin menambahkan fitur pinjaman online di aplikasi mobile mereka. Di diagram saya melihat tiga service berbasis Spring, Service Worker, SOA, Core Banking System, OpenAPI 3.1, Kibana, dan Jenkins.

Tidak ada panah yang menghubungkan komponen-komponen itu, jadi urutan komunikasinya tidak bisa dipastikan dari gambar saja. Penjelasan di bawah saya buat berdasarkan fungsi umum masing-masing komponen.

## Komponen

| Komponen | Pemahaman saya |
|---|---|
| Service Spring (kotak di kiri) | Tiga pasang logo Spring dan ikon panah melingkar. Saya membacanya sebagai service backend, misalnya microservice Spring Boot. Dari gambar belum jelas apakah ini tiga service berbeda atau tiga instance dari service yang sama. Ikon panah melingkarnya juga tidak diberi keterangan. |
| Service Worker | Saya membacanya sebagai worker di backend untuk proses yang jalan di belakang, supaya nasabah tidak perlu menunggu proses yang lama. Istilah ini juga dipakai di web/PWA untuk hal yang berbeda, jadi perlu dikonfirmasi. |
| SOA | Lapisan service yang menghubungkan antar sistem, sehingga satu aplikasi tidak perlu tahu detail internal aplikasi lain. |
| Core Banking System | Sistem utama bank untuk data dan transaksi perbankan. |
| OpenAPI 3.1 | Standar untuk mendokumentasikan API: endpoint, request, response, dan status code. |
| Kibana | Untuk mencari dan memantau log, berguna saat menelusuri error. |
| Jenkins | Untuk build, test, dan deploy secara otomatis. |

## Kalau diterapkan ke fitur pinjaman

Aplikasi mobile-nya sendiri tidak digambar di diagram, tapi disebut di soal. Menurut saya alurnya seperti ini:

1. Nasabah mengisi form pengajuan di aplikasi.
2. Aplikasi mengirim data lewat HTTPS ke API gateway.
3. Gateway memeriksa login dan membatasi jumlah request, lalu meneruskannya ke API pengajuan pinjaman (service Spring).
4. API memvalidasi data dan memastikan pengajuan yang sama belum pernah masuk.
5. Data pengajuan disimpan bersama event "perlu diproses" dalam satu transaksi database.
6. Event dikirim ke queue, lalu worker melanjutkan prosesnya, misalnya cek KYC, penilaian kredit, atau meneruskan ke Loan Origination System (LOS).
7. Status pengajuan diperbarui, dan nasabah bisa mengeceknya lewat API status.

Saya tidak berasumsi setiap pengajuan langsung masuk ke Core Banking. Bisa saja pengajuan diproses dulu di LOS, dan Core Banking baru dipakai saat pinjaman dibukukan atau dicairkan. Ini perlu dipastikan ke pemilik sistemnya.

## Hal yang perlu diperhatikan

- Aplikasi mobile tidak boleh terhubung langsung ke Core Banking.
- Nasabah bisa saja menekan Submit dua kali, jadi perlu idempotency key.
- Kalau sistem lain sedang mati, pengajuan yang sudah tersimpan harus tetap ada dan diproses ulang.
- Worker harus aman kalau menerima pesan yang sama dua kali.
- Setiap request membawa correlation ID supaya gampang dilacak. Token dan data pribadi yang tidak perlu jangan sampai masuk log.
