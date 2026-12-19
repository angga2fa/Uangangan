# Panduan Hosting Catatan di Cloudflare Pages

Aplikasi **Catatan** sudah siap penuh untuk di-hosting di **Cloudflare Pages**, lengkap dengan **Cloudflare Pages Functions** (`functions/api/scan-receipt.ts` & `functions/api/health.ts`), routing fungsi (`public/_routes.json`), header keamanan & cache (`public/_headers`), fallback SPA (`public/_redirects`), versi Node (`.node-version`), dan `wrangler.jsonc`.

---

## 1. Deploy ke Cloudflare Pages (Connect to Git — Direkomendasikan)

1. Push seluruh kode sumber proyek ini (termasuk folder `functions/`, `shared/`, `src/`, `public/`, `wrangler.jsonc`, `.node-version`, `package.json`, `vite.config.ts`) ke repository GitHub atau GitLab.
2. Buka **Cloudflare Dashboard** → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Pilih repository Anda, lalu isi pengaturan build:
   - **Framework preset**: `Vite` (atau `None`)
   - **Build command**: `npm run build`
   - **Build output directory**: `dist`
   - *(Opsional)* Environment variable `NODE_VERSION` = `22` (sudah otomatis terbaca dari file `.node-version`).
4. Setelah deploy pertama selesai, buka proyek Anda di **Settings → Variables and Secrets → Add**:
   - **Type**: `Secret`
   - **Variable name**: `GEMINI_API_KEY`
   - **Value**: API key Gemini Anda dari `https://aistudio.google.com/apikey`
5. Lakukan **Retry deployment / Redeploy** agar `GEMINI_API_KEY` aktif pada fitur Scan Struk.

---

## 2. Deploy via Wrangler CLI (Dari Terminal / Laptop)

1. Jalankan:
   ```bash
   npm install
   npm run deploy:cf
   ```
   Perintah ini otomatis menjalankan `npm run build` lalu `npx wrangler pages deploy dist` (mengunggah folder `dist/` sekaligus folder `functions/`).
2. Pasang secret API key Gemini:
   ```bash
   npx wrangler pages secret put GEMINI_API_KEY
   ```

> Catatan: Jika Anda mengunggah manual lewat **Direct Upload** (`Upload assets`) hanya dengan folder `dist/`, Cloudflare tidak menyertakan folder `functions/`. Semua fitur pencatatan tetap berjalan normal, kecuali **Scan Struk Pembelian** membutuhkan Git atau Wrangler agar endpoint `/api/scan-receipt` ikut terpasang.

---

## 3. Pengaturan Wajib Firebase (`catatan-angga`)

Agar **Masuk dengan Google** dan penyimpanan Cloud berjalan di domain Cloudflare Pages Anda:
1. Buka **Firebase Console** → project `catatan-angga`.
2. Di **Authentication → Sign-in method**, pastikan provider **Google** sudah aktif.
3. Di **Authentication → Settings → Authorized domains**, klik **Add domain** lalu masukkan domain Anda (misalnya `catatan.pages.dev` atau custom domain).
4. Di **Firestore Database → Rules**, pastikan isi `firestore.rules` terbaru sudah dipublikasikan (wajib jika menggunakan unggah gambar **Custom Logo**).

---

## 4. Verifikasi Setelah Deploy

- Buka `https://<domain-anda>/api/health` → harus menampilkan `{"ok":true,"platform":"cloudflare-pages"}`.
- Buka halaman utama → login Google atau masuk Mode Tamu, coba muat ulang halaman di tab mana pun (SPA fallback aktif), dan uji fitur **Scan Struk**.
