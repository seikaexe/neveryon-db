# neveryon-db

Database member untuk [neveryon-site](https://github.com/seikaexe/neveryon-site) — cukup satu file JSON.

## `members.json`

```json
{
  "members": [
    { "username": "ryykagenou", "addedAt": "2026-12-07T05:00:00.000Z" }
  ]
}
```

- `username` = username TikTok tanpa `@`.
- Boleh juga `"members": ["ryykagenou", "sora"]`.
- Nama, foto, followers, like, video, dan generasi **tidak** disimpan di sini; situs mengambilnya langsung dari TikTok setiap kali halaman dibuka.
- Hanya akun yang nickname-nya mengandung `Neveryone` atau `NV` yang tampil.

## Cara menambah member

1. **Manual** — edit `members.json` di GitHub, tambahkan username, commit.
2. **Otomatis** — kalau `GITHUB_TOKEN` diisi di Vercel, akun yang lolos seleksi di halaman *Join* ditambahkan sendiri oleh situs.
