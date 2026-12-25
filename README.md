<div align="center">

<img src="docs/exit-toys.svg" width="76" alt="EXIT Toys">

# Google Indexing Tool

**Welke pagina’s van je webshops staan in Google?**<br>Lees sitemaps uit, controleer URL’s via Search Console en bewaar de stand per dag.

[Installatie](#4-installatie) · [Eerste meting](#6-eerste-meting) · [Werking](WORKFLOW.md) · [Dashboard](https://github.com/Dutchtoysgroup/google-indexing-dashboard)

![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![Google Search Console](https://img.shields.io/badge/Google-Search_Console-4285F4?logo=googlesearchconsole&logoColor=white) ![Azure WebJob](https://img.shields.io/badge/Azure-WebJob-0078D4) [![Licentie MIT](https://img.shields.io/badge/Licentie-MIT-557536)](LICENSE)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/pipeline-donker.png">
  <img src="docs/pipeline.png" alt="De tool verzamelt URL’s uit sitemaps, vraagt hun status op met URL Inspection en bewaart de dagstand in PostgreSQL." width="100%">
</picture>

</div>

> [!NOTE]
> Voor productpagina’s gebruik je **URL Inspection**. Meldingen via de Indexing API staan standaard uit en zijn alleen bedoeld voor [ondersteunde vacatures en livestreams](#8-indexing-api).

## Inhoudsopgave

| Kennismaken | Aan de slag | Naslag |
|---|---|---|
| [1. Werking](#1-werking) | [4. Installatie](#4-installatie) | [7. Planning en limieten](#7-planning-en-limieten) |
| [2. Voorbeeldrapport](#2-voorbeeldrapport) | [5. Webshops en Google](#5-webshops-en-google) | [8. Indexing API](#8-indexing-api) |
| [3. Projectstructuur](#3-projectstructuur) | [6. Eerste meting](#6-eerste-meting) | [9. Problemen oplossen](#9-problemen-oplossen) |

---

## 1. Werking

Je publiceert een nieuwe collectie. Een dag later staat de collectiepagina in de sitemap. Heeft Google die pagina ook al opgenomen? De tool houdt bij welke URL’s bekend zijn, welke je al hebt gecontroleerd en wat Google bij de laatste inspectie teruggaf.

| Fase | Wat gebeurt er? | Waar zie je het terug? |
|---|---|---|
| Scan | Leest `/sitemap.xml` en onderliggende sitemaps per webshop. | De tabel `urls` bevat de actuele lijst en markeert verdwenen URL’s. |
| Inspectie | Vraagt de indexstatus op. Nieuwe URL’s komen eerst, daarna hercontroles. | `verdict`, `coverage_state` en `last_inspected` per URL |
| Melding, optioneel | Controleert expliciet toegestane pagina’s vóór een melding aan Google. | `indexing_requests` en het JSON-rapport |
| Dagstand | Telt de laatst bekende resultaten per webshop. | `daily_snapshots`, de terminal en het [dashboard](https://github.com/Dutchtoysgroup/google-indexing-dashboard) |

Een losse `scan` verzamelt URL’s. Een volledige `run` voegt de inspecties en historische dagstand toe. Je kunt de tool zelfstandig gebruiken zonder dashboard.

## 2. Voorbeeldrapport

![Terminal met drie fictieve webshops. Van 3.700 URL’s zijn er 3.080 geïndexeerd, 340 hebben een andere uitkomst en 280 zijn nog niet gecontroleerd.](docs/rapport.png)

Bij deze fictieve webshops is **83,2%** van de URL’s als geïndexeerd gemeten. Voor het Nederlandse domein zijn 76 URL’s nog niet gecontroleerd. Bekijk eerst de 104 URL’s waarvoor Google al een andere uitkomst teruggaf.

| Kolom | Betekenis |
|---|---|
| `Indexed` | Laatste inspectie gaf `PASS`. |
| `Not OK` | Er is een uitkomst anders dan `PASS`. Bekijk de reden en de door Google gekozen canonical. |
| `Unknown` | Er staat nog geen resultaat in `verdict`. |
| `Coverage` | `Indexed` gedeeld door alle actieve sitemap-URL’s, inclusief `Unknown`. |

Een dagstand kan oudere inspecties bevatten. Een dalend percentage kan bijvoorbeeld komen doordat je veel nieuwe URL’s hebt toegevoegd. Vergelijk daarom ook de totale aantallen en de laatste inspectiedatum.

## 3. Projectstructuur

| Bestand | Functie |
|---|---|
| [cli.py](cli.py) en [main.py](main.py) | Losse opdrachten en volledige runs |
| [config/](config) | Webshops, limieten en toegestane paginatypen |
| [collectors/sitemap.py](collectors/sitemap.py) | Sitemaps ophalen en volledigheid controleren |
| [scheduler/strategy.py](scheduler/strategy.py) | Dagbudget verdelen en URL’s selecteren |
| [inspectors/](inspectors) | URL Inspection en diagnose van indexeringssignalen |
| [pushers/](pushers) | Paginatype valideren en toegestane meldingen versturen |
| [db/models.py](db/models.py) en [db/queries.py](db/queries.py) | Tabellen, verbindingen en transacties |
| [pipeline_report.py](pipeline_report.py) | Voortgang en uitkomsten per webshop bewaren |

## 4. Installatie

Gebruik Python 3.12, Git en een eigen PostgreSQL-database. De commando’s hieronder zijn voor macOS en Linux.

```sh
git clone https://github.com/Dutchtoysgroup/google-indexing-tool.git
cd google-indexing-tool
python3.12 -m venv venv
source venv/bin/activate
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
cp config/shops.example.json config/shops.json
```

De basistests werken zonder Google-account. De CLI leest je shopconfiguratie bij het opstarten.

### Database aansluiten

Gebruik voor een nieuwe installatie een eigen database en een rol die tabellen en tijdelijke tabellen mag aanmaken. Wil je ook het dashboard gebruiken, werk dan in **`app_indexing`**. Het dashboard kiest dit schema expliciet.

```sh
# Vervang de voorbeeldverbinding door die van je eigen database.
export DATABASE_URL='postgresql://gebruiker@db.example.org/indexing?sslmode=verify-full'
psql "$DATABASE_URL" -v ON_ERROR_STOP=1 -c 'CREATE SCHEMA IF NOT EXISTS app_indexing'
export PGOPTIONS='-c search_path=app_indexing'
python cli.py status
```

Bewaar de instellingen ook in de omgeving van je planner. De tool leest omgevingsvariabelen rechtstreeks. Geef geheimen via je eigen lokale configuratie of secretsbeheer door.

<details>
<summary><b>Welke tabellen worden aangemaakt?</b></summary>

Met een gewone PostgreSQL-verbinding maakt `init_db()` de tabellen `urls`, `api_log`, `indexing_requests`, `daily_snapshots` en `priority_urls` aan als ze ontbreken. Het schema moet al bestaan. De sitemapscan gebruikt ook het recht `TEMPORARY`.

Bij `DATABASE_AUTH=entra` gebruikt de tool Azure Identity en een wachtwoordloze `DATABASE_URL` met schema `app_indexing`. In deze modus controleert hij de vijf tabellen. De beheerder van het dataplatform verzorgt de migraties. De aanvullende dashboardtabellen hebben [eigen installatie-instructies](https://github.com/Dutchtoysgroup/google-indexing-dashboard#5-database).

</details>

## 5. Webshops en Google

Begin met één shop in `config/shops.json`. Vervang de voorbeeldwaarden door je eigen domein en property.

```json
[
  {
    "shop_id": "voorbeeld_nl",
    "name": "Nederland",
    "base_url": "https://www.example.org",
    "gsc_site_url": "https://www.example.org/",
    "language_code": "nl-NL",
    "enabled": true
  }
]
```

- **`shop_id`** is de sleutel voor historie en rapportages. Gebruik dezelfde waarde als `id` in het dashboard.
- **`base_url`** is de basis voor de sitemap. **`gsc_site_url`** moet overeenkomen met de Search Console-property, bijvoorbeeld `https://www.example.org/` of `sc-domain:example.org`.
- **`enabled`** bepaalt of de shop meedraait in de volledige pipeline. Voor hosting kun je de hele JSON-lijst in `SHOPS_JSON` zetten. Die krijgt voorrang op het bestand.

### Toegang voor URL Inspection

1. Kies een Google Cloud-project en activeer de [Search Console API](https://console.cloud.google.com/apis/library/searchconsole.googleapis.com).
2. Maak een [serviceaccount](https://console.cloud.google.com/iam-admin/serviceaccounts) aan. Noteer het e-mailadres.
3. Geef dit adres in [Search Console](https://search.google.com/search-console) via **Instellingen → Gebruikers en rechten** toegang tot elke relevante property.
4. Gebruik lokaal de JSON-sleutel als `service-account-key.json` in de projectmap. Op een server kan `GOOGLE_SERVICE_ACCOUNT_KEY` dezelfde JSON als base64 bevatten. Het lokale bestand krijgt voorrang.

Houd sleutels, shopconfiguratie en runrapporten privé. Base64 is alleen een codering. Voor de eerste sitemapscan heb je nog geen Google-sleutel nodig.

## 6. Eerste meting

```sh
python cli.py scan --shop voorbeeld_nl
python cli.py report --shop voorbeeld_nl
python cli.py inspect --shop voorbeeld_nl --limit 5
python cli.py report
```

Na de eerste stap verwacht je een aantal URL’s en `volledig`. Controleer het domein en het aantal voordat je Google aanroept. De inspectie gebruikt maximaal vijf geselecteerde URL’s binnen het resterende dagbudget.

### Historie opbouwen

```sh
python cli.py run
python cli.py report --shop voorbeeld_nl --history 30
python cli.py status
```

`run` verwerkt alle ingeschakelde shops. Eén enkele dag levert nog geen trend op. `--history` toont alleen bewaarde dagstanden en vereist `--shop`. Met `status` controleer je het verbruik en de uitslag van meldingen.

<details>
<summary><b>Een URL onderzoeken met een opgeslagen rapport</b></summary>

Gebruik het bestandspad uit de uitvoer van de run. Vervang `RUN_ID` door de werkelijke bestandsnaam zonder extensie.

```sh
python cli.py diagnostics data/pipeline-runs/RUN_ID.json --shop voorbeeld_nl
```

Deze opdracht leest eerdere waarnemingen uit `phases.inspect.observations`. Vergelijk de opgegeven canonical met de door Google gekozen URL. Bekijk daarna de robotsregels, noindex-signalen, ophaalstatus en bekende sitemaps. Een ontbrekend veld blijft onbekend. Een afwijkende canonical is een aanwijzing die nader onderzoek vraagt.

Zie de [velduitleg van Google](https://developers.google.com/webmaster-tools/v1/urlInspection.index/UrlInspectionResult).

</details>

## 7. Planning en limieten

Plan `python cli.py run` bijvoorbeeld eenmaal per dag. Gebruik het absolute pad naar `venv/bin/python` en geef de planner dezelfde configuratie en database-instellingen. De onderstaande waarden zijn de standaardinstellingen van [deze tool](config/settings.py). Controleer daarnaast je eigen Google-quotum.

| Instelling | Standaard | Bereik |
|---|---:|---|
| `INSPECTION_DAILY_LIMIT_PER_SHOP` | 15 | Inspecties per webshop per dag |
| `INSPECTION_DELAY_SECONDS` | 2 | Pauze tussen inspecties |
| `INDEXING_DAILY_LIMIT` | 200 | Meldingspogingen per dag over alle webshops samen |
| `INDEXING_DELAY_SECONDS` | 0,5 | Pauze tussen meldingen in seconden |
| `TIME_BUDGET_MINUTES` | geen limiet | Tijd voor scan en inspectie samen. Meldingen en dagstanden volgen daarna. |
| `PIPELINE_REPORT_DIR` | `data/pipeline-runs/` | Map voor de JSON-rapporten |

Nieuwe URL’s gaan voor. Binnen het resterende budget volgen uitkomsten zonder `PASS` na drie dagen en oudere inspecties na zeven dagen.

### Azure en GitHub Actions

De meegeleverde [deployworkflow](.github/workflows/deploy-azure.yml) test en publiceert naar de Azure-omgeving van Dutch Toys Group. [Daily Indexing Pipeline](.github/workflows/daily-indexing.yml) heeft alleen een handmatige trigger (`workflow_dispatch`). De naam van die workflow stelt geen dagelijks schema in.

Het [triggerscript](scripts/trigger_azure_webjob.py) start een specifieke Azure WebJob met `AZURE_WEBAPP_PUBLISH_PROFILE` en `GOOGLE_SERVICE_ACCOUNT_KEY`. Pas voor een eigen installatie eerst de doelen aan. Een geslaagde start zegt nog niets over de volledige run. Controleer het runrapport, op Azure standaard onder `/home/data/indexing-pipeline-runs/`.

## 8. Indexing API

Google ondersteunt deze meldingen uitsluitend voor `JobPosting` en voor een `BroadcastEvent` binnen een `VideoObject`. Raadpleeg de [officiële gebruiksvoorwaarden en uitleg](https://developers.google.com/search/apis/indexing-api/v3/using-api). Een geaccepteerde melding bewijst alleen ontvangst. De gemeten indexstatus komt van URL Inspection.

<details>
<summary><b>Alleen voor vacatures en livestreams — toegestane URL’s instellen</b></summary>

Activeer de Indexing API en regel de vereiste toegang tot de property. Neem alleen gecontroleerde, exacte HTTPS-URL’s op in `config/indexing-pages.json` of kies een eigen pad met `INDEXING_PAGES_FILE`.

```json
{
  "https://www.example.org/vacatures/designer": "JobPosting",
  "https://www.example.org/live/presentatie": "BroadcastEvent"
}
```

Bij een ontbrekend bestand of `{}` blijven meldingen uit. De [validatie](pushers/eligibility.py) controleert vlak voor verzending de JSON-LD. Een livestream vereist `VideoObject.publication` met `BroadcastEvent` en `isLiveBroadcast: true`. Producten, categorieën, redirects en ongeldige of ontbrekende markup vallen af. Microdata en RDFa volstaan niet.

| Opdracht | Effect |
|---|---|
| `python cli.py priority add --file urls.csv` | Een lijst inplannen. Ook tekst en Excel worden ondersteund. |
| `python cli.py priority list --days 14` | De planning bekijken |
| `python cli.py push --shop voorbeeld_nl --limit 1` | Maximaal één reguliere melding proberen. Dit is een echte API-actie. |

Tijdens `run` komt de prioriteitslijst vóór de reguliere selectie. Beide delen hetzelfde budget en dezelfde toelatingsregels. Producten komen ook via prioriteit niet in aanmerking.

</details>

<details>
<summary><b>Wat gebeurt er bij een time-out of onderbroken melding?</b></summary>

De tool reserveert vóór verzending één poging in `indexing_requests`. De budgetcontrole en registratie in `api_log` gebeuren binnen één transactie met een gedeelde PostgreSQL-vergrendeling. Gelijktijdige processen kunnen zo dezelfde budgetplek niet dubbel besteden.

Een time-out kan `unknown` opleveren. Na een onderbreking kan `reserved` blijven staan. Beide tellen die dag mee. Ook een fout kan dus budget kosten. Een niet-ondersteunde pagina krijgt geen reservering.

Alleen een geaccepteerde melding verhoogt `push_count` en werkt `last_pushed` bij. De registratie en de eventuele prioriteitsstatus worden samen opgeslagen. Een herhaalde afronding telt hetzelfde succes slechts eenmaal. Oudere waarden als `pushed` of `succeeded` geven geen uitsluitsel over indexering.

</details>

## 9. Problemen oplossen

| Signaal | Wat kun je doen? |
|---|---|
| `INCOMPLEET` na een scan | Controleer ook onderliggende sitemaps op lege antwoorden, ongeldige XML, ontbrekende URL’s of HTTP-fouten. De vorige lijst blijft intact. |
| Geen URL’s geselecteerd | Bekijk `status`, de laatste inspectiedatum en het resterende budget per webshop. |
| Google geeft 403 | Controleer API-activering, het serviceaccount en de property inclusief protocol en eventuele `www`. |
| Wel dagstanden, geen nieuwe inspecties | Lees de fase-uitkomsten. Na een scanprobleem kan de pipeline doorgaan met de laatst bekende URL’s. |
| Dashboard blijft leeg | Vergelijk database, schema, shop-ID’s en de actieve URL’s van beide projecten. |

De scan zet resultaten eerst in een tijdelijke tabel. Pas na een volledige scan worden de nieuwe lijst en verdwenen URL’s samen verwerkt. Een lege sitemap kan dus geen hele winkel uit de meting wissen.

**Runstatus** — `success` geeft exitcode 0. `incomplete` of `failed` geeft 1. Een Google-uitkomst `FAIL` kan een correct uitgevoerde inspectie zijn. De optionele melding heeft een eigen status en bepaalt de exitcode niet. Zie [runstatus en foutdiagnostiek](WORKFLOW.md#runstatus-en-foutdiagnostiek).

### Bijdragen

Voeg aan [tests/](tests) een reproduceerbaar geval toe met fictieve gegevens. Gebruik voor de transactietests een aparte PostgreSQL-testdatabase. Zonder `TEST_DATABASE_URL` slaat de suite deze tests over.

```sh
TEST_DATABASE_URL='postgresql:///indexing_test' python -m unittest discover -s tests -v
```

---

[MIT](LICENSE) · [Google Indexing Dashboard](https://github.com/Dutchtoysgroup/google-indexing-dashboard) · [Alle projecten](https://www.svendijk.com/open-source)
