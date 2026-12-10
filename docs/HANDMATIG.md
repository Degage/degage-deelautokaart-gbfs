# Met de hand bijwerken

**Normaal hoeft dit niet.** De feed, de foto's, het rijbereik en het openbaar vervoer
worden vanzelf bijgewerkt; wat er wanneer gebeurt en wanneer jij iets moet doen, staat in
[`BEDIENING.md`](BEDIENING.md). Dit document is voor als je zelf een script wilt draaien:

- de nachtelijke run is mislukt en je wilt het op je eigen computer oplossen;
- je wilt een nieuw model meteen indelen of het openbaar vervoer niet tot zondag laten wachten;
- je werkt aan de scripts of de kaart en wilt het resultaat zien vóór het online gaat.

## Alles in één keer

**Eén opdracht, en de kaart is bij.**

```
py scripts/bijwerken.py
```

### Het script starten

Je typt die opdracht in een terminal, **in de map van deze repo** (`degage-deelautokaart-gbfs`,
niet in `scripts`):

- **Windows:** open de map in de Verkenner, klik met de rechtermuisknop op een lege plek en
  kies *Openen in Terminal*. Of typ `cmd` in de adresbalk van de Verkenner en druk op Enter.
  Daarna `py scripts/bijwerken.py`.
- **Visual Studio Code:** open de map, dan *Terminal → New Terminal*; die start al in de
  juiste map.
- **macOS of Linux:** `cd` naar de map en typ `python3 scripts/bijwerken.py`. Overal waar
  hieronder `py` staat, typ je daar `python3`.

Het venster blijft na afloop gewoon open, met alles wat er gebeurd is erin. Lees het
voor je het sluit: onderaan staat wat er veranderd is, of wat er misging. Vlaggen zet je
erachter, bijvoorbeeld `py scripts/bijwerken.py --alleen ov` (zie [De vlaggen](#de-vlaggen)).

Zegt het venster dat `py` niet bestaat, dan staat Python er niet (zie hieronder).

### Wat je vooraf nodig hebt

1. **Python**, van <https://www.python.org/downloads/>. Vink bij het installeren
   *"Add python.exe to PATH"* aan.
2. **Eén module**, eenmalig te installeren:

   ```
   py -m pip install jsonschema
   ```

3. **Internet.** De feed komt uit de publieke API van Dégage,
   [`degapp.be/api/v1/public/cars`](https://degapp.be/api/v1/public/cars); er is geen
   databankreplica meer nodig.

4. **De interne repo** `degage-deelautokaart-gbfs-private`, **naast** deze map. Daarin staan
   het script dat de vloot ophaalt en de sleutel van de vervaging; zie
   [De feed](#de-feed--genereer_gbfspy).

   ```
   ...\Degage\degage-deelautokaart-gbfs\           <- deze map
   ...\Degage\degage-deelautokaart-gbfs-private\   <- de interne repo
   ```

   Daarin staat ook `correcties-token.txt`: het token waarmee de feedstap na het bouwen
   naar de beheerpagina stuurt wat hij in de bron rechtzette (zie
   `feedback-worker/README.md`, stap 7). Ontbreekt het, dan wordt de feed gewoon gebouwd;
   alleen mist `/beheer/datafouten` dan die lijst.

Het script kijkt dit allemaal na **vóór** het begint, en zegt in gewone taal wat er
ontbreekt en hoe je het oplost. Klopt er iets niet, dan draait er niets en verandert er
niets.

### Wat er dan gebeurt

Vier stappen, in deze volgorde, samen ongeveer een minuut:

| | wat | waarvandaan | resultaat |
|---|---|---|---|
| 1 | de feed | de API van Dégage | `gbfs/` |
| 2 | de modelfoto's | Wikimedia Commons | `map/fotos/` |
| 3 | het rijbereik | Open EV Data | `map/bereik.json` |
| 4 | openbaar vervoer en Mobiscore | De Lijn, NMBS, Mercator | `map/ov.json` |

De volgorde ligt vast en dáárom bestaat dit script: stap 2 tot 4 lezen uit de feed die stap 1
schrijft.

De geplande run doet hetzelfde, zonder iets te vragen: elke nacht stap 1 tot 3, op
zondag ook stap 4 (zie [`BEDIENING.md`](BEDIENING.md#wat-er-vanzelf-gebeurt)).

Je hoeft niets te beslissen onderweg. Eén uitzondering: zit er een **auto van een merk of
model dat er nog nooit was** bij, dan vraagt stap 1 of dat een personenwagen of een
bestelwagen is. Dat staat niet in de API. Typ het antwoord en het script gaat
verder; het onthoudt het voorgoed in `scripts/carrosserie.json`.

Duikt er een **nieuw district** op, dan zet stap 1 het leeg in `scripts/districten.json`.
Vul daar het contactadres van die lokale groep in (alleen een adres op `@degage.be`); tot
dan draagt de feed voor die auto's geen contact.

Aan het eind staat er wat er veranderd is. **Geen enkel bestand veranderd is geen fout:**
dezelfde vloot op dezelfde dag erin betekent byte-voor-byte dezelfde feed eruit. Op een
andere dag verandert minstens de datum van de feed.

### Als er iets misgaat

Het script **stopt meteen** bij het eerste probleem en draait de volgende stappen niet — met
een half resultaat verder gaan levert een kaart op die niet klopt. Onderaan staat wat er
misging en wat je eraan kunt doen.

Er raakt daarbij niets stuk. Faalt de feedcontrole of de privacyscan, dan wordt er **niets**
weggeschreven en blijft de vorige feed ongeschonden staan. Dat is opzet, geen bug.

Los het op en start gewoon opnieuw. Wat al gelukt was, is meestal in een oogwenk over; alleen
wat nog moet:

```
py scripts/bijwerken.py --alleen fotos,bereik,ov
```

### Nakijken en publiceren

Vóór het online gaat, kijk je even naar de kaart zelf:

```
py -m http.server 8000
```

Open dan <http://localhost:8000/map/>. Staan de auto's op de kaart, opent er een
popup als je erop klikt, werken de filters en de taalwissel (`?taal=nl`, `?taal=fr`,
`?taal=en`)? Dan is het goed.

Daarna vraagt het script of het mag publiceren. **Het doet dat nooit uit zichzelf** — pas als
je `ja` typt. Het legt alleen de bijgewerkte gegevens vast (`gbfs/`, `map/fotos/`,
`map/bereik.json`, `map/ov.json`, `scripts/carrosserie.json`, `scripts/districten.json`) en laat werk aan de kaart zelf
met rust. Wat er precies online gaat, staat op je scherm voor je antwoordt.

Heb je "nee" geantwoord en wil je het later alsnog:

```
py scripts/bijwerken.py --alleen-publiceren
```

Een paar minuten later staat het op GitHub Pages. Controleer dan nog de feed op
[gbfs-validator.mobilitydata.org](https://gbfs-validator.mobilitydata.org) — elke fout én
elke waarschuwing hoort opgelost te worden.

### De vlaggen

Je hebt ze zelden nodig; zonder vlaggen doet het script wat nodig is.

| vlag | waarvoor |
|---|---|
| `--alleen feed,fotos,bereik,ov` | draai alleen deze stappen |
| `--alleen-publiceren` | werk niets bij, zet alleen online wat al klaar staat |
| `--basis-url <url>` | een ander adres dan `CNAME` of de git-remote |
| `--opnieuw-fotos` | ⚠ **af te raden**: gooit alle met de hand gekozen modelfoto's weg en zoekt ze opnieuw zonder bouwjaar — zie [De juiste generatie](BEDIENING.md#de-juiste-generatie). Vraagt eerst bevestiging |
| `--vernieuw-ov` | haal de dienstregelingen opnieuw op in plaats van uit de cache |
| `--publiceer` | publiceer na afloop zonder het te vragen |
| `--niet-publiceren` | vraag achteraf niets over publiceren |
| `--no-interactive` | vraag niets, aan niemand; faal luid in plaats van te vragen |
| `--onbekende-carrosserie-leeg` | voor een geplande run: een nieuw model krijgt geen carrosserie in plaats van dat de feedstap faalt. `/beheer/datafouten` meldt het als *Soort auto ontbreekt*; zie [`BEDIENING.md`](BEDIENING.md#soort-auto-ontbreekt) |

**Veranderde er niets** aan de vloot behalve de datum, dan schrijft de feedstap niets: de
feed houdt zijn datum, en er valt niets te publiceren. Zo kan dit script ook gepland
draaien (de planning zelf staat in de interne repo) zonder elke dag een commit te maken.

Verderop staat per script wat het doet. Voor een gewone verversing hoef je dat niet te
lezen.

## Basis-URL in de feed

De feed woont op GitHub Pages; `gbfs.json` adverteert
`https://degage.github.io/degage-deelautokaart-gbfs/gbfs/…`. Dat adres vindt de generator
zelf terug uit de git-remote, dus bij een gewone run hoef je niets mee te geven.

Komt er later een eigen domein, zet dat dan in een `CNAME` in de root — dat wint op het
github.io-adres. Voor een eenmalige afwijking:

```bash
py scripts/bijwerken.py --alleen feed --basis-url https://<ander-adres>/gbfs
```

De generator print bij elke run welk adres hij gebruikt en waar het vandaan komt.

## De kaart lokaal bekijken

```bash
py -m http.server 8000
```

Dan `http://localhost:8000/map/`. Een webserver is nodig omdat de pagina de feed
via relatieve paden leest — als `file://` blokkeert de browser dat.

---

# De scripts apart

Per script wat het doet. **Voor een gewone verversing hoef je dit niet te lezen** —
`py scripts/bijwerken.py` draait ze al in de juiste volgorde.

## De feed — `genereer_gbfs.py`

De feed wordt in twee helften gebouwd:

- **`scripts/genereer_gbfs.py`** (deze repo) is de **bouwer**. Hij kent de bron niet:
  hij neemt een lijst wagens in een vast, neutraal formaat (zie `INVOERVELDEN` bovenaan het
  script) en maakt daar de zeven bestanden van. Normaliseren, vervagen, stations vormen,
  valideren en de privacyscan gebeuren hier.
- **`scripts/lees_api.py`** in de interne repo haalt de wagens op bij de API van Dégage,
  zet ze om naar dat formaat en roept de bouwer aan. `bijwerken.py` start dat script
  vanzelf als de interne repo naast deze map staat.

De gewone manier is dus gewoon:

```bash
py scripts/bijwerken.py --alleen feed
```

Wie de interne repo niet heeft, kan de bouwer proberen op het verzonnen voorbeeld:

```bash
py scripts/genereer_gbfs.py --invoer scripts/voorbeeld_vloot.json --uit voorbeeld-uit
```

`--uit` is daar verplicht, zodat een proefrun de echte feed in `gbfs/` nooit overschrijft.

De generator zoekt zelf uit welke datum erbij hoort en wat de publieke basis-URL is, en
**print bij elke waarde waar ze vandaan komt** — zodat in het logboek staat waarop een feed
gebouwd is. Wat hij niet kan vinden, vult hij niet in: dan faalt hij en zegt hij wat je mee
moet geven. De datum is de dag waarop de vloot bij de API opgehaald werd — zelfde invoer
op dezelfde dag betekent byte-voor-byte dezelfde bestanden.

Overrulen kan, maar hoeft niet. Al deze vlaggen kun je ook aan `bijwerken.py` meegeven:

| vlag | in plaats van |
|---|---|
| `--basis-url <url>` | `CNAME` of de git-remote |
| `--no-interactive` | gebeurt vanzelf zonder terminal |

De generator valideert tegen de officiële GBFS-schema's en draait een privacyscan over
zijn eigen output. **Faalt er iets, dan schrijft hij niets weg** — dat is opzet, geen bug.

Zijn er nieuwe merk/model-combinaties bij gekomen, dan vraagt hij per nieuw model of het
een personenwagen of een bestelwagen is. Zonder terminal — in een geplande run — vraagt
hij niets en faalt hij luid met de ontbrekende modellen erbij.

**Het `station_id`** is een korte hash van het vervaagde punt (`station_id()` in de bouwer),
twaalf letters na `st-`. Het zegt dus niets wat niet al in de feed staat; een nummer van
een auto staat nergens in de feed.

## Modelfoto's — `haal_stockfotos.py`

```bash
py scripts/haal_stockfotos.py
```

Staat bewust **buiten** de generator: die moet deterministisch en zonder netwerk draaien.
Alles wat al in `map/fotos/fotos.json` staat wordt overgeslagen zónder netwerkverkeer, dus
een run over een ongewijzigde vloot doet nul verzoeken.

De foto's komen van **Wikimedia Commons**, uitsluitend onder een vrije licentie (CC of
publiek domein). Auteur en licentie staan per foto in `fotos.json` en **de kaart toont ze
bij de foto** — dat is de licentievoorwaarde, net als de OSM-attributie.

Modellen waarvoor niets bruikbaars gevonden wordt, krijgen geen foto: de kaart toont dan
een tekening van een auto. Beter dat dan een foto van de verkeerde auto.

Een foto weigeren, de juiste generatie kiezen of een model anders laten zoeken, doe je
in `map/fotos/fotos.json`; zie [Bijstellen](BEDIENING.md#bijstellen).

## Rijbereik en openbaar vervoer — `haal_bereik.py`, `haal_ov.py`

```bash
py scripts/haal_bereik.py
py scripts/haal_ov.py
```

Allebei **ná** `genereer_gbfs.py`, want ze lezen uit de feed — `bijwerken.py` regelt dat. Net als het fotoscript staan
ze buiten de generator: ze hebben netwerk nodig.

**`haal_ov.py` vraagt ook de live vloot op** (degapp.be, dezelfde lijst als de kaart) en
rekent de bereikbaarheid uit voor elke plek waar een nieuwe of verhuisde auto staat. Zo
heeft ook een auto die nog niet in de feed staat een OV-blok en een afstand tot bus en
trein. Een auto die na de run bijkomt, heeft dat pas na de volgende run — wie dat wil
bijwerken zonder nieuwe feed, draait gewoon `py scripts/bijwerken.py --alleen ov`.

**`haal_ov.py` draait elke zondag** in de geplande run, niet elke nacht. `map/ov.json` hangt aan
het `station_id` van elke standplaats, een hash van het vervaagde punt: een plek die
blijft, houdt haar gegevens, en een nieuwe of verhuisde plek krijgt ze bij de volgende run.
De datum van de feed waarvoor het berekend is, staat erin als `voor_feed`; de kaart meldt
een verschil alleen in de console. De eerste run
haalt de dienstregelingen van De Lijn (±210 MB) en de NMBS (±9 MB) binnen, in
`~/.cache/degage-gtfs/` — buiten de repo. Die worden een week hergebruikt; `--vernieuw`
haalt ze toch opnieuw.

**`haal_bereik.py`** is alleen nodig als er elektrische modellen bij komen. Het zegt
welke het niet vindt; een bereik met de hand invullen staat in
[`BEDIENING.md`](BEDIENING.md#een-rijbereik-met-de-hand).

Wat de cijfers betekenen en welke keuzes erachter zitten, staat in `FUNCTIONEEL.md` en in de
kop van elk script.

### Naamsvermelding

Elke bron die de kaart gebruikt, en hoe ze vermeld wordt, staat in de
[README](../README.md#naamsvermelding). Komt er een bron bij of gaat er een weg, pas dat
dan daar aan.
