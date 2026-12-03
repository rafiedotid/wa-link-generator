# WA Link Generator

🌐 **Coba langsung: https://rafiedotid.github.io/wa-link-generator/**

Buat link WhatsApp (`wa.me`) dengan pesan otomatis. Ketik nomor (08xx, 62xx, atau +62) dan pesan — link langsung jadi, tinggal salin atau buka di WhatsApp.

## Cara pakai

1. Isi **Nomor WhatsApp** — boleh `081234567890`, `6281234567890`, atau `+62 812-3456-7890`.
2. Isi **Pesan otomatis** (opsional) — pesan yang langsung terisi saat pelanggan membuka chat.
3. Klik **Salin Link** atau **Buka di WhatsApp**.

## Contoh

Nomor `081234567890` + pesan `Halo, saya mau tanya stok produknya.` menjadi:

```
https://wa.me/6281234567890?text=Halo%2C%20saya%20mau%20tanya%20stok%20produknya.
```

## Fitur

- Normalisasi nomor otomatis: `08xx` diubah ke `62xx`, spasi/tanda hubung/plus dibersihkan.
- Validasi nomor Indonesia (awalan 62, 9–15 digit) dengan pesan error yang jelas.
- Pesan otomatis di-encode sesuai standar URL.
- Contoh cepat: Tanya stok, Order produk, Tanpa pesan.
- Tanpa server, tanpa daftar — semua diproses di browser.

## Lisensi

MIT — bebas dipakai, diubah, dan dibagikan.

Dibuat oleh [rafiedotid](https://github.com/rafiedotid), sponsored by [Mirai Pedia](https://mirai-pedia.com).
