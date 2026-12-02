# Deploy halaman unkernel ke Vercel

Cabang `vercel` = rilis upstream `v0.3.0-261130-3ef745b` + 3 perubahan deploy:
`web/vercel.json`, `engines`/`packageManager` di `web/package.json`, dan file ini.

Kernel dan image distro **tidak** ikut di-host. Saat build, halaman memakai
rilis GitHub upstream lewat mirror `mirror.unkernel.dev` (dipilih oleh
`KW_KERNEL_RELEASE` di `web/vercel.json`).

## Project Vercel (sudah dibuat)

- Tim `argakukas-projects`, project `unkernel`, terhubung ke repo ini (GitHub).
- Production Branch `vercel`, Root Directory `web`, Node 24. Push ke `vercel` = deploy otomatis.
- URL produksi: **https://unkernel-jade.vercel.app** (dicek 2026-12-02: boot Debian 13 dalam 4,8 detik).
- Kalau membuat project baru: Framework Preset **Other**. Build Command,
  Output Directory, dan rilis kernel sudah tertulis di `web/vercel.json`.
- Biarkan **Include source files outside of the Root Directory** aktif
  (butuh `pnpm-lock.yaml` dan `pnpm-workspace.yaml` di akar repo).

Hasil: `https://<proyek>.vercel.app`. Domain kustom juga bisa: mirror rilis
(kernel + image) menjawab `access-control-allow-origin: *` (dicek 2026-12-02).

## Yang jalan tanpa setting tambahan

Boot, desktop, terminal, filesystem, penyimpanan di browser.

## Yang butuh jaringan: `apt`, `apk`, aplikasi desktop, `curl`

Tanpa setting tambahan semuanya gagal di origin lain:
- mirror paket Debian (`mirror.unkernel.dev/deb`) menjawab 403 untuk origin
  selain `unkernel.dev`, `localhost`, `unkernel.vercel.app`;
- proxy Wisp bawaan proyek menolak origin asing.

Supaya jalan:

1. Jalankan Wisp proxy sendiri (mis. di VPS, `wisp.argakuka.com`, wss://).
2. Di Vercel → Settings → Environment Variables tambah
   `KW_WISP=wss://wisp.argakuka.com/`, lalu deploy ulang.
3. Buka dengan `?routes=0` supaya `deb.debian.org` lewat proxy, bukan lewat
   mirror yang menolak origin Anda.

## Update ke rilis baru

```sh
git fetch upstream --tags
git checkout vercel
git reset --hard <tag-baru>            # mis. v0.4.0-...
git cherry-pick <commit-deploy>        # atau ulangi 3 perubahan di atas
# sesuaikan KW_KERNEL_RELEASE di web/vercel.json dengan tag baru
git push --force-with-lease origin vercel
```

Rilis harus cocok dengan ABI checkout (`page.json`), jadi jangan bangun dari
`main` saat ada rilis yang lebih baru.

## Development lokal

```sh
cd web && pnpm install && pnpm dev      # http://localhost:8080
VERCEL=1 pnpm build                     # keluaran .vercel/output/ (Build Output API v3)
```
