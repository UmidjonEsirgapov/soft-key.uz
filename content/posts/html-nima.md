---
title: "HTML nima? Teglar, sahifa tuzilishi va birinchi sahifa"
slug: "html-nima"
description: "HTML nima va nima uchun kerak: asosiy teglar jadvali, sahifa tuzilishi, birinchi veb-sahifangizni 5 daqiqada yaratish va HTML bilan CSS farqi. Oddiy misollar bilan."
date: "2026-12-23"
updatedAt: "2026-12-23"
categories: ["dasturlash", "junior"]
tags: ["html", "css", "veb dasturlash", "frontend", "sayt yaratish"]
wordCount: 566
---

**HTML** (HyperText Markup Language, gipermatnni belgilash tili) — veb-sahifaning tuzilishini yozish uchun ishlatiladigan til. U brauzerga qayerda sarlavha, qayerda matn, rasm yoki havola turganini aytadi. Siz ochadigan har qanday saytning ortida HTML yotadi.

HTML dasturlash tili emas, **belgilash tili**. Unda shart (agar... bo'lsa) yoki takrorlash yo'q, u hisob-kitob qilmaydi. U faqat mazmunni belgilaydi.

## HTML nima uchun kerak?

- matnni sarlavha, paragraf va ro'yxatlarga ajratish;
- rasm, video va audio qo'yish;
- sahifalarni havola orqali bog'lash;
- ro'yxatdan o'tish yoki qidiruv kabi formalar yasash;
- qidiruv tizimlariga sahifa nima haqida ekanini tushuntirish.

## Teg, element va atribut

HTML **teglardan** iborat. Teg burchakli qavs ichida yoziladi va ko'pincha juft bo'ladi: ochuvchi va yopuvchi.

```html
<a href="https://soft-key.uz">Saytga o'tish</a>
```

Bu yerda:

- `<a>` — ochuvchi teg, `</a>` — yopuvchi teg;
- `href` — **atribut**, tegga qo'shimcha ma'lumot beradi;
- "Saytga o'tish" — foydalanuvchi ko'radigan matn;
- hammasi birgalikda **element** deyiladi.

`<img>` va `<br>` kabi ayrim teglar yopilmaydi.

## Eng kerakli teglar

| Teg | Vazifasi |
|---|---|
| `<h1>` ... `<h6>` | Sarlavhalar, `<h1>` eng asosiysi |
| `<p>` | Paragraf |
| `<a>` | Havola |
| `<img>` | Rasm |
| `<ul>`, `<ol>`, `<li>` | Belgili va raqamli ro'yxat, uning bandi |
| `<table>`, `<tr>`, `<td>` | Jadval, qator, katak |
| `<form>`, `<input>`, `<button>` | Forma, maydon, tugma |
| `<div>` | Bloklarni guruhlash |
| `<header>`, `<main>`, `<footer>` | Sahifaning yuqori, asosiy va pastki qismi |

Boshlanishiga shu yigirmatacha teg yetadi. Hammasini yodlash shart emas.

## Birinchi sahifangizni yarating

Dastur o'rnatish kerak emas, oddiy Bloknot ham bo'ladi.

1. Bloknot'ni oching va quyidagi kodni yozing:

```html
<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8">
  <title>Mening sahifam</title>
</head>
<body>
  <h1>Salom!</h1>
  <p>Bu mening birinchi veb-sahifam.</p>
  <ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
  </ul>
</body>
</html>
```

2. Faylni `index.html` nomi bilan saqlang. "Fayl turi"ni "Barcha fayllar" qilib tanlang, aks holda `index.html.txt` bo'lib qoladi.
3. Faylni ikki marta bosing. U brauzerda ochiladi.

### Bu kod nimani anglatadi?

- `<!DOCTYPE html>` — hujjat zamonaviy HTML ekanini bildiradi.
- `<html lang="uz">` — butun sahifa, tili o'zbekcha.
- `<head>` — foydalanuvchiga ko'rinmaydigan xizmat ma'lumotlari.
- `<meta charset="UTF-8">` — harflar buzilib chiqmasligi uchun.
- `<title>` — brauzer yorlig'idagi nom.
- `<body>` — ekranda ko'rinadigan hamma narsa.

## HTML, CSS va JavaScript farqi

Uyga o'xshatsak: **HTML** — devor va xonalar, **CSS** — bo'yoq va jihoz, **JavaScript** — chiroq va eshik qo'ng'irog'i, ya'ni harakat.

| | HTML | CSS | JavaScript |
|---|---|---|---|
| Vazifasi | Tuzilish | Ko'rinish | Harakat, mantiq |
| Misol | Tugma bor | Tugma ko'k rangda | Bosilganda oyna ochiladi |
| Turi | Belgilash tili | Uslub tili | Dasturlash tili |

## Boshlovchilar ko'p qiladigan xatolar

- **Tegni yopmaslik.** Bitta `</div>` unutilsa, butun sahifa siljib ketishi mumkin.
- **`<h1>` ni kattaroq yozuv uchun ishlatish.** Sarlavha darajasi ma'noni bildiradi, o'lchamni CSS bilan bering.
- **Rasmga `alt` yozmaslik.** Rasm ochilmasa yoki ko'zi ojiz odam o'qisa, `alt` matni ishlaydi.
- **Rasm yo'lini noto'g'ri ko'rsatish.** `rasm.JPG` va `rasm.jpg` serverda ikki xil fayl bo'lishi mumkin.

## Ko'p beriladigan savollar

### HTML'ni o'rganishga qancha vaqt ketadi?

Asosiy teglarni bir-ikki haftada o'zlashtirsa bo'ladi. Keyin CSS'ga o'tib, ikkalasini birga mashq qilish kerak.

### HTML5 nima?

HTML'ning zamonaviy avlodi. Unda `<video>`, `<audio>`, `<article>`, `<nav>` kabi teglar paydo bo'lgan. Bugun "HTML" deganda aynan shu nazarda tutiladi.

### Faqat HTML bilan ishga kirsa bo'ladimi?

Yo'q, yoniga CSS, JavaScript va odatda biror framework kerak. To'liq yo'l [frontend va backend haqidagi maqolada](/blog/frontend-va-backend-nima) yozilgan.
