# Logotip Shazam z Bezierjevimi krivuljami

Šolska/fakultetna naloga za prikaz logotipa **Shazam** z uporabo kubičnih Bezierjevih krivulj v **HTML5** (Canvas in SVG), oblikovana po vzoru spletne strani aplikacije Shazam.

## Zahteve naloge in izvedba

1. **HTML5 Canvas (`bezierCurveTo`)**: izris modrega kroga in obeh belih členov z metodo `ctx.bezierCurveTo(cp1x, cp1y, cp2x, cp2y, x, y)` v JavaScriptu, vključno z možnostjo prikaza kontrolnih točk, sidrišč in tangent ter animacije risanja.
2. **Vektorski `<svg>`**: izris znaka z vektorskimi elementi `<svg>` in `<path>` s kubičnimi krivuljami ter možnostjo ogleda SVG kode.
3. **Priložena originalna slika**: v repozitoriju je priložena referenčna slika originalnega znaka (`Shazam_icon.svg`) za neposredno primerjavo.

## Struktura projekta

- `index.html` – semantična HTML5 struktura, `<svg>` izris in JavaScript logika za `<canvas>`
- `style.css` – oblikovanje strani v temno modrem Shazam slogu
- `Shazam_icon.svg` – priložena originalna slika znaka Shazam
- `README.md` – opis projekta

## Opomba

Logotip Shazam se v tem projektu uporablja izključno v izobraževalne namene (lastnik blagovne znamke je Apple Inc.).
