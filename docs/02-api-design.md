# 2. Rancangan API: Pengajuan Pinjaman

Fitur yang saya pilih adalah pengajuan pinjaman. Nasabah mengirim pengajuan dari aplikasi, lalu bisa mengecek statusnya. Penilaian kredit, tanda tangan kontrak, dan pencairan tidak masuk cakupan API ini.

## Endpoint

| Method | Endpoint | Fungsi |
|---|---|---|
| `POST` | `/api/v1/loans/applications` | Mengirim pengajuan baru |
| `GET` | `/api/v1/loans/applications/{applicationId}` | Mengecek status pengajuan |

Formatnya JSON lewat HTTPS, dengan bearer token. Metode autentikasi final mengikuti standar bank.

## Contoh request

```http
POST /api/v1/loans/applications HTTP/1.1
Authorization: Bearer <access-token>
Content-Type: application/json
Idempotency-Key: 7c9b3a6e-3d11-4db5-a1f8-2a6f4d8b1001
X-Correlation-ID: 2d5f8a10-6f1c-4c87-a3f1-4b1e5c6d7e80
```

```json
{
  "productCode": "PERSONAL_LOAN",
  "requestedAmount": 10000000,
  "currency": "IDR",
  "tenorMonths": 12,
  "purpose": "Renovasi rumah",
  "consent": {
    "termsVersion": "2026-01",
    "privacyNoticeVersion": "2026-01"
  }
}
```

`customerId` sengaja tidak saya masukkan. Identitas nasabah diambil dari token, supaya tidak bisa diubah dari sisi aplikasi. Bagian `consent` mencatat versi syarat dan kebijakan privasi yang disetujui.

## Contoh response

Saya pakai `202 Accepted` karena pengajuan baru diterima untuk diproses, belum disetujui.

```json
{
  "applicationId": "LN-2026-000123",
  "status": "RECEIVED",
  "submittedAt": "2026-12-14T06:00:00Z",
  "statusUrl": "/api/v1/loans/applications/LN-2026-000123",
  "message": "Loan application received and queued for processing.",
  "correlationId": "2d5f8a10-6f1c-4c87-a3f1-4b1e5c6d7e80"
}
```

Status yang saya usulkan: `RECEIVED`, `PROCESSING`, `IN_REVIEW`, lalu `APPROVED` atau `REJECTED`. Ada juga `REQUIRES_ACTION` kalau nasabah perlu melengkapi data, dan `FAILED` untuk kegagalan yang tidak bisa dicoba lagi. Disetujui belum berarti dananya sudah cair.

## Idempotency

Contohnya, pengajuan sudah diterima server, tapi koneksi nasabah putus sebelum response sampai. Saat dicoba lagi, jangan sampai pengajuannya jadi dua.

- Aplikasi memakai key yang sama untuk percobaan ulang.
- Key dan data yang sama: server mengembalikan hasil sebelumnya.
- Key sama tapi data berbeda: server menolak dengan `409 Conflict`.
- Di database dipasang unique constraint, untuk berjaga kalau dua request datang bersamaan.

## Error

```json
{
  "error": {
    "code": "BUSINESS_RULE_VIOLATION",
    "message": "The requested tenor is not available for this product.",
    "details": [
      { "field": "tenorMonths", "issue": "Select a tenor supported by the selected product." }
    ],
    "correlationId": "2d5f8a10-6f1c-4c87-a3f1-4b1e5c6d7e80"
  }
}
```

| HTTP status | Kapan dipakai |
|---|---|
| `400` | JSON rusak, field wajib kosong, atau tipe data salah |
| `401` | Token tidak ada, salah, atau kedaluwarsa |
| `403` | Tidak punya hak akses |
| `404` | Pengajuan tidak ditemukan |
| `409` | Idempotency key dipakai untuk data berbeda, atau masih ada pengajuan aktif |
| `422` | Format benar tapi melanggar aturan produk, misalnya tenor tidak tersedia |
| `429` | Terlalu banyak request |
| `500` | Error tak terduga di server |
| `503` | Server belum bisa menerima dan menyimpan pengajuan |

Kalau pengajuan sudah tersimpan tapi sistem lain sedang mati, response-nya tetap `202`, bukan `503`. Prosesnya dicoba ulang di belakang. Pesan error juga tidak boleh menampilkan stack trace atau detail internal.

## Validasi

- Produk pinjaman harus aktif.
- Nominal lebih dari nol dan sesuai limit produk.
- Tenor harus termasuk yang disediakan produk.
- Versi consent sesuai dengan yang ditampilkan ke nasabah.
- Cek KYC, kredit, dan fraud dilakukan di backend, bukan percaya pada hasil dari aplikasi.

## Proses di belakang

1. API memvalidasi request dan memeriksa idempotency key.
2. Data pengajuan dan event outbox disimpan dalam satu transaksi.
3. Publisher mengirim event ke message queue.
4. Worker memanggil service terkait (KYC, penilaian kredit, atau LOS) lalu memperbarui status.
5. Kalau gagal sementara, dicoba lagi dengan jeda. Yang terus gagal masuk dead-letter queue untuk diperiksa.

Outbox dipakai supaya event tidak hilang kalau queue bermasalah tepat setelah data disimpan.

## Perlu dikonfirmasi

Sebelum implementasi, saya akan memastikan sistem mana pemilik data pengajuan, apakah ada LOS, kapan Core Banking dipakai, daftar produk dan limitnya, serta standar autentikasi dan keamanannya.
