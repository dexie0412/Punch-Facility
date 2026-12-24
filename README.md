# Punch Facility

Een VR-game voor de **Meta Quest 3 en 3S** (alleen VR). Iets is ontsnapt uit sector 7: beweeg als een gorilla, sla het monster aan stukken en overleef samen met je vrienden.

De hele game staat in één bestand: `index.html`. Hij draait in de browser (WebXR) en gebruikt [three.js](https://threejs.org) via een CDN.

## Spelen op je Quest

1. Zet GitHub Pages aan (zie hieronder). Je krijgt dan een link zoals `https://dexie0412.github.io/Punch-Facility/`.
2. Zet je headset op en open die link in de **Meta Quest Browser**.
3. Vul je naam in en druk op **Start VR**.

### GitHub Pages aanzetten

1. Ga in deze repository naar **Settings → Pages**.
2. Kies bij *Source* voor **Deploy from a branch**.
3. Kies de branch **main** en de map **/ (root)**, en klik op **Save**.
4. Na een minuutje staat de game online op de link die GitHub laat zien.

## In de Meta Horizon Store

Testen op je eigen Quest en de game als echte app in de Store zetten: volg het stappenplan in [STORE.md](STORE.md). De app (APK) wordt automatisch gebouwd in **Actions → Quest-app bouwen**.

## Besturing

| | Quest |
|---|---|
| Lopen | Duw met je handen tegen de vloer en de muren, net als in Gorilla Tag |
| Springen / klimmen | Zwaai en laat los |
| Hoogte | Gaat vanzelf: de game meet hoe lang je bent en maakt je gorilla-klein |
| Kijken / draaien | Je hoofd, rechter joystick draait 45° |
| Slaan | Sla echt: hoe sneller, hoe meer schade |
| Menu | Verlaat VR |

Je leven, de ronde en het leven van het monster zie je op je linkerpols en op het scorebord aan de muur.

## Lobby en spelmodi

Je start in de **lobby**: een casual ruimte waar je vrij kunt rondlopen, klimmen en elkaar voor de lol wegslaan (dat doet geen schade, maar wel bloed en slierten). Verder staan er:

- vier **standbeelden**, één per spelmodus, met een groene **PLAY**-knop erop. Druk erop (met je hand, of klikken op pc) om die modus met iedereen in je kamer te starten.
- een **computer** met een toetsenbord dat je met je handen indrukt:
  - **KAMER**: typ een kamercode en druk ENTER. Iedereen met dezelfde code speelt samen. Standaard zit je in `PUBLIEK`.
  - **NAAM**: typ je naam
  - **KLEUR**: kies een van 10 kleuren met de cijfers
- een **spiegel** waarin je jezelf als gorilla ziet
- een **bord** met uitleg over de spelmodi

| Standbeeld | Modus | Wat je doet |
|---|---|---|
| Gorilla slaat een stenen monster | Versla het monster | Samen tegen het monster. Hoe vaak verslaan jullie hem in 5 minuten? |
| Rood monster met een gorilla in zijn klauw | Wees het monster | Eén speler is het monster. De gorilla's hebben 3 levens. (2+ spelers) |
| Oranje gorilla tikt een grijze | Infectie | Tikkertje: wie getikt wordt, is besmet en tikt mee. Overleef 4 minuten. (2+ spelers) |
| Gorilla op kratten met een zandloper | Overleven | Eén leven. Het monster wordt steeds sneller en kan niet dood. |

Raakt het monster een gorilla, dan komen er bloed en slierten vanaf zijn klauw. Gaat een gorilla dood, dan spat hij uit elkaar. Met de rode **STOP**-knop bij het startpunt in de facility ga je terug naar de lobby.

## Wat zit erin

- Gorilla-locomotion: handen die zich vastzetten op oppervlakken, met springen en klimmen
- Een facility met gangen, kratten, een platform, een loopbrug en een kapotte containment-cel
- Een monster dat je achtervolgt en na elke ronde sterker terugkomt
- Gore: bloedspatten die blijven liggen, wonden, armen die je eraf kunt slaan, uitrekkende "cheese pull"-slierten en een monster dat in stukken uit elkaar vliegt
- Power-ups: groene EHBO-kistjes verspreid door de facility geven +35 leven (tot 150) en komen na 20 seconden terug
- Trillen in je controllers en geluidseffecten

## Multiplayer

Spelers met dezelfde **kamercode** spelen samen (standaard `PUBLIEK`). De speler die het eerst in de kamer zat, houdt de tijd en de winnaar bij.

- **Via GitHub Pages en de Quest-app:** multiplayer loopt via internet met [PeerJS](https://peerjs.com). Je hebt geen eigen server nodig. De spelers verbinden direct met elkaar; de eerste in de kamer stuurt alles door. Sommige school- of bedrijfsnetwerken blokkeren dit; dan speel je solo.
- **Via de Claude-artifact:** multiplayer loopt via Claude. Dat werkt alleen voor ingelogde spelers die je **uitnodigt via Delen**. Wie de game via een **openbare link** opent, speelt solo.

## Lokaal testen

WebXR werkt alleen via `https` of `localhost`. Op je pc kun je testen met:

```
python3 -m http.server 8000
```

Open daarna `http://localhost:8000`.
