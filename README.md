> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

<div align="center">

# Crypto**Meme**

**Buy high. Sell low.**

A multiplayer crypto and stock trading game with **100% fictional** assets: a living market, NPC traders, rug pulls, mining, a stock exchange, absurd events, and a seasonal leaderboard.

*A multiplayer trading game with fake meme coins and parody stocks. Play it in French or English.*

[![CI](https://github.com/Itaromi/CryptoMeme/actions/workflows/ci.yml/badge.svg)](https://github.com/Itaromi/CryptoMeme/actions/workflows/ci.yml)
[![Images Docker](https://github.com/Itaromi/CryptoMeme/actions/workflows/docker.yml/badge.svg)](https://github.com/Itaromi/CryptoMeme/actions/workflows/docker.yml)
[![CodeQL](https://github.com/Itaromi/CryptoMeme/actions/workflows/codeql.yml/badge.svg)](https://github.com/Itaromi/CryptoMeme/actions/workflows/codeql.yml)
[![Licence MIT](https://img.shields.io/badge/licence-MIT-e4ef3a)](LICENSE)

**[Play → cryptomeme.younsylvestre.fr](https://cryptomeme.younsylvestre.fr)**

</div>

---

Each player starts the season with $10,000 in fictional money. At the end, only one person is #1. In between: cryptos named Bitconnard or RugPull Inu, panicking NPCs, rigs catching fire, the flat tax hitting without warning, and takeover bids for Leroy Merdelin.

## What's inside

| | |
|---|---|
| **Crypto market** | AMM pricing (x·y=k): every order moves the price. NPC traders (Ornstein-Uhlenbeck fair value, calm / hype / panic regimes, jumps), rug pulls, slippage shown before the order, real-time candles. |
| **Stock exchange** | 12 parody companies, trading from 9 a.m. to 10 p.m. with opening gaps, quarterly earnings vs. consensus, dividends, news briefs, takeover bids, bankruptcies, splits. |
| **Mining** | ~400 components (CPU, GPU, ASIC, PSUs, cooling, racks), premises, 4 networks with halving, PPS / PPLNS / Solo / shady pools, electricity, wear, breakdowns, fires. |
| **Banks** | 5 fictional banks: fees, interest, electricity discount, insurance, tax shield… and bankruptcy risk
| [`packages/shared`](packages/shared) | Schémas Zod, constantes, icônes partagés front/back |
| [`apps/api`](apps/api) | **NestJS 12** + **Prisma 6** / PostgreSQL 16, Socket.IO, tâches planifiées sous bail |
| [`apps/web`](apps/web) | **Next.js 16**, next-intl (français / anglais), TanStack Query, lightweight-charts, Tailwind v4, Phosphor Icons |
| [`deploy`](deploy) | Pile Docker de production : Caddy, Postgres, sauvegardes quotidiennes |

## Démarrer en local

Prérequis : Node 26 (`.nvmrc`, 22 minimum), pnpm 10, Docker.

```bash
pnpm install
pnpm db:up                                   # Postgres (5434) + Mailpit (http://localhost:8025)
cp apps/api/.env.example apps/api/.env
pnpm --filter @cryptomeme/api exec prisma migrate dev
pnpm db:seed                                 # cryptos, sociétés, catalogue, banques, succès, admin
pnpm dev                                     # API :4000 + site :3000
```

- Jeu : http://localhost:3000
- E-mails de dev : http://localhost:8025
- Admin de dev : `SEED_ADMIN_EMAIL` / `SEED_ADMIN_PASSWORD` dans `apps/api/.env`

Vérifications :

```bash
pnpm lint
pnpm typecheck
pnpm --filter @cryptomeme/engine test
pnpm --filter @cryptomeme/engine simulate 30 7   # simule 7 jours de marché
```

## Déployer

Images Docker publiées sur GHCR à chaque push sur `main` :
`ghcr.io/itaromi/cryptomeme-api` et `ghcr.io/itaromi/cryptomeme-web`.

```bash
cd deploy && cp .env.example .env   # secrets, Resend, URL publique
docker compose -f docker-compose.prod.yml up -d --build
docker compose -f docker-compose.prod.yml exec api node_modules/.bin/tsx prisma/seed.ts
```

Guide complet (NAS, tunnel Cloudflare, e-mails Resend, mises à jour, sauvegardes) : **[docs/DEPLOY.md](docs/DEPLOY.md)**.

## Documentation

- [docs/SPEC.md](docs/SPEC.md) — conception complète du jeu et de son économie
- [docs/DEPLOY.md](docs/DEPLOY.md) — mise en production
- [CONTRIBUTING.md](CONTRIBUTING.md) — contribuer
- [SECURITY.md](SECURITY.md) — signaler une faille

## Communauté

Questions, idées de cryptos absurdes, captures de tes meilleurs trades : tout se passe dans les **[Discussions](https://github.com/Itaromi/CryptoMeme/discussions)**. Les bugs vont dans les [issues](https://github.com/Itaromi/CryptoMeme/issues).

## Licence

[MIT](LICENSE). Toutes les cryptos, sociétés, banques et personnes du jeu sont fictives ou parodiques ; aucun argent réel n'est en jeu.


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
