# Aqua Plus

Istanbulda tezgâh ostiga o‘rnatiladigan suv filtri (teskari osmos) uchun landing sahifa.

Sahifa uch tilda ishlaydi — **turk**, **rus**, **o‘zbek** — va ochilganda qurilma tiliga qarab o‘zi tanlanadi.

## Fayllar

| Fayl | Nima |
|---|---|
| `index.html` | Saytning o‘zi — butun sahifa bitta faylda |
| `img/` | Rasmlar: hero banner, mahsulot suratlari, o‘rnatish fotolari |
| `og.jpg` | Havola ulashilganda ko‘rinadigan rasm |
| `favicon.svg` | Brauzer yorlig‘i belgisi |
| `robots.txt` | Qidiruv tizimlari uchun |
| `aqua-plus.html` | Manba fayl (sarlavhasiz, tahrirlash uchun) |

## Joylashtirish

Repo ildizining o‘zi tayyor sayt. Vercel yoki Netlify uchun qo‘shimcha sozlash kerak emas:

- **Root Directory:** `./`
- **Build Command:** yo‘q
- **Framework Preset:** Other

## Imkoniyatlari

- Uch til, qurilma tiliga qarab avtomatik tanlanadi
- Telegram va WhatsApp tugmalari — xabar oldindan to‘ldirilgan holda ochiladi
- Yillik xarajatni hisoblab ko‘rsatadigan kalkulyator
- Ikki narx paketi, har birida mahsulot surati
- Boshqaruv paneli: matn, narx va rasmlarni to‘g‘ridan-to‘g‘ri sahifada tahrirlash
- Bir tilda yozilgani qolgan ikkitasiga avtomatik tarjima qilinadi
- O‘zgarishlar bulut bazada saqlanadi — hamma darhol yangi holatini ko‘radi

## Texnologiya

Ramka ishlatilmagan: sof HTML, CSS va JavaScript. Yig‘ish (build) talab qilinmaydi.

Ma'lumotlar bazasi: Firebase Realtime Database.
