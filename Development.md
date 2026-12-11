# Phát triển

Repo: `lyminhtanh/kwantalk` (Next.js, thư mục gốc của repo — không còn nằm trong home-lab).

```bash
npm ci
npm run dev       # dev server
npm run lint
npm run typecheck
npm run test:unit # node --test các module lib
npm run test       # playwright e2e
npm run build
```

CI: GitHub Actions chạy test bắt buộc khi mở PR; merge vào `main` tự deploy Vercel/GitHub Pages (ADR 0030). Đừng deploy local nếu project đã deploy qua CI.
