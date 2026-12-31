---
title: Deploy Aplikasi Vue 3 + Vite ke GitHub Pages
date: 2026-12-31
author: fwtr007
published: true
tags: ['Tutorial', 'Vue', 'Vite', 'GitHub Pages', 'Deploy']
series: false
cover_image: ./images/deploy-aplikasi-vue-3-vite-ke-github-pages/cover.png
canonical_url: false
description: 'Cara deploy aplikasi Vue 3 + Vite ke GitHub Pages gratis: atur base di vite.config, build otomatis dengan GitHub Actions, dan atasi blank page serta 404.'
---

Aplikasi Vue kamu sudah jalan di `localhost`, tapi belum bisa dibuka orang lain? GitHub Pages bisa jadi hosting gratisnya: cukup repository publik, tanpa kartu kredit, dan sudah termasuk HTTPS. Artikel ini memandu deploy aplikasi Vue 3 yang dibuat dengan Vite, termasuk dua jebakan yang paling sering membuat pemula mentok: halaman blank dan aset 404.

## Kenapa hasil build, bukan source code

GitHub Pages hanya melayani file statis (HTML, CSS, JavaScript). Browser tidak bisa menjalankan file `.vue`, jadi yang dideploy adalah hasil `npm run build`, yaitu folder `dist`. Setiap kali kode berubah, build harus dijalankan lagi — di artikel ini proses itu diotomatiskan dengan GitHub Actions supaya cukup `git push`.

## Langkah 1: Atur `base` di vite.config

Ini langkah yang paling sering terlewat. Kalau repository kamu bernama `nama-repo`, alamat websitenya berbentuk `https://username.github.io/nama-repo/`, jadi Vite harus tahu aplikasi tinggal di subfolder itu:

```js
// vite.config.js
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  base: '/nama-repo/',
})
```

Ganti `nama-repo` dengan nama repository kamu persis, termasuk huruf besar/kecilnya. Pengecualian: kalau repository bernama `username.github.io` atau kamu memakai custom domain, `base` cukup `'/'` (atau tidak perlu ditulis sama sekali).

Kalau `base` salah, gejalanya khas: halaman terbuka tapi blank, dan di Console browser muncul error 404 untuk file JavaScript/CSS. Itu bukan error Vue — browser mencari aset di alamat yang salah.

## Langkah 2: Push project ke GitHub

Pastikan folder `dist` dan `node_modules` tidak ikut ter-commit (keduanya sudah ada di `.gitignore` bawaan Vite). Yang di-push adalah source code-nya saja; folder `dist` akan dibuat ulang oleh GitHub Actions.

## Langkah 3: Buat workflow GitHub Actions

Buat file `.github/workflows/deploy.yml` di repository kamu:

```yaml
name: Deploy ke GitHub Pages

on:
  push:
    branches: [main]

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-pages-artifact@v3
        with:
          path: dist
      - id: deployment
        uses: actions/deploy-pages@v4
```

## Langkah 4: Aktifkan GitHub Pages dari Actions

Di repository kamu, buka **Settings → Pages**, lalu pada bagian **Build and deployment** pilih Source: **GitHub Actions**. Setelah itu, setiap push ke branch `main` akan otomatis build dan deploy. Alamat website muncul di Settings → Pages dan di tab **Actions** setelah workflow selesai, biasanya dalam satu-dua menit.

## Jebakan Vue Router: refresh malah 404

Kalau aplikasi kamu memakai Vue Router mode history (`createWebHistory`), membuka halaman utama aman, tapi me-refresh di route seperti `/tentang` akan menghasilkan 404 — GitHub Pages mencari file bernama `tentang` yang memang tidak ada.

Dua cara mengatasinya:

1. Pakai `createWebHashHistory()`. Alamat jadi berbentuk `/#/tentang`, tapi refresh selalu aman. Paling sederhana untuk portofolio dan demo.
2. Salin `index.html` menjadi `404.html` setelah build, supaya GitHub Pages menyajikan aplikasi kamu untuk route yang tidak dikenal. Tambahkan langkah ini di workflow setelah `npm run build`:

```yaml
      - run: cp dist/index.html dist/404.html
```

## Troubleshooting cepat

- **Blank page, aset 404 di Console** — `base` di `vite.config.js` tidak sama dengan nama repository. Periksa lagi langkah 1.
- **Workflow gagal di `npm ci`** — biasanya `package-lock.json` belum ter-commit. Commit file itu, atau ganti perintahnya jadi `npm install`.
- **Perubahan tidak muncul** — cek tab Actions, pastikan workflow run terakhir hijau, lalu refresh dengan membersihkan cache.
- **Gambar dari folder `public` tidak tampil** — panggil dengan path yang menghormati `base`, misalnya lewat `import.meta.env.BASE_URL`, bukan path absolut `/gambar.png` mentah.

## Kesimpulan

Deploy Vue ke GitHub Pages pada dasarnya tiga hal: atur `base`, build folder `dist`, dan biarkan GitHub Actions mengulanginya setiap push. Setelah online, alamatnya bisa kamu taruh di README repository dan CV.

Kalau kamu baru pertama kali memakai GitHub Pages dan ingin versi paling dasarnya untuk website HTML statis, saya pernah menulis panduan [deploy website gratis dengan GitHub Pages](https://kulikgithub.my.id/cara-deploy-website-gratis-github-pages/) di KulikGithub, blog tutorial GitHub bahasa Indonesia yang saya kelola.
