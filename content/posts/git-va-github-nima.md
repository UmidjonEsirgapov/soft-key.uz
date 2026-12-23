---
title: "Git va GitHub nima? Farqi va birinchi buyruqlar"
slug: "git-va-github-nima"
description: "Git nima, GitHub nima va ular qanday farq qiladi. Birinchi repozitoriyni yaratish, eng kerakli 10 ta buyruq va boshlovchilar qiladigan xatolar."
date: "2026-12-23"
updatedAt: "2026-12-23"
categories: ["dasturlash", "junior"]
tags: ["git", "github", "dasturchi asboblari", "versiya nazorati", "portfolio"]
wordCount: 551
---

**Git** — koddagi har bir o'zgarishni eslab qoladigan, kompyuteringizda ishlaydigan dastur. **GitHub** — Git loyihalarini internetda saqlash va birga ishlash uchun sayt. Qisqasi: Git asbob, GitHub esa shu asbob bilan qilingan ishlar turadigan joy.

## Git qanday muammoni hal qiladi?

Papkangizda shunday fayllar bo'lganmi: `diplom.docx`, `diplom_yangi.docx`, `diplom_oxirgi_ANIQ.docx`? Dasturchilarda ham shu muammo bo'lgan, faqat yuzlab fayl va o'nlab odam bilan.

Git yordamida:

- istalgan paytdagi holatga qaytasiz;
- kim, qachon, nimani va nega o'zgartirganini ko'rasiz;
- yangi g'oyani asosiy kodga tegmasdan sinaysiz;
- bir necha odam bir loyihada bir-biriga xalaqit bermay ishlaydi.

Git'ni 2005-yilda Linux yaratuvchisi Linus Torvalds yozgan.

## Farqi jadvalda

| | Git | GitHub |
|---|---|---|
| Bu nima | Dastur | Internet xizmati |
| Qayerda | Kompyuteringizda | Bulutda |
| Internet kerakmi | Yo'q | Ha |
| Egasi | Ochiq kodli loyiha | Microsoft |
| Muqobillari | Mercurial, SVN | GitLab, Bitbucket |

## Asosiy tushunchalar

- **Repozitoriy (repo)** — Git kuzatayotgan loyiha papkasi.
- **Commit** — loyihaning izohli "surati". Shu nuqtaga qaytish mumkin.
- **Branch (tarmoq)** — asosiy koddan ajratilgan parallel nusxa.
- **Merge** — tarmoqni asosiy kodga qo'shish.
- **Push / pull** — o'zgarishni GitHub'ga yuborish / u yerdan olish.
- **Pull request** — "o'zgarishimni ko'rib, qabul qiling" degan taklif.

## Birinchi loyihani GitHub'ga joylash

1. [git-scm.com](https://git-scm.com) dan Git'ni o'rnating va [github.com](https://github.com) da akkaunt oching.
2. O'zingizni tanishtiring (bir marta qilinadi):

```bash
git config --global user.name "Ismingiz"
git config --global user.email "pochta@example.com"
```

3. Loyiha papkasida terminal ochib, birinchi commit'ni qiling:

```bash
git init
git add .
git commit -m "Birinchi versiya"
```

4. GitHub'da **New repository** ni bosib, bo'sh repo yarating.
5. Ikkalasini bog'lab, yuboring:

```bash
git branch -M main
git remote add origin https://github.com/login/loyiha.git
git push -u origin main
```

Sahifani yangilang, kodingiz GitHub'da ko'rinadi.

## Har kuni kerak bo'ladigan buyruqlar

| Buyruq | Vazifasi |
|---|---|
| `git status` | Nima o'zgarganini ko'rsatadi |
| `git add fayl` | Faylni commit'ga tayyorlaydi |
| `git commit -m "izoh"` | O'zgarishni saqlaydi |
| `git log --oneline` | Tarixni qisqa ko'rsatadi |
| `git diff` | Qaysi qatorlar o'zgarganini ko'rsatadi |
| `git switch -c nom` | Yangi tarmoq ochib, unga o'tadi |
| `git merge nom` | Tarmoqni joriy tarmoqqa qo'shadi |
| `git pull` | Yangiliklarni GitHub'dan oladi |
| `git push` | Commit'larni GitHub'ga yuboradi |
| `git restore fayl` | Saqlanmagan o'zgarishni bekor qiladi |

Oxirgisi bilan ehtiyot bo'ling: commit qilinmagan o'zgarish qaytib kelmaydi.

## Boshlovchilar xatolari

- **Parol va API kalitni yuklab yuborish.** Fayl keyin o'chirilsa ham tarixda qoladi. Maxfiy fayllarni oldindan `.gitignore` ga yozing, oshkor bo'lgan kalitni almashtiring.
- **"fix", "update", "aaa" kabi izohlar.** "Login formasidagi xato tuzatildi" deb yozing, bir oydan keyin o'zingizga kerak bo'ladi.
- **Haftada bitta ulkan commit.** Kichik va tez-tez saqlagan ma'qul.
- **`node_modules` kabi papkalarni yuklash.** Ular qayta o'rnatiladi, repoda o'rni yo'q.

## GitHub portfolio sifatida

Ish beruvchi rezyumedagi havolani ochib ko'radi. O'nta chala loyihadan ko'ra, tushunarli README'si bor ikki-uchta tugallangan loyiha yaxshiroq taassurot qoldiradi. README'da loyiha nima qilishi, qanday ishga tushirilishi va bitta skrinshot bo'lsin. Rezyume haqida [CV qo'llanmamizda](/blog/dasturchi-resume-cv-yozishda-nimalarga-etibor-berish-kerak-va-ishga-kirishga-yordam-beradigan-rezyumeni-qanday-yozamiz) yozganmiz.

## Ko'p beriladigan savollar

### GitHub pullikmi?

Asosiy imkoniyatlari bepul, shu jumladan yopiq repozitoriylar ham.

### Buyruqlarsiz ishlatsa bo'ladimi?

Ha, GitHub Desktop yoki VS Code ichidagi oynadan foydalanish mumkin. Lekin 5–6 ta asosiy buyruqni bilish baribir kerak bo'ladi.
