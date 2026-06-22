# StyleHub — ใบงานที่ 7

เว็บไซต์ร้านแฟชั่นออนไลน์ สร้างด้วย **Tailwind CSS v4** สำหรับวิชา Web Development

## หน้าเว็บ (4 หน้า)
- **หน้าแรก** — Hero, Feature Cards, สินค้าแนะนำ, Stats
- **สินค้า** — Product Grid พร้อม Filter
- **เกี่ยวกับเรา** — Story, Team Cards, ค่านิยม
- **ติดต่อ** — Contact Form + ข้อมูลติดต่อ

## UI Components
- **Card** — Product cards, Feature cards, Team cards, Info cards
- **Menu** — Responsive Navbar + Mobile hamburger menu
- **Modal** — Product detail, Cart, Promo, Success

## วิธีรัน
```bash
npm install
npm run dev      # development (watch mode)
npm run build    # production build
```
เปิด `public/index.html` ในเบราว์เซอร์

## Deploy บน Vercel
1. Push โค้ดขึ้น GitHub
2. Import repo บน vercel.com
3. Settings: Output Directory = `public`, Build Command = `npm run build`
4. Deploy!

## Deploy บน Railway
1. Push โค้ดขึ้น GitHub
2. New Project บน railway.com -> Deploy from GitHub repo
3. Railway จะใช้ `nixpacks.toml` ที่กำหนด Node.js 20, รัน `npm run build` ตอน build
   และรัน `npm start` (เปิดเซิร์ฟเวอร์ static ด้วยแพ็กเกจ `serve`) ตอน deploy โดยอัตโนมัติ
4. ใต้ Settings -> Networking กด **Generate Domain** เพื่อเปิดให้เข้าถึงจากภายนอกได้
