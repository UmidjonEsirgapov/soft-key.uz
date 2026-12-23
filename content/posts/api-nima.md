---
title: "API nima? Oddiy misol bilan tushuntirish"
slug: "api-nima"
description: "API nima degani va nima uchun kerak: restoran misoli, so'rov va javob, REST API, API kalit nima, status kodlar va o'zingiz sinab ko'radigan amaliy misol."
date: "2026-12-23"
updatedAt: "2026-12-23"
categories: ["dasturlash", "backend"]
tags: ["api", "rest api", "backend", "veb dasturlash", "api kalit"]
wordCount: 534
---

**API** (Application Programming Interface, dasturlash interfeysi) — bir dastur boshqasidan ma'lumot yoki xizmat so'rashi uchun kelishilgan qoidalar to'plami. Ob-havo ilovasi haroratni o'zi o'lchamaydi: u ob-havo xizmatining API'siga so'rov yuboradi va javobni ekranda ko'rsatadi.

## Restoran misoli

- **Siz** — ilova (mijoz).
- **Oshxona** — server, taom shu yerda tayyorlanadi.
- **Ofitsiant** — API.

Siz oshxonaga kirmaysiz va taom qanday pishishini bilishingiz shart emas. Menyudan tanlaysiz, ofitsiant buyurtmani olib borib, tayyor taomni keltiradi. API ham shunday: ichkarida nima bo'layotganini yashiradi, faqat ruxsat etilgan buyurtmalarni qabul qiladi.

## Kundalik misollar

- Do'kon ilovasida karta bilan to'lov: ilova to'lov tizimining API'siga murojaat qiladi.
- "Google orqali kirish" tugmasi: sayt Google API'sidan sizni tasdiqlashni so'raydi.
- Taksi ilovasidagi xarita: xarita xizmatining API'si.
- Telegram botlar: hammasi Telegram Bot API orqali ishlaydi.

## So'rov va javob qanday ko'rinadi?

Veb API'larda so'rov odatiy manzilga (URL) yuboriladi. Masalan:

```http
GET https://api.example.com/users/15
```

Server ko'pincha **JSON** formatida javob beradi:

```json
{
  "id": 15,
  "name": "Dilnoza",
  "city": "Samarqand"
}
```

JSON odam uchun ham, dastur uchun ham o'qishga qulay, shuning uchun keng tarqalgan.

### So'rov turlari

| Metod | Nima qiladi | Misol |
|---|---|---|
| GET | Ma'lumotni oladi | Mahsulotlar ro'yxatini ko'rish |
| POST | Yangi yozuv yaratadi | Ro'yxatdan o'tish |
| PUT / PATCH | Mavjudini o'zgartiradi | Profil ismini yangilash |
| DELETE | O'chiradi | Izohni o'chirish |

### Javob kodlari

| Kod | Ma'nosi |
|---|---|
| 200 | Hammasi joyida |
| 201 | Yangi yozuv yaratildi |
| 400 | So'rov noto'g'ri tuzilgan |
| 401 | Kim ekaningiz tasdiqlanmagan |
| 403 | Ruxsat yo'q |
| 404 | Bunday narsa topilmadi |
| 429 | Juda ko'p so'rov yubordingiz |
| 500 | Server tomonida xato |

## REST API nima?

**REST** — veb API'ni tuzishning eng ko'p tarqalgan uslubi. Unda har bir narsa alohida manzilga ega bo'ladi (`/users`, `/orders`), amal esa GET, POST kabi metodlar bilan bildiriladi. REST'dan boshqa yondashuvlar ham bor: GraphQL, gRPC, WebSocket. Boshlovchi uchun REST'ni tushunish yetarli.

## API kalit nima?

**API kalit** — xizmat sizni tanishi uchun beriladigan uzun maxfiy satr. U orqali xizmat kim qancha so'rov yuborganini hisoblaydi.

Kalit bilan ehtiyot bo'ling:

- uni GitHub'ga yoki saytning brauzerda ishlaydigan kodiga qo'ymang;
- alohida `.env` faylida saqlang va bu faylni `.gitignore` ga qo'shing;
- oshkor bo'lib qolsa, darhol bekor qilib, yangisini oling. Begona odam sizning hisobingizdan pullik so'rov yuborishi mumkin.

## O'zingiz sinab ko'ring

Buning uchun hech narsa o'rnatish shart emas. Brauzerda istalgan sahifani oching, `F12` ni bosib, **Console** bo'limiga quyidagini yozing:

```javascript
const javob = await fetch("https://jsonplaceholder.typicode.com/users/1");
const odam = await javob.json();
console.log(odam.name, odam.email);
```

JSONPlaceholder — mashq uchun ochilgan bepul API, kalit talab qilmaydi. Ayrim saytlar xavfsizlik sababli tashqi so'rovni bloklaydi, unda bo'sh sahifada (`about:blank`) sinang.

## Ko'p beriladigan savollar

### API va sayt o'rtasida qanday farq bor?

Sayt odam uchun: rang, tugma va rasmlar bor. API dastur uchun: faqat toza ma'lumot qaytaradi.

### API yaratish uchun nimani bilish kerak?

Bitta server tili (Python, JavaScript, PHP, Java), uning framework'i va ma'lumotlar bazasi asoslari. Bu backend dasturchining kundalik ishi, batafsil [frontend va backend farqi](/blog/frontend-va-backend-nima) maqolasida.

### Hamma API bepulmi?

Yo'q. Ko'p xizmatlar ma'lum songacha bepul, undan keyin pullik. Ulashdan oldin narx va kunlik cheklovni ko'ring.
