# RingSizer — meranie veľkosti prsteňa

Jednostránková webová aplikácia (čisté HTML/JS, bez závislostí) na zistenie veľkosti
prsteňa priamo v mobilnom prehliadači. Stačí otvoriť `index.html`.

## Metódy merania

1. **Prst na displeji** (primárna metóda) — displej sa skalibruje platobnou kartou
   (norma ISO/IEC 7810: 53,98 × 85,60 mm; používa sa kratšia strana, aby sa karta
   zmestila na displej telefónu v portréte) a prst sa zľahka priloží medzi dve
   čiary, ktoré sa posuvníkom prisunú k jeho okrajom. Prepínačom sa dá namiesto
   prsta zmerať aj vnútorný priemer existujúceho prsteňa (±0,1 mm). Kalibrácia
   sa ukladá do `localStorage`.
2. **Fotka s mincou** (±0,5 mm) — na fotke prsta s mincou (eurové mince so známym
   priemerom) sa natiahnu dve meracie čiary; pomer pixelov dá šírku prsta.
   Pri ťahaní bodov sa zobrazuje lupa pre presné umiestnenie.
3. **Papierik / špagát** — klasická metóda s meraním obvodu, plus prevodná tabuľka
   EU (obvod v mm) / US / UK.

## Prečo nie LiDAR?

LiDAR v iPhone má hĺbkové rozlíšenie rádovo v milimetroch (~5 mm), zatiaľ čo rozdiel
medzi susednými veľkosťami prsteňa je ~0,3 mm v priemere. Navyše by vyžadoval natívnu
iOS aplikáciu. Kalibrovaný displej a referenčný objekt (karta/minca) sú presnejšie
a fungujú na každom zariadení.

## Prevody veľkostí

- **EU** = obvod prsta v mm (ISO 8653)
- **US**: priemer `d = 11,6306 + 0,8128 × veľkosť`
- **UK**: obvod `c = 37,4 + 1,257 × (index písmena − 1)`, A–Z s polovičnými krokmi
