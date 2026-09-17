# WhoFights

A combat sports events calendar (UFC, ONE, RIZIN, BKFC, and other tracked promotions) at [whofights.com](https://whofights.com), built as a multi-repo project: a shared JSON API backend, a scraper that feeds it, and a React frontend. This page is the system-wide overview - each repo's own README covers the setup/usage details specific to that repo.

## Repositories

| Repo | What it is | Owns |
|---|---|---|
| [whofights-api](https://github.com/T3mon/whofights-api) | ASP.NET Core JSON API + auth service | Postgres schema, Staging/Production deploys |
| [Tapology-firebase-scraper](https://github.com/T3mon/Tapology-firebase-scraper) | Node.js scraper | Writes raw events to the shared Firestore |
| [whofights-web-ui](https://github.com/T3mon/whofights-web-ui) | React frontend | The site at whofights.com, Staging/Production static deploys |

## Architecture

```mermaid
flowchart TD
    You[You / local machine]
    Compose[Docker Compose\ndev-only, isolated]
    GH[GitHub - main branch]
    Scraper[tapology-firebase-scraper\nrun manually]
    FS[(Firestore\npublic read)]
    Staging[Render: Staging\nauto-deploy on push]
    Prod[Render: Production\nmanual deploy only]
    NeonS[(Neon: whofights-staging)]
    NeonP[(Neon: whofights-production)]

    You --> Compose
    You --> GH
    You --> Scraper
    Scraper --> FS
    GH -- auto-deploy --> Staging
    GH -. manual deploy .-> Prod
    FS --> Staging
    FS --> Prod
    Staging --> NeonS
    Prod --> NeonP
```

## Why this shape?

**Two Postgres databases, never shared.** Staging and Production are fully separate Neon projects with separate connection strings, so nothing you test in Staging can ever touch real Production data.

**Firestore is a landing zone, not "our" database.** The scraper (a separate repo) writes raw scraped events into a shared Firebase Firestore project (`fightfinder-8eb4b`) with public read rules - no credentials needed to read it. The API reads that raw feed and normalizes it into the real queryable Postgres schema. Both Staging and Production read from the *same* Firestore project independently every 12 hours - the raw feed doesn't need duplicating per environment, only the normalized Postgres copies do.

## Bringing on a new contributor

### To develop locally - this is genuinely all you need

- A GitHub invite as a collaborator on whichever repo(s) you're working in
- Local tools: [.NET 10 SDK](https://dotnet.microsoft.com/download), [Docker Desktop](https://www.docker.com/products/docker-desktop/), git, and the `dotnet-ef` CLI tool (`dotnet tool install --global dotnet-ef`)

No Render, Neon, or Firebase account needed to start coding. Local development runs against a throwaway Docker Postgres (not Neon), and reading the event data from Firestore doesn't require credentials - its security rules allow anonymous/public reads. Follow the "Local development" section in [whofights-api's README](https://github.com/T3mon/whofights-api#local-development) to get running.

### To manage the deployed environments (only if you're touching infra, not day-to-day coding)

| Account | Needed for | Who invites |
|---|---|---|
| [Render](https://render.com) | Viewing logs, deploying Production, changing env vars | Current workspace owner adds you |
| [Neon](https://neon.tech) | Browsing live Staging/Production data directly, rotating DB credentials | Current project owner adds you |
| Google/Firebase | Only if you need to inspect raw scraped data in the Firestore console directly (the scraper itself needs no account - it authenticates anonymously on its own) | Firebase project owner adds you as a member |

### Who to ask

The current owner on GitHub, Render, and Neon is `T3mon` - that's who sends the invites above.

## Repo-specific docs

- [whofights-api README](https://github.com/T3mon/whofights-api#readme) - local setup, environment variables, deployment details, project layout
- [whofights-web-ui README](https://github.com/T3mon/whofights-web-ui#readme) - frontend setup, environment variables
- [Tapology-firebase-scraper README](https://github.com/T3mon/Tapology-firebase-scraper#readme) - how the scraper works, what it scrapes
