# E-Surat — Rilis

Repo ini menyimpan paket rilis **E-Surat** (aplikasi surat sekolah, Laravel)
untuk updater di dalam aplikasi.

- Updater memeriksa rilis terbaru di:
  `https://api.github.com/repos/bg-dw/e-surat-releases/releases/latest`
- Setiap rilis berisi satu file `e-surat-vX.Y.Z.zip`: kode aplikasi +
  `vendor/` + aset hasil build (`public/build`) + `version.json`.
- Kode sumber: https://github.com/bg-dw/e-surat
