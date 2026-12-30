---
title: "Prompt nima? Yaxshi prompt yozish qoidasi va 10 ta usul"
slug: "prompt-yozish-boyicha-qollanma"
description: "Prompt nima va uning asosiy qoidasi: rol, kontekst, vazifa. Prompt tuzishning 3 bosqichi, 10 ta amaliy usul, tayyor shablon va o'zbekcha misollar."
date: "2026-11-01"
updatedAt: "2026-12-23"
categories: ["suniy-intellekt", "shaxsiy-rivojlanish"]
tags: ["ai", "prompt", "chatgpt", "unumdorlik", "sun'iy intellekt"]
wordCount: 826
---

Bir xil AI yordamchidan ikki kishi foydalanadi: biri foydali javob oladi, ikkinchisi "AI hech narsa bilmaydi" degan xulosaga keladi. Ko'pincha farq vositada emas, savolning qanday berilishida. 

## Prompt nima?

**Prompt** — sun'iy intellektga beriladigan topshiriq matni: savol, buyruq yoki izoh. Uni to'g'ri tuzish ko'nikmasi *prompt engineering* (prompt-injiniring) deyiladi.

## Yaxshi promptning asosiy qoidasi

Asosiy qoida: **rol, kontekst va vazifani aniq yozing.** AI kim sifatida javob berishini, vaziyat qandayligini va aynan nima qilish kerakligini bilishi lozim.

| Qism | Savol | Misol |
|---|---|---|
| Rol | Kim sifatida javob bersin? | "Sen boshlang'ich sinf o'qituvchisisan" |
| Kontekst | Vaziyat qanday, kim uchun? | "3-sinf, bolalar kasrni birinchi marta o'rganyapti" |
| Vazifa | Aynan nima qilsin? | "Kasrni pitsa misolida tushuntir va 5 ta savol tuz" |

Prompt tuzish uch bosqichdan iborat:

1. **Maqsadni aniqlang:** tayyor natija qanday bo'lishini tasavvur qiling.
2. **Promptni yozing:** rol, kontekst, vazifa va kerakli formatni kiriting.
3. **Tekshirib, aniqlashtiring:** javobni o'qing, kamchiligini ayting va qayta so'rang.

Quyida shu qoidani amalda qo'llashning 10 ta usuli berilgan.

## 1. Kontekst bering

AI sizning vaziyatingizni bilmaydi. Kim ekaningiz, nima ustida ishlayotganingiz va natija kimga mo'ljallanganini yozing.

*   Yomon: "Rezyume yoz."
*   Yaxshi: "Men 1 yillik tajribaga ega frontend dasturchiman, React va TypeScript bilan ishlaganman. Toshkentdagi mahsulot kompaniyasiga junior/middle lavozimiga topshiryapman. Rezyumemning 'Tajriba' bo'limini qayta yozib ber."

## 2. Aniq vazifa qo'ying

"Yordam ber" o'rniga nima qilish kerakligini fe'l bilan ayting: "qisqartir", "xatolarini top", "3 ta variant taklif qil", "jadval ko'rinishida solishtir".

## 3. Natija formatini belgilang

Javob qanday ko'rinishda kerakligini oldindan ayting: ro'yxat, jadval, JSON, 5 jumladan oshmaydigan matn, kod va izohsiz. Bu keyin qayta ishlashni ancha osonlashtiradi.

## 4. Misol ko'rsating

Agar sizga ma'lum uslub kerak bo'lsa, bitta-ikkita namuna bering. Masalan, mahsulot tavsiflarini yozdirmoqchi bo'lsangiz, avval o'zingiz yozgan bitta yaxshi tavsifni ko'rsating va "shu uslubda yana 5 tasini yoz" deng. Bu usul ingliz tilida *few-shot prompting* deb ataladi.

## 5. Cheklovlarni yozing

Nima kerak emasligini aytish ham muhim:

*   "Inglizcha atamalarni tarjima qilma."
*   "Tashqi kutubxona ishlatma."
*   "Taxmin qilma, bilmasang 'bilmayman' de."

Oxirgi cheklov ayniqsa foydali. U AI'ning faktlarni to'qib chiqarishini kamaytiradi.

## 6. Murakkab vazifani bo'laklarga ajrating

Bitta katta so'rov o'rniga bir necha kichik qadam qiling. Masalan, maqola yozishda:

1. Avval reja (sarlavhalar) so'rang.
2. Rejani o'zingiz tuzating.
3. Keyin har bir bo'limni alohida yozdiring.

Har qadamda natijani nazorat qilasiz va xato keyingi bosqichga o'tib ketmaydi.

## 7. "Avval o'ylab ko'r" deb so'rang

Mantiqiy yoki hisob-kitob talab qiladigan masalalarda AI'dan javobdan oldin yechim yo'lini bosqichma-bosqich yozishni so'rang. Shunda xatoni qayerda qilganini ko'rish osonroq bo'ladi.

## 8. Manba materialni prompt ichiga qo'ying

AI'ning "xotirasi"ga emas, siz bergan matnga tayanishi uchun hujjat, maqola yoki kodni to'g'ridan-to'g'ri qo'shing va "faqat shu matn asosida javob ber" deb yozing. Qonun, narx yoki sana kabi aniq ma'lumot kerak bo'lsa, bu usul ayniqsa muhim.

## 9. Javobni tanqid qildiring

Birinchi javobni olgach, so'rang: "Bu javobdagi zaif joylarni ko'rsat" yoki "Tajribali muharrir sifatida buni baholab, yaxshilash bo'yicha 3 ta taklif ber." Ko'pincha ikkinchi variant birinchisidan sezilarli darajada yaxshiroq bo'ladi.

## 10. Muloqotni davom ettiring

Prompt bir martalik buyruq emas. Javob yoqmasa, nima yoqmaganini aniq ayting: "juda rasmiy chiqdi, do'stona ohangda yoz", "3-banddagi misol noto'g'ri, uni almashtir". Aniq izoh umumiy "yana urinib ko'r"dan ancha samarali.

## Tayyor shablon

Ko'p holatlarda quyidagi tuzilma yaxshi ishlaydi:

```
Rol: Sen [soha] bo'yicha tajribali mutaxassissan.
Kontekst: [vaziyat, auditoriya, maqsad]
Vazifa: [aniq fe'l bilan nima qilish kerak]
Material: [matn, kod yoki ma'lumot]
Cheklovlar: [nima qilmaslik kerak]
Format: [natija qanday ko'rinishda bo'lsin]
```

## Uchta tayyor misol

**Talaba uchun**

```
Sen fizika o'qituvchisisan. Men 9-sinf o'quvchisiman, Om qonunini tushunmayapman.
Avval suv quvuri misolida tushuntir, keyin osondan qiyinga 3 ta masala ber.
Javoblarini birdan aytma, men yechganimdan keyin tekshir.
```

**Ish xati uchun**

```
Sen tajribali ofis menejerisan. Yetkazib beruvchi tovarni 5 kun kechiktirdi.
Unga xushmuomala, lekin qat'iy xat yoz: yangi muddatni so'ra.
O'zbek tilida, 100 so'zdan oshmasin.
```

**O'qish uchun**

```
Quyidagi matnni 5 ta asosiy fikrga qisqartir. Matnda yo'q narsani qo'shma.
Oxirida o'zimni tekshirishim uchun 3 ta savol yoz.
Matn: [shu yerga qo'ying]
```

## Ko'p beriladigan savollar

### Promptni qaysi tilda yozgan ma'qul?

O'zbekcha yozsa ham bo'ladi, zamonaviy modellar tushunadi. Texnik mavzuda javob sayoz chiqsa, inglizcha so'rab, natijani o'zbekcha berishini ayting.

### Prompt qancha uzun bo'lishi kerak?

Uzunlik muhim emas, aniqlik muhim. Oddiy savolga bir gap yetadi, murakkab ishga esa yarim sahifa ham ortiqcha emas.

### Promptga nimani yozish mumkin emas?

Parol, karta raqami, pasport ma'lumoti va birovning shaxsiy ma'lumotlarini yozmang.

## Har doim tekshiring

Eng yaxshi prompt ham AI xato qilmasligini kafolatlamaydi. Raqamlar, sanalar, nomlar, iqtiboslar va kodni har doim tekshiring. Ayniqsa o'zbek tilidagi matnlarda imlo va atamalarga e'tibor bering: model ba'zan rus yoki turk tilidagi shakllarni aralashtirib yuboradi.

Dasturchi bo'lsangiz, AI bilan kod yozish bo'yicha alohida tavsiyalarni [AI yordamchilar bilan kod yozish](/blog/dasturchilar-uchun-ai-yordamchilar) maqolamizda topasiz.

## Xulosa

Yaxshi prompt — bu yaxshi topshiriq. Yangi xodimga ish berayotgandek yozing: kontekst, aniq vazifa, namuna, cheklovlar va kutilgan format. Shunda AI'dan oladigan natijangiz bir necha baravar yaxshilanadi, siz esa vaqtingizni tuzatishga emas, haqiqiy ishga sarflaysiz.

Bilimingizni hujjat bilan tasdiqlamoqchi bo'lsangiz, [5 million prompter kursi](/blog/suniy-intellekt-sertifikati-olish) bepul sertifikat beradi.
