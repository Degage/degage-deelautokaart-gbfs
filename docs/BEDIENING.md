# Bediening

**De kaart en de feed houden zichzelf bij.** Je hoeft niets te draaien. Dit document zegt
wat er vanzelf gebeurt, wanneer je toch iets moet doen — meestal één regel in een bestand,
rechtstreeks op GitHub — en hoe de beheerpagina en de hosting werken. Zelf een script
draaien staat in [`HANDMATIG.md`](HANDMATIG.md).

Wat het project is en hoe de onderdelen in elkaar haken, staat in de [README](../README.md).
Wat de kaart doet, staat in [`FUNCTIONEEL.md`](FUNCTIONEEL.md), hoe ze gebouwd is in
[`TECHNIEK.md`](TECHNIEK.md).

## Wat er vanzelf gebeurt

| wanneer | wat |
|---|---|
| elke nacht | de feed uit de API van Dégage, de modelfoto's van nieuwe modellen en het rijbereik van nieuwe elektrische modellen. Meteen gepubliceerd |
| in de nacht van zaterdag op zondag | daarbovenop het openbaar vervoer en de Mobiscore |
| bij elk openen van de kaart | de live vloot: welke auto's er zijn, waar ze staan en hun gegevens (zie [`FUNCTIONEEL.md`](FUNCTIONEEL.md#de-live-vloot-welke-autos-er-zijn)) |
| bij elke melding op de kaart | een issue op GitHub, toegekend aan de beheerders (zie [Wie krijgt de meldingen](#wie-krijgt-de-meldingen)) |
| elke nacht, op de Worker | een mailadres van een melder gewist, 30 dagen nadat zijn issue gesloten is |

De geplande run staat in de interne repo en draait `scripts/bijwerken.py`, hetzelfde script
als met de hand. Veranderde er niets aan de vloot behalve de datum, dan publiceert hij
niets. Wat hij niet zelf kan beslissen, raadt hij niet: hij laat het leeg en meldt het op
[de beheerpagina](#de-beheerpagina).

Een nieuwe of verhuisde standplaats heeft tot de volgende zondag geen OV-blok; de rest
houdt het zijne.

## Wanneer je iets moet doen

Wat je in een bestand op GitHub verandert, neemt de volgende nachtelijke run mee. Bewerken
kan rechtstreeks op GitHub (het potlood, *Edit this file*), met een commit op `main`.

### De nachtelijke run is mislukt

Dan komt er een issue in de interne repo, toegekend aan wie de planning het laatst
wijzigde; mislukt hij opnieuw, dan komt er een reactie bij. Wat vóór de fout lukte, staat
online; de rest houdt de vorige versie. Faalt de controle van de feed of de privacyscan,
dan wordt er niets geschreven en niets gepubliceerd. Het logboek van de run zegt in gewone
taal wat er misging. Los het op en start de run opnieuw, of draai `py scripts/bijwerken.py`
met de hand (zie [`HANDMATIG.md`](HANDMATIG.md)).

### Soort auto ontbreekt

Een model dat er nog nooit was, staat op `/beheer/datafouten` als *Soort auto ontbreekt*:
of het een personenwagen of een bestelwagen is, staat niet in de API. Tot het ingedeeld is,
valt de auto weg zodra een bezoeker op personenwagen of bestelwagen filtert.

**De nachtelijke run vraagt het je.** Hij opent een issue *Soort auto: Merk Model* in de
interne repo, toegekend aan wie de planning beheert, met de wagens erbij en twee vakjes.
Vink er één aan (of reageer met "personenwagen" of "bestelwagen"). De volgende nacht zet de
run het antwoord in `scripts/carrosserie.json`, publiceert de feed en sluit het issue.

Liever meteen? Zet zelf een regel in `scripts/carrosserie.json`, onder `carrosserie`:

```json
"Merk|Model": "Personenwagen"
```

met `Personenwagen` of `Bestelwagen`, en de sleutel exact zoals merk en model in de feed
staan. Of draai `py scripts/bijwerken.py` met de hand: dat vraagt het en schrijft de regel zelf. Het
issue gaat dan bij de volgende nachtelijke run vanzelf dicht.

### Een nieuw district

Duikt er een nieuwe lokale groep op, dan zet de run haar leeg in `scripts/districten.json`.
Vul het contactadres in; zie [Contactadressen per groep](#contactadressen-per-groep).

### Een datafout of een melding

Allebei op de beheerpagina: een fout in de gegevens van een auto verbeter je in de bron, een
melding beantwoord je per mail. Zie [De beheerpagina](#de-beheerpagina).

### Het openbaar vervoer niet tot zondag laten wachten

Start de run in de interne repo met de hand (*Run workflow*, met *openbaar vervoer*
aangevinkt), of draai `py scripts/bijwerken.py --alleen ov`.

## Bijstellen

Wat de scripts zelf zoeken, kun je met de hand overschrijven. Elke ingreep is een regel in
een bestand; de scripts laten die regels daarna met rust.

### Een lelijke foto weigeren

Het fotoscript zeeft op bestandsnaam, categorie en beeldverhouding, maar smaak kun je niet
programmeren — soms is een foto technisch in orde en gewoon lelijk. Zet dan de
bestandsnaam in de lijst `geweigerd` in `map/fotos/fotos.json`:

```json
"geweigerd": ["File:Toyota Auris Touring Sports Hybrid.JPG"]
```

De volgende run gooit die foto weg en kiest de eerstvolgende kandidaat. Die lijst
**overleeft ook `--opnieuw`**: ze is met de hand gemaakt en wordt nooit weggegooid.

Wil je zelf een foto aanleveren, zet het bestand dan in `map/fotos/` en pas de regel in
`fotos.json` aan (met auteur en licentie erbij). Het script laat bestaande sleutels met
rust, dus die keuze blijft staan.

### De juiste generatie

Het script zoekt op merk en model, niet op bouwjaar. Het vond dus vaak het goede model in
de verkeerde generatie: een Corolla uit 1969 bij wagens van 2020, een Tiguan III bij wagens
van 2014. Op 28-09-2026 zijn alle foto's daarom met de hand nagekeken tegen het bouwjaar
van de wagens die ze gebruiken, en 133 foto's vervangen door een foto uit de Commons-
categorie van de juiste generatie. Die categorie staat per foto in `gezocht_op`
(bijvoorbeeld `Toyota Corolla (E210) hatchback`). Draagt een sleutel wagens van
verschillende generaties ("Volkswagen|Polo" van 2007 tot 2023), dan kreeg hij de generatie
van de meerderheid.

De 108 foto's die eruit gingen, staan in `geweigerd`. **Gebruik `--opnieuw-fotos` dus
liever niet:** het zoekt élke foto opnieuw op merk en model, en dan kan een verkeerde
generatie terugkomen, alleen niet meer dezelfde foto. Het script zegt dat ook en vraagt
eerst of je het zeker weet (typ `ja`); antwoord je iets anders, dan draait het gewoon
zonder `--opnieuw` verder. Zonder terminal weigert het, tenzij je er `--ja` bij zet.

Eén foto vervangen kan zonder `--opnieuw`: zet hem in `geweigerd` (zie hierboven), en
alleen die ene wordt opnieuw gezocht. Komt er een nieuw model bij, kijk zijn foto dan
even na tegen het bouwjaar.

### Een model dat Commons anders noemt

De vloot noemt een wagen zoals de leden hem kennen, Commons zoals de fabrikant hem noemt.
Meestal is dat hetzelfde, soms niet: de **Mercedes A-150** van 2007 heet op Commons
nergens zo — daar is het een *Mercedes-Benz W169*. Zoeken op "Mercedes A-150" levert dan
een vooroorlogse Grosser Mercedes op, die (terecht) afgekeurd wordt, en de wagen blijft
zonder foto. Daar bestaat geen regel voor: het is geen patroon maar kennis van auto's.

Zet zo'n geval met de hand in `zoek_als` in `map/fotos/fotos.json`:

```json
"zoek_als": { "Mercedes|A-150": "Mercedes-Benz|W169" }
```

Links de sleutel zoals de vloot hem kent, rechts waarop gezocht moet worden. De foto komt
onder de **linkersleutel** in het manifest terecht, want daarmee vraagt de kaart hem op.
Ook deze lijst **overleeft `--opnieuw`**. Een sleutel die hier in staat, staat nooit in
`niet_gevonden`: je voegt zo'n regel juist toe voor een wagen die eerder niets opleverde.

### Een rijbereik met de hand

`haal_bereik.py` zoekt het bereik op in Open EV Data en zegt welke modellen het niet
vindt. Weet je het bereik van zo'n model wel, zet het dan in `map/bereik.json` met
`"bron": "handmatig"` — het script laat die regels daarna met rust. Dat werkt ook om een
schatting te **overschrijven**: kent Open EV Data voor een bouwjaar meerdere batterijversies,
dan komt er een brede marge uit, en weet je welke versie in de vloot zit, dan is één
handmatige regel nauwkeuriger.

De sleutel is `merk|model|bouwjaar`, of `merk|model` voor een regel die voor elk bouwjaar
geldt. **Per wagen kan niet** — een handmatige regel geldt voor élke wagen van dat model en
bouwjaar. De kaart schrijft zo'n bereik ook niet toe aan Open EV Data maar aan Dégage zelf
(`popup.bereikUitlegHandmatig` in `map/taal/`); een onterechte naamsvermelding is even fout
als een ontbrekende.

### Contactadressen per groep

`scripts/districten.json` koppelt onder `adressen` elke lokale Dégage-groep aan een contactadres. De adressen zijn al ingevuld voor zover ze bekend zijn. **Een ontbrekend adres betekent gewoon dat de kaart er geen toont.**

Alleen adressen op @degage.be worden aanvaard. Een persoonlijk adres zorgt ervoor dat de generator faalt.

## De beheerpagina

**<https://degage-kaart-feedback.degage.workers.dev/beheer>**

Het kale adres van de Worker (zonder `/beheer`) stuurt je hierheen, en ook `/admin` achter
het adres van de kaart (<https://degage.github.io/degage-deelautokaart-gbfs/admin/>).

Op de kaart zelf staat voor beheerders een knop (een schildje onder de ⓘ) die hierheen
leidt. Gewone bezoekers zien die niet: je zet hem per browser aan door de kaart te openen
met `?adminButton=on` achter het adres, en weer uit met `?adminButton=off`. De knop
*Naar de kaart* op de beheerpagina doet dat eerste vanzelf.

Je meldt je aan met je GitHub-account. Binnen mag wie schrijfrechten heeft op deze repo;
voor de anderen blijft de pagina dicht. Toegang geven doe je dus op GitHub, onder
*Settings → Collaborators*, niet op de pagina zelf. Het adres is geen geheim: de aanmelding
beschermt de pagina. Na acht uur meld je je opnieuw aan.

De tabs tonen wat er te doen is: bij *Meldingen* hoeveel meldingen op een antwoord
wachten, bij *Datafouten* hoeveel fouten er open staan. Rechtsboven opent *GBFS* de instappagina
van de feed, en *Cloudflare* de Worker in het dashboard van Cloudflare (logboek, databank, geheimen), in een nieuw
tabblad. Daar meld je je apart aan, met een account dat toegang heeft tot Cloudflare.

- **Meldingen** — alles wat op de kaart gemeld werd: de soort (*klopt niet op de kaart*,
  *werkt niet*, *idee*, *anders*) en de beschrijving staan erbij, dus je hoeft niet elk
  issue op GitHub te openen. Wie een mailadres achterliet, krijgt het label *antwoord
  gewenst*. Een klik op het adres opent een mail in de taal van de melder, met de melding
  erin geciteerd. Gemaild? Druk dan op *Markeer als beantwoord*, zodat de andere
  beheerders het weten. Het filter *Antwoord → Wacht op antwoord* toont wat nog open
  staat. Het adres staat alleen hier, nooit op GitHub, en verdwijnt vanzelf dertig dagen
  nadat het issue gesloten is; een onbeantwoorde melding valt de laatste week op. Wissen
  kan ook meteen. Onderaan staat wie een nieuwe melding toegekend krijgt, en dus een
  bericht van GitHub (zie [Wie krijgt de meldingen](#wie-krijgt-de-meldingen)).
- **Filters op de kaart** — welke filters bezoekers zien, en waar: in de gewone lijst,
  onder *Meer filters* (een uitklapper onderaan de lijst), of niet. Per filter ook welke
  keuzes erin staan, met achter elke keuze hoeveel auto's in de feed ze hebben. Een
  toebehoren dat uit staat (zoals *bed*), verdwijnt ook uit de popup. Een filter waarvan
  alle keuzes uit staan, verdwijnt van de kaart. Een wijziging is binnen een minuut op de
  kaart te zien.
- **Datafouten** — wat er niet klopt aan de auto's in de feed, per auto bij elkaar, zoals
  een elektrische auto met een euronorm of een euronorm die niet bij het bouwjaar past.
  Ook wat de generator bij de laatste feedrun al rechtzette (schrijfwijze, hoofdletters, een
  onbruikbare euronorm) staat erbij, want in de bron is het nog fout. Verbeter de bron en
  druk op *Opgelost, wissen*. Een gewiste fout komt terug als de volgende feed ze nog
  altijd bevat; tot dan staat ze onderaan bij *Als opgelost gewist*, met wie ze wiste, en
  kun je ze terugzetten. Fouten bij auto's die niet meer in de live vloot staan, zijn
  standaard verborgen: de kaart toont die auto's niet. *Alles als CSV* geeft de lijst
  voor wie de bron beheert maar niet op deze pagina kan. Onderaan: de nieuwe auto's die
  al in de live vloot staan maar nog niet in de feed.

Hoe je de pagina opzet, staat in [`feedback-worker/README.md`](../feedback-worker/README.md).

### Wie krijgt de meldingen

Een nieuwe melding wordt op GitHub toegekend aan de mensen in
[`.github/workflows/assign-issues.yml`](../.github/workflows/assign-issues.yml), en wie een
melding toegekend krijgt, krijgt er een bericht van GitHub over. De beheerpagina toont die
lijst onderaan bij *Meldingen*, en zegt erbij wie GitHub overslaat omdat die persoon geen
toegang heeft tot de repo.

Iemand erbij zetten of weghalen:

1. Pas in dat bestand de regel aan die begint met `assignees:`, bijvoorbeeld
   `assignees: ['Smile4ever', 'een-andere-naam']`: GitHub-gebruikersnamen tussen enkele
   aanhalingstekens, met komma's ertussen, hooguit tien. Dat kan rechtstreeks op GitHub
   (het potlood, *Edit this file*).
2. Commit op `main`. Binnen enkele minuten toont de beheerpagina de nieuwe lijst.
3. Geef een nieuwe naam toegang tot de repo, minstens de rol *Triage*, onder *Settings →
   Collaborators*, en laat die persoon de uitnodiging aanvaarden (via de mail van GitHub,
   of op `github.com/<eigenaar>/<repo>/invitations`). Tot dan staat de naam daar als
   *Pending invite* en slaat GitHub hem over zonder foutmelding, ook bij wie als admin
   uitgenodigd is.

De lijst geldt alleen voor nieuwe meldingen. Een bestaande melding geef je door op het
issue zelf, rechts bij *Assignees*. Of het bericht ook als mail komt, kiest ieder zelf op
GitHub onder *Settings → Notifications*. Wie alleen wil meelezen, zet op de repo *Watch →
Custom → Issues* aan.

---

# Hosting

Gehost op GitHub Pages, rechtstreeks vanaf de branch `main` en de root van de repo. Alles
wat op `main` staat, is dus publiek te openen, ook wat er niet voor bedoeld is: de
scripts, de README's en `feedback-worker/` staan erbij omdat ze bij het project horen,
niet omdat iemand ze via de site moet uitvoeren. Zet er dus nooit iets geheims in.
`.nojekyll` in de root zorgt dat GitHub de bestanden ongewijzigd toont, zonder ze eerst
door Jekyll te halen.

Wat de site echt nodig heeft: elke map met een `index.html` is een pagina, samen met wat
die pagina laadt, plus de `favicon`-bestanden in de root. Welke pagina's dat zijn, zie je
met `git ls-files '*index.html'`. Komt er een pagina bij, dan staat ze vanzelf online;
hier hoeft niets aangepast te worden. Werk je met een andere host die maar een deel van de
repo publiceert, neem dan die mappen mee.

**`map/index.js` en `map/taal/` horen er altijd bij.** De pagina laadt ze met gewone
scripttags. Ontbreekt `index.js`, dan blijft er een lege kaart over; ontbreken de
taalbestanden, dan werkt de kaart wel maar blijven de teksten uit het script onvertaald —
en dan zet ze een waarschuwing in beeld.

**De iframe heeft `allow="geolocation"` nodig.** Zonder dat attribuut weigert de browser
de knop "Auto's in mijn buurt", ook als de bezoeker toestemming geeft:

```html
<iframe src="https://<adres>/map/" allow="geolocation"
        style="width:100%;height:640px;border:0" title="Deelautokaart van Dégage"></iframe>
```

**De databankreplica hoort hier nooit in.** Zie `.gitignore` — die sluit `*.duckdb`,
dumps en archieven uit. Eenmaal gecommit blijft zo'n bestand in de git-historie staan,
ook na verwijderen.
