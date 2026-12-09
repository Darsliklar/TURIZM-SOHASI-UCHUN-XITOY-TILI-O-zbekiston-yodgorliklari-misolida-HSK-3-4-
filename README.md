# Turizm sohasi uchun xitoy tili — audio va darslik sayti

GitHub Pages uchun tayyor sayt.

## Fayllar

| Fayl | Vazifasi |
|---|---|
| `index.html` | Audio sahifa. `index.html?=1` — 1-darsning audiolari, `index.html?=40` — 40-dars. Raqamsiz ochilsa, 40 darsning ro‘yxati chiqadi. |
| `darslik.html` | Darslikning to‘liq veb-nusxasi, **parol bilan shifrlangan** (AES-256). Parolsiz faqat kirish oynasi ochiladi. Har bir darsning “Yangi so‘zlar”, “Dialog” va “Gid matni” bo‘limi yonida pleyer bor. `darslik.html#dars-5` — 5-dars. |
| `admin.html` | Admin panel: kod yaratish, muddat uzaytirish, qurilmalar, so‘rovlar, to‘lov ma’lumoti. Parol bilan kiriladi. |
| `qr/` | Darslikka bosilgan QR-kodlar (`D01.png` … `D40.png`, `index.png` — bosh sahifa). |
| `HAVOLALAR.txt` | 40 darsning to‘liq havolalari. |

Havola quyidagi shakllarda ham ishlaydi: `index.html?=1`, `index.html?1`, `index.html?d=1`, `index.html#1`.

## Audio va matnlar (kod bilan)

Audio fayllar va xitoycha matnlar bu omborda **yo‘q**: ular Supabase’dagi yopiq joyda saqlanadi (`hsk-xotira` loyihasi, `darslik` sxemasi, `darslik-audio` bucket, `darslik` edge funksiyasi).

- QR kod `index.html?=N` sahifasini ochadi. Birinchi marta kod so‘raladi (`TUR-XXXX-XXXX`), keyin qurilma uni eslab qoladi.
- Kod to‘g‘ri bo‘lsa, server o‘sha dars matnini va 3 soat amal qiladigan audio havolalarini beradi (ayol va erkak ovozi).
- Bitta kod belgilangan sondagi qurilmada ishlaydi (standart 3 ta).
- Kod muddati **birinchi kiritilgan kundan** hisoblanadi; umrbod kod ham bo‘lishi mumkin.
- Kodi yo‘q yoki muddati tugagan foydalanuvchi sahifadan obuna so‘rovi qoldiradi; so‘rovlar admin panelda ko‘rinadi.

Pleyerda: ayol/erkak ovozi, tezlik 0.10–2.00×, balandlik 0–200%, matnni yashirish.

**Bu omborga hech qachon mp3 yoki ochiq matn yuklamang** — ombor ochiq.

## Manzillar

- Bosh sahifa: https://darsliklar.github.io/TURIZM-SOHASI-UCHUN-XITOY-TILI-O-zbekiston-yodgorliklari-misolida-HSK-3-4-/index.html
- 1-dars audiosi: https://darsliklar.github.io/TURIZM-SOHASI-UCHUN-XITOY-TILI-O-zbekiston-yodgorliklari-misolida-HSK-3-4-/index.html?=1 (… ?=40)
- Darslik matni: https://darsliklar.github.io/TURIZM-SOHASI-UCHUN-XITOY-TILI-O-zbekiston-yodgorliklari-misolida-HSK-3-4-/darslik.html

Darslikdagi QR-kodlar aynan shu manzillarga olib boradi. **Ombor nomini va `Darsliklar` username’ini o‘zgartirmang** — aks holda bosilgan QR-kodlar ishlamay qoladi.

## GitHub’ga joylash

1. Ombor: https://github.com/Darsliklar/TURIZM-SOHASI-UCHUN-XITOY-TILI-O-zbekiston-yodgorliklari-misolida-HSK-3-4-
2. Shu papkadagi hamma narsani omborga yuklang (Add file → Upload files). Fayllar 100 MB dan kichik bo‘lishi kerak, Git LFS ishlatmang.
3. Settings → Pages → Source: “Deploy from a branch”, Branch: `main`, papka: `/ (root)` → Save.
4. Bir-ikki daqiqadan keyin sayt yuqoridagi manzilda ochiladi.

## Darslik matni yangilansa

`darslik.html` shifrlangan holda saqlanadi. Ochiq (shifrlanmagan) nusxani bu omborga hech qachon yuklamang: ombor ochiq, uni istalgan odam ko‘ra oladi. Yangilash kerak bo‘lsa, yangi nusxa kompyuterda shifrlanib, faqat shifrlangan fayl yuklanadi.
