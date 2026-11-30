<p align="center">
  <img src="https://raw.githubusercontent.com/spacy-games/.github/main/assets/logo.svg" alt="Spacy" width="120" />
</p>

<h1 align="center">Spacy</h1>

<p align="center">
  <strong>Jeu de stratégie spatiale multijoueur en temps réel</strong><br/>
  Construisez votre empire, explorez la galaxie et affrontez d'autres joueurs dans un univers procédural.
</p>

<p align="center">
  <a href="https://spacy.games">Site officiel</a> &bull;
  <a href="https://discord.gg/kgmdFc56mt">Discord</a> &bull;
  <a href="https://www.facebook.com/spacygamesofficial">Facebook</a> &bull;
  <a href="https://www.instagram.com/spacy.games.official/">Instagram</a> &bull;
  <a href="https://www.threads.com/@spacy.games.official">Threads</a> &bull;
  <a href="https://bsky.app/profile/spacy.games">Bluesky</a>
</p>

---

## Le projet

Spacy est un jeu de stratégie spatiale en ligne où les joueurs gèrent des planètes, produisent des ressources, recherchent des technologies, construisent des flottes et s'affrontent en temps réel dans un univers de **10 galaxies** pouvant contenir **jusqu'à 500 systèmes** de **15 positions orbitales** chacun.

Un même compte joue sur **plusieurs serveurs de jeu indépendants** (bêta, andromede, serveurs saisonniers ou modes spéciaux), depuis le navigateur ou depuis Steam.

### Fonctionnalités

- **Économie et construction** — Production de ressources, bâtiments avec files de construction et prérequis
- **Recherche** — Arbre technologique avec dépendances et bonus progressifs
- **Chantier naval** — Vaisseaux, défenses planétaires et modules d'équipement
- **Flottes** — Attaque, transport, espionnage, Découverte des systèmes inconnus, colonisation, expédition, recyclage, minage d'astéroïdes, soutien de ses alliés
- **Combat en temps réel** — Moteur tick-par-tick avec rapports détaillés et replays
- **Galaxie** — Exploration multi-niveaux sous brouillard de guerre, cartographie procédurale
- **Alliances** — Banque d'alliance, sphère de Dyson, plans d'attaque coordonnés
- **Classements et primes** — Classements par catégorie et Bureau des primes
- **Social** — Messagerie et chat en temps réel, relations militaires, communauté Discord, présence sur Facebook, Instagram, Threads et Bluesky

---

## Architecture

Spacy repose sur une architecture **TypeScript full-stack**, organisée en monorepo de **sous-modules Git** et de **workspaces npm**.

| Service | Rôle |
|---------|------|
| **Spacy-Landing** | Vitrine publique en rendu serveur, compte joueur et sélecteur de serveur |
| **Spacy-Auth** | Identité globale : comptes, OAuth, JWKS, administration |
| **Spacy-Frontend** | Client de jeu (une instance par serveur de jeu) |
| **Spacy-Backend** | Serveur de jeu (un par serveur de jeu) |
| **Spacy-TickWorker** | Moteurs temps réel, mis à l'échelle horizontalement |
| **Spacy-Backoffice** | Administration centralisée |
| **Spacy-Com** | Bot Discord de la communauté et publication sur les réseaux sociaux |
| **Spacy-Desktop** | Client Steam |
| **SpacyTypes** | Code partagé entre tous les services |

---

## Santé du projet

Chaque service publie l'issue de sa dernière CI — staging sur `dev`, production sur `main` — et passe l'analyse [SonarQube](https://www.sonarsource.com/products/sonarqube/) à chaque push.

| Service | CI | Barrière qualité | Couverture | Fiabilité | Sécurité | Maintenabilité |
|---------|:---:|:---:|:---:|:---:|:---:|:---:|
| **Spacy-Landing** | ![production](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fspacy-games%2F.github%2Fmain%2Fbadges%2Fspacy-landing-production.json) | ![Quality Gate](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.landing&metric=alert_status&token=sqb_0450fa1699bedc0bfabb37d1d7a65f018291b62d) | ![Coverage](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.landing&metric=coverage&token=sqb_0450fa1699bedc0bfabb37d1d7a65f018291b62d) | ![Reliability](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.landing&metric=reliability_rating&token=sqb_0450fa1699bedc0bfabb37d1d7a65f018291b62d) | ![Security](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.landing&metric=security_rating&token=sqb_0450fa1699bedc0bfabb37d1d7a65f018291b62d) | ![Maintainability](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.landing&metric=sqale_rating&token=sqb_0450fa1699bedc0bfabb37d1d7a65f018291b62d) |
| **Spacy-Auth** | ![production](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fspacy-games%2F.github%2Fmain%2Fbadges%2Fspacy-auth-production.json) | ![Quality Gate](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.auth&metric=alert_status&token=sqb_c73586ed2ca4731917d131e6a979c693b58815d2) | ![Coverage](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.auth&metric=coverage&token=sqb_c73586ed2ca4731917d131e6a979c693b58815d2) | ![Reliability](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.auth&metric=reliability_rating&token=sqb_c73586ed2ca4731917d131e6a979c693b58815d2) | ![Security](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.auth&metric=security_rating&token=sqb_c73586ed2ca4731917d131e6a979c693b58815d2) | ![Maintainability](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.auth&metric=sqale_rating&token=sqb_c73586ed2ca4731917d131e6a979c693b58815d2) |
| **Spacy-Frontend** | ![staging](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fspacy-games%2F.github%2Fmain%2Fbadges%2Fspacy-frontend-staging.json)<br/>![production](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fspacy-games%2F.github%2Fmain%2Fbadges%2Fspacy-frontend-production.json) | ![Quality Gate](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.frontend&metric=alert_status&token=sqb_71156c674f431da1a3a8e1baab86eb3f3dca9a40) | ![Coverage](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.frontend&metric=coverage&token=sqb_71156c674f431da1a3a8e1baab86eb3f3dca9a40) | ![Reliability](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.frontend&metric=reliability_rating&token=sqb_71156c674f431da1a3a8e1baab86eb3f3dca9a40) | ![Security](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.frontend&metric=security_rating&token=sqb_71156c674f431da1a3a8e1baab86eb3f3dca9a40) | ![Maintainability](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.frontend&metric=sqale_rating&token=sqb_71156c674f431da1a3a8e1baab86eb3f3dca9a40) |
| **Spacy-Backend** | ![staging](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fspacy-games%2F.github%2Fmain%2Fbadges%2Fspacy-backend-staging.json)<br/>![production](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fspacy-games%2F.github%2Fmain%2Fbadges%2Fspacy-backend-production.json) | ![Quality Gate](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.backend&metric=alert_status&token=sqb_0f182d39b56a76e59b7b546f25298d8de427a120) | ![Coverage](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.backend&metric=coverage&token=sqb_0f182d39b56a76e59b7b546f25298d8de427a120) | ![Reliability](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.backend&metric=reliability_rating&token=sqb_0f182d39b56a76e59b7b546f25298d8de427a120) | ![Security](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.backend&metric=security_rating&token=sqb_0f182d39b56a76e59b7b546f25298d8de427a120) | ![Maintainability](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.backend&metric=sqale_rating&token=sqb_0f182d39b56a76e59b7b546f25298d8de427a120) |
| **Spacy-TickWorker** | ![staging](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fspacy-games%2F.github%2Fmain%2Fbadges%2Fspacy-tickworker-staging.json)<br/>![production](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fspacy-games%2F.github%2Fmain%2Fbadges%2Fspacy-tickworker-production.json) | ![Quality Gate](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.tickworker&metric=alert_status&token=sqb_966019ec98d3490441dc96159b9bcfe114a33365) | ![Coverage](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.tickworker&metric=coverage&token=sqb_966019ec98d3490441dc96159b9bcfe114a33365) | ![Reliability](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.tickworker&metric=reliability_rating&token=sqb_966019ec98d3490441dc96159b9bcfe114a33365) | ![Security](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.tickworker&metric=security_rating&token=sqb_966019ec98d3490441dc96159b9bcfe114a33365) | ![Maintainability](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.tickworker&metric=sqale_rating&token=sqb_966019ec98d3490441dc96159b9bcfe114a33365) |
| **Spacy-Backoffice** | ![production](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fspacy-games%2F.github%2Fmain%2Fbadges%2Fspacy-backoffice-production.json) | ![Quality Gate](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.backoffice&metric=alert_status&token=sqb_a019d2c8aeb02de74a7f601a80467bae8e480ad3) | ![Coverage](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.backoffice&metric=coverage&token=sqb_a019d2c8aeb02de74a7f601a80467bae8e480ad3) | ![Reliability](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.backoffice&metric=reliability_rating&token=sqb_a019d2c8aeb02de74a7f601a80467bae8e480ad3) | ![Security](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.backoffice&metric=security_rating&token=sqb_a019d2c8aeb02de74a7f601a80467bae8e480ad3) | ![Maintainability](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.backoffice&metric=sqale_rating&token=sqb_a019d2c8aeb02de74a7f601a80467bae8e480ad3) |
| **Spacy-Com** | ![production](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fspacy-games%2F.github%2Fmain%2Fbadges%2Fspacy-com-production.json) | ![Quality Gate](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.com&metric=alert_status&token=sqb_26b6486dd72eae9326a66ec01ebe2eacbf53805b) | ![Coverage](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.com&metric=coverage&token=sqb_26b6486dd72eae9326a66ec01ebe2eacbf53805b) | ![Reliability](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.com&metric=reliability_rating&token=sqb_26b6486dd72eae9326a66ec01ebe2eacbf53805b) | ![Security](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.com&metric=security_rating&token=sqb_26b6486dd72eae9326a66ec01ebe2eacbf53805b) | ![Maintainability](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.com&metric=sqale_rating&token=sqb_26b6486dd72eae9326a66ec01ebe2eacbf53805b) |
| **Spacy-Desktop** | ![ci](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fspacy-games%2F.github%2Fmain%2Fbadges%2Fspacy-desktop-ci.json) | ![Quality Gate](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.desktop&metric=alert_status&token=sqb_5a15acefca2e65ed1fb779d287282709721f5ed7) | ![Coverage](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.desktop&metric=coverage&token=sqb_5a15acefca2e65ed1fb779d287282709721f5ed7) | ![Reliability](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.desktop&metric=reliability_rating&token=sqb_5a15acefca2e65ed1fb779d287282709721f5ed7) | ![Security](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.desktop&metric=security_rating&token=sqb_5a15acefca2e65ed1fb779d287282709721f5ed7) | ![Maintainability](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.desktop&metric=sqale_rating&token=sqb_5a15acefca2e65ed1fb779d287282709721f5ed7) |
| **SpacyTypes** | ![CI](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fspacy-games%2F.github%2Fmain%2Fbadges%2Fspacy-types-ci.json) | ![Quality Gate](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.types&metric=alert_status&token=sqb_23667262ab7e128c3c4d5412a6394ee60137a47c) | ![Coverage](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.types&metric=coverage&token=sqb_23667262ab7e128c3c4d5412a6394ee60137a47c) | ![Reliability](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.types&metric=reliability_rating&token=sqb_23667262ab7e128c3c4d5412a6394ee60137a47c) | ![Security](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.types&metric=security_rating&token=sqb_23667262ab7e128c3c4d5412a6394ee60137a47c) | ![Maintainability](https://sonarqube.rahona.app/api/project_badges/measure?project=games.spacy.types&metric=sqale_rating&token=sqb_23667262ab7e128c3c4d5412a6394ee60137a47c) |

---

## Stack technique

Les versions en service, relevées dans les dépôts (`package.json`, `Dockerfile`) et sur les serveurs de production.

| Catégorie | Technologies |
|---|---|
| **Langages et exécution** | [![TypeScript 5.9](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org) [![Node.js 26](https://img.shields.io/badge/Node.js-26-5FA04E?logo=nodedotjs&logoColor=white)](https://nodejs.org) [![npm 12 · workspaces](https://img.shields.io/badge/npm-12%20%C2%B7%20workspaces-CB3837?logo=npm&logoColor=white)](https://docs.npmjs.com/cli/using-npm/workspaces) |
| **Interface** | [![Vue 3.5](https://img.shields.io/badge/Vue-3.5-4FC08D?logo=vuedotjs&logoColor=white)](https://vuejs.org) [![Nuxt 4.6](https://img.shields.io/badge/Nuxt-4.6-00DC82?logo=nuxt&logoColor=white)](https://nuxt.com) [![Vuetify 4.3](https://img.shields.io/badge/Vuetify-4.3-1867C0?logo=vuetify&logoColor=white)](https://vuetifyjs.com) [![Pinia 3](https://img.shields.io/badge/Pinia-3-FFD859?logo=pinia&logoColor=black)](https://pinia.vuejs.org) [![Vue I18n 11](https://img.shields.io/badge/Vue%20I18n-11-4FC08D?logo=vuedotjs&logoColor=white)](https://vue-i18n.intlify.dev) [![Vite 8](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)](https://vite.dev) [![ECharts 6](https://img.shields.io/badge/ECharts-6-AA344D)](https://echarts.apache.org) [![Electron 44](https://img.shields.io/badge/Electron-44-47848F?logo=electron&logoColor=white)](https://www.electronjs.org) |
| **Serveur et données** | [![Express 5](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)](https://expressjs.com) [![Prisma 7.10](https://img.shields.io/badge/Prisma-7.10-2D3748?logo=prisma&logoColor=white)](https://www.prisma.io) [![PostgreSQL 15 · 16](https://img.shields.io/badge/PostgreSQL-15%20%C2%B7%2016-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org) [![Redis 7](https://img.shields.io/badge/Redis-7-FF4438?logo=redis&logoColor=white)](https://redis.io) [![Zod 4](https://img.shields.io/badge/Zod-4-3E67B1?logo=zod&logoColor=white)](https://zod.dev) [![MinIO S3](https://img.shields.io/badge/MinIO-S3-C72E49?logo=minio&logoColor=white)](https://min.io) [![sharp 0.35](https://img.shields.io/badge/sharp-0.35-99CC00?logo=sharp&logoColor=white)](https://sharp.pixelplumbing.com) |
| **Temps réel** | [![Socket.IO 4.8](https://img.shields.io/badge/Socket.IO-4.8-010101?logo=socketdotio&logoColor=white)](https://socket.io) [![Redis Streams tick par tick](https://img.shields.io/badge/Redis%20Streams-tick%20par%20tick-FF4438?logo=redis&logoColor=white)](https://redis.io/docs/latest/develop/data-types/streams/) |
| **3D et films** | [![three.js r183 · r187](https://img.shields.io/badge/three.js-r183%20%C2%B7%20r187-000000?logo=threedotjs&logoColor=white)](https://threejs.org) [![TresJS 5](https://img.shields.io/badge/TresJS-5-82DBC5)](https://tresjs.org) [![playwright-core 1.65](https://img.shields.io/badge/playwright--core-1.65-2EAD33)](https://playwright.dev) [![FFmpeg encodage](https://img.shields.io/badge/FFmpeg-encodage-007808?logo=ffmpeg&logoColor=white)](https://ffmpeg.org) [![Scaleway GPU · films 3D](https://img.shields.io/badge/Scaleway-GPU%20%C2%B7%20films%203D-4F0599?logo=scaleway&logoColor=white)](https://www.scaleway.com/fr/gpu-instances/) |
| **Infrastructure et déploiement** | [![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/) [![Docker Swarm](https://img.shields.io/badge/Docker-Swarm-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/engine/swarm/) [![Dokploy 0.31](https://img.shields.io/badge/Dokploy-0.31-1F2937)](https://dokploy.com) [![Traefik proxy](https://img.shields.io/badge/Traefik-proxy-24A1C1?logo=traefikproxy&logoColor=white)](https://traefik.io) [![Harbor registre](https://img.shields.io/badge/Harbor-registre-60B932?logo=harbor&logoColor=white)](https://goharbor.io) [![Vault 2.1](https://img.shields.io/badge/Vault-2.1-FFEC6E?logo=vault&logoColor=black)](https://developer.hashicorp.com/vault) [![Cloudflare CDN · Turnstile](https://img.shields.io/badge/Cloudflare-CDN%20%C2%B7%20Turnstile-F38020?logo=cloudflare&logoColor=white)](https://www.cloudflare.com) [![Cloudflare R2 assets](https://img.shields.io/badge/Cloudflare%20R2-assets-F38020?logo=cloudflare&logoColor=white)](https://www.cloudflare.com/developer-platform/products/r2/) [![GitHub Actions auto-hébergé](https://img.shields.io/badge/GitHub%20Actions-auto--h%C3%A9berg%C3%A9-2088FF?logo=githubactions&logoColor=white)](https://docs.github.com/actions) |
| **Qualité et observabilité** | [![Vitest 4.1](https://img.shields.io/badge/Vitest-4.1-6E9F18?logo=vitest&logoColor=white)](https://vitest.dev) [![ESLint 10](https://img.shields.io/badge/ESLint-10-4B32C3?logo=eslint&logoColor=white)](https://eslint.org) [![SonarQube analyse continue](https://img.shields.io/badge/SonarQube-analyse%20continue-126ED3?logo=sonarqubeserver&logoColor=white)](https://www.sonarsource.com/products/sonarqube/) [![Sentry auto-hébergé](https://img.shields.io/badge/Sentry-auto--h%C3%A9berg%C3%A9-362D59?logo=sentry&logoColor=white)](https://sentry.io) [![Umami 3.2](https://img.shields.io/badge/Umami-3.2-000000?logo=umami&logoColor=white)](https://umami.is) [![Playwright recette](https://img.shields.io/badge/Playwright-recette-2EAD33)](https://playwright.dev) |
| **Intégrations** | [![discord.js 14](https://img.shields.io/badge/discord.js-14-5865F2?logo=discord&logoColor=white)](https://discord.js.org) [![Stripe 20](https://img.shields.io/badge/Stripe-20-635BFF?logo=stripe&logoColor=white)](https://stripe.com) [![Steam Steamworks](https://img.shields.io/badge/Steam-Steamworks-000000?logo=steam&logoColor=white)](https://partner.steamgames.com) [![Claude Opus 5.5](https://img.shields.io/badge/Claude-Opus%205.5-D97757?logo=claude&logoColor=white)](https://www.anthropic.com/claude) |

---

<p align="center">
  <sub>Développé par <a href="https://codecrafted.fr">CodeCrafted</a></sub>
</p>
