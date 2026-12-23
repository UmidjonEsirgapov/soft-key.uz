---
title: "Python nima? Nima uchun kerak va noldan qanday o'rganiladi"
slug: "python-nima"
description: "Python dasturlash tili nima, qayerda ishlatiladi, afzallik va kamchiliklari, birinchi dastur hamda noldan o'rganish uchun 12 haftalik aniq reja."
date: "2026-12-23"
updatedAt: "2026-12-23"
categories: ["dasturlash", "junior"]
tags: ["python", "dasturlash tillari", "python darslari", "dasturlash asoslari", "yo'l xaritasi"]
wordCount: 517
---

**Python** — sodda yozilishi bilan mashhur, keng qo'llaniladigan yuqori darajali dasturlash tili. Uni gollandiyalik dasturchi Gvido van Rossum yaratgan, birinchi versiyasi 1991-yilda chiqqan. Nomi ilondan emas, "Monty Python" nomli ingliz komediya guruhidan olingan.

## Python qayerda ishlatiladi?

- **Sun'iy intellekt va ma'lumotlar tahlili.** PyTorch, scikit-learn, pandas kabi asosiy kutubxonalar Python uchun yozilgan.
- **Backend.** Django, FastAPI va Flask yordamida saytlarning server qismi qilinadi.
- **Telegram botlar.** Aiogram kutubxonasi O'zbekistonda juda ommabop.
- **Avtomatlashtirish.** Yuzlab faylni qayta nomlash, Excel jadvallarini birlashtirish, hisobot yuborish.
- **Ta'lim va fan.** Ko'p universitetlarda birinchi til sifatida o'qitiladi.

## Kuchli va zaif tomonlari

| Kuchli tomonlari | Zaif tomonlari |
|---|---|
| Kodi qisqa va o'qishga oson | C++ yoki Go'dan sekinroq |
| Tayyor kutubxonalar juda ko'p | Mobil ilova uchun deyarli ishlatilmaydi |
| Hamjamiyati katta, javob topish oson | Brauzerda ishlamaydi, u yerda JavaScript kerak |
| Windows, macOS va Linux'da ishlaydi | Ba'zi xatolar faqat ishga tushganda bilinadi |

## Python kodi qanday ko'rinadi?

```python
ism = input("Ismingiz nima? ")
yosh = int(input("Yoshingiz nechada? "))

if yosh >= 18:
    print(f"Salom, {ism}! Siz voyaga yetgansiz.")
else:
    print(f"Salom, {ism}! 18 ga {18 - yosh} yil qoldi.")
```

E'tibor bering: `if` ostidagi qatorlar ichkariga surilgan. Boshqa tillarda blok jingalak qavs bilan ajratiladi, Python'da esa **surish (indentatsiya) majburiy**. Odatda to'rtta bo'sh joy qo'yiladi.

## Qanday o'rnatiladi?

1. [python.org](https://www.python.org/downloads/) saytidan oxirgi versiyani yuklab oling.
2. Windows'da o'rnatishning birinchi oynasida **"Add python.exe to PATH"** belgisini qo'ying. Ko'p boshlovchining birinchi muammosi shu belgini unutishdan chiqadi.
3. Terminalda `python --version` deb yozing. Versiya raqami chiqsa, hammasi joyida.
4. Kod yozish uchun VS Code yoki PyCharm o'rnating.

Kompyuteringiz bo'lmasa, Google Colab'da brauzerning o'zida yozsa ham bo'ladi.

## Noldan o'rganish rejasi: 12 hafta

Kuniga 1–1,5 soat ajratasiz deb hisoblaymiz.

| Hafta | Mavzu | Natija |
|---|---|---|
| 1–2 | O'zgaruvchilar, turlar, `if` | Oddiy kalkulyator |
| 3–4 | `for`, `while`, ro'yxatlar | Son topish o'yini |
| 5–6 | Funksiyalar, lug'atlar, satrlar | Telefon daftari |
| 7 | Fayllar va xatolarni ushlash | Daftar ma'lumoti faylda saqlanadi |
| 8 | Modullar, `pip`, virtual muhit | Valyuta kursini API'dan olish |
| 9–10 | Klasslar va obyektlar | Kichik kutubxona tizimi |
| 11–12 | Tanlangan yo'nalish | Telegram bot, sayt yoki tahlil loyihasi |

Har bosqichda natija ustuniga qarang. Loyihani mustaqil yoza olmasangiz, keyingi mavzuga shoshilmang.

## Boshlovchilar uchun maslahatlar

- **Kodni ko'chirmang, terib yozing.** Xato qilib, uni tuzatish o'rganishning bir qismi.
- **Xato xabarini oxirgi qatoridan o'qing.** Sabab odatda shu yerda yoziladi.
- **Python 2 darslaridan qoching.** Unda `print` qavssiz yoziladi. Bu versiya 2020-yildan beri qo'llab-quvvatlanmaydi.
- **AI'dan tayyor kod emas, tushuntirish so'rang.** Buni qanday qilish [AI yordamchilar haqidagi maqolada](/blog/dasturchilar-uchun-ai-yordamchilar) bor.

## Ko'p beriladigan savollar

### Python'ni necha oyda o'rgansa bo'ladi?

Asoslariga taxminan uch oy ketadi. Ishga kirish darajasi uchun tanlangan yo'nalish, loyihalar va SQL bilan birga odatda bir yil atrofida vaqt kerak.

### Python bilan qanday ishga kiriladi?

Backend dasturchi, ma'lumotlar tahlilchisi, machine learning muhandisi yoki avtotest muhandisi bo'lib.

### Python'dan boshlasam, boshqa tilga o'tish qiyinmi?

Yo'q. Mantiq bir xil, faqat turlar va sintaksisga ko'nikish kerak bo'ladi. Boshqa variantlarni [dasturlash tillari jadvalida](/blog/dasturlash-tillari) solishtiring.
