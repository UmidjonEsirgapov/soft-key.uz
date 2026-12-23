---
title: "Neyron tarmoq nima? Turlari va qanday o'rganadi"
slug: "neyron-tarmoq-nima"
description: "Neyron tarmoqlar oddiy tilda: sun'iy neyron qanday ishlaydi, tarmoq qatlamlari, o'rganish jarayoni, CNN, RNN va transformer turlari hamda hayotiy misollar."
date: "2026-12-23"
updatedAt: "2026-12-23"
categories: ["suniy-intellekt", "dasturlash"]
tags: ["neyron tarmoq", "deep learning", "sun'iy intellekt", "machine learning", "transformer"]
wordCount: 516
---

**Neyron tarmoq** — misollar asosida o'rganadigan matematik model. U bir-biriga ulangan ko'plab oddiy hisoblash birliklaridan, ya'ni sun'iy neyronlardan tuziladi. G'oyasi miyadan olingan, lekin u miyaning nusxasi emas: ichida faqat ko'paytirish, qo'shish va oddiy funksiyalar bor.

## Bitta neyron qanday ishlaydi?

Tasavvur qiling, "bugun sayrga chiqamanmi?" degan savolni hal qilyapsiz. Uchta omil bor: havo ochiqmi, vaqtim bormi, do'stim boradimi. Har birining siz uchun **ahamiyati** har xil.

Neyron ham shunday qiladi:

1. Kirish qiymatlarini oladi.
2. Har birini o'z **vazniga** (ahamiyatiga) ko'paytiradi.
3. Natijalarni qo'shib, **siljish** (bias) qiymatini qo'shadi.
4. Yig'indini **aktivatsiya funksiyasidan** o'tkazib, natija beradi.

Raqamlar bilan: havo ochiq (1), vaqt bor (1), do'st bormaydi (0). Vaznlar 0,5; 0,8; 0,3. Siljish −1.

`1 × 0,5 + 1 × 0,8 + 0 × 0,3 − 1 = 0,3`

Natija noldan katta, demak javob "ha".

## Tarmoq tuzilishi

- **Kirish qatlami** — ma'lumot kiradi (masalan, rasm piksellari).
- **Yashirin qatlamlar** — qonuniyatlar topiladi.
- **Chiqish qatlami** — javob beradi ("mushuk — 94%").

Yashirin qatlamlar ko'p bo'lsa, tarmoq **chuqur** deyiladi. *Deep learning* (chuqur o'qitish) atamasi shundan.

Rasm bilan ishlashda dastlabki qatlamlar odatda chiziq va qirralarni, keyingilari shakllarni, oxirgilari yaxlit narsalarni ajratadi.

## Neyron tarmoq qanday o'rganadi?

Boshida vaznlar tasodifiy bo'ladi, shuning uchun javoblar ham ma'nosiz. Keyin quyidagi aylana takrorlanadi:

1. **Taxmin.** Tarmoqqa mushuk rasmi beriladi, u "it" deydi.
2. **Xatoni o'lchash.** Javob to'g'ri javobdan qanchalik uzoqligi hisoblanadi.
3. **Aybdorni topish.** Xato oxirgi qatlamdan orqaga qarab taqsimlanadi (*backpropagation*).
4. **Tuzatish.** Har bir vazn xato kamayadigan tomonga ozgina suriladi (*gradient descent*).

Bu jarayon minglab va millionlab marta takrorlanadi. Xato yetarlicha kamayganda o'qitish to'xtatiladi.

## Turlari

| Turi | Nimaga yaxshi | Misol |
|---|---|---|
| To'liq bog'langan (MLP) | Jadvaldagi ma'lumot | Kredit xavfini baholash |
| Konvolyutsion (CNN) | Rasm va video | Yuzni tanish, rentgen tahlili |
| Rekurrent (RNN, LSTM) | Ketma-ketlik | Vaqt qatorlari, eski tarjimonlar |
| Transformer | Matn, hozir rasm va ovoz ham | ChatGPT, Claude, Gemini |
| Diffuzion modellar | Rasm yaratish | Matndan rasm chizish |

**Transformer** 2017-yilda "Attention Is All You Need" maqolasida taklif qilingan. U gapdagi so'zlarning bir-biriga bog'liqligini birdaniga ko'radi. Bugungi katta til modellari shu tuzilishga asoslangan.

## Hayotdagi misollar

- telefonni yuz bilan ochish;
- ovozli xabarni matnga aylantirish;
- tarjimon ilovalar;
- pochtadagi spam filtri;
- bankda shubhali o'tkazmani aniqlash;
- tibbiyotda rentgen va MRT tasvirlarini tahlil qilishda shifokorga yordam.

## Kamchiliklari

- **Ko'p ma'lumot kerak.** Yuzta rasm bilan noldan yaxshi model o'qitib bo'lmaydi.
- **Tushuntirish qiyin.** Nega aynan shunday qaror qilganini aniq aytish ko'pincha imkonsiz.
- **Yodlab olishi mumkin** (*overfitting*). O'quv misollarida a'lo, yangi misolda yomon ishlaydi.
- **Ma'lumotdagi xatoni takrorlaydi.** Misollar bir tomonlama bo'lsa, javoblar ham shunday bo'ladi.

## Neyron tarmoq va machine learning farqi

Machine learning — ma'lumotdan o'rganadigan barcha usullarning umumiy nomi. Neyron tarmoq shu usullardan biri. Jadvaldagi kichik ma'lumotda ko'pincha oddiyroq usullar (masalan, qaror daraxtlari) tezroq va yaxshiroq ishlaydi. Tushunchalar farqini [sun'iy intellekt haqidagi maqolada](/blog/suniy-intellekt-nima-oddiy-tilda) batafsil ko'rsatganmiz.

## O'rganishni nimadan boshlash kerak?

Avval [Python](/blog/python-nima), keyin vektor va matritsalar, so'ng PyTorch. Birinchi loyiha sifatida qo'lda yozilgan raqamlarni taniydigan model yasang: MNIST to'plami aynan shuning uchun mashhur. To'liq tartib [machine learning yo'l xaritasida](/blog/machine-learning-yol-xaritasi) bor.
