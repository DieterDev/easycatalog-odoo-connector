# Odoo JSON-RPC voor EasyCatalog — configuratie en klantvereisten

Versie: 1.0 — juli 2026

Dit document beschrijft welke informatie nodig is om de universele `Odoo JSON-RPC.lua`-connector aan een nieuwe Odoo-klant te koppelen, welke velden in EasyCatalog verplicht zijn en hoe de verschillende Odoo-datatypes worden verwerkt.

De connector is **read-only**: hij gebruikt Odoo `execute_kw` / `search_read` om records op te halen en schrijft geen wijzigingen terug naar Odoo.

## 1. Wat moet een nieuwe klant minimaal voorzien?

Voor een eerste werkende test zijn deze gegevens nodig:

1. **Odoo JSON-RPC URL**  
   Bijvoorbeeld `https://odoo.klant.be/jsonrpc`.

2. **Exacte databasenaam**  
   Dit is de technische Odoo-databasenaam, niet noodzakelijk de commerciële bedrijfsnaam.

3. **Een Odoo-integratiegebruiker**  
   Bij voorkeur een aparte gebruiker voor EasyCatalog, met alleen leesrechten op de benodigde gegevens.

4. **User ID of login**  
   Minimaal één van beide is nodig. Met een login kan de connector het numerieke User ID zelf ophalen.

5. **API-key**  
   De API-key moet bij dezelfde Odoo-gebruiker horen. Een API-key is te verkiezen boven een persoonlijk wachtwoord.

6. **Technische modelnaam**  
   Bijvoorbeeld `product.product`, `product.template` of `res.partner`.

7. **Een uniek sleutelveld**  
   Dit veld moet voor ieder geëxporteerd record ingevuld, uniek en stabiel zijn. Voorbeelden zijn `id`, `default_code` of een eigen extern artikelnummer.

8. **Lijst van gewenste technische veldnamen**  
   Bijvoorbeeld `default_code,name,barcode,list_price`. Dit is technisch niet verplicht, maar sterk aanbevolen voor snelheid, veiligheid en voorspelbaarheid.

9. **Leesrechten op het model en alle gekozen velden**  
   Ook Odoo record rules en multi-companyregels moeten toelaten dat de integratiegebruiker de bedoelde records ziet.

Met deze gegevens kunnen de overige connectorinstellingen meestal door de EasyCatalog-beheerder worden gekozen.

## 2. Minimaal in te vullen connectorvelden

| Connectorveld | Verplicht? | Door wie te leveren? | Opmerking |
|---|---:|---|---|
| Name | Ja | EasyCatalog-beheerder | Vrije naam voor de nieuwe databron. |
| JSON-RPC URL | Ja | Klant / Odoo-partner | Moet eindigen op `/jsonrpc`. Gebruik HTTPS. |
| Database | Ja | Klant / Odoo-partner | Exacte technische databasenaam. |
| User ID | Eén van beide | Klant / Odoo-partner | Positief numeriek Odoo-gebruikers-ID. |
| Login | Eén van beide | Klant / Odoo-partner | Wordt gebruikt om het User ID op te halen als User ID leeg is. |
| API key / password | Ja | Klant / Odoo-partner | API-key aanbevolen; veilig overdragen. |
| Model | Ja | Klant / Odoo-partner | Technische modelnaam. |
| Unique key field | Ja | Klant / Odoo-partner | Moet ingevuld, uniek en stabiel zijn. |
| Fields | Aanbevolen | Klant / Odoo-partner | Technische veldnamen, kommagescheiden. |
| Domain | Nee | Functionele eigenaar | Standaard `[]`: alle zichtbare records. |
| Order | Nee, wel aanbevolen | EasyCatalog-beheerder | Standaard `id asc` voor stabiele paginatie. |
| Context | Nee | Klant / Odoo-partner | Voor taal, bedrijven of gearchiveerde records. |
| Page size | Ja, heeft standaard | EasyCatalog-beheerder | Standaard `500`. |
| Aliases | Nee | EasyCatalog-beheerder | Hernoemt Odoo-velden in EasyCatalog. |
| Many2one fields | Nee | EasyCatalog-beheerder | Standaard leesbare waarde. |
| Other arrays | Nee | EasyCatalog-beheerder | Standaard waarden op aparte regels. |
| Image URL fields | Nee | Klant / EasyCatalog-beheerder | Velden met rechtstreeks bereikbare afbeeldings-URL's. |

## 3. Uitleg per connectorveld

### Name

De naam waaronder de databron in EasyCatalog verschijnt.

Voorbeeld: `Klantnaam - Odoo Producten`.

Deze waarde heeft geen invloed op Odoo en hoeft niet door de klant te worden aangeleverd.

### JSON-RPC URL

Het volledige endpoint waarnaar de connector zijn HTTP POST-verzoeken stuurt.

Voorbeelden:

- `https://odoo.klant.be/jsonrpc`
- `https://klant.odoo.com/jsonrpc`

Aandachtspunten:

- Gebruik HTTPS voor externe verbindingen.
- De URL moet bereikbaar zijn vanaf de computer of server waarop EasyCatalog draait.
- Firewallregels, VPN, proxy, TLS-certificaten of IP-allowlisting kunnen de toegang blokkeren.
- Dit is het API-endpoint, niet enkel de URL van de Odoo-homepagina.

### Database

De technische naam van de Odoo-database waarop moet worden aangemeld.

Voorbeeld: `customer-production-v18`.

Bij Odoo Online lijkt de databasenaam vaak op het subdomein, maar laat de klant of Odoo-partner dit altijd bevestigen.

### User ID

Het numerieke ID van de Odoo-gebruiker waarmee de API-call wordt uitgevoerd.

Voorbeeld: `153`.

Als het User ID is ingevuld, gebruikt de connector dit rechtstreeks. De login mag dan leeg blijven.

### Login

De gebruikerslogin, meestal een e-mailadres of technische gebruikersnaam.

Voorbeeld: `easycatalog-api@klant.be`.

Als User ID leeg is, voert de connector eerst een Odoo `authenticate`-call uit. Odoo geeft dan het numerieke User ID terug. De login en API-key moeten bij dezelfde gebruiker horen.

### API key / password

De geheime sleutel waarmee Odoo de gebruiker authenticeert. Odoo laat een API-key toe op dezelfde plaats waar anders het wachtwoord zou worden gebruikt.

Aanbevolen werkwijze:

- Maak een aparte API-key voor EasyCatalog.
- Gebruik geen persoonlijk wachtwoord.
- Geef de sleutel door via een beveiligd kanaal of wachtwoordkluis.
- Zet de sleutel nooit in publieke documentatie, voorbeeldcode of een downloadbaar template.
- Trek de sleutel in wanneer de koppeling niet meer wordt gebruikt of bij vermoeden van misbruik.

Odoo beschouwt de API-key praktisch als een wachtwoord: de sleutel geeft dezelfde rechten als de gebruiker waaraan ze gekoppeld is.

Een API-key aanmaken in Odoo 18:

1. Meld aan als de bedoelde integratiegebruiker.
2. Open **Preferences** of **My Profile**.
3. Open het tabblad **Account Security**.
4. Kies **New API Key**.
5. Geef een duidelijke omschrijving, bijvoorbeeld `EasyCatalog productie`.
6. Kies **Generate Key** en kopieer de sleutel onmiddellijk naar een veilige plaats.

Odoo toont een gegenereerde sleutel slechts één keer. Bij verlies moet een nieuwe sleutel worden gemaakt en kan de oude worden ingetrokken.

### Model

De technische naam van het Odoo-model dat wordt bevraagd.

Veelgebruikte voorbeelden:

| Functionele gegevens | Technisch model |
|---|---|
| Productvarianten | `product.product` |
| Productsjablonen | `product.template` |
| Klanten en contacten | `res.partner` |
| Verkooporders | `sale.order` |
| Verkooporderregels | `sale.order.line` |
| Prijslijstregels | `product.pricelist.item` |

De technische modelnaam kan met developer mode worden opgezocht via **Settings → Technical → Database Structure → Models**.

### Unique key field

Het veld waarmee EasyCatalog ieder record blijvend identificeert.

Het sleutelveld moet:

- voor ieder geëxporteerd record een waarde bevatten;
- uniek zijn binnen de export;
- niet veranderen tussen synchronisaties;
- als veld leesbaar zijn voor de integratiegebruiker.

Mogelijke keuzes:

| Sleutel | Voordeel | Aandachtspunt |
|---|---|---|
| `id` | Altijd uniek binnen dezelfde Odoo-database | Kan veranderen bij migratie, herimport of vervanging van records. |
| `default_code` | Herkenbaar artikelnummer | Alleen geschikt als het gegarandeerd uniek en altijd ingevuld is. |
| Eigen extern ID | Vaak stabiel over systemen heen | Uniciteit en verplichte invulling moeten in Odoo bewaakt worden. |

De connector stopt bewust met een duidelijke fout als een sleutel leeg of dubbel is. Zo worden verkeerde koppelingen in bestaande InDesign-documenten voorkomen.

### Fields

Een kommagescheiden lijst van de technische Odoo-veldnamen die moeten worden opgehaald.

Voorbeeld:

```text
default_code,name,barcode,list_price,product_brand_id,image_url
```

Belangrijk:

- Gebruik technische namen, niet de zichtbare Odoo-labels.
- Odoo voegt `id` automatisch toe aan `search_read`-resultaten.
- Als het gekozen sleutelveld niet in de lijst staat, voegt de connector het automatisch toe.
- Een lege lijst vraagt alle leesbare velden op. Dit kan zeer traag zijn, veel data opleveren en onbedoeld informatie ontsluiten. Gebruik daarom vrijwel altijd een expliciete lijst.
- De gebruiker moet leesrechten hebben op elk opgevraagd veld.

Technische veldnamen zijn met developer mode zichtbaar in Studio of onder **Settings → Technical → Database Structure → Models → Fields**.

### Domain

Een Odoo-zoekfilter in geldige JSON-notatie. Het domain bepaalt welke records worden opgehaald.

Alle zichtbare records:

```json
[]
```

Alleen actieve verkoopproducten:

```json
[["sale_ok", "=", true], ["active", "=", true]]
```

Een categorie en alle onderliggende categorieën:

```json
[["categ_id", "child_of", 42]]
```

Gebruik dubbele aanhalingstekens, omdat de invoer geldige JSON moet zijn. Odoo record rules blijven bovenop dit domain van toepassing: een domain kan nooit gegevens zichtbaar maken waarvoor de gebruiker geen rechten heeft.

### Order

De sorteervolgorde die Odoo gebruikt voordat paginatie wordt toegepast.

Aanbevolen standaard:

```text
id asc
```

Een vaste, unieke sortering is belangrijk. Zonder stabiele volgorde kunnen records worden overgeslagen of dubbel worden opgehaald wanneer de dataset tijdens een synchronisatie verandert.

Andere voorbeelden:

```text
default_code asc, id asc
```

```text
write_date desc, id asc
```

Gebruik bij voorkeur altijd `id` als laatste sorteerveld om een gelijke waarde in een ander sorteerveld eenduidig te maken.

### Context

Een optioneel JSON-object met extra Odoo-context.

Nederlandse waarden opvragen:

```json
{"lang":"nl_BE"}
```

Ook gearchiveerde records toelaten:

```json
{"active_test":false}
```

Een specifieke multi-companycontext:

```json
{"allowed_company_ids":[1,3]}
```

De opgegeven bedrijven moeten toegestaan zijn voor de integratiegebruiker. Laat de context leeg wanneer er geen bijzondere taal-, archief- of companyvereisten zijn.

### Page size

Het maximale aantal records dat per API-call wordt opgehaald. De connector verhoogt automatisch de `offset` totdat een pagina minder records bevat dan de ingestelde limiet.

- Standaard: `500`
- Toegestaan door de connector: `1` tot `10000`
- Praktisch advies: meestal `200` tot `1000`

Een grotere pagina betekent minder API-calls maar grotere antwoorden en meer geheugengebruik. Bij brede modellen met veel tekst of relationele data kan een kleinere pagina betrouwbaarder zijn.

### Aliases

Hiermee kan een technische Odoo-veldnaam onder een andere naam in EasyCatalog verschijnen.

Formaat:

```text
bronveld=easycatalogveld
```

Meerdere aliassen worden met komma's gescheiden:

```text
product_brand_id=product_brand,categ_id=category
```

Gebruik aliassen om bestaande EasyCatalog-veldnamen te behouden of om klantafhankelijke veldnamen te normaliseren.

### Many2one fields

Odoo retourneert een many2one-relatie meestal als een combinatie van numeriek ID en leesbare naam, bijvoorbeeld:

```json
[5, "Escalo"]
```

De connector biedt drie keuzes:

| Keuze | EasyCatalog-waarde |
|---|---|
| Display value | `Escalo` |
| ID | `5` |
| JSON | `[5,"Escalo"]` |

Voor catalogi is **Display value** meestal de beste keuze. Gebruik **ID** wanneer verdere koppelingen op het relationele record-ID nodig zijn.

### Other arrays

One2many-, many2many- en andere lijsten worden door Odoo vaak als een reeks IDs of waarden geleverd.

Voorbeeldbron:

```json
[10, 11, 12]
```

De connector kan dit omzetten naar:

| Keuze | Resultaat |
|---|---|
| Line breaks | Iedere waarde op een aparte regel |
| Comma separated | `10, 11, 12` |
| JSON | `[10,11,12]` |

Let op: bij relationele lijsten levert `search_read` doorgaans alleen de IDs. Als leesbare namen of gegevens uit de gerelateerde records nodig zijn, is een extra model/databron of een klantveld in Odoo nodig.

### Image URL fields

Een kommagescheiden lijst met velden die een rechtstreeks bruikbare afbeeldings-URL bevatten.

Voorbeeld:

```text
main_image_url,extra_image_url
```

EasyCatalog behandelt deze velden dan als URL-afbeeldingen. Een Odoo-waarde `false` wordt voor zo'n veld leeg gemaakt, zodat EasyCatalog niet probeert om `false` als URL te downloaden.

Vereisten voor de URL:

- bereikbaar vanaf de EasyCatalog-computer of InDesign Server;
- bij voorkeur HTTPS;
- geeft het afbeeldingsbestand rechtstreeks terug;
- vereist geen interactieve Odoo-login of browsersessie;
- blijft voldoende lang stabiel.

Als de afbeelding alleen met Odoo-authenticatie of een tijdelijke sessie kan worden gedownload, is een uitbreiding van de connector nodig. Vraag de klant dan bij voorkeur om een publiek of token-beveiligd DAM/CDN-veld met een directe URL. Vraag geen Odoo binary image-velden met base64-inhoud op voor grote catalogi; dit maakt de export onnodig zwaar.

## 4. Hoe Odoo-datatypes in EasyCatalog terechtkomen

| Odoo-type | Gedrag in de connector |
|---|---|
| Char, Text, HTML, Selection | Tekstinhoud |
| Integer, Float, Monetary | Tekstuele numerieke waarde; verdere nummeropmaak gebeurt in EasyCatalog |
| Boolean | `true` of `false`; false image-URL wordt leeg |
| Date, Datetime | Odoo-datumtekst; verdere datumopmaak gebeurt in EasyCatalog |
| Many2one | Display value, ID of JSON volgens de instelling |
| Many2many, One2many | Lijst met meestal relationele IDs |
| Lege relationele waarde | Meestal `false` of een lege waarde |
| Geneste JSON/objectwaarde | JSON-tekst |
| Binary | Base64; voor grote media af te raden |

## 5. Odoo-gebruiker en rechten

Gebruik bij voorkeur een aparte integratiegebruiker, bijvoorbeeld `easycatalog-api@klant.be`.

Aanbevolen rechten:

- **Read** op de gevraagde modellen en velden;
- alleen toegang tot de bedrijven waarvan data geëxporteerd mag worden;
- passende record rules voor het gewenste gegevensbereik;
- geen Write, Create of Delete wanneer deze niet voor andere doeleinden nodig zijn;
- geen administrator- of superuserrechten.

Hoewel de EasyCatalog-connector zelf alleen `search_read` uitvoert, heeft een uitgelekte API-key alle rechten van de gekoppelde Odoo-gebruiker. Beperk daarom de rechten aan Odoo-zijde.

Controleer met precies die integratiegebruiker:

- hoeveel records zichtbaar zijn;
- of alle gevraagde velden leesbaar zijn;
- of multi-companyregels de juiste records tonen;
- of gearchiveerde records al dan niet moeten worden meegenomen;
- of gevoelige velden bewust uitgesloten zijn.

## 6. Odoo Online en API-beschikbaarheid

Volgens de Odoo 18-documentatie is de externe API bij Odoo Online beschikbaar op het **Custom**-abonnement, niet op One App Free of Standard. Voor Odoo.sh, on-premise en Community-installaties moet de klant of Odoo-partner bevestigen dat het endpoint extern bereikbaar is en dat de installatie webservicecalls toelaat.

Deze connector is gebouwd voor Odoo 18 `/jsonrpc`. Odoo heeft aangekondigd dat de externe XML-RPC/JSON-RPC-endpoints in Odoo 22 en Odoo Online 21.1 worden verwijderd ten voordele van JSON-2. Voor die versies zal een nieuwe transportlaag nodig zijn.

## 7. Aan te leveren testinformatie

Vraag naast de verbindingsgegevens ook het volgende:

- verwachte hoeveelheid records;
- 3 tot 10 representatieve voorbeeldrecords;
- minstens één record met alle optionele velden ingevuld;
- minstens één record met lege waarden;
- een voorbeeld met meerdere afbeeldingen of relaties;
- betekenis en datatype van ieder aangeleverd veld;
- gewenste taal;
- gewenste bedrijven bij multi-company;
- regel voor actieve versus gearchiveerde records;
- gewenste synchronisatiefrequentie;
- technisch contact bij API- of rechtenproblemen.

Met voorbeelden kunnen many2one-, many2many-, boolean-, afbeeldings- en lege waarden vóór productie correct worden gecontroleerd.

## 8. Kopieerbare checklist voor een nieuwe klant

```text
Voor de EasyCatalog-koppeling met Odoo ontvangen we graag onderstaande informatie.

OMGEVING
- Odoo-versie:
- Hosting: Odoo Online / Odoo.sh / on-premise / andere:
- Productie- of testomgeving:
- JSON-RPC URL (volledig, inclusief /jsonrpc):
- Technische databasenaam:
- Is toegang beperkt via VPN, firewall of IP-allowlist?:

INTEGRATIEGEBRUIKER
- Login van de aparte integratiegebruiker:
- Numeriek User ID, indien gekend:
- API-key: graag apart via een beveiligd kanaal bezorgen
- Bevestiging dat deze gebruiker leesrechten heeft op alle gevraagde modellen en velden:
- Toegestane Odoo-bedrijven bij multi-company:

DATA
- Technische modelnaam, bijvoorbeeld product.product:
- Uniek en altijd ingevuld sleutelveld:
- Technische namen van alle gewenste velden:
- Betekenis en datatype per veld:
- Gewenst domain/filter, of [] voor alle zichtbare records:
- Moeten gearchiveerde records worden meegenomen?:
- Gewenste taal/context:
- Verwacht aantal records:
- Gewenste sorteervolgorde, indien anders dan id asc:

AFBEELDINGEN
- Welke velden bevatten afbeeldings-URL's?:
- Zijn de URL's rechtstreeks bereikbaar zonder interactieve login?:
- Zijn de URL's permanent of tijdelijk?:

TESTDATA
- Graag 3 tot 10 representatieve voorbeeldrecords
- Graag voorbeelden met lege waarden, relaties en meerdere afbeeldingen
- Technisch contact voor vragen over Odoo of toegangsrechten:
```

Stuur de API-key niet samen met alle overige configuratiegegevens in een onbeveiligde e-mail. Gebruik een wachtwoordkluis, beveiligde link of een ander afgesproken geheimenkanaal.

## 9. Acceptatietest vóór ingebruikname

1. **Test-knop** geeft een succesvolle verbinding en één testrecord.
2. Volledige synchronisatie eindigt zonder API- of rechtenfout.
3. Aantal records komt overeen met de verwachting van de klant.
4. Sleutelveld bevat geen lege of dubbele waarden.
5. Gewenste taal en companycontext zijn correct.
6. Many2one- en lijstvelden hebben de gewenste voorstelling.
7. Afbeeldings-URL's downloaden correct vanuit EasyCatalog.
8. Lege en `false` waarden veroorzaken geen foutieve content.
9. Een tweede synchronisatie koppelt dezelfde Odoo-records aan dezelfde EasyCatalog-records.
10. Toegevoegde, gewijzigde, gearchiveerde en verwijderde testrecords gedragen zich zoals afgesproken.

## 10. Officiële referenties

- [Odoo 18 — External API en API Keys](https://www.odoo.com/documentation/18.0/developer/reference/external_api.html)
- [Odoo 18 — Access Rights](https://www.odoo.com/documentation/18.0/applications/general/users/access_rights.html)
- [Odoo 18 — Developer Mode](https://www.odoo.com/documentation/18.0/applications/general/developer_mode.html)
- [Odoo 18 — Modellen en relationele velden](https://www.odoo.com/documentation/18.0/developer/howtos/website_themes/setup.html)
- [Odoo 18 — Technische veldnamen](https://www.odoo.com/documentation/18.0/applications/studio/fields.html)
- [Odoo 19 — Migratie van RPC naar JSON-2](https://www.odoo.com/documentation/19.0/developer/reference/external_rpc_api.html)
