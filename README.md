# TV Nazorat

> Klinika va jamoat joylaridagi Android televizorlarni **bitta joydan** nazorat qiladigan va boshqaradigan Windows tizimi.

TV Nazorat lokal tarmoqdagi barcha Android TVlarni kuzatadi: TV yoniqmi, kerakli ilova (masalan **DMED** navbat ilovasi) ekranda turibdimi. Ilova yopilib qolsa — qayta ochadi, ekran o'chsa — uyg'otadi, belgilangan vaqtda ilovani yangilab turadi. Shuningdek **Reklama** funksiyasi orqali barcha TVlarga bir vaqtda rasm yoki video chiqarib, so'ng avtomatik asosiy ilovaga qaytaradi.

> ⚠️ **Diqqat:** bu dastur **litsenziyalangan**. Dasturni o'rnatganingiz bilan uni shunchaki ishlatib bo'lmaydi — ishga tushirish uchun dastur egasidan **aktivatsiya kaliti** olishingiz kerak. Pastdagi [Aktivatsiya](#-aktivatsiya-litsenziya) bo'limiga qarang.

---

## 🏗️ Tizim arxitekturasi

![Arxitektura](docs/architecture.svg)

Bitta Windows kompyuter **server** bo'ladi va doimiy fon xizmati sifatida ishlaydi. TVlar, boshqaruvchi brauzerlar va telefonlar u bilan bitta lokal tarmoqda bo'ladi. Server TVlarni `adb` orqali boshqaradi, media esa `DLNA` orqali uzatiladi.

---

## ✨ Nima qila oladi

- **Doimiy nazorat** — har bir TV yoniqmi, tarmoqdami, kerakli ilova ekrandami. Kompyuter yonganda o'zi ishga tushadi, oyna yopilsa ham fon­da davom etadi.
- **O'zini tuzatish** — ilovadan chiqilsa 10 soniya ichida qaytaradi (pult ko'p ishlatilayotgan bo'lsa 5 daqiqa kutadi), ekran o'chsa uyg'otadi, rejali vaqtda ilovani qayta ishga tushiradi.
- **📺 Reklama (broadcast)** — barcha (yoki tanlangan) TVlarga bir vaqtda rasm/video chiqaradi, belgilangan vaqt tugagach har bir TV avtomatik asosiy ilovaga qaytadi.
- **IP o'zgarishiga chidamli** — TVning IP manzili o'zgarsa, dastur uni MAC manzili bo'yicha qayta topadi.
- **Hisobot** — har bir TV ish vaqtining necha foizida tarmoqda va to'g'ri ishlaganini ko'rsatadi, Excelga yuklab olish mumkin.
- **Telefon va Telegram** — QR kod orqali telefondan boshqarish (PWA), yoki Telegram bot orqali uydan (VPNsiz) holat va buyruqlar.
- **Rollar** — Kuzatuvchi / Operator / Administrator huquqlari bilan bir necha xodim ishlashi mumkin.
- **Xavfsiz yangilanish** — yangi versiyalar RSA raqamli imzo bilan tekshiriladi; imzosiz fayl o'rnatilmaydi.

---

## 📺 Reklama funksiyasi

![Reklama oqimi](docs/broadcast.svg)

Muhim e'lon, video yoki rasmni bir tugma bilan barcha ekranlarga chiqaring. Media fayl dasturning o'z serveridan uzatilgani uchun Windows xavfsizlik devorini alohida sozlash shart emas.

| TV turi | Rasm | Video (mp4) |
|---|:---:|:---:|
| **Toptech** | ✅ | ✅ |
| **TCL** | ✅ | ✅ |
| **CVTE panel** | — | ✅ |

---

## 🚀 Avzalliklari

- **Bitta kompyuter yetarli** — alohida server, bulut yoki obuna kerak emas; dastur Windows xizmati sifatida doimiy ishlaydi.
- **Mustaqil (dependency-free)** — faqat standart Python kutubxonalari bilan yozilgan; qo'shimcha paketlarsiz bitta `.exe` ga yig'iladi.
- **O'rnatish oson** — bitta o'rnatuvchi fayl, UAC ruxsati, tamom.
- **Xavfsiz** — parollar xeshlanadi, sessiyalar imzolanadi, yangilanishlar imzo bilan tekshiriladi, HTTP faqat lokal tarmoqda.
- **Ko'p turdagi TV** — Toptech (Hisilicon), TCL (Google TV), CVTE/MaxHub panellari qo'llab-quvvatlanadi.
- **O'zbek tilida** — butun interfeys va qo'llanma o'zbekcha.

---

## ⚙️ Ishlash prinsipi

1. Server har bir TVni belgilangan oraliqda `adb` orqali so'roq qiladi: ekran holati, old­dagi ilova paketi.
2. Holat kutilganidan farq qilsa (ilova yopiq, ekran o'chgan), tegishli buyruq yuboriladi — uyg'otish, ilovani ochish yoki qayta ishga tushirish.
3. Reklama vaqtida nazorat vaqtincha to'xtaydi, media `DLNA` orqali chiqariladi, vaqt tugagach TVlar yana asosiy ilovaga qaytariladi.
4. Barcha hodisalar (kim, qachon, nima) yozib boriladi va hisobotga aylanadi.

Batafsil foydalanuvchi qo'llanmasi: **[QOLLANMA.md](QOLLANMA.md)**.

---

## 🔐 Aktivatsiya (litsenziya)

![Aktivatsiya](docs/activation.svg)

Dastur **aktivatsiya kaliti**siz ishlamaydi. Birinchi ishga tushirishda aktivatsiya ekrani chiqadi va kompyuterning **Kompyuter ID** si ko'rsatiladi:

1. Foydalanuvchi o'z **Kompyuter ID** sini dastur egasiga yuboradi.
2. Ega maxfiy kalit bilan shu ID ga mos **aktivatsiya kalitini** yasaydi va qaytaradi.
3. Foydalanuvchi kalitni kiritadi — dastur ochiladi.

Kalit **RSA raqamli imzo** bilan himoyalangan va faqat dastur egasi yasay oladi. Shu sababli har qanday foydalanuvchi **o'zidan haqiqiy kalit yasay olmaydi** — u egadan so'rashi shart.

---

## 💾 O'rnatish

**⬇️ Yuklab olish:** [TVNazorat-Setup-1.4.0.exe](https://github.com/abdullayevsardor01/tv-nazorat/raw/main/TVNazorat-Setup-1.4.0.exe) (versiya 1.4.0, 10 MB)

Qisqa o'rnatish yo'riqnomasi: **[ORNATISH.txt](ORNATISH.txt)**

1. Yuklab olingan o'rnatuvchini ishga tushiring.
2. UAC administrator ruxsatini bering.
3. O'rnatish tugagach dastur doimiy xizmat sifatida ro'yxatdan o'tadi va aktivatsiya ekrani ochiladi.
4. Egadan olingan kalitni kiriting, so'ng birinchi sozlash ustasini bajaring.

**Kirish:** `http://localhost:8090` (yoki bir tarmoqdan `http://<server-IP>:8090`).

**Talablar:** Windows 10/11 (64-bit), TVlar va kompyuter bitta lokal tarmoqda, administrator huquqi.

---

## 🧩 Texnologiya

- **Til:** Python (standart kutubxona, qo'shimcha paketlarsiz).
- **Yig'ish:** PyInstaller (bitta `.exe`) + Inno Setup (o'rnatuvchi).
- **TV boshqaruv:** `adb` (Android Debug Bridge), Google TV uchun pult protokoli.
- **Media:** `DLNA/UPnP` (MediaRenderer, AVTransport).
- **Xavfsizlik:** RSA PKCS#1 v1.5 imzolar (yangilanish va litsenziya), parol xeshlash, imzolangan sessiyalar.

---

## 📄 Mualliflik va foydalanish

© TV Nazorat. Barcha huquqlar himoyalangan.

Bu dastur **yopiq litsenziya** asosida tarqatiladi. Dasturdan foydalanish uchun dastur egasidan olingan **aktivatsiya kaliti** talab qilinadi. Ruxsatsiz tijorat maqsadida foydalanish, qayta tarqatish yoki himoyani chetlab o'tish taqiqlanadi.

Bu loyiha DMED yoki Uzinfocom bilan rasmiy aloqador emas; DMED faqat nazorat qilinadigan ilovaga misol sifatida keltirilgan.
