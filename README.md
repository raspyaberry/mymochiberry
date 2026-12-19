# mymochiberry

Official site and project hub for **MochiBerry**.

- Website: https://mymochiberry.localhost.cc
- Hosting: GitHub Pages (static, deployed via Actions)

## Struktur

```
mymochiberry/
├─ index.html            # landing page
├─ CNAME                 # custom domain GitHub Pages
├─ .github/workflows/    # deploy otomatis ke GitHub Pages
└─ README.md
```

## Deploy

1. Buat repo `mymochiberry` di GitHub, lalu push folder ini ke branch `main`.
2. Repo Settings -> Pages -> Build and deployment -> Source: **GitHub Actions**.
3. Settings -> Pages -> Custom domain: `mymochiberry.localhost.cc`, lalu aktifkan **Enforce HTTPS** setelah sertifikat terbit.
4. Setiap push ke `main` akan otomatis deploy lewat workflow.

## DNS

| Type | Name | Value |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| AAAA | @ | 2606:50c0:8000::153 |
| AAAA | @ | 2606:50c0:8001::153 |
| AAAA | @ | 2606:50c0:8002::153 |
| AAAA | @ | 2606:50c0:8003::153 |

## Lisensi

MIT
