# Bima Finance: cara pakai di iPhone

Isi folder ini (`index.html`, `manifest.webmanifest`, `sw.js`, `icons/`) harus di-upload
ke hosting HTTPS. Data keuangan TIDAK ikut ter-upload: data hanya tersimpan di perangkat.

## Opsi A: GitHub Pages (gratis, permanen)
1. Buat akun di github.com, lalu buat repository baru (mis. `bima-finance`).
2. Klik "Add file → Upload files", lalu upload SEMUA isi folder ini (termasuk folder `icons`).
3. Buka Settings → Pages → Source: "Deploy from a branch" → Branch `main` / root → Save.
4. Tunggu 1–2 menit. Alamatnya: https://USERNAME.github.io/bima-finance/

## Opsi B: Netlify Drop (paling cepat)
1. Buka https://app.netlify.com/drop lalu seret folder ini ke halaman itu.
2. Buat akun gratis/klaim situsnya supaya tidak terhapus.

## Pasang di iPhone
1. Buka alamat tadi di **Safari** (bukan Chrome).
2. Ketuk tombol Bagikan (kotak dengan panah ke atas) → **Tambah ke Layar Utama** → Tambah.
3. Buka Bima Finance dari ikon di Home Screen.
4. Ketuk Lainnya → Pengaturan → **Pulihkan / import JSON**, lalu pilih file backup kamu
   (simpan dulu file .json-nya di app Files / iCloud Drive).

## Penting
- Data di iPhone dan di laptop TERPISAH (tidak sinkron otomatis). Pindahkan pakai backup JSON.
- Rutin ketuk **Simpan backup** → "Simpan ke File" (iCloud Drive). Kalau app dihapus dari
  Home Screen, datanya ikut hilang.
- Setelah meng-update `index.html`, naikkan angka `VERSION` di `sw.js` supaya iPhone mengambil versi baru.
