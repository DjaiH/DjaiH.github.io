# 🎄 SRO Kerst Reddingsactie

Een kleine kerstverrassing: een simpel, leuk browsergame in SRO-/zwembadstijl.

**Red de kindjes** die dreigen te verdrinken in het SRO-zwembad door ze aan te
tikken — maar **pas op voor de Gymsharks!** Tik je een haai aan (of laat je een
kindje verdrinken), dan kost dat een hartje. Vang 🎁 cadeautjes voor bonuspunten
en bouw een combo op door achter elkaar te redden.

## Spelen

Open `index.html` in een browser, of ga naar de GitHub Pages-site. Werkt op
desktop (klikken) en mobiel (tikken), en is te installeren als app (PWA) zodat
het ook offline werkt.

- 🧒 **Tik** = kindje redden (+punten, combo stijgt)
- 🦈 **Gymshark** = níet aanraken (−punten, −hartje)
- 🎁 **Cadeautje** = bonuspunten
- ❤❤❤ Drie levens — hou het zwembad veilig zo lang mogelijk!

## Techniek

Volledig buildless: één `index.html` met canvas + vanilla JS, een service worker
(`sw.js`) voor offline gebruik, een web-app-manifest en een SVG-icoon. Geen
dependencies, geen buildstap.
