# AdForge — SaaS d'automatisation e-commerce & social media

> **Plateforme tout-en-un** : génération vidéo IA (Higgsfield) → automatisation WhatsApp (Baileys + OpenRouter) → publication multi-réseaux (Facebook, Instagram, TikTok) → gestion abonnement Stripe/CinetPay.

Cible : commerçants en ligne, agences marketing, influenceurs, e-commerçants africains (Cameroun en priorité, focus Mobile Money).

---

## 📚 Documentation

| Fichier | Contenu |
|---|---|
| [01-FONCTIONNALITES.md](./01-FONCTIONNALITES.md) | Liste exhaustive des fonctionnalités, modules, sous-modules |
| [02-ARCHITECTURE.md](./02-ARCHITECTURE.md) | Architecture hexagonale, monorepo, Drizzle ORM, sidebar UI |
| [03-VPS-DOCKER-DEPLOIEMENT.md](./03-VPS-DOCKER-DEPLOIEMENT.md) | VPS Hostinger, Docker Compose, CI/CD, mise en prod |
| [04-SERVICES-EXTERNES.md](./04-SERVICES-EXTERNES.md) | Higgsfield, OpenRouter, Meta, TikTok, Stripe, CinetPay, R2, etc. |
| [05-PHASES-DEPLOIEMENT.md](./05-PHASES-DEPLOIEMENT.md) | Roadmap MVP (4 phases), critères de sortie |
| [06-SCALABILITE.md](./06-SCALABILITE.md) | Inversion des dépendances HTTP, scaling horizontal/vertical |
| [07-SECURITE.md](./07-SECURITE.md) | Sécurité du plus simple (HTTPS, env) au plus complexe (ABAC, zero-trust) |

---

## 🎯 Stack technique (verrouillée)

### Frontend (`apps/web`)
- **React 18 + Vite + TypeScript strict**
- **Redux Toolkit + Entity Adapter + `currentId` pattern**
- **React Hook Form + Zod** (schémas partagés FE/BE)
- **Tailwind CSS + shadcn/ui + 21st.dev**
- **React Router v6**
- Architecture **hexagonale** (Ports & Adapters)

### Backend (`apps/api`)
- **NestJS + TypeScript strict**
- **Drizzle ORM + PostgreSQL** (dockerisé en local et en prod)
- **Redis** (BullMQ pour jobs, cache, sessions)
- **CASL** pour ABAC, Passport JWT pour auth
- **Nodemailer** (transactional emails)
- Architecture **hexagonale** (Domain / Application / Infrastructure)

### Workers (`apps/worker-*`)
- `worker-whatsapp` → **Baileys** (process séparé, sessions persistées)
- `worker-publisher` → **BullMQ consumer** pour Meta/TikTok scheduling
- `worker-higgsfield` → **Polling** des jobs de génération vidéo

### Infrastructure
- VPS **Hostinger KVM 4** (4 vCPU, 16 GB RAM, 200 GB NVMe) pour le MVP
- **Docker Compose + Traefik** (reverse proxy + Let's Encrypt)
- **Cloudflare R2** (storage médias) + Cloudflare CDN
- **GitHub Actions** (CI/CD)
- **PostgreSQL 16 + pgvector** dockerisés (local et prod)

---

## 🏗️ Monorepo (Turborepo + pnpm)

```
adforge/
├── apps/
│   ├── web/                  # Frontend React (Vite + RTK)
│   ├── api/                  # Backend NestJS (REST + WebSocket)
│   ├── worker-whatsapp/      # Baileys worker (process dédié)
│   ├── worker-publisher/     # Meta/TikTok scheduled publishing
│   └── worker-higgsfield/    # Higgsfield job polling
│
├── packages/
│   ├── shared-types/         # Types TS partagés (DTOs, enums)
│   ├── shared-zod/           # Schémas Zod réutilisables FE+BE
│   ├── shared-config/        # ESLint, TSConfig, Prettier
│   ├── ui-kit/               # Composants React partagés
│   └── db/                   # Drizzle schema + migrations
│
├── infra/
│   ├── docker/               # Dockerfiles multi-stage
│   ├── docker-compose.yml    # Dev local
│   ├── docker-compose.prod.yml
│   ├── traefik/              # Config reverse-proxy
│   └── nginx/                # Fallback statique
│
├── docs/                     # Ce dossier
├── .github/workflows/        # CI/CD
├── turbo.json
└── pnpm-workspace.yaml
```

> Le **frontend et le backend cohabitent dans le même repo** (monorepo). Ils partagent les schémas Zod, types et configurations via les `packages/`.

---

## 🚀 Quick start

1. Lire **01-FONCTIONNALITES.md** pour le périmètre
2. Lire **02-ARCHITECTURE.md** pour la structure technique
3. Suivre **05-PHASES-DEPLOIEMENT.md** pour l'ordre d'implémentation
4. Configurer les services externes via **04-SERVICES-EXTERNES.md**
5. Déployer en suivant **03-VPS-DOCKER-DEPLOIEMENT.md**

---

## 💰 Coût estimé du MVP (3 premiers mois)

| Poste | Coût mensuel |
|---|---|
| Hostinger VPS KVM 4 | ~13 €/mois |
| Cloudflare R2 (50 GB médias) | ~0,75 €/mois |
| Higgsfield Pro | ~45 €/mois |
| OpenRouter (~1k req/jour) | ~10-30 €/mois |
| Brevo SMTP (Free 300 mails/jour) | 0 € |
| Stripe / CinetPay | 1,4 % à 2,9 % par transaction |
| Meta Graph API / TikTok API | Gratuit |
| Domaine + Email | ~12 €/an |
| **Total infra MVP** | **~70-90 €/mois** |

---

## 🔐 Conventions critiques

- **Aucun `fetch`/`axios` direct** dans les composants ou services métier. Tout passe par un **Gateway/Port** + **HttpProvider Adapter**.
- **snake_case → camelCase** : transformation systématique au niveau de l'adapter, jamais dans l'UI ni le domaine.
- **Zod first** : schémas définis avant les types, partagés FE/BE via `packages/shared-zod`.
- **Entity Adapter** pour toutes les collections RTK (CRUD listes, `currentId` pour l'élément sélectionné).
- **Multi-tenant** : tout est scopé `workspaceId` au niveau du repository + middleware NestJS.
- **i18n** : `react-i18next` (FR par défaut, EN supportée). Aucune string en dur.
- **Drizzle ORM** : schema déclaratif TypeScript, migrations versionnées, query builder type-safe.
