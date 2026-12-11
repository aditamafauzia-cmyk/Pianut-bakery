# Pianut Bakery — Website B2B

Situs statis (HTML/CSS/JS), tanpa build step.

## Struktur
- `index.html` — seluruh halaman
- `images/` — foto produk asli (burger-bun, hotdog, bun-pandan, hotdog-pandan)
- `vercel.json`, `package.json`, `robots.txt`, `sitemap.xml`

## Mengubah data
Nomor WhatsApp: cari `var NUM=` di bagian `<script>` di `index.html` (format 62...).
Harga dan teks produk: edit langsung di `index.html` (cari `class="card product"`).

## Deploy ke Vercel
1. Upload folder ini ke GitHub, atau jalankan `npx vercel` di folder ini.
2. Vercel: Add New > Project > import repo. Framework Preset: **Other**. Build Command dan Output Directory dikosongkan.
3. Deploy.
4. Settings > Domains > tambahkan `pianutbakery.com` dan `www.pianutbakery.com`, lalu atur DNS sesuai petunjuk Vercel.
