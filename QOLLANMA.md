# TV Nazorat — qisqa qo'llanma

Android TVlarni bitta joydan kuzatadi: TV yoniqmi, kerakli ilova ekranda turibdimi. Ilova yopilib qolsa qayta ochadi,
ekran o'chsa uyg'otadi, belgilangan vaqtda ilovani yangilab turadi.

## Nima kerak

* Windows 10 yoki 11 (64-bit). Python va boshqa dasturlar kerak emas.
* Kompyuter TVlar bilan **bitta tarmoqda** bo'lsin va ish vaqtida yoniq tursin.
* O'rnatish uchun administrator huquqi.

## O'rnatish

1. `TVNazorat-Setup-1.3.5.exe` ni ishga tushiring.
2. Windows ko'k oynada **"Windows protected your PC"** deb ogohlantiradi. Sabab: dasturda pullik raqamli imzo
   (code signing) yo'q. **More info → Run anyway** (Подробнее → Выполнить в любом случае) ni bosing.
   Faylni faqat o'zingiz ishongan odamdan oling.
3. "Qo'shimcha amallar" oynasida **Google adb** ni belgilang. U Google saytidan yuklanadi (taxminan 8 MB) va TVlarni
   boshqarish uchun kerak. Faqat "tarmoqda bormi" deb kuzatmoqchi bo'lsangiz, shart emas.
4. Oxirida dastur ochiladi va sozlash ustasi chiqadi.

## Birinchi sozlash (4 qadam)

1. **Parol** — telefon yoki boshqa kompyuterdan kirish uchun ham shu parol ishlatiladi.
2. **Ilova** — TVlarda turishi kerak bo'lgan ilova (DMED yoki boshqasi).
3. **Ish vaqti** — shu kun va soatlarda TVlar yoniq bo'lishi kerak. Boshqa vaqtda o'chiq TV muammo hisoblanmaydi.
4. **TVlar** — "Tarmoqni skanerlash" ni bosing, keraklilarini belgilang. Belgilanmagan qurilmaga dastur tegmaydi.

Har bir TV uchun profil tanlanadi:

| Profil | Nima qiladi |
|---|---|
| **Ilova ekrani** | kuzatadi, uyg'otadi, ilovani ochadi va qayta ishga tushiradi |
| **Fleshkadan video** | ekran yoniqligi va video pleyer ochiqligini kuzatadi; o'zi buyruq yuborishi alohida yoqiladi |
| **Faqat kuzatish** | tarmoqda bor-yo'qligini ko'rsatadi, TVga hech qanday buyruq yubormaydi |

## Har bir TVda bir marta bajariladigan ish

"Ilova ekrani" profilidagi TVda pult bilan:

1. Sozlamalar → Qurilma haqida → **Build / Сборка** ni 7 marta bosing.
2. Dasturchi sozlamalari → **USB debugging** ni yoqing ("Network debugging / Сетевая отладка" bo'lsa, uni ham).
3. 20–30 soniyada TV ekranida savol chiqadi: **Always allow** ni belgilab, OK ni bosing.

ADB ochilmagan TVda dastur faqat uning tarmoqda bor-yo'qligini ko'radi, boshqara olmaydi. Istisno: Google TV (pastda).

## Google TV'ni ADB'siz ulash

Google TV va yangi Android TVlarni (masalan TCL) telefon pultlari ishlatadigan protokol orqali ulash mumkin. Skaner bunday
TVni topsa, kartasida **TVni ulash** tugmasi chiqadi (profil "Faqat kuzatish" bo'lmasligi kerak).

1. TV yoniq tursin va yonida bo'ling. **TVni ulash** ni bosing.
2. TV ekranida 6 belgili kod chiqadi. Uni 3 daqiqa ichida dasturga kiriting. Bu bir marta qilinadi.

Shundan keyin ekran yoniqligi va ochiq ilova ko'rinadi, TVni yoqish-o'chirish, ilovani ochish va **Pult** ishlaydi.
Skrinshot, TVni sozlash, qayta yuklash va ilovani rejali qayta ishga tushirish uchun baribir ADB kerak.

## Fleshkadan video ko'rsatadigan TV

1. TVni tahrirlab, profilini **Fleshkadan video** qiling va TVni ulang (yuqoridagidek yoki ADB orqali).
2. TVda videoni odatdagidek pult bilan ishga tushiring.
3. Dasturda shu TV kartasida ⋯ → **Ekrandagi ilova — video pleyer**. Endi pleyer yopilsa yoki ekran o'chsa xabar keladi.
4. Pleyer ochilgach video o'zi boshlanmasa: **Pult** → "Pleyerni ochish", keyin "Yozib olish", videoni pult tugmalari
   bilan ishga tushiring va saqlang. Dastur keyin shu tugmalarni o'zi bosadi.
5. "Videoga qaytarish" to'g'ri ishlashini tekshirgach, xohlasangiz tahrirlash oynasida **Avtomatik** ni yoqing.

Dastur pleyer ochiqligini biladi, lekin video aynan o'ynayotganini yoki pauzada turganini bila olmaydi. Fleshkadagi papkalar
o'zgarsa, tugmalarni qayta yozib oling.

## Kundalik ishlatish

* **Ochish**: ish stolidagi yorliq yoki soat yonidagi ikonka. Boshqa kompyuter yoki telefondan:
  `http://<shu kompyuter IP manzili>:8090`.
* **Ikonka rangi**: yashil — hammasi joyida, qizil — muammo bor, kulrang — server ishlamayapti yoki hali sozlanmagan.
* **Ikonka menyusi** (o'ng tugma): ochish, holat, serverni qayta ishga tushirish, parolni unutdim, chiqish.
* Oynani yoki ikonkani yopsangiz ham **kuzatuv fonda davom etadi** va kompyuter yonganda o'zi ishga tushadi.
* **Yangi TV** tarmoqda paydo bo'lsa, sahifa tepasida xabar chiqadi. Siz tasdiqlamaguningizcha u boshqarilmaydi.
* **TVning IP manzili o'zgarsa**, dastur uni MAC manzili bo'yicha o'zi topadi (30 daqiqagacha, TV yo'qolgan bo'lsa 10 daqiqagacha).
* Ish vaqtida dastur kompyuterni uxlatmaydi. Baribir uxlasa yoki o'chsa, "Hodisalar"da qachondan qachongacha kuzatuv
  ishlamagani yoziladi. Uxlab yotgan kompyuterni dastur o'zi uyg'ota olmaydi.

## Telefondan boshqarish

Dasturda yuqoridagi **Telefon** tugmasini bosing.

**Klinika ichida (o'sha Wi-Fi).** Chiqqan QR kodni telefon kamerasi bilan skanerlang va **Ulash** ni bosing. Parol so'ralmaydi.
Kod 5 daqiqa va faqat bir marta ishlaydi, uni begonaga ko'rsatmang. Keyin brauzer menyusidan "Bosh ekranga qo'shish" ni
tanlasangiz, telefonda dastur ikonkasi paydo bo'ladi.

**Telegram bot.** Muammo xabarlari va buyruqlar Telegram'da, uydan ham ishlaydi, VPN kerak emas.

1. Telegram'da **@BotFather** ga `/newbot` yuboring, botga nom bering, u bergan tokenni nusxalang.
2. Dasturda: Telefon → Telegram bot → tokenni qo'ying → **Botni ulash**. Tokenni hech kimga bermang.
3. **Odam ulash** ni bosing, chiqqan QR kodni telefonda skanerlab, **Start** ni bosing. Har bir odam uchun alohida kod.

Buyruqlar: `/holat` (umumiy holat), `/tvlar` (TVni tanlab uyg'otish, ilovani ochish yoki qayta ishga tushirish), `/uzish`.
Bot faqat siz ulagan odamlarga javob beradi. TV nomlari va holati Telegram serverlari orqali o'tadi. Skrinshot yuborish
standart holatda o'chiq, chunki ekranda bemorlar ismi bo'lishi mumkin. Server kompyuteri o'chiq bo'lsa, bot javob bermaydi.

**Tashqaridan to'liq interfeys (VPN).** Shu kompyuterga va telefonga **Tailscale** (tailscale.com) o'rnating, ikkalasida bitta
hisob bilan kiring. Keyin Telefon oynasida ikkinchi QR kod chiqadi. Routerda port ochmang: aloqa shifrlanmagan holda
internetga chiqib qoladi.

**Telefon yo'qolsa:** Telefon → **Hamma qurilmalardan chiqarish**, Telegram uchun esa o'sha odam yonidagi **Uzish**.

## Bir necha kishi ishlatsa (rollar)

**Sozlamalar → Foydalanuvchilar** da har bir xodimga ism, parol va rol bering:

| Rol | Nima qila oladi |
|---|---|
| **Kuzatuvchi** | TVlar holati va hisobotni ko'radi. Skrinshot va buyruqlar yopiq. |
| **Operator** | Yuqoridagilar, skrinshot, pult va TVlarga buyruqlar (ochish, uyg'otish, qayta yuklash). |
| **Administrator** | Hamma narsa: TV qo'shish, sozlamalar, Telegram, foydalanuvchilar. |

* Asosiy administrator (birinchi sozlashda parol qo'ygan odam) kirishda ism maydonini bo'sh qoldiradi.
* Rol o'zgarsa, darhol kuchga kiradi. Parol almashtirilsa yoki foydalanuvchi o'chirilsa, u hamma qurilmada dasturdan chiqariladi.
* **Telefon** tugmasidagi QR kod telefonni shu kodni ochgan odamning nomi va roli bilan ulaydi.
* Foydalanuvchilar qo'shilgach, hodisalarda buyruqni kim bergani yozilib boradi: “Qo'lda (Olim): …”.
* Telegramga odam ulashda “faqat ko'rsin, buyruq bermasin” ni belgilash mumkin.

## Hisobot

**Hisobot** tugmasi har bir TV ish vaqtining necha foizida tarmoqda bo'lgani va ekrani to'g'ri ishlaganini ko'rsatadi. Jadvalni Excel uchun yuklab olsa bo'ladi.

* Hisobot 1.3.0 o'rnatilgan kundan yig'ila boshlaydi, undan oldingi kunlar yo'q.
* Faqat **ish vaqti** hisoblanadi. Kompyuter o'chiq bo'lgan payt TVlarga yozilmaydi, lekin “kuzatilgan” foizi kamayadi.
* “—” belgisi: ekran ko'p vaqt ko'rinmagan (ADB yoqilmagan TV). Bunday TVda faqat tarmoqda bor-yo'qligi ma'lum.
* Telegram ulangan bo'lsa, **Telefon** oynasida “Ish vaqti tugagach kunlik hisobot yuborish” ni yoqing.

## Parol unutilsa

Dastur o'rnatilgan kompyuterda: soat yonidagi ikonka → o'ng tugma → **Parolni unutdim…**. TVlar va sozlamalar saqlanadi.

## Yangilash va o'chirish

* **Yangilash (qo'lda)**: yangi setup faylni ustidan ishga tushiring. Sozlamalar, TVlar va parol saqlanadi.
* **Yangilash (dastur ichidan)**: **Sozlamalar → Yangilanish** ga dasturni bergan odamdan olingan manzilni yozing. Dastur har kuni tekshiradi. “Yuklab olish” dan keyin shu kompyuterda soat yonidagi ikonka → o'ng tugma → **Yangilanishni o'rnatish**. Nashr qiluvchining raqamli imzosi bo'lmagan fayl o'rnatilmaydi. Telefondan o'rnatib bo'lmaydi.
* **O'chirish**: Windows sozlamalari → Ilovalar → TV Nazorat → O'chirish. Sozlamalarni ham o'chirish-o'chirmaslik so'raladi.
* Sozlamalar joyi: `C:\ProgramData\TV Nazorat` (`data` papkasini faqat administrator ocha oladi).
  Loglar: `data\tvmon.log`, o'rnatish logi: `setup.log`.
* **Boshqa kompyuterga ko'chirish**: `data` papkasidan `config.json` va `tvs.json` ni ko'chiring. TVlarda "Always allow"
  ni qayta bosmaslik uchun `C:\Windows\System32\config\systemprofile\.android` dagi `adbkey` va `adbkey.pub` ni ham.

## Muhim

* Bitta TVni **bir vaqtda ikkita kompyuterdan** boshqarmang: ikkalasi ham buyruq yuboradi.
* "Jadvaldan tashqari TV ekranini o'chirish" sozlamasi standart holatda o'chiq. Ba'zi TVlar (masalan Toptech A101)
  o'chgandan keyin masofadan yonmaydi, pult kerak bo'ladi. Avval bitta TVda sinang.
* Bir tarmoqdagi boshqa odamlar ham kirish sahifasini ko'ra oladi, shuning uchun parolni oddiy qo'ymang.
  Aloqa shifrlanmagan (HTTP): dasturni internetga ochmang.

## Sinab ko'rish (TVlarsiz)

`"C:\Program Files\TV Nazorat\TVNazorat.exe" --demo` — soxta TVlar bilan alohida nusxa ochiladi, haqiqiy sozlamalarga
tegmaydi.
