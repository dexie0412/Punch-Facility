# Punch Facility in de Meta Horizon Store zetten

De game is een WebXR-website. Meta laat zo'n website als app inpakken met een tool die **Bubblewrap** heet. Dan wordt het een "PWA": een gewone Quest-app die je in de Store kunt zetten en die meteen in VR opent.

Wat al klaar staat in deze repository:

- `manifest.webmanifest`: naam, iconen en instellingen van de app
- `icons/`: app-iconen (192 en 512 pixels)
- `index.html` start automatisch in VR als je hem als app opent
- `privacy.html`: privacybeleid (de Store vraagt hierom)
- `.nojekyll`, zodat GitHub Pages ook mappen met een punt ervoor laat zien

Wat jij zelf moet doen, staat hieronder. Daar zijn je eigen accounts, sleutels en wachtwoorden voor nodig.

> **Let op:** je developer-account en de Store-inzending staan op jouw naam. Check bij het aanmaken van het account de leeftijdseisen van Meta. Ben je jonger dan 18, vraag dan een ouder om te helpen.

---

## Stap 1 · Zet GitHub Pages aan

1. Ga in deze repository naar **Settings → Pages**.
2. Kies **Deploy from a branch**, met **main** en **/ (root)**, en klik op **Save**.
3. Controleer dat deze links werken:
   - https://dexie0412.github.io/Punch-Facility/
   - https://dexie0412.github.io/Punch-Facility/manifest.webmanifest
   - https://dexie0412.github.io/Punch-Facility/privacy.html

## Stap 2 · Maak een tweede repository voor de "asset links"

De Quest-app moet kunnen bewijzen dat de website van jou is. Daarvoor moet er een bestand staan op
`https://dexie0412.github.io/.well-known/assetlinks.json`, dus in de **hoofdmap van je domein** en niet in `/Punch-Facility/`.

1. Maak op GitHub een nieuwe, openbare repository met precies de naam **`dexie0412.github.io`**.
2. Zet daar ook GitHub Pages aan (main, root).
3. De inhoud van `assetlinks.json` krijg je pas in stap 5. Je kunt Claude vragen het bestand daar neer te zetten.

## Stap 3 · Maak de app aan bij Meta

1. Ga naar het **Meta Horizon Developer Dashboard** (developers.meta.com/horizon) en maak een developer-account.
2. Klik op **Create New App**, kies **Meta Horizon Store** en noem de app **Punch Facility**.
3. Noteer de **App ID** en, voor het uploaden, het **App Secret** (te vinden onder API).

## Stap 4 · Pak de game in als app (op je computer)

Je hebt **Node.js 18 of nieuwer** nodig. Bubblewrap downloadt zelf de juiste Java- en Android-tools.

```bash
npm install --global @meta-quest/bubblewrap-cli
mkdir punch-facility-app
cd punch-facility-app
bubblewrap init --manifest=https://dexie0412.github.io/Punch-Facility/manifest.webmanifest --metaquest
```

Antwoorden op de vragen:

- **App mode:** `immersive`
- **Package ID:** bijvoorbeeld `com.dexie0412.punchfacility` (kun je later niet meer veranderen)
- **Horizon Billing:** nee
- **Signing key:** laat Bubblewrap een nieuwe maken

> **Belangrijk:** bewaar het `.keystore`-bestand en de wachtwoorden goed, bijvoorbeeld in een wachtwoordmanager. Zonder deze sleutel kun je nooit meer een update uitbrengen. Zet ze **nooit** in GitHub.

Daarna bouw je de app:

```bash
bubblewrap build
```

Je krijgt dan `app-release-signed.apk`.

## Stap 5 · Koppel de app aan de website

```bash
keytool -list -v -keystore android.keystore -alias android
```

Kopieer de **SHA256**-waarde en voer uit:

```bash
bubblewrap fingerprint add <jouw-SHA256-waarde>
```

Nu maakt Bubblewrap een `assetlinks.json`. Zet dat bestand in de repository `dexie0412.github.io` als `.well-known/assetlinks.json`, samen met een leeg bestand `.nojekyll`. Dit bestand is niet geheim, dus je kunt het ook aan Claude geven om het neer te zetten.

Controleer daarna of https://dexie0412.github.io/.well-known/assetlinks.json werkt.

## Stap 6 · Test op je eigen Quest

1. Zet **Developer Mode** aan op je Quest (via de Meta Horizon-app op je telefoon).
2. Sluit de Quest met een kabel aan op je computer en installeer de app:

```bash
adb install app-release-signed.apk
```

3. Open de app in je bibliotheek onder **Onbekende bronnen**. De game hoort meteen in VR te starten.

## Stap 7 · Uploaden naar de Store

Het makkelijkst is de **Meta Quest Developer Hub** (MQDH) op je computer. Je kunt ook het commando-programma `ovr-platform-util` van Meta gebruiken:

```bash
ovr-platform-util upload-quest-build --app-id <APP_ID> --app-secret <APP_SECRET> --apk app-release-signed.apk --channel ALPHA
```

Begin met het **ALPHA**-kanaal, zodat alleen jij en testers de app zien.

## Stap 8 · De Store-pagina invullen

In het Developer Dashboard moet je onder andere invullen:

- **Leeftijdsgroep**: verplicht voor elke app. Door het bloed en geweld past *Teens and Adults (13+)*, niet *Children*.
- **IARC-leeftijdsclassificatie**: een vragenlijst. Vul eerlijk in dat er bloed en geweld in zit.
- **Privacybeleid**: https://dexie0412.github.io/Punch-Facility/privacy.html
- **Screenshots, een omslagafbeelding, een trailer (optioneel) en een beschrijving**

Daarna stuur je de app in voor review. Meta controleert hem op techniek, inhoud en privacy.

---

## Goed om te weten

- **Multiplayer** werkt in de Store-versie niet. Die gebruikt een functie van Claude. Voor multiplayer in de Store-app is een eigen server nodig.
- De game laadt three.js en de lettertypen van internet, dus je Quest moet online zijn tijdens het spelen.
- Na een wijziging in `index.html` staat de nieuwe versie meteen in de app, want die laadt gewoon de website. Je hoeft alleen een nieuwe APK te bouwen als je het manifest of de iconen verandert.
