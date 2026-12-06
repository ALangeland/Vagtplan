# Vagtløn

Webapp til vagtplan, løn og overenskomsttjek for læger og andet sundhedspersonale i Danmark, Grønland og på Færøerne. Kører på [vagtloen.dk](https://vagtloen.dk).

## Grene
- **`main`**: kilden og testversionen. Statisk udgave uden konti, så login, Loop og synkronisering virker ikke her.
- **`live`**: det, der kører på vagtloen.dk. Grenen indeholder kun `VERSION` og `vagtplan-php-pakke.zip`.

## Filer på `main`
| Fil | Indhold |
|---|---|
| `app.html` | Hele appen (HTML, CSS og JavaScript i én fil), inkl. overenskomstprofiler og changelog (`CHG`, vist som «Hvad er nyt») |
| `index.html` | Forsiden |
| `admin.html` | Administrationssiden |
| `privatliv.html` | Persondatapolitik |
| `okmeta.json`, `sw.js`, `manifest.webmanifest`, ikoner | Metadata, service worker og app-ikoner |
| `img/` | Billeder og skrifttyper til forsiden |

Server, API og drift (`api/`, `server/`, `webhotel/`, `START-HER.md`, `DRIFT.md`) ligger kun i live-pakken.

## Udgivelse
1. Ret og test på `main`. Changelogen i `app.html` skal have udgivelsesdagens dato øverst.
2. Udgivelse sker kun, når ejeren siger «go».
3. Tag `vagtplan-php-pakke.zip` fra `live`, udskift `webroot/app.html` og andre ændrede filer, og bevar resten.
4. Skriv `VERSION` med versionsnavn (UTC, `ÅÅÅÅMMDD-TTMMSS`) og pakkens sha256, commit «Udgiv til live (version)» på `live`, og push.
5. Server og webhotel henter selv inden for 10 minutter, tjekker kontrolsummen, tager backup og ruller tilbage ved fejl.

## Opsætning i appen (december 2026)
Overblik, Ansættelser, Vagtformer, Kalender (abonnement), Loop (kalenderlink fra Loop med guide), App-opsætning og Konto og data. «Importér og gem» (Lægeløn og vagtplaner med AI) vises kun, når avancerede indstillinger er slået til under Konto og data. Opus-integrationen er fjernet.
