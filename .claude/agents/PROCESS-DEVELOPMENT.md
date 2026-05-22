# Processus de développement — du local à la prod

> Workflow complet, opérationnel, à suivre **dans l'ordre**. Chaque étape a des critères de sortie binaires. Si une étape échoue, ne pas passer à la suivante.

---

## Sommaire

1. [Setup machine de développement](#1-setup-machine-de-développement)
2. [Bootstrap du projet (premier clone)](#2-bootstrap-du-projet-premier-clone)
3. [Workflow Git](#3-workflow-git)
4. [Cycle de développement local](#4-cycle-de-développement-local-au-quotidien)
5. [Tests](#5-tests)
6. [Simulation locale (sans appeler les vrais tiers)](#6-simulation-locale-sans-appeler-les-vrais-tiers)
7. [Pré-merge & PR review](#7-pré-merge--pr-review)
8. [Staging](#8-staging-environnement-pré-prod)
9. [Préparation production](#9-préparation-production-éléments-à-ajouter)
10. [Déploiement production](#10-déploiement-production)
11. [Post-déploiement](#11-post-déploiement--validation--rollback)
12. [Maintenance courante](#12-maintenance-courante)

---

## 1. Setup machine de développement

### Pré-requis logiciels

| Outil | Version min | Install |
|---|---|---|
| Node.js | 20 LTS | `nvm install 20 && nvm use 20` |
| pnpm | 9.x | `corepack enable && corepack prepare pnpm@9 --activate` |
| Docker Desktop | 4.30+ | https://docker.com |
| Git | 2.40+ | déjà présent sur macOS/Linux |
| direnv | dernier | `brew install direnv` puis hook shell |
| gitleaks | 8.x | `brew install gitleaks` |
| pre-commit | 3.x | `pip install pre-commit` |

### IDE recommandé : VS Code ou Cursor

Extensions obligatoires :
- ESLint
- Prettier - Code formatter
- Tailwind CSS IntelliSense
- Drizzle ORM (autocompletion schema)
- TypeScript Hero
- Error Lens
- GitLens
- Vitest Runner
- i18n Ally (FR/EN)

`.vscode/settings.json` du repo :

```json
{
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": { "source.fixAll.eslint": "explicit", "source.organizeImports": "explicit" },
  "typescript.tsdk": "node_modules/typescript/lib",
  "typescript.enablePromptUseWorkspaceTsdk": true,
  "tailwindCSS.experimental.classRegex": [["cn\\(([^)]*)\\)", "(?:'|\"|`)([^']*)(?:'|\"|`)"]],
  "files.exclude": { "**/.turbo": true, "**/dist": true, "**/.next": true }
}
```

### Configuration Git globale

```bash
git config --global user.name "Ton Nom"
git config --global user.email "toi@adforge.com"
git config --global core.autocrlf input         # macOS/Linux
git config --global pull.rebase true
git config --global init.defaultBranch main
```

### Génération de clé SSH (pour GitHub)

```bash
ssh-keygen -t ed25519 -C "toi@adforge.com" -f ~/.ssh/id_ed25519_adforge
ssh-add ~/.ssh/id_ed25519_adforge
cat ~/.ssh/id_ed25519_adforge.pub      # → coller dans GitHub Settings → SSH Keys
```

---

## 2. Bootstrap du projet (premier clone)

```bash
# 1. Cloner
git clone git@github.com:tonpseudo/adforge.git
cd adforge

# 2. Installer les hooks pre-commit
pre-commit install

# 3. Installer les deps
pnpm install

# 4. Copier les variables d'env
cp .env.example .env
# → éditer .env : DATABASE_URL, REDIS_URL, JWT secrets dev, etc.

# 5. Démarrer la stack Docker (PostgreSQL + Redis + Mailhog)
docker compose -f infra/docker-compose.yml up -d
docker compose -f infra/docker-compose.yml ps        # tous "healthy"

# 6. Appliquer les migrations Drizzle
pnpm --filter @adforge/db migrate

# 7. Seed initial (super_admin + plans + Higgsfield pricing par défaut)
pnpm --filter @adforge/api seed

# 8. Lancer le dev (turbo orchestre web + api + workers en parallèle)
pnpm dev

# Accès :
# Frontend : http://localhost:5173
# API      : http://localhost:3000   (Swagger : /docs)
# Mailhog  : http://localhost:8025
# Drizzle Studio : pnpm --filter @adforge/db studio → http://localhost:4983
```

### Variables d'env dev type (`.env.example`)

```bash
# Base
NODE_ENV=development
LOG_LEVEL=debug

# DB
DATABASE_URL=postgresql://adforge:dev_password_change_me@localhost:5432/adforge
REDIS_URL=redis://:dev_redis_password@localhost:6379

# Auth (générer via openssl rand -hex 64)
JWT_ACCESS_SECRET=dev-only-replace-with-openssl-rand-hex-64
JWT_REFRESH_SECRET=dev-only-replace-with-openssl-rand-hex-64
TOKEN_ENCRYPTION_KEY=dev-base64-32-bytes==

# Mail (Mailhog)
SMTP_HOST=localhost
SMTP_PORT=1025
SMTP_USER=
SMTP_PASS=
SMTP_FROM=AdForge Dev <dev@adforge.local>

# Tiers en MODE FAKE (cf. § 6)
HIGGSFIELD_API_KEY=fake
OPENROUTER_API_KEY=fake
STRIPE_SECRET_KEY=sk_test_...   # mode test obligatoire en dev
CINETPAY_API_KEY=fake
R2_ACCESS_KEY_ID=fake
R2_SECRET_ACCESS_KEY=fake

# Frontend (Vite)
VITE_API_URL=http://localhost:3000
VITE_SENTRY_DSN=

# Toggle des adapters (cf. § 6)
USE_FAKE_VIDEO_ADAPTER=true
USE_FAKE_LLM_ADAPTER=true
USE_FAKE_WHATSAPP_ADAPTER=true
USE_FAKE_SOCIAL_PUBLISHER=true
USE_FAKE_BILLING_ADAPTER=true
```

### Critères de sortie

- [ ] `pnpm dev` lance sans erreur
- [ ] `http://localhost:5173` charge l'app
- [ ] Login fonctionne avec le compte super admin seedé
- [ ] `pnpm typecheck` et `pnpm lint` passent
- [ ] `pnpm test` retourne 0 échec

---

## 3. Workflow Git

### Branches

- `main` : protégée, déployée auto en prod
- `develop` : optionnelle, déployée en staging
- `feat/<scope>-<short-desc>` : nouvelle feature → branchée sur `main`
- `fix/<scope>-<short-desc>` : bugfix
- `chore/<short-desc>` : tâche technique (deps, refacto)
- `docs/<short-desc>` : documentation

Exemple : `feat/whatsapp-broadcast-scheduler`

### Commits — Conventional Commits

```
<type>(<scope>): <description>

[corps optionnel]

[footer optionnel]
```

Types : `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `perf`, `style`, `ci`, `build`

Exemples :
```
feat(product): add bulk CSV import
fix(auth): rotate refresh token on every refresh call
refactor(video): extract Higgsfield retry logic into adapter wrapper
test(whatsapp): cover broadcast scheduler edge cases
```

### Pre-commit hooks (`.pre-commit-config.yaml`)

```yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.0
    hooks: [{ id: gitleaks }]
  - repo: local
    hooks:
      - id: typecheck
        name: typecheck
        entry: pnpm turbo typecheck
        language: system
        pass_filenames: false
      - id: lint
        name: lint
        entry: pnpm turbo lint
        language: system
        pass_filenames: false
```

### Process de PR

1. Créer la branche depuis `main` à jour
2. Coder + tester localement
3. `git push origin feat/...`
4. Ouvrir PR vers `main` avec :
   - Description claire (quoi + pourquoi)
   - Screenshots si UI
   - Checklist (tests, doc, migration DB)
   - Lien vers l'issue/ticket
5. CI doit être verte (lint, typecheck, test, build)
6. **Au moins 1 review** approuvée (auto-merge si solo)
7. Merge en **squash** (1 commit par PR sur `main`)
8. Suppression auto de la branche

### Template `.github/pull_request_template.md`

```markdown
## Quoi
<!-- 2-3 lignes : ce que fait la PR -->

## Pourquoi
<!-- contexte business / technique -->

## Comment tester
1.
2.
3.

## Checklist
- [ ] Tests unit + integration ajoutés
- [ ] `pnpm test`, `pnpm typecheck`, `pnpm lint` verts en local
- [ ] Migration Drizzle si schema modifié (`pnpm --filter @adforge/db generate` committé)
- [ ] Documentation mise à jour (`docs/` ou `features/`)
- [ ] i18n (`apps/web/src/assets/i18n/fr.json` + `en.json`) si nouveaux libellés
- [ ] Pas de secret committé (gitleaks vert)
- [ ] CASL `@CheckPolicies` sur nouvelles routes mutantes
- [ ] Validation Zod sur tout body entrant
```

---

## 4. Cycle de développement local au quotidien

### Démarrage matin

```bash
git checkout main && git pull
docker compose -f infra/docker-compose.yml up -d         # si arrêté
pnpm install                                              # si lockfile a bougé
pnpm --filter @adforge/db migrate                         # si nouvelles migrations
pnpm dev                                                  # turbo dev (web + api + workers)
```

### Créer une nouvelle feature

1. **Branche** : `git checkout -b feat/<scope>-<desc>`
2. **Schema Zod d'abord** dans `packages/shared-zod/src/<feature>.ts`
3. **Schema Drizzle** si nouvelle table : `packages/db/src/schema.ts`
4. **Migration** : `pnpm --filter @adforge/db generate` puis review SQL puis `pnpm --filter @adforge/db migrate`
5. **Backend** : module NestJS hexagonal (domain → application → infrastructure → controller)
6. **Tests backend** : unit (handler) avec InMemoryRepo + integration (controller) avec supertest
7. **Frontend** : gateway/port + adapter HTTP + slice (entity adapter + currentId) + selectors + usecases + composants
8. **Tests frontend** : Vitest (usecase + slice) + Testing Library (composants)
9. **i18n** : ajouter clés FR + EN
10. **Commit** : conventional commits, atomic
11. **PR**

### Hot reload

- **Frontend Vite** : HMR instantané, pas de full reload
- **Backend NestJS** : `--watch` mode, redémarre en ~1-2 s
- **Workers** : `tsx watch`, idem

### Drizzle Studio (visualisation DB)

```bash
pnpm --filter @adforge/db studio
# → http://localhost:4983
```

Utile pour :
- Vérifier les données après une opération
- Inspecter un cas edge sans écrire de SELECT
- Comprendre les relations

### Mailhog (interception emails)

```
http://localhost:8025
```

Tous les emails envoyés par Nodemailer en dev s'y affichent (pas d'envoi réel).

---

## 5. Tests

### Hiérarchie des tests

```
┌─────────────────────────────────────────┐
│  E2E Playwright (lentes, fragiles)      │   ~5%  : flows critiques only
├─────────────────────────────────────────┤
│  Integration NestJS (supertest)         │   ~20% : routes + DB réelle (test container)
├─────────────────────────────────────────┤
│  Component tests (Testing Library)      │   ~15% : composants UI complexes
├─────────────────────────────────────────┤
│  Unit (Vitest, in-memory ports)         │   ~60% : domain + usecases + slices
└─────────────────────────────────────────┘
```

### Unit tests d'usecase frontend

```ts
// apps/web/src/features/product/usecases/listProducts/listProducts.usecase.test.ts
import { describe, it, expect, beforeEach } from 'vitest'
import { configureStore } from '@reduxjs/toolkit'
import { MockHttpProvider } from '@/core/http/MockHttpProvider'
import { HttpProductGateway } from '../../infra/repo/HttpProductGateway'
import { productReducer } from '../../slices/productSlice'
import { listProducts } from './listProducts.usecase'

describe('listProducts usecase', () => {
  it('fetches and stores products', async () => {
    const http = new MockHttpProvider()
    http.on('GET', '/products', () => ({ data: [/* … */], total: 1, page: 1 }))
    const gateway = new HttpProductGateway(http)
    const store = configureStore({
      reducer: { products: productReducer },
      middleware: (d) => d({ thunk: { extraArgument: { productGateway: gateway } } }),
    })
    await store.dispatch(listProducts({ page: 1, limit: 20 }))
    expect(store.getState().products.total).toBe(1)
  })
})
```

### Unit tests de handler backend

```ts
// apps/api/test/product/create-product.handler.spec.ts
import { CreateProductHandler } from '@/modules/product/application/commands/create-product.handler'
import { InMemoryProductRepository } from './stubs/in-memory-product.repo'

describe('CreateProductHandler', () => {
  it('creates a product scoped to workspace', async () => {
    const repo = new InMemoryProductRepository()
    const handler = new CreateProductHandler(repo)
    const result = await handler.execute({
      workspaceId: 'w1', name: 'Test', description: 'x', priceCents: 1000,
      currency: 'XAF', imageUrls: [], videoUrls: [], tags: [], sku: null,
      externalUrl: null, botContext: null, isActiveInBot: false,
    })
    expect(result.workspaceId).toBe('w1')
  })
})
```

### Integration NestJS

```ts
// apps/api/test/product/products.e2e-spec.ts
describe('Products (e2e)', () => {
  let app: INestApplication
  let token: string

  beforeAll(async () => {
    const moduleFixture = await Test.createTestingModule({ imports: [AppModule] }).compile()
    app = moduleFixture.createNestApplication()
    await app.init()
    token = await loginAsTestUser(app)   // helper
  })

  it('POST /products → 201', async () => {
    const res = await request(app.getHttpServer())
      .post('/products')
      .set('Authorization', `Bearer ${token}`)
      .set('X-Workspace-Id', testWorkspaceId)
      .send({ name: 'Test', description: '...', priceCents: 1000, currency: 'XAF', imageUrls: [] })
    expect(res.status).toBe(201)
  })

  it('GET /products from another workspace → 404', async () => {
    // crée un product dans ws B, tente de lire depuis ws A
    // doit retourner 404, pas 403 (anti info-leak)
  })

  afterAll(async () => { await app.close() })
})
```

### E2E Playwright

```ts
// e2e/tests/full-flow.spec.ts
test('signup → workspace → product → video → publish', async ({ page }) => {
  // tout le flow critique avec UI réelle, DB réelle, MAIS FakeAdapters pour les tiers
})
```

### Commandes

```bash
pnpm test                          # tous les tests (Vitest)
pnpm --filter @adforge/api test:watch
pnpm --filter @adforge/api test:e2e
pnpm --filter @adforge/web test --coverage
pnpm test:e2e                      # Playwright (nécessite stack up)
```

---

## 6. Simulation locale (sans appeler les vrais tiers)

> Principe : grâce à l'**inversion des dépendances** (cf. `06-SCALABILITE.md`), chaque service tiers est derrière un **port**. En dev, on peut activer des **fake adapters** qui simulent le comportement.

### Toggle par variable d'env

```env
USE_FAKE_VIDEO_ADAPTER=true        # Higgsfield → FakeVideoAdapter
USE_FAKE_LLM_ADAPTER=true          # OpenRouter → FakeLLMAdapter
USE_FAKE_WHATSAPP_ADAPTER=true     # Baileys → FakeWhatsAppAdapter
USE_FAKE_SOCIAL_PUBLISHER=true     # Meta/TikTok → FakeSocialPublisher
USE_FAKE_BILLING_ADAPTER=false     # Stripe → garder en mode test_mode (Stripe test keys)
```

### Wiring conditionnel (NestJS)

```ts
// apps/api/src/modules/video/video.module.ts
@Module({
  providers: [{
    provide: VIDEO_GENERATION_PORT,
    useClass: process.env.USE_FAKE_VIDEO_ADAPTER === 'true' ? FakeVideoAdapter : HiggsfieldAdapter,
  }],
})
export class VideoModule {}
```

### Exemple : `FakeVideoAdapter`

```ts
@Injectable()
export class FakeVideoAdapter implements VideoGenerationPort {
  private jobs = new Map<string, VideoJobStatus>()

  async estimateCost() { return { credits: 0 } }

  async generate(params: GenerateVideoParams) {
    const jobId = 'fake-' + crypto.randomUUID()
    this.jobs.set(jobId, { status: 'processing' })
    // simule complétion en 3s
    setTimeout(() => {
      this.jobs.set(jobId, {
        status: 'completed',
        outputUrl: 'https://placehold.co/720x1280/mp4',
        thumbnailUrl: 'https://placehold.co/720x1280',
        viralityScore: 75,
      })
    }, 3000)
    return { externalJobId: jobId }
  }

  async getStatus(jobId: string) {
    return this.jobs.get(jobId) ?? { status: 'failed' }
  }
}
```

### Stripe en mode test

Stripe propose un **mode test** complet (clés `sk_test_*`). Pas de fake adapter nécessaire pour Stripe : on garde l'adapter réel pointant vers Stripe test API.

- Cartes test : https://stripe.com/docs/testing
- Webhooks test : `stripe listen --forward-to localhost:3000/webhooks/stripe`

### WhatsApp / Baileys simulation

`FakeWhatsAppAdapter` qui :
- N'établit aucune connexion WebSocket
- Expose une CLI `pnpm --filter @adforge/worker-whatsapp simulate-incoming` pour injecter manuellement un message entrant
- Stocke les outgoing dans une queue mémoire qu'on peut inspecter

### Meta / TikTok simulation

`FakeSocialPublisher` qui :
- Retourne un faux `external_post_id` après 1 seconde
- Permet de tester les flows de planification sans App Review Meta

### Pourquoi cette discipline est critique

- Pas besoin de **clés API tiers** en dev → onboarding ultra rapide
- **Tests reproductibles** (pas de quota, pas de rate limit, pas de panne tiers)
- **Coût zéro** pour itérer
- Le code de prod reste **identique** : seul le wiring change

---

## 7. Pré-merge & PR review

### Check-list automatique (CI)

GitHub Actions exécute :
- `pnpm lint` (ESLint sur tout le repo)
- `pnpm typecheck` (TypeScript strict)
- `pnpm test` (Vitest)
- `pnpm test:e2e` (Playwright, déjà avec stack Docker en CI)
- `pnpm --filter @adforge/db generate` (vérifie qu'il n'y a pas de drift schema → migration)
- `pnpm audit --prod` (vulnérabilités deps)
- Build Docker images (sans push) → vérifier que tout build

### Check-list humaine (reviewer)

- [ ] Code lisible (noms explicites, fonctions courtes, pas de magic numbers)
- [ ] Pas de duplication évidente
- [ ] Pas d'effet de bord caché (impure functions au domaine = ❌)
- [ ] Hexagonal respecté : domaine n'importe pas `infra/`
- [ ] Pas de string en dur côté UI (i18n)
- [ ] Tests cohérents avec le code
- [ ] Erreurs gérées + messages utilisables
- [ ] Migration Drizzle réversible si possible

### Outils

- **CodeRabbit** ou **Codium PR-Agent** : review automatique LLM (suggestions non bloquantes)
- **SonarCloud** (free pour open-source, payant sinon) : qualité de code

---

## 8. Staging (environnement pré-prod)

### Pourquoi un staging

- Reproduire **exactement** la prod (mêmes images Docker, même config Traefik, mêmes secrets en mode test)
- Tester les intégrations tiers en **vrai** (Stripe test, Meta test app, TikTok sandbox)
- Valider les migrations Drizzle sur des **vraies données** (clone de la prod anonymisé)
- Faire de la **UAT** (validation utilisateur final) avant prod

### Setup

Un 2e VPS Hostinger KVM 2 (~9 €/mois, suffisant) :
- Domaine : `staging.adforge.com`, `api.staging.adforge.com`
- Mêmes Dockerfiles, mêmes images GHCR (tag `staging`)
- `.env.staging` : Stripe test, Meta dev app, CinetPay sandbox, R2 bucket dédié `adforge-staging-media`
- DB : PostgreSQL dockerisé, séparée de la prod
- Backups quotidiens (rétention 7j seulement)

### Workflow staging

```
Push sur develop branch
   ↓
GitHub Actions → build + push images :staging tag
   ↓
SSH staging VPS → docker compose pull + up -d
   ↓
Smoke tests automatisés (Playwright headless)
   ↓
Slack notification : "Staging deployed at https://staging.adforge.com"
```

Promotion staging → prod : merge `develop` → `main`, puis déploiement auto.

---

## 9. Préparation production (éléments à ajouter)

> Ce qui est **différent** entre le dev local et la prod. À mettre en place **avant** le premier déploiement payant.

### 9.1 Secrets

- [ ] Tous les secrets générés via `openssl rand` (32-64 caractères)
- [ ] Aucun secret committé (gitleaks vert dans CI)
- [ ] `.env.prod` créé sur le VPS, chmod 600, propriétaire `adforge`
- [ ] Idéalement, migration vers Doppler ou Vault (cf. `07-SECURITE.md` § Niveau 11)

### 9.2 Tiers en mode production

| Tiers | Action |
|---|---|
| Stripe | Activer le mode Live, configurer les products/prices, ajouter le webhook prod |
| CinetPay | KYC validé, clés prod récupérées |
| Higgsfield | Plan Pro souscrit |
| Meta App | App Review validé (1-4 semaines de délai !) |
| TikTok App | Production approuvée |
| R2 bucket | Custom domain `cdn.adforge.com` configuré |
| Brevo | Sender vérifié, SPF + DKIM + DMARC DNS posés |
| Sentry | DSN prod, environnement "production" |
| UptimeRobot | Monitors créés pour `adforge.com` et `api.adforge.com/healthz` |

### 9.3 DNS

- [ ] `A @ → IP_VPS`
- [ ] `A www → IP_VPS`
- [ ] `A api → IP_VPS`
- [ ] `A traefik → IP_VPS`
- [ ] `CNAME cdn → public.r2.dev`
- [ ] `MX` Brevo
- [ ] `TXT` SPF, DKIM, DMARC
- [ ] (Optionnel) Cloudflare Proxied ON sauf sur `api` (webhooks)

### 9.4 Sécurité serveur

- [ ] SSH port custom (2222), no root login, no password
- [ ] UFW : 2222, 80, 443 only
- [ ] Fail2ban actif
- [ ] Mises à jour auto sécurité (`unattended-upgrades`)

### 9.5 Backups

- [ ] Cron `backup-postgres.sh` toutes les 6h (cf. `03-VPS-DOCKER-DEPLOIEMENT.md` § 14)
- [ ] Upload R2 du dernier backup
- [ ] Rétention locale 14j, R2 90j
- [ ] **Restauration testée** au moins une fois (perdu un dump → restore → vérification)
- [ ] Hostinger weekly VM snapshot activé

### 9.6 Monitoring

- [ ] Sentry intégré (api + web + workers, 3 DSN distincts)
- [ ] UptimeRobot : 4 monitors min (`adforge.com`, `api.adforge.com/healthz`, `traefik.adforge.com`, `cdn.adforge.com`)
- [ ] Alertes UptimeRobot vers email + WhatsApp perso
- [ ] Logs Docker rotation configurée (10 MB × 5 fichiers)

### 9.7 Performance

- [ ] PostgreSQL tuning (cf. `06-SCALABILITE.md` § 7.2) : `shared_buffers=4GB`, etc.
- [ ] Redis maxmemory 512mb avec policy `allkeys-lru`
- [ ] BullMQ : `removeOnComplete: 1000`, `removeOnFail: 5000`
- [ ] Cloudflare Brotli + cache assets `*.js`, `*.css` 1 an immutable

### 9.8 Légal & RGPD

- [ ] Politique de confidentialité publiée (`/privacy`)
- [ ] CGU publiées (`/terms`)
- [ ] URL de suppression de compte (`/data-deletion`) — **obligatoire** pour Meta + TikTok App Review
- [ ] DPA signés avec sous-traitants principaux
- [ ] Email DPO/contact RGPD : `dpo@adforge.com`

### 9.9 CI/CD

- [ ] Workflow `deploy.yml` actif et vert
- [ ] Secrets GitHub : `VPS_HOST`, `VPS_SSH_KEY` (clé dédiée CI, jamais ta perso)
- [ ] Premier déploiement manuel réussi avant d'activer l'auto

### 9.10 Documentation opérationnelle

- [ ] Runbook incident (qui appeler, comment rollback, comment restaurer)
- [ ] Page status interne (`status.adforge.com`)
- [ ] Procédures dans `docs/runbooks/`

---

## 10. Déploiement production

### Déploiement automatique (recommandé)

```
1. PR mergée sur main
2. GitHub Actions ci.yml → tests + lint + build (5-7 min)
3. GitHub Actions deploy.yml → build matrix 6 images + push GHCR (5-10 min)
4. SSH au VPS → backup DB + docker compose pull + up -d (1-2 min)
5. Healthchecks Docker valident le démarrage
6. Sentry release tracking créé
7. Slack notification : "🚀 Deployed sha-abc1234 to production"
```

### Déploiement manuel d'urgence

```bash
ssh adforge@vps-ip -p 2222
cd ~/adforge && git pull
cd infra
~/scripts/backup-postgres.sh                          # toujours backup avant
docker compose -f docker-compose.prod.yml --env-file .env.prod pull
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d
docker compose -f docker-compose.prod.yml ps          # tout "healthy" ?
docker compose -f docker-compose.prod.yml logs --tail=100 -f api
```

### Migrations Drizzle en prod

Le service `migrator` (one-shot) du `docker-compose.prod.yml` s'exécute **avant** que l'API et les workers démarrent (`depends_on: service_completed_successfully`).

Stratégies pour migrations risquées :

| Type | Risque | Stratégie |
|---|---|---|
| ADD COLUMN nullable | Bas | Migration directe |
| ADD TABLE | Bas | Migration directe |
| ADD INDEX | Moyen (lock court) | `CREATE INDEX CONCURRENTLY` (manuel, hors Drizzle) |
| RENAME COLUMN | Haut | 2 déploiements : ajout nouvelle col + copie + drop |
| DROP COLUMN | Haut | 2 déploiements : code n'utilise plus + drop |
| Migration data lourde | Haut | Script séparé, hors heures de pointe |

### Fenêtre de déploiement

- Heures creuses Cameroun + Europe (jours ouvrés 04h00-06h00 UTC, dimanche après-midi pour gros refactos)
- **Jamais le vendredi soir**
- Communication 48h avant via email si breaking change

---

## 11. Post-déploiement — validation & rollback

### Smoke tests immédiats (premières 5 min)

- [ ] `curl https://adforge.com/healthz` → 200
- [ ] `curl https://api.adforge.com/healthz` → 200
- [ ] Login depuis un compte de test → OK
- [ ] Création d'un produit → OK
- [ ] Génération vidéo Higgsfield (1 vidéo cheap) → OK
- [ ] Webhook Stripe test → traité

### Monitoring (premières 30 min)

- Sentry : pas de nouvelle erreur critique
- UptimeRobot : tous verts
- Métriques Docker : RAM, CPU stable
- BullMQ : pas de jobs stuck

### Rollback si problème

```bash
# Récupérer le SHA précédent
git log --oneline main | head -5

# Sur le VPS
ssh adforge@vps-ip -p 2222
cd ~/adforge/infra
export IMAGE_TAG=sha-abc1234        # SHA précédent stable
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d
```

Si migration DB cassante :
```bash
# Stop apps, restore backup, démarrer ancienne image
docker compose stop api worker-whatsapp worker-publisher worker-higgsfield
gunzip -c /home/adforge/backups/postgres/adforge_AVANT_DEPLOY.sql.gz | \
  docker compose exec -T postgres psql -U adforge adforge
docker compose up -d
```

### Communication d'incident

1. **< 5 min** : page status mise à jour
2. **< 15 min** : notification utilisateurs (in-app banner + email si > 30 min)
3. **< 24h** : post-mortem interne
4. **< 7j** : post-mortem public si incident majeur

---

## 12. Maintenance courante

### Quotidien

- Check Sentry (5 min)
- Check UptimeRobot
- Lire 1-2 logs random pour repérer warnings

### Hebdomadaire

- Review métriques (workspaces actifs, jobs Higgsfield, broadcasts WhatsApp)
- `pnpm outdated` → planifier mises à jour deps non critiques
- Vérifier que les backups R2 montent bien

### Mensuel

- Mise à jour OS VPS (`sudo apt update && upgrade` + reboot planifié)
- Mise à jour Docker images base (Node, Postgres, Redis, Nginx, Traefik)
- Test de restauration backup (download dernier, restore sur staging, vérifier intégrité)
- Rotation des secrets non critiques

### Trimestriel

- Audit sécurité (cf. `07-SECURITE.md` checklist)
- Pen test interne (au moins une fois par an externalisé)
- Review des dépendances vulnérables critiques (`pnpm audit`)
- Audit cross-tenant (queries logs → vérifier pas de fuite)
- Revue des permissions IAM Cloudflare, R2, GitHub, etc.

### Annuel

- Rotation **complète** des secrets critiques (JWT, encryption key, DB password)
- Renouvellement domaines
- Audit RGPD : durées conservation respectées ?
- Revue plan d'infrastructure : doit-on scaler ?

---

## Annexe — scripts utiles

```bash
# Compter les lignes de code par feature
git ls-files apps/web/src/features | sed 's|/.*||' | sort -u | while read f; do
  count=$(git ls-files "apps/web/src/features/$f" | xargs wc -l 2>/dev/null | tail -1 | awk '{print $1}')
  echo "$f: $count"
done

# Lister tous les TODO/FIXME du repo
git grep -nP '\b(TODO|FIXME|XXX|HACK)\b' -- '*.ts' '*.tsx'

# Voir l'évolution du nombre de migrations Drizzle
ls packages/db/drizzle | wc -l

# Vérifier qu'aucun composant n'a un fetch direct
git grep -nE "(^|[^a-zA-Z])fetch\(|axios\." -- 'apps/web/src/features/**/*.tsx' 'apps/web/src/features/**/*.ts'
# → doit retourner 0 résultats
```
