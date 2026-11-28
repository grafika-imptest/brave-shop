# Brave Shop – podklady pro kodéra

Grafický návrh šablony e-shopu Brave Shop je postavený jako **funkční statický prototyp**. Slouží jako předloha pro nakódování do e-shopového systému.
Obsahuje tři styly téže šablony: **Interiér**, **Sport** a **Výživa** (přepínač vlevo dole nebo parametr `?style=`).

- **Živý náhled:** https://grafika-imptest.github.io/brave-shop/
  - Interiér: https://grafika-imptest.github.io/brave-shop/?style=interior
  - Sport: https://grafika-imptest.github.io/brave-shop/?style=sport
  - Výživa: https://grafika-imptest.github.io/brave-shop/?style=nutrition
- **Zdrojové kódy:** https://github.com/grafika-imptest/brave-shop
- **Stažení jako ZIP:** https://github.com/grafika-imptest/brave-shop/archive/refs/heads/main.zip
- **Funkční předloha (původní demo):** https://demo.braveshop.cz/

> Stav k 26. 11. 2026 (verze v2).

---

## 1. Stránky

Web je jedna stránka (`dist/index.html`) s hashovým routerem. Všechny adresy jsou pod `https://grafika-imptest.github.io/brave-shop/…`

| Stránka | Adresa | Obsah |
|---|---|---|
| Úvod | `#home` | hero slider přes celou obrazovku, bento mozaika kategorií, karusely produktů s taby (Novinka / Akce / Bestseller / Výprodej), kolekce, „nakupte celý pokoj“ s hotspoty, manifest, pás značek, blog, výhody |
| Katalog | `#catalog/<kategorie>` | podkategorie, filtry (cena, materiál, barva, sklad…), řazení, mřížka / seznam, načíst další, počet na stránku |
| Detail produktu | `#product/<id>` | galerie se zoomem, varianty (barva, provedení, záruka), cena, sklad, specifikace, výrobce, poradna, související produkty, mobilní nákupní lišta |
| Košík (boční panel) | ikona košíku | rychlý přehled, doprava zdarma, „Přejít do košíku“ |
| Objednávka | `#checkout` | 4 kroky podle demo.braveshop.cz s ikonami: **1 Košík** (počty, odebrání, slevový kód BRAVE5 / JARO2026) → **2 Doprava a platba** (země ČR/SK, osobní odběr / Zásilkovna 89 Kč / PPL 149 Kč / expres 290 Kč, platby podle dopravy) → **3 Dodací údaje** (nabídka účtu, kontakt, fakturační adresa, firma, jiná doručovací adresa) → **4 Shrnutí** (kontrola s odkazy „upravit“, souhlas, odeslání) → poděkování. Vpravo vždy souhrn na světle šedém podkladu. |
| Účet | `#account` | přihlášení / registrace, objednávky, věrnostní body |
| Oblíbené / Porovnání | `#wishlist`, `#compare` | uložené produkty, porovnání až 4 produktů |
| Blog | `#page/blog`, `#article/<id>` | články |
| Obsahové stránky | `#page/<id>` | 20 stránek: o nás, kontakty, FAQ, doprava, vrácení, obchodní podmínky, soukromí, cookies, výrobci, dodavatelé, recenze, reference, poradna, rezervace konzultace, slovník, aktuality, události, mapa stránek, odstoupení od smlouvy |

Kategorie podle stylu:

| Styl | Kategorie | Produktů |
|---|---|---|
| Interiér | Obývací pokoj, Ložnice, Kuchyně a jídelna, Úložné prostory, Kancelář a pracovna, Zahrada a balkon, Výprodej | 24 |
| Sport | Cyklistika, Lyžování, Skialp a běžky, Snowboard, Turistika, Výprodej | 17 |
| Výživa | Superpotraviny, Ořechy a plody, Oříšková másla, Doplňky stravy, Přírodní kosmetika, Čaje a matcha, Výhodný výběr | 16 |

---

## 2. Technologie a spuštění

- Čisté HTML + CSS + JavaScript, **bez frameworku a bez buildu**. Knihovna Lenis (plynulý scroll) z CDN jsDelivr.
- Lokálně: Node ≥ 18

```bash
npm start       # http://127.0.0.1:5360
npm run check   # kontrola syntaxe JS
npm install     # jen pro testy (playwright-core)
npm test        # funkční testy v Edge (17 scénářů, všechny styly)
```

- Nasazuje se **jen obsah složky `dist/`** na libovolný statický hosting (cesty jsou relativní, server nepotřebuje přepisovací pravidla).
- **Cache-busting:** po změně CSS/JS zvýšit `?v=N` u odkazů v `dist/index.html` (teď `v=11`).
- Nasazení náhledu na GitHub Pages: `git subtree split --prefix dist -b gh-pages && git push -f origin gh-pages`.

---

## 3. Struktura

```
dist/index.html                kostra: hlavička, mega menu, patička, modaly, pořadí skriptů
dist/presets.js                DATA všech tří stylů – viz kapitola 4
dist/app.js                    jádro: router, render, košík, pokladna, filtry, hledání, účet,
                               oblíbené, porovnání, CZK/EUR, chat, cookies, obsahové stránky
dist/experience.js             šablony v2: hero slider, bento, karusely, detail produktu,
                               mega menu s náhledy, přepínač stylů, přechody
dist/checkout.js               proces objednávky ve 4 krocích (přepisuje checkout() z app.js; data SHIP, PAY)
dist/motion.js                 Lenis, reveal animace, kontextový kurzor, magnetická tlačítka
dist/styles.css                všechny styly (styly se přepínají přes body[data-style=…])
dist/assets/m/                 fotky produktů a scén (name.webp 1600 px + name-s.webp 720 px)
dist/assets/logos/             zástupná loga značek
dist/assets/brave-shop-logo*.svg   logo (tmavé / bílé)
tools/                         testy, screenshoty, příprava fotek a log (nejsou potřeba pro provoz)
raw/                           originály fotek – NENÍ v repozitáři
```

Funkce v `app.js` jsou globální a `experience.js` je přepisuje (`home`, `card`, `productPage`…). Pořadí skriptů: presets → app → experience → checkout → motion.

---

## 4. Data (co bude v e-shopu)

Veškerý obsah je v `dist/presets.js` v objektu `BRAVE_PRESETS` (klíče `interior`, `sport`, `nutrition`):

| Část | Obsah | V e-shopu jako |
|---|---|---|
| `products` | název, značka, cena, původní cena, štítek, kategorie, podkategorie, varianty, sklad, parametry, hodnocení, fotky | katalog produktů |
| `categories`, `subcategories` | kategorie a podkategorie | strom kategorií |
| texty sekcí, `articles` | hero, kolekce, manifest, blog | obsahové bloky / blog |
| `categoryImages` | fotky kategorií do mega menu a bento | obrázek kategorie |

- **Stav v prohlížeči** (`localStorage`, klíče `brave-*`): košík, oblíbené, porovnání a objednávky zvlášť pro každý styl, souhlas s cookies, měna, uživatel.
- **Maketa bez backendu:** pokladna, platby, účet, formuláře (poradna, newsletter, hlídání ceny) a chat nic neodesílají – napojit v e-shopu.
- Hodnocení Heureka 4,9 / 5 je ilustrační → skutečný widget.

---

## 5. Klíčové funkce k zachování

1. **Hero slider** přes celou obrazovku pod průhlednou hlavičkou, hlavička se při scrollu dolů skrývá.
2. **Produktová karta** 4:5, při najetí prolnutí do fotky v interiéru, rychlý nákup, oblíbené, porovnání.
3. **Mega menu** s podkategoriemi a náhledem fotky.
4. **Karusely** tažením myší se setrvačností a ukazatelem průběhu.
5. **Detail produktu** – galerie (na mobilu posuvná), lepicí panel s nákupem, varianty, mobilní nákupní lišta.
6. **Katalog** – filtry, řazení, živé hledání bez diakritiky, načíst další.
7. **Kontextový kurzor** („Zobrazit“, „Táhnout“, „Zvětšit“) a magnetická tlačítka – jen na desktopu.
8. **Přístupnost** – fokus, klávesnice, dialogy, `prefers-reduced-motion` (vše statické), mobil 390 px bez vodorovného přetečení.

---

## 6. Design

- **Písmo** (Google Fonts): **Geist** (300–700) pro vše.
- **Barvy**: tokeny v `:root` v `styles.css` – bílý podklad `#fff`, text `#111110`, linky `#e8e8e4`, dlaždice `#f3f2ef`. Akcent podle stylu: Interiér `#9a5b34`, Sport `#c8f03c`, Výživa `#4f7a2e`.
- **Logo**: `dist/assets/brave-shop-logo.svg` (tmavé), `brave-shop-logo-white.svg` (nad fotkou), favicon `dist/favicon.svg`.
- Responzivita: hlavní zlomy 1000 px a 760 px.

---

## 7. Obrázky

- Všechny fotky jsou **generované přes Magnific (AI)** a nezobrazují skutečné výrobky – před ostrým provozem nahradit fotkami z katalogu (nebo ověřit licenci).
- Formát WebP ve dvou šířkách přes `srcset`: `name.webp` (max 1600 px) a `name-s.webp` (720 px).
- **Loga značek** v pásu „V dobré společnosti“ jsou smyšlená (zástupná) – nahradit logy skutečných výrobců.
- Texty na obalech Výživy jsou ilustrační, nejde o skutečné etikety ani výživová tvrzení.

---

## 8. Otevřené body

- Který styl půjde do ostrého provozu (každý obchod používá jen jeden).
- Převod do e-shopového systému – hashové URL vyhledávače neindexují dobře.
- Napojení pokladny, plateb, účtu a formulářů.
- Skutečná produktová data, fotky a loga značek.
