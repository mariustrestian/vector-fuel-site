# VECTOR FUEL — două versiuni ale aceluiași site

Proiect academic (Programare Web). Site fictiv pentru o rețea de stații de alimentare din Moldova.

| Folder | Descriere |
|---|---|
| `native-css/` | HTML5 + CSS3 nativ (o singură foaie de stil: `css/style.css`) |
| `tailwind/` | Același conținut, stilizat cu Tailwind CSS (clase utilitare în HTML) |

## Versiunea cu CSS nativ
Deschideți `native-css/index.html` în browser. Nu necesită instalare.

## Versiunea cu Tailwind
Necesită Node.js (versiunea LTS).

```
cd tailwind
npm install
npm run build      # generează css/output.css (o singură dată)
npm run watch      # sau: regenerează automat la fiecare modificare
```

Apoi deschideți `tailwind/index.html` în browser.
Fișierul `css/output.css` este generat; după orice modificare de clase în HTML, rulați din nou comanda.

Culorile brandului sunt definite în `tailwind/src/input.css` (blocul `@theme`).

## Sursa prețurilor
Plafoane maxime de referință ANRE, 12–14 decembrie 2026: https://anre.md/?id=289
VECTOR FUEL este o companie fictivă; locațiile și datele de contact sunt demonstrative.

## Site-ul pe Vercel:
CSS nativ: https://vector-fuel-site-native-css.vercel.app/
Tailwind: https://vector-fuel-site-tailwind.vercel.app/
