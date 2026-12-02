# Deploy halaman unkernel ke Vercel

Cabang `vercel` = rilis upstream `v0.3.0-261130-3ef745b` + 3 perubahan deploy:
`web/vercel.json`, `engines`/`packageManager` di `web/package.json`, dan file ini.

Kernel dan image distro **tidak** ikut di-host. Saat build, halaman memakai
rilis GitHub upstream lewat mirror `mirror.unkernel.dev` (dipilih oleh
`KW_KERNEL_RELEASE` di `web/vercel.json`).

## Import sekali

1. vercel.com/new → import `madearga/unkernel`.
2. **Production Branch:** `vercel`.
3. **Root Directory:** `web`.
4. **Framework Preset:** Other. Build Command `pnpm build`, Output Directory
   `.vercel/output/static` (sudah tertulis di `web/vercel.json`, biasanya terisi otomatis).
5. Biarkan **Include source files outside of the Root Directory** aktif
   (butuh `pnpm-lock.yaml` dan `pnpm-workspace.yaml` di akar repo).
6. Deploy. Node 24 dan pnpm 12.14.0 diambil dari `web/package.json`.

Hasil: `https://<proyek>.vercel.app`. Pakai URL `*.vercel.app` dulu: mirror
hanya mengizinkan origin `unkernel.dev`, localhost, LAN, dan `*.vercel.app`.

## Internet di dalam Linux-nya

Browser tidak bisa membuka TCP, jadi guest lewat **Wisp proxy**. Proxy bawaan
menolak origin asing. Supaya `apk add`/`apt` jalan di domainmu:

1. Jalankan Wisp proxy sendiri (mis. di VPS, `wisp.argakuka.com`, wss://).
2. Di Vercel → Settings → Environment Variables tambah
   `KW_WISP=wss://wisp.argakuka.com/`, lalu deploy ulang.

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
