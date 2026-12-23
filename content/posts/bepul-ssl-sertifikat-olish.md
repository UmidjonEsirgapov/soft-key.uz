---
title: "Bepul SSL sertifikat olish: Let's Encrypt va Certbot"
slug: "bepul-ssl-sertifikat-olish"
description: "Saytga bepul SSL sertifikat o'rnatish: hosting, Cloudflare va VPS uchun yo'l, Certbot buyruqlari, avtomatik yangilash va ko'p uchraydigan xatolar yechimi."
date: "2026-06-13"
updatedAt: "2026-12-23"
categories: ["texnologiya", "backend"]
tags: ["ssl", "linux", "xavfsizlik", "https", "server"]
wordCount: 401
---

**SSL sertifikat** (texnik jihatdan to'g'ri nomi TLS) — sayt bilan brauzer o'rtasidagi aloqani shifrlaydigan raqamli hujjat. U o'rnatilgan saytning manzili `https://` bilan boshlanadi. Sertifikat bo'lmasa, brauzer foydalanuvchiga "Xavfsiz emas" deb ogohlantiradi, Telegram bot webhook'i va to'lov tizimlari esa umuman ulanmaydi.

Buning uchun pul to'lash shart emas. [Let's Encrypt](https://letsencrypt.org/) notijorat markazi sertifikatni bepul beradi.

## Avval tekshiring: balki sizda allaqachon bordir

| Sayt qayerda turibdi | Nima qilish kerak |
|---|---|
| Netlify, Vercel, GitHub Pages | Hech narsa, sertifikat avtomatik qo'yiladi |
| cPanel'li hosting | "SSL/TLS Status" bo'limida AutoSSL'ni yoqing |
| Cloudflare orqali | "Full (strict)" rejimini tanlang, serverda ham sertifikat bo'lsin |
| O'z serveringiz (VPS) | Quyidagi Certbot yo'riqnomasi |

## VPS'da Certbot bilan o'rnatish

Quyidagi misol Ubuntu va Nginx uchun. Boshqa tizim uchun aniq buyruqni [Certbot saytidagi](https://certbot.eff.org/) tanlagich ko'rsatib beradi.

### 1. Shartlar

- domeningizning A yozuvi server IP manziliga yo'naltirilgan;
- sayt `http://` orqali ochiladi;
- serverda 80 va 443-portlar ochiq.

### 2. Certbot'ni o'rnating

```bash
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
```

### 3. Sertifikat oling

```bash
sudo certbot --nginx -d example.uz -d www.example.uz
```

Certbot elektron pochtangizni so'raydi, domen sizniki ekanini tekshiradi va Nginx sozlamasini o'zi yangilaydi. Apache bo'lsa, `--nginx` o'rniga `--apache` yoziladi.

### 4. Avtomatik yangilanishni sinang

```bash
sudo certbot renew --dry-run
```

Let's Encrypt'ning oddiy sertifikati **90 kun** amal qiladi. Certbot uni muddati tugashidan oldin o'zi yangilaydi. Yuqoridagi buyruq xatosiz o'tsa, boshqa hech narsa qilish kerak emas.

> Eski qo'llanmalarda `letsencrypt-auto` buyrug'i va GitHub'dan klonlash uchraydi. Bu usul eskirgan, Certbot'dan foydalaning.

## Ko'p uchraydigan xatolar

- **"Challenge failed".** Domen hali serverga yo'naltirilmagan yoki 80-port yopiq.
- **Sahifa HTTPS'da ochiladi, lekin rasmlar chiqmaydi.** Kodda `http://` bilan yozilgan havolalar qolgan (*mixed content*).
- **Cheksiz qayta yo'naltirish.** Cloudflare'da "Flexible" rejimi turibdi, "Full (strict)" ga o'tkazing.
- **`www` da ishlamaydi.** Sertifikat olishda ikkala nomni ham ko'rsatish kerak edi.

## Ko'p beriladigan savollar

### Bepul sertifikat pulligidan yomonmi?

Shifrlash darajasi bir xil. Pullik sertifikatlarning ayrim turlari tashkilotni ham tekshiradi va texnik yordam beradi. Blog, do'kon yoki kompaniya sayti uchun bepuli yetadi.

### SSL Google'dagi o'ringa ta'sir qiladimi?

Google HTTPS'ni reyting omillaridan biri deb e'lon qilgan, lekin ta'siri kichik. Asosiy foydasi xavfsizlik va foydalanuvchi ishonchi.

### Qulf belgisi sayt halol ekanini bildiradimi?

Yo'q. Firibgar ham sertifikat olishi mumkin. Soxta saytni ajratish yo'llari [kiberxavfsizlik maqolasida](/blog/kiberxavfsizlik-nima) yozilgan.

Agar siz sayt uchun emas, **bepul kurs sertifikati** izlayotgan bo'lsangiz, sizga [1 million dasturchi loyihasi haqidagi maqola](/blog/bir-million-dasturchi-sertifikat-olish) kerak.
