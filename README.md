# Fitnes sayt

Kerak: Node.js 20 yoki yangiroq.

## Kompyuterda ishga tushirish
1. `npm install`
2. `cp .env.example .env` va `.env` ichidagi qiymatlarni to'ldiring (har bir qator tushuntirilgan).
3. `npm run dev` — sayt: http://localhost:5173 , admin: http://localhost:5173/#/admin

Admin kirishi: `.env` dagi **ADMIN_EMAIL** va **ADMIN_PASSWORD**.

## Internetga joylash (deploy)
Bu oddiy statik sayt emas: Node serveri kerak (a'zolar bazasi, chat, to'lovlar server tomonida).
**Netlify, Vercel, GitHub Pages ga yuklasangiz sayt ochilmaydi** (server ishlamaydi) — ular uchun mos emas.
Mos variantlar: VPS (Ubuntu), Render, Railway, yoki Node.js qo'llab-quvvatlaydigan hosting.

Hostingdagi sozlamalar:
- **Build command:** `npm install && npm run build`
- **Start command:** `npm start` (dist yo'q bo'lsa, o'zi build qiladi)
- **Environment variables:** `.env.example` dagi kalitlar (kamida `ADMIN_EMAIL`, `ADMIN_PASSWORD`)
- **Doimiy disk:** ma'lumotlar o'chib ketmasligi uchun `DATA_DIR` ni diskka yo'naltiring
- HTTPS yoqing.

Ochilmasa, avval `https://saytingiz/api/health` ni tekshiring: `{"ok":true}` chiqsa server ishlayapti.

## Birinchi ish
Admin > Sozlamalar: nom, manzil, telefon, narxlar va to'lov kartasini o'zingiznikiga almashtiring.

## Karta to'lovi qanday ishlaydi
1. Mijoz ariza qoldiradi va "Karta orqali to'lash"ni bosadi, sizning kartangizni ko'radi.
2. Pulni o'tkazib, "To'lov qildim" ni bosadi.
3. Admin > Arizalar da "To'lovni tasdiqlash" paydo bo'ladi (belgi ham chiqadi). Pul tushganini bank ilovangizda tekshirib tasdiqlaysiz: mijoz a'zo bo'ladi, to'lov yoziladi, mijoz sahifasida holat o'zi yangilanadi.

Avtomatik to'lov (Payme/Click) uchun merchant shartnomasi kerak.

## Galereya
Admin > Galereya: zal va mashg'ulotlar rasmlarini yuklang (JPG/PNG/WEBP, 6 MB gacha), nomini o'zgartiring yoki o'chiring. Boshidagi 6 ta rasm namuna: Unsplash'dagi bepul haqiqiy suratlar (Unsplash litsenziyasi, tijoriy foydalanish mumkin; sayt ularni Unsplash serveridan oladi, internet kerak). Ularni o'chirib, o'z zalingiz suratlarini qo'ying. Yuklangan rasmlar `DATA_DIR/uploads` da saqlanadi, shuning uchun hostingda doimiy disk kerak.

## Eslatma
- Ma'lumotlar `data/db.json` da. Admin > Sozlamalar > "Zaxira nusxani yuklash" bilan vaqti-vaqti bilan saqlab qo'ying.
- Server qayta ishga tushsa admin chiqib ketmaydi (sessiya imzolangan token).
# fit
