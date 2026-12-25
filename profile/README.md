# StjærSpil

Gratis børnespil på dansk, samlet på **[stjaerspillet.dk](https://stjaerspillet.dk)**. Børnene vælger et spil på et kort over landsbyen Stjær og spiller i browseren på iPad, telefon eller computer. Ingen reklamer og ingen køb.

[![Forsiden: kortet over Stjær](https://github.com/stjaerspil/.github/raw/main/profile/kort.jpg)](https://stjaerspillet.dk)

## De tre repoer

| Repo | Hvad det er | Teknik |
|---|---|---|
| [**portal**](https://github.com/stjaerspil/portal) | Forsiden med kortet, SMS-login, spillerprofiler og det API, spillene gemmer data i | .NET 10, Razor Pages, EF Core, PostgreSQL |
| [**games**](https://github.com/stjaerspil/games) (privat) | Alle spillene i ét monorepo, plus den lille server, der leverer dem | TypeScript, Vite, Phaser/Three.js/Babylon.js, .NET 10 |
| [**ci-runner**](https://github.com/stjaerspil/ci-runner) (privat) | Vores egen GitHub Actions-runner, som tester `games` | Docker Compose, Playwright, .NET 10 |

## Sådan hænger det sammen

Portalen og spillene er to containere på samme domæne. Spillene har ingen egen database: alt, der skal gemmes på tværs af enheder, går gennem portalens API.

```mermaid
flowchart LR
    B["Browser"]
    subgraph C["Coolify (egen server)"]
        T["Traefik<br/>stjaerspillet.dk"]
        P["portal<br/>.NET 10"]
        G["games<br/>.NET 10 + statiske filer"]
        D[("PostgreSQL")]
    end
    M["Cloudflare R2<br/>musik"]
    S["SMS-gateway<br/>login-koder"]

    B --> T
    T -->|"/ og /api/v1"| P
    T -->|"/spil/..."| G
    P --> D
    P --> S
    B -->|"media.stjaerspillet.dk"| M
```

## Fra kode til live

Et merge til `main` er en udgivelse. Coolify henter koden, bygger repoets `Dockerfile` og skifter til den nye container, når dens sundhedstjek er grønt.

```mermaid
flowchart LR
    PR["Pull request"] --> CI{"GitHub Actions<br/>tests og licenstjek"}
    CI -->|"grøn"| MAIN["Merge til main"]
    MAIN -->|"webhook"| BUILD["Coolify bygger<br/>Dockerfile"]
    BUILD --> HEALTH{"Sundhedstjek"}
    HEALTH -->|"ok"| LIVE["Live på<br/>stjaerspillet.dk"]
    HEALTH -->|"fejl"| OLD["Den gamle version<br/>kører videre"]
```

`portal` testes på GitHubs maskiner og `games` på `ci-runner`, som selv kører på Coolify og starter en ren container til hvert job.

## Kom i gang

```bash
# Et spil: http://localhost:5173/spil/tog/
cd games && npm ci --ignore-scripts && npm run dev -w trains

# Nyt spil ud fra skabelonen
node tools/new-game.mjs treasure-hunt --slug skattejagten --title "Skattejagten"

# Portalen (kræver PostgreSQL, se portalens README)
cd portal && dotnet run --project src/Stjaerspil.Portal.Web
```

Et spil taler med portalen gennem et lille script, `/sdk/stjaer.js`:

```js
const { loggedIn, player } = await Stjaer.mig();   // hvem spiller?
await Stjaer.gemGemt("bane", { niveau: 3 });       // gem privat på profilen
```

Mere i [spil-guiden](https://github.com/stjaerspil/portal/blob/main/docs/spil-guide.md) og [API-beskrivelsen](https://github.com/stjaerspil/portal/blob/main/docs/portal-api-for-spil.md).
