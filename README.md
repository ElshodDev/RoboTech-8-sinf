# RoboTech — 8-sinf Informatika va AT (2-BSB Amaliy loyihasi)

Ushbu repozitoriy 8-sinf "Informatika va axborot texnologiyalari" fanidan **I yarim yillik 2-BSB** nazorat ishini **Bloknot (Notepad)** dasturi yordamida bajarish bo'yicha to'liq qo'llanma va tayyor kodlarni o'z ichiga oladi.

**Saytning jonli ko'rinishi (Namuna):** https://elshoddev.github.io/RoboTech-8-sinf/

---

## Loyihani kompyuterga yuklab olish va ishga tushirish

1. Yuqoridagi yashil **Code** tugmasini bosing.
2. **Download ZIP** bandini tanlab, arxivni kompyuteringizga yuklab oling.
3. Arxivni **Ish stoliga (Desktop)** chiqaring (Extract Here).
4. Papka ichidagi **index.html** faylining ustiga ikki marta bosib, brauzerda oching.

---

## BSB Topshiriqlarining bosqichma-bosqich tahlili va kodlar sharhi

### 1-topshiriq: Papkalar tizimi va HTML hujjat skeletini yaratish [3 ball]
* `<!DOCTYPE html>` — brauzerga bu hujjat zamonaviy HTML5 standartida yozilganini bildiradi.
* `<meta charset="UTF-8">` — matnlar va belgilar brauzerda xatosiz, to'g'ri ko'rinishini ta'minlaydi.
* `<title>RoboTech Home</title>` — brauzerning eng yuqori qismidagi sarlavha nomini belgilaydi (`robots.html` sahifasida `RoboTech Robots`).
* **Eslatma:** Bloknotda saqlayotganda fayl turini **All Files** qilib tanlash va oxiriga albatta **.html** yozish shart.

### 2-topshiriq: Matnlar, ro'yxatlar va giperhavolalar bilan ishlash [9 ball]
* `<h1>` va `<h2>` — 1- va 2-darajali sarlavha teglari (`h1` eng kattasi).
* `<b><i><u>` — matnni bir vaqtda **qalin**, *kursiv* va <u>tagiga chizilgan</u> qiladi.
* `<ol>` — raqamlangan ro'yxat (`STEPS TO BUILD A ROBOT`), `<ul>` — belgili ro'yxat (`ROBOT COMPONENTS`).
* `<a href="...">` — ichki (`robots.html`) va tashqi (`https://...`) giperhavolalar.

### 3-topshiriq: Veb-sahifaga rasmlar joylashtirish [4 ball]
* `<img src="images/robot1.jpg" width="300" align="right">` — `images` papkasidagi rasmlarni eni 300px o'lchamda o'ng tomonga tekislab joylashtiradi.

### 4-topshiriq: Sahifa dizayni, shriftlar va ranglarni sozlash [9 ball]
* `background-color: #EAF4EC` — sahifaning och yashil orqa foni.
* `font-family: Verdana` — sarlavhalar shrifti (`#3F4FA0` va `#663F85` ranglarida).
* `color: #264540; background-color: #E1E6F4` — navigatsiya havolalari dizayni.

### 5-qadam: Ikkinchi sahifa (`robots.html`) va o'zaro bog'lanishni tekshirish
1. `index.html` sahifasini ochib, barcha dizayn va rasmlarni tekshiring.
2. Menyudagi **Robots** havolasi orqali `robots.html` sahifasiga o'ting.
3. **Back to Home** havolasi orqali yana `index.html` sahifasiga qayting.
