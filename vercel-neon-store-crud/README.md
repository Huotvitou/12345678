# Neon Digital Store — Next.js + Tailwind (Vercel Ready, Admin CRUD)

## Develop
npm install
npm run dev

## Deploy to Vercel
- Import to Vercel as Next.js project
- Build command: `npm run build` (auto)
- Routes:
  - `/` — Home + Products grid
  - `/admin/login` — Admin login (admin/1234)
  - `/admin` — Full CRUD (localStorage)

Data model:
- Sample products live in `products.json`
- Admin-added/edited ones save to `localStorage.extraProducts`

Telegram checkout:
- Edit `t.me/Vitouhuot` in `pages/index.js`
