Welcome to the api-doc-writing-samples wiki!

## Pendahuluan
> Apa itu Stripe? (fintech untuk transaksi online).
> Apa itu Stripe API? Apakah REST API?
> Use case singkat: integrasi pembayaran untuk toko online.

## Koneksi (Base URL)
> Tulis base URL Stripe API.
> Instruksikan pembaca untuk mendaftar akun Stripe agar mendapatkan akses penuh (termasuk test keys).

## Autentikasi
> Jelaskan cara mendapatkan API key (menu Developers → API keys).
> Tunjukkan contoh Bearer token pada header Authorization: Bearer <SECRET_KEY>.
> Sebutkan opsi keamanan lain (mis. restricted keys) bila relevan.

## Requests & Responses
> Jelaskan metode yang digunakan (GET/POST/PUT/DELETE).
> Cantumkan contoh request (endpoint + parameter).
> Jelaskan response: format (JSON), struktur field, dan status code umum (200, 400, 401, 404, 500).

## Fungsionalitas Inti (Pilih 1 dulu)
> Mulai dari satu fitur—contoh: Retrieve Balance.
> Jelaskan apa yang dilakukan fitur ini, kapan digunakan, dan endpoint-nya.
`Operasi: GET`
`Endpoint: /v1/balance`
response code `200: OK`

`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "myr",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "myr",
            "source_types": {
                "card": 0
            }
        }
    ],
    "refund_and_dispute_prefunding": {
        "available": [
            {
                "amount": 0,
                "currency": "myr"
            }
        ],
        "pending": [
            {
                "amount": 0,
                "currency": "myr"
            }
        ]
    }
}`

## Tipe Parameters:
Jelaskan secara singkat apa fungsi parameter ini dan kapan perlu dipakai.
Mandatory→ parameter wajib diisi agar request berhasil.
Optional → boleh dikosongkan atau diabaikan.




