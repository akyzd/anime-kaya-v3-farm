# Toko Digital Abi K

Website toko digital sendiri — pengganti jualan numpang di marketplace.
Pola: pembeli pilih produk di web → pesan masuk WhatsApp → bayar transfer →
produk dikirim setelah pembayaran terkonfirmasi. Tanpa fee marketplace,
tanpa langganan, tanpa payment gateway.

## Isi

- `index.html` — halaman utama (hero, 2 produk, cara beli, FAQ)
- `style.css` — stylesheet, mobile-first, tanpa dependensi eksternal
  (tanpa Google Fonts, tanpa CDN — biar ringan dan bisa dibuka offline)

## Produk (harga saat dibuat, 10 Des 2026)

| Produk | Harga | Coret |
|---|---|---|
| Paket Skill Kreator YouTube (5 skill) | Rp39.000 | Rp99.000 |
| Motion Grafis Kit | Rp29.000 | Rp99.000 |

Harga di Lynk.id saat ini sama. Kalau harga di Lynk berubah, ubah juga di sini.

## TODO sebelum dipakai jualan

1. **Nomor WhatsApp** — sudah diisi nomor asli (628137779985) di tombol
   "Beli via WhatsApp" (2 tempat di `index.html`).
2. **Cek tautan produk** — pastikan deskripsi produk masih cocok dengan
   listing Lynk.id terbaru sebelum diumumkan.

## Menjalankan lokal

Buka `index.html` langsung di browser, atau jalankan server statis:

```bash
cd toko-digital-abi
python3 -m http.server 8000
# buka http://localhost:8000
```

## Deploy

Opsi paling gampang (gratis):

- **GitHub Pages** — push repo ini ke GitHub, aktifkan Pages di
  Settings → Pages → Branch `main` → folder `/ (root)`.
- **Netlify / Vercel** — drag folder ini ke dashboard mereka.

Setelah deploy, pasang domain sendiri kalau sudah ada (misal
`toko.abikyzd.id` atau sejenisnya) lewat pengaturan DNS di layanan
domain + Pages/Netlify/Vercel.
