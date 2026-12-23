# 🎄 SRO Kerst Reddingsactie

Een kleine kerstverrassing: een simpel, leuk browsergame in SRO-/zwembadstijl.

Badjuf **Tabitha** heeft jouw hulp nodig! **Red zo veel mogelijk kindjes** in
**60 seconden** door ze aan te tikken — maar **raak géén haai aan**, want dan is
het meteen voorbij. Haal je de 60 seconden? Dan krijg je je beloning via de
QR-code.

## Spelen

Open `index.html` in een browser, of ga naar de GitHub Pages-site. Werkt op
desktop (klikken) en mobiel (tikken), en is te installeren als app (PWA) zodat
het ook offline werkt.

- 🧒 **Tik** = kindje redden (+punten, combo stijgt)
- ⭐ **Goudkindje** = zeldzaam bonuskindje, flink extra punten
- 🦈 **Haai** = níet aanraken — één tik en de dienst is voorbij!
- ⏱️ **60 seconden** — overleef de dienst en red zo veel mogelijk kindjes
- 🎉 Haal de finish en je krijgt de beloning via de QR-code
- 🔊 **Geluid aan/uit** met de knop rechtsboven (muziekje + effecten); trilt mee op mobiel
- Een korte **3·2·1-aftelling** voordat de dienst begint

## Techniek

Volledig buildless: één `index.html` met canvas + vanilla JS, een service worker
(`sw.js`) voor offline gebruik, een web-app-manifest en een SVG-icoon. Geen
dependencies, geen buildstap. Tabitha is een inline SVG-illustratie.

De SRO-huisstijl is overgenomen van sro.nl: het officiële SRO-logo (ingesloten
als data-URI zodat het offline werkt) en de merkkleuren marineblauw `#202868`
en cyaan `#0098e0`.
