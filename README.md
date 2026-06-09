# Tiratissima Prato — sito web

Sito vetrina **multipagina, responsive, bilingue (IT/EN)** per *Tiratissima — Pizza Lunga & Cocktail* (Prato).
Realizzato e sponsorizzato da **LuxLab**.

## Avvio in locale
Il sito è statico (HTML/CSS/JS) e usa percorsi relativi: va **servito** (non aperto con doppio clic, altrimenti i video/le foto non si vedono).

```bash
cd tiratissima-prato
python3 -m http.server 8080
# apri http://localhost:8080
```

Per esporlo con ngrok (come nel tuo stack):
```bash
ngrok http 8080
```

## Pagine
- `index.html` — home: hero con **video dei camerieri**, "Scopri il menu", storia, locale, riconoscimenti, contatti
- `menu.html` — menu cucina completo (pizze rosse/bianche, focaccISSIME, antipasti, dolci, bevande) + allergeni
- `cocktail.html` — CocktailISSIMI (signature "Comics", bevutissimi, spritz, analcolici)
- `brunchissimo.html` — il brunch della domenica
- `locale.html` — gli ambienti, il bancone, il dehor + galleria con lightbox
- `storia.html` — la storia del format
- `press.html` — rassegna stampa (link agli articoli) + premi/guide

## Lingue
Pulsante **IT / EN** in alto a destra (la scelta resta salvata). La struttura è pronta per altre lingue: ogni testo è in
`<span class="it">…</span><span class="en">…</span>`; per aggiungere FR/DE/ES basta aggiungere le classi e i pulsanti.

## Asset (sostituibili)
- `assets/img/` — foto (nomi parlanti: `pizza-*`, `cocktail-*`, `room-*`, `dehor-*`, `bar-*`, `exterior-*`, `dessert-*`, `box-*`, `sign-*`, `poster-*`)
- `assets/video/` — `video-hero.mp4` (camerieri/servizio), `video-interior.mp4`, `video-cocktail.mp4`, `video-brunch.mp4`, ecc.
- `assets/brand/` — i 4 riconoscimenti (Golosario, Gambero Rosso 2024/2025, Pizzerie Eccellenti)
- `assets/logo.svg` / `assets/logo-word.svg` — logo vettoriale (tracciato dal logo originale)
- `assets/favicon.svg` + PNG — **la "T" di Tiratissima**

Per cambiare una foto/un video basta sostituire il file mantenendo lo stesso nome.

## Rigenerare
Le pagine sono generate da `build.py` (dati menu, testi e componenti condivisi in `_style.css` / `_main.js`).
```bash
python3 build.py   # riscrive le pagine in questa cartella
```

## Note
- Contatti: **Prenota ora** apre la chiamata (`tel:`), più email e **Apri in Maps** (Apple Maps).
- Effetto pulviscolo dorato in hero: three.js (con fallback e rispetto di `prefers-reduced-motion`).
- Le foto del locale sono usate come ambiente del brand, senza attribuzioni di sede.
