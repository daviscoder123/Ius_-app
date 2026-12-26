# Římské právo – učení (webová aplikace)

Samostatná aplikace bez serveru. Postup se ukládá v zařízení (localStorage prohlížeče), nic se nikam neodesílá.

## Nahrání na GitHub Pages
1. Na github.com vytvoř nový repozitář (např. `rimske-pravo`), veřejný.
2. Nahraj do něj všechny soubory z této složky: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-180.png`, `icon-192.png`, `icon-512.png`.
3. Settings → Pages → Source: „Deploy from a branch“, větev `main`, složka `/ (root)` → Save.
4. Za minutu až dvě je aplikace na `https://TVOJE-JMENO.github.io/rimske-pravo/`.

## Na plochu telefonu
- iPhone (Safari): Sdílet → Přidat na plochu.
- Android (Chrome): menu ⋮ → Přidat na plochu / Instalovat aplikaci.

## Důležité
- Postup je vázaný na zařízení a prohlížeč. Na jiném telefonu začneš znovu. Použij „Záloha postupu“ na domovské obrazovce (zkopíruješ kód a v jiném zařízení ho vložíš a načteš).
- Smazání dat webu v prohlížeči smaže i postup. Zálohuj.
- Aplikace funguje i offline (service worker). Když nahraješ novou verzi `index.html`, zvyš v `sw.js` číslo v `CACHE` (např. `rimske-pravo-v2`), jinak telefon ukáže starou verzi.
- Adresa se na GitHub Pages mění podle repozitáře. Jiná adresa = jiné uložiště, postup se nepřenese (použij zálohu).
