# Punch Facility op je Quest en in de Meta Horizon Store

Er zijn drie stappen. Doe ze in deze volgorde:

1. **Snel testen in de browser** van je Quest (2 minuten)
2. **Testen als echte app** op je eigen Quest (de APK)
3. **In de Store zetten**

---

## 1 · Snel testen in de browser

1. Zet je Quest op en open de **Meta Quest Browser**.
2. Ga naar **https://dexie0412.github.io/Punch-Facility/**
3. Druk op **Start VR**.

Elke wijziging in de game staat hier binnen een minuut online.

---

## 2 · Testen als echte app op je eigen Quest

### A. Developer Mode aanzetten (één keer)

Dit kan alleen als je een Meta developer-account met een organisatie hebt (zie het Developer Dashboard).

1. Open de **Meta Horizon-app** op je telefoon.
2. Ga naar **Apparaten → je Quest → Headset-instellingen → Ontwikkelaarsmodus** en zet die aan.
3. Start je Quest opnieuw op.

### B. De app downloaden

GitHub bouwt de app automatisch.

1. Ga in je repository naar het tabblad **Actions**.
2. Klik links op **Quest-app bouwen** en dan op de bovenste groene run.
   - Wil je een nieuwe bouwen, klik dan op **Run workflow**.
3. Download onderaan bij **Artifacts** het bestand **PunchFacility-quest-app-…** en pak de zip uit.
4. Daarin zit **PunchFacility-….apk**.

> Zolang je nog geen eigen sleutel hebt ingesteld (stap 3A), wordt de app met een **testsleutel** ondertekend. Prima om te testen, maar niet voor de Store.

### C. De app op je Quest zetten

Het makkelijkst is **Meta Quest Developer Hub** (MQDH), gratis voor Windows en Mac:

1. Installeer MQDH en log in met je developer-account.
2. Sluit je Quest met een USB-C-kabel aan op je computer.
3. Kies in je headset **Toestaan** bij "USB-foutopsporing toestaan".
4. Sleep het **.apk**-bestand in MQDH op je apparaat (onder **Apps**).

Op de Quest vind je de app daarna in je **Bibliotheek**, bij het filter **Onbekende bronnen**. Hij start meteen in VR.

---

## 3 · In de Meta Horizon Store zetten

### A. Je eigen ondertekeningssleutel maken (één keer, heel belangrijk)

Met deze sleutel bewijs je dat updates van jou komen. **Kwijt = nooit meer updates**, dus bewaar hem goed (bijvoorbeeld in een wachtwoordmanager én op een USB-stick). Zet hem **nooit** zelf in de repository.

Op je computer (Java nodig, bijvoorbeeld via MQDH of Android Studio):

```bash
keytool -genkeypair -keystore punchfacility.keystore -alias android -keyalg RSA -keysize 2048 -validity 10000
```

Kies een sterk wachtwoord en gebruik hetzelfde voor beide vragen.

Geef de sleutel daarna veilig aan GitHub, als **geheim (secret)**:

1. Maak er tekst van:
   - Mac/Linux: `base64 -i punchfacility.keystore | pbcopy` (Mac) of `base64 -w0 punchfacility.keystore` (Linux)
   - Windows (PowerShell): `[Convert]::ToBase64String([IO.File]::ReadAllBytes("punchfacility.keystore")) | Set-Clipboard`
2. Ga in je repository naar **Settings → Secrets and variables → Actions → New repository secret**:
   - `KEYSTORE_BASE64` = de tekst die je net kopieerde
   - `KEYSTORE_PASSWORD` = je wachtwoord
3. Ga naar **Actions → Quest-app bouwen → Run workflow**. De samenvatting van de run zegt nu **"jouw eigen sleutel (geschikt voor de Store)"**.

### B. De app aan de website koppelen (assetlinks)

De app moet kunnen bewijzen dat de website van jou is. Daarvoor moet het bestand `assetlinks.json` (zit in dezelfde zip als de APK) hier staan:
`https://dexie0412.github.io/.well-known/assetlinks.json`

1. Maak een nieuwe, openbare repository met precies de naam **`dexie0412.github.io`**.
2. Zet daarin `assetlinks.json` in een map `.well-known`, plus een leeg bestand `.nojekyll`.
3. Zet GitHub Pages aan (Settings → Pages → main → root).

Je kunt Claude vragen dit voor je te doen zodra de repository bestaat. Het bestand is niet geheim.

### C. De app aanmaken en uploaden

1. Ga naar **developers.meta.com/vr/manage**, klik op **Create New App**, kies **Meta Horizon Store** en noem hem **Punch Facility**.
2. Upload de APK (de versie met je eigen sleutel) naar het **ALPHA**-kanaal, via het Dashboard of in MQDH. Dan zien eerst alleen jij en je testers hem.
3. Package-naam van de app: `com.dexie0412.punchfacility`

### D. De Store-pagina invullen

In de map **`store-art/`** staan plaatjes die je kunt gebruiken:

| Bestand | Waarvoor |
|---|---|
| `cover-landscape-2560x1440.png` | Omslag liggend |
| `cover-square-1440x1440.png` | Omslag vierkant |
| `cover-portrait-1008x1440.png` | Omslag staand |
| `hero-3000x900.png` | Grote banner |
| `icon-512x512.png` | App-icoon |
| `screenshot-1…3-2560x1440.png` | Screenshots |

Controleer in het Dashboard welke maten Meta op dat moment vraagt. Die kunnen veranderen.

Verder vul je in:

- **Beschrijving**: bijvoorbeeld *"Beweeg als een gorilla met je armen en versla samen het monster dat uit sector 7 ontsnapte. Vier spelmodi: Versla het monster, Wees het monster, Infectie en Overleven. Speel met vrienden via een kamercode."*
- **Leeftijdsgroep**: door het bloed en geweld past *Teens and Adults (13+)*, niet *Children*.
- **IARC-leeftijdsclassificatie**: vul eerlijk in dat er bloed, gore en geweld in zit.
- **Privacybeleid**: https://dexie0412.github.io/Punch-Facility/privacy.html
- **Multiplayer**: spelers verbinden via internet met elkaar (PeerJS). Er is geen chat.

Daarna stuur je de app in voor **review**. Meta controleert hem op techniek (bijvoorbeeld snelheid en stabiliteit), inhoud en privacy.

---

## Goed om te weten

- **Updates:** de app laadt de website. Een wijziging in `index.html` staat dus meteen in de app. Een nieuwe APK bouwen hoeft alleen als je het manifest, de iconen of de app-naam verandert.
- **Versienummers:** elke run in Actions krijgt automatisch een hoger versienummer (1.0.2, 1.0.3, …), zoals de Store wil.
- **Internet:** de game heeft internet nodig (three.js, lettertypen en multiplayer).
- **Developer-account:** dat staat op jouw naam. Ben je jonger dan 18, check dan de leeftijdseisen van Meta en vraag eventueel een ouder om te helpen.
