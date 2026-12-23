---
title: "Algoritm nima? Turlari, xossalari va oddiy misollar"
slug: "algoritm-haqida-1-dars"
description: "Algoritm nima, xossalari va turlari: chiziqli, tarmoqlanuvchi, takrorlanuvchi. Python'da misollar, blok-sxema belgilari, samaradorlik va mashq uchun 5 ta masala."
date: "2026-06-13"
updatedAt: "2026-12-23"
categories: ["dasturlash", "karyera"]
tags: ["algoritm", "dasturlash-asoslari", "mantiqiy-fikrlash", "kodlash", "optimizatsiya"]
wordCount: 538
---

**Algoritm** — ma'lum natijaga olib boradigan aniq, tartibli va chekli qadamlar ketma-ketligi. Choy damlash ham algoritm: suvni qaynating, choynakni chaying, choy soling, qaynoq suv quying, besh daqiqa kuting. Tartibni buzsangiz, natija ham o'zgaradi.

Kompyuter uchun yozilgan har bir dastur ortida algoritm turadi. Farqi shundaki, odam "ozgina kut" degan gapni tushunadi, kompyuterga esa aniq "300 soniya" deyish kerak.

"Algoritm" so'zi buyuk vatandoshimiz **Muhammad al-Xorazmiy** nomidan olingan. Uning hisoblash haqidagi asari lotin tiliga tarjima qilinganda ismi "Algoritmi" deb yozilgan.

## Algoritmning xossalari

- **Tushunarlilik:** har bir buyruq bajaruvchiga tushunarli bo'lishi kerak.
- **Aniqlik:** qadam ikki xil talqin qilinmaydi.
- **Uzluklilik (diskretlik):** jarayon alohida qadamlarga bo'linadi.
- **Cheklilik:** ma'lum qadamdan keyin tugaydi.
- **Ommaviylik:** faqat bitta misolga emas, shu turdagi hamma masalaga yaraydi.
- **Natijaviylik:** oxirida javob chiqadi yoki javob yo'qligi ma'lum bo'ladi.

## Algoritm turlari

### 1. Chiziqli algoritm

Qadamlar shartsiz, birin-ketin bajariladi. Masalan, to'g'ri to'rtburchak yuzini topish:

```python
a = 5
b = 8
yuza = a * b
print(yuza)   # 40
```

### 2. Tarmoqlanuvchi algoritm

Shartga qarab yo'l tanlanadi. Son juft yoki toqligini aniqlash:

```python
n = 7
if n % 2 == 0:
    print("juft")
else:
    print("toq")   # toq
```

### 3. Takrorlanuvchi (siklik) algoritm

Bir amal bir necha marta bajariladi. 1 dan 100 gacha sonlar yig'indisi:

```python
yigindi = 0
for i in range(1, 101):
    yigindi += i
print(yigindi)   # 5050
```

Haqiqiy dasturlarda uchalasi aralash ishlatiladi.

## Algoritmni yozish usullari

| Usul | Ko'rinishi | Qachon qulay |
|---|---|---|
| So'z bilan | Raqamlangan ro'yxat | G'oyani tushuntirishda |
| Blok-sxema | Shakl va strelkalar | O'qitishda, murakkab shartlarda |
| Psevdokod | Kodga o'xshash oddiy matn | Dastur yozishdan oldin |
| Dasturlash tili | Python, C++ va boshqalar | Kompyuter bajarishi uchun |

Blok-sxemada **oval** boshlanish va tugashni, **parallelogramm** kiritish-chiqarishni, **to'rtburchak** amalni, **romb** shartni bildiradi.

## Bir masala, uch yechim

Xonadagi odamlarni sanash kerak.

1. **Birma-bir sanash.** To'g'ri, lekin 100 kishida sekin.
2. **Ikkitadan sanash.** Ikki baravar tez, lekin odamlar soni toq bo'lsa, oxirgi kishi hisobdan tushib qoladi.
3. **Ikkitadan sanash va qoldiqni tekshirish.** Oxirida bitta odam qolsa, 1 qo'shiladi. Ham tez, ham to'g'ri.

Shu misolda dasturchining kundalik ishi ko'rinadi: avval ishlaydigan yechim, keyin tezroq yechim, so'ng "qaysi holatda buziladi?" degan savol.

## Algoritm samaradorligi

1000 ta ism ichidan bittasini izlaymiz.

- **Ketma-ket qidirish:** eng yomon holatda 1000 marta taqqoslanadi.
- **Ikkilik qidirish:** ro'yxat alifbo bo'yicha tartiblangan bo'lsa, har safar o'rtasiga qarab, yarmini tashlab yuboramiz. Ko'pi bilan 10 marta taqqoslash yetadi.

Million ismda farq yanada kattalashadi: bir millionga qarshi 20 ta taqqoslash. Dasturchilar bu farqni *Big O* belgisi bilan yozadi: O(n) va O(log n).

## Mashq uchun masalalar

1. Uchta sondan eng kattasini topish.
2. Berilgan sonning raqamlari yig'indisini hisoblash (253 → 10).
3. So'z teskarisiga ham bir xil o'qilishini tekshirish ("kiyik").
4. Ro'yxatdagi eng kichik sonni topish.
5. Sonning tub ekanini aniqlash.

Avval yechimni qog'ozda so'z bilan yozing, keyin kodga o'tkazing. Qaysi tilda yozishni bilmasangiz, [Python haqidagi maqolamizdan](/blog/python-nima) boshlang.

## Ko'p beriladigan savollar

### Algoritm va dastur o'rtasida qanday farq bor?

Algoritm — yechim g'oyasi, u hech qaysi tilga bog'liq emas. Dastur esa shu g'oyaning aniq bir [dasturlash tilida](/blog/dasturlash-tillari) yozilgani.

### Algoritm o'rganish uchun matematika kuchli bo'lishi kerakmi?

Boshlash uchun arifmetika va mantiq yetadi. Olimpiada darajasida kombinatorika va graflar nazariyasi kerak bo'ladi.
