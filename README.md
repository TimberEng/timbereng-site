# timbereng-site

Source for **www.timbereng.top** — the personal engineering portfolio of
Chunhao (Alan) Lyu: interactive teaching tools, lab instrument trainers,
and workflow automation case studies.

## Run locally

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # -> dist/
npm run preview
```

Node 24 (see `.nvmrc`). Astro 7 requires Node 22.23.4 or newer.

## Deploy

Cloudflare Pages builds `main` on push.

| Setting        | Value           |
| -------------- | --------------- |
| Build command  | `npm run build` |
| Output         | `dist`          |
| Node version   | 24              |

## Notes

Personal work, published in a personal capacity. Not published on behalf of
any employer. All demo data is dummy data.
