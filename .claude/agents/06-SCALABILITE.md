# 06 — Scalabilité & inversion des dépendances

> Comment le projet est conçu pour scaler de **10 workspaces à 10 000+**, et comment l'inversion des dépendances (DI) est appliquée partout — HTTP, base de données, services tiers, queues, storage.

---

## Sommaire

1. [Principes d'inversion des dépendances](#1-principes-dinversion-des-dépendances)
2. [Inversion HTTP côté frontend](#2-inversion-http-côté-frontend)
3. [Inversion HTTP côté backend (services tiers)](#3-inversion-http-côté-backend-services-tiers)
4. [Inversion DB (Drizzle behind ports)](#4-inversion-db-drizzle-behind-ports)
5. [Inversion Queue / Storage / Cache](#5-inversion-queue--storage--cache)
6. [Scalabilité applicative](#6-scalabilité-applicative)
7. [Scalabilité PostgreSQL](#7-scalabilité-postgresql)
8. [Scalabilité Redis & BullMQ](#8-scalabilité-redis--bullmq)
9. [Scalabilité des workers](#9-scalabilité-des-workers)
10. [Scalabilité du frontend](#10-scalabilité-du-frontend)
11. [Quand changer d'infrastructure](#11-quand-changer-dinfrastructure)

---

## 1. Principes d'inversion des dépendances

> **Règle d'or** : aucun module de domaine n'importe directement un service concret. Il dépend d'une **interface** (port), l'implémentation concrète (adapter) est injectée à l'initialisation.

### Bénéfices concrets
- **Tests** : remplacer une dépendance par un mock = un changement de provider DI
- **Swap fournisseur** : passer de Higgsfield à Runway, de Baileys à Cloud API, de PostgreSQL à autre, sans toucher au domaine
- **Évolution séparée** : faire évoluer un adapter sans casser le métier
- **Découplage temporel** : un service externe down → on remplace temporairement par un fake

### Schéma type

```
                ┌────────────────────┐
                │   DOMAIN / APP     │
                │   (no framework)   │
                └─────────┬──────────┘
                          │ uses
                          ▼
                ┌────────────────────┐
                │   PORT (interface) │   ← contrat
                └─────────┬──────────┘
                          ▲
                          │ implements
              ┌───────────┼───────────┐
              │           │           │
     ┌────────┴───┐ ┌────┴─────┐ ┌───┴───────┐
     │   ADAPTER  │ │  MOCK    │ │  ANOTHER  │
     │  Production│ │  Test    │ │  Provider │
     └────────────┘ └──────────┘ └───────────┘
```

---

## 2. Inversion HTTP côté frontend

### 2.1 Le port `HttpProvider`

Voir **02-ARCHITECTURE.md § 3.2** pour l'interface complète.

```ts
export interface HttpProvider {
  get<T>(url: string, config?: ...): Promise<T>
  post<T>(url: string, body?: unknown, config?: ...): Promise<T>
  // ...
}
```

### 2.2 Implémentations possibles

| Adapter | Usage | Statut |
|---|---|---|
| `FetchHttpProvider` | Production (fetch natif) | ✅ Implémenté |
| `AxiosHttpProvider` | Alternative avec interceptors riches | Optionnel |
| `MockHttpProvider` | Tests unitaires | Pour tests |
| `MswHttpProvider` | Tests d'intégration via Mock Service Worker | Pour tests |
| `LoggingHttpProvider` | Wrapper qui log toutes les requêtes | Debug |

### 2.3 MockHttpProvider pour les tests

```ts
// apps/web/src/core/http/MockHttpProvider.ts
import type { HttpProvider, HttpRequestConfig, HttpResponse } from './HttpProvider'

type RouteHandler = (config: HttpRequestConfig) => Promise<unknown> | unknown

export class MockHttpProvider implements HttpProvider {
  private handlers = new Map<string, RouteHandler>()

  /** Enregistre une réponse pour `METHOD url-pattern` */
  on(method: HttpRequestConfig['method'], url: string | RegExp, handler: RouteHandler) {
    this.handlers.set(this.key(method, url), handler)
    return this
  }

  async request<T>(config: HttpRequestConfig): Promise<HttpResponse<T>> {
    const handler = this.findHandler(config.method, config.url)
    if (!handler) throw new Error(`No mock handler for ${config.method} ${config.url}`)
    const data = (await handler(config)) as T
    return { data, status: 200, headers: new Headers() }
  }

  get = async <T>(url: string, config?: Omit<HttpRequestConfig, 'method' | 'url'>) =>
    (await this.request<T>({ ...config, method: 'GET', url })).data

  post = async <T>(url: string, body?: unknown, config?: Omit<HttpRequestConfig, 'method' | 'url' | 'body'>) =>
    (await this.request<T>({ ...config, method: 'POST', url, body })).data

  put = async <T>(url: string, body?: unknown, config?: Omit<HttpRequestConfig, 'method' | 'url' | 'body'>) =>
    (await this.request<T>({ ...config, method: 'PUT', url, body })).data

  patch = async <T>(url: string, body?: unknown, config?: Omit<HttpRequestConfig, 'method' | 'url' | 'body'>) =>
    (await this.request<T>({ ...config, method: 'PATCH', url, body })).data

  delete = async <T>(url: string, config?: Omit<HttpRequestConfig, 'method' | 'url'>) =>
    (await this.request<T>({ ...config, method: 'DELETE', url })).data

  private key(method: string, url: string | RegExp): string {
    return `${method}:${url instanceof RegExp ? url.source : url}`
  }

  private findHandler(method: string, url: string): RouteHandler | undefined {
    return this.handlers.get(`${method}:${url}`)
  }
}
```

### 2.4 Tests d'usecase

```ts
// apps/web/src/features/product/usecases/listProducts/listProducts.usecase.test.ts
import { describe, it, expect, beforeEach } from 'vitest'
import { configureStore } from '@reduxjs/toolkit'
import { MockHttpProvider } from '@/core/http/MockHttpProvider'
import { HttpProductGateway } from '../../infra/repo/HttpProductGateway'
import { productReducer } from '../../slices/productSlice'
import { listProducts } from './listProducts.usecase'

describe('listProducts usecase', () => {
  let store: ReturnType<typeof setupStore>

  function setupStore() {
    const http = new MockHttpProvider()
    http.on('GET', '/products', () => ({
      data: [
        { id: '1', workspace_id: 'w1', name: 'P1', description: 'd', price_cents: 1000, currency: 'XAF', image_urls: [], created_at: '2026-01-01', updated_at: '2026-01-01' },
      ],
      total: 1,
      page: 1,
    }))
    const gateway = new HttpProductGateway(http)
    return configureStore({
      reducer: { products: productReducer },
      middleware: (d) => d({ thunk: { extraArgument: { productGateway: gateway } } }),
    })
  }

  beforeEach(() => { store = setupStore() })

  it('fetches and stores products', async () => {
    await store.dispatch(listProducts({ page: 1, limit: 20 }))
    const state = store.getState().products
    expect(state.total).toBe(1)
    expect(state.ids).toHaveLength(1)
  })
})
```

### 2.5 Décorateurs / Middleware HTTP

Le pattern permet d'ajouter facilement :

```ts
// Wrapper qui ajoute retry exponentiel
export class RetryingHttpProvider implements HttpProvider {
  constructor(
    private readonly inner: HttpProvider,
    private readonly maxAttempts = 3,
  ) {}
  // … wrap chaque méthode avec retry sur 5xx/network
}

// Wrapper qui log
export class LoggingHttpProvider implements HttpProvider {
  constructor(private readonly inner: HttpProvider) {}
  // … log avant/après chaque requête
}

// Composition au démarrage
const http = new RetryingHttpProvider(
  new LoggingHttpProvider(
    new FetchHttpProvider(baseUrl, getToken, onUnauth, getWorkspace),
  ),
)
```

---

## 3. Inversion HTTP côté backend (services tiers)

Même principe pour **chaque** service externe.

### 3.1 Ports déclarés dans le domaine

```ts
// apps/api/src/modules/video/domain/ports/video-generation.port.ts
export interface GenerateVideoParams {
  prompt: string
  model: string
  startImageUrl?: string
  soulId?: string
  durationSeconds?: number
  aspectRatio?: '9:16' | '16:9' | '1:1' | '4:5'
}

export interface VideoJobStatus {
  status: 'pending' | 'processing' | 'completed' | 'failed'
  outputUrl?: string
  thumbnailUrl?: string
  viralityScore?: number
}

export interface VideoGenerationPort {
  estimateCost(params: GenerateVideoParams): Promise<{ credits: number }>
  generate(params: GenerateVideoParams): Promise<{ externalJobId: string }>
  getStatus(externalJobId: string): Promise<VideoJobStatus>
}

export const VIDEO_GENERATION_PORT = Symbol('VIDEO_GENERATION_PORT')
```

### 3.2 Adapters interchangeables

```ts
// apps/api/src/modules/video/infrastructure/external/higgsfield.adapter.ts
@Injectable()
export class HiggsfieldAdapter implements VideoGenerationPort {
  // … impl appels HTTP Higgsfield
}

// apps/api/src/modules/video/infrastructure/external/runway.adapter.ts (futur)
@Injectable()
export class RunwayAdapter implements VideoGenerationPort {
  // … impl appels HTTP Runway
}

// apps/api/src/modules/video/infrastructure/external/fake.adapter.ts (tests/dev)
@Injectable()
export class FakeVideoAdapter implements VideoGenerationPort {
  async estimateCost() { return { credits: 0 } }
  async generate() { return { externalJobId: 'fake-' + Date.now() } }
  async getStatus() { return { status: 'completed', outputUrl: 'https://placehold.co/720x1280' } }
}
```

### 3.3 Wiring conditionnel selon l'env

```ts
// apps/api/src/modules/video/video.module.ts
@Module({
  providers: [
    {
      provide: VIDEO_GENERATION_PORT,
      useClass: process.env.NODE_ENV === 'test' ? FakeVideoAdapter : HiggsfieldAdapter,
    },
  ],
})
export class VideoModule {}
```

### 3.4 Ports pour TOUS les services tiers

| Domaine | Port | Adapters |
|---|---|---|
| Génération vidéo | `VideoGenerationPort` | Higgsfield, Runway, Fake |
| LLM | `LLMPort` | OpenRouter, OpenAI direct, Anthropic direct, Fake |
| Transcription audio | `AudioTranscriptionPort` | OpenAIWhisper, Deepgram |
| TTS | `TextToSpeechPort` | OpenAITts, ElevenLabs |
| WhatsApp | `WhatsAppGateway` | Baileys, CloudApi |
| Publication sociale | `SocialPublisherPort` | Meta, TikTok (1 par plateforme) |
| Paiement | `BillingPort` | Stripe, CinetPay |
| Stockage | `StoragePort` | R2, S3, local FS |
| Email | `MailPort` | Brevo, Resend, Mailhog (dev) |

Cette discipline permet de **changer de fournisseur en 1 sprint** au lieu de réécrire un module entier.

---

## 4. Inversion DB (Drizzle behind ports)

### 4.1 Pourquoi cacher Drizzle derrière un port

- Permettre de tester un usecase sans DB réelle (utilisation d'un repository in-memory)
- Garder la possibilité de **changer d'ORM** ou de **dénormaliser** vers un cache sans réécrire le métier
- Forcer la **discipline multi-tenant** : impossible de faire un `SELECT` sans `workspaceId`

### 4.2 Pattern repository

```ts
// Port
export interface ProductRepositoryPort {
  findById(id: string, workspaceId: string): Promise<Product | null>
  findMany(opts: FindProductsOptions): Promise<{ items: Product[]; total: number }>
  create(product: Omit<Product, 'id' | 'createdAt' | 'updatedAt'>): Promise<Product>
  update(id: string, workspaceId: string, patch: Partial<Product>): Promise<Product>
  delete(id: string, workspaceId: string): Promise<void>
}

// Adapter Drizzle
@Injectable()
export class DrizzleProductRepository implements ProductRepositoryPort { /* … */ }

// Adapter in-memory pour tests
export class InMemoryProductRepository implements ProductRepositoryPort {
  private store = new Map<string, Product>()
  // …
}
```

### 4.3 Mapper Row ↔ Domain

Toujours faire transiter par un `Mapper` (cf. **02-ARCHITECTURE.md § 4.3**). Le domaine ne connaît jamais le format DB.

---

## 5. Inversion Queue / Storage / Cache

### 5.1 Queue (BullMQ)

```ts
export interface QueuePort {
  enqueue<T>(queueName: string, jobName: string, data: T, opts?: JobOptions): Promise<string>
  schedule<T>(queueName: string, jobName: string, data: T, runAt: Date): Promise<string>
  cancel(queueName: string, jobId: string): Promise<void>
}

// Adapter BullMQ
@Injectable()
export class BullMQQueueAdapter implements QueuePort { /* … */ }

// Adapter mémoire (tests)
export class InMemoryQueueAdapter implements QueuePort {
  private jobs: Array<{ id: string; data: unknown }> = []
  // …
}
```

### 5.2 Cache

```ts
export interface CachePort {
  get<T>(key: string): Promise<T | null>
  set<T>(key: string, value: T, ttlSeconds?: number): Promise<void>
  delete(key: string): Promise<void>
  invalidatePattern(pattern: string): Promise<void>
}

@Injectable()
export class RedisCacheAdapter implements CachePort { /* … */ }
export class InMemoryCacheAdapter implements CachePort { /* … */ }
```

### 5.3 Bénéfice direct : tests massivement plus rapides

Stack de test typique d'un usecase :
- `InMemoryProductRepository`
- `InMemoryQueueAdapter`
- `FakeVideoAdapter`
- `InMemoryCacheAdapter`

→ Tests d'usecase **< 10 ms chacun**, pas besoin de Docker pour PostgreSQL, idéal pour TDD.

---

## 6. Scalabilité applicative

### 6.1 Scaling vertical (jusqu'à ~500 workspaces actifs)

Sur le VPS Hostinger KVM 4 :
- Augmenter les ressources allouées à PostgreSQL (`shared_buffers`, `work_mem`)
- Augmenter la concurrence BullMQ des workers
- Upgrade vers **KVM 8** (32 GB RAM, 8 vCPU) si saturation

### 6.2 Scaling horizontal (au-delà de 500 workspaces)

L'API NestJS est **stateless**, donc trivialement scalable :
1. Sortir PostgreSQL et Redis sur des services managés ou VPS dédiés
2. Multiplier les containers `api` (3-5 instances)
3. Traefik fait le load balancing en round-robin
4. Sticky sessions **non nécessaires** pour l'API (JWT stateless)

```yaml
# docker-compose.prod.yml (scaling)
api:
  deploy:
    replicas: 3
```

Avec Docker Swarm ou Kubernetes pour orchestrer plusieurs hosts.

### 6.3 Stateless = règles à respecter

- ❌ Pas de variables module-scoped qui accumulent l'état
- ❌ Pas de cache en mémoire de l'API (utiliser Redis)
- ❌ Pas d'uploads sur le disque local (toujours R2)
- ✅ Toute info de session/cache vit dans Redis ou DB

### 6.4 Cas particulier : `worker-whatsapp`

Baileys maintient une connexion WebSocket persistante par numéro WhatsApp → **sticky par sessionId**.

Stratégie de sharding par session :
```ts
function workerIdForSession(sessionId: string, totalWorkers: number): number {
  // Hash consistant pour répartir les sessions
  return parseInt(sessionId.replace(/-/g, '').slice(0, 8), 16) % totalWorkers
}
```

Chaque `worker-whatsapp` ne traite que les sessions qui hashent vers son index. Lors du démarrage :
- Le worker reçoit son `WORKER_INDEX` et `TOTAL_WORKERS` via env
- Au boot, il liste les sessions en DB et reprend seulement celles qui lui sont attribuées

---

## 7. Scalabilité PostgreSQL

### 7.1 Optimisations applicatives prioritaires

- **Indexes** sur toutes les FK et colonnes filtrées (déjà fait dans le schema)
- **Pagination par cursor** plutôt qu'offset (au-delà de la page 100)
- **Connection pooling** côté API (pool de 20 connexions par instance API)
- **PgBouncer** si on dépasse 100 connexions concurrentes
- **EXPLAIN ANALYZE** systématique sur les requêtes lentes

### 7.2 Réglages PostgreSQL pour le KVM 4

```sql
-- À appliquer via docker-compose env ou postgresql.conf
shared_buffers = 4GB              -- 25% de la RAM allouée à postgres
effective_cache_size = 8GB        -- 50% RAM
work_mem = 32MB
maintenance_work_mem = 512MB
random_page_cost = 1.1            -- SSD NVMe
effective_io_concurrency = 200    -- SSD
max_connections = 100
```

À placer dans un `postgresql.conf` monté en volume :

```yaml
postgres:
  command: postgres -c config_file=/etc/postgresql/postgresql.conf
  volumes:
    - ./infra/postgres/postgresql.conf:/etc/postgresql/postgresql.conf:ro
    - postgres_data:/var/lib/postgresql/data
```

### 7.3 Quand sortir PostgreSQL du VPS

Vers **500-1000 workspaces actifs** ou si la DB consomme plus de 6 GB RAM :
- **Neon Postgres** (~10-30 €/mois pour 8 GB) : serverless, scale-to-zero, branching
- **Supabase** : Postgres + auth + storage (mais on a déjà tout ça)
- **VPS dédié DB** : KVM 4 séparé, $13/mois, simple

### 7.4 Read replicas

Au-delà de 5 000 workspaces, créer une réplique en lecture :
- Toutes les requêtes `findMany` / dashboards / analytics → replica
- Mutations + lectures cohérentes (post-write) → primary

```ts
// Adapter Drizzle avec routing
export class DrizzleProductRepository implements ProductRepositoryPort {
  constructor(
    private readonly write: DrizzleService,
    private readonly read: DrizzleService,
  ) {}

  findById(id: string, ws: string) {
    return this.read.db.select().from(products).where(...).limit(1)
  }
  create(p: Product) {
    return this.write.db.insert(products).values(p).returning()
  }
}
```

### 7.5 Partitioning de `whatsapp_messages`

`whatsapp_messages` peut exploser (un workspace actif = 10k messages/mois). Au-delà de 50M de lignes :
- Partition par `workspace_id` (hash) ou par mois (range)
- Suppression rapide des anciens messages (DROP PARTITION)
- Drizzle ne gère pas natif → faire en SQL natif via migration

---

## 8. Scalabilité Redis & BullMQ

### 8.1 Optimisations BullMQ

- **Concurrency par worker** : démarrer avec 5, augmenter selon CPU
- **Rate limit** par queue : éviter de spammer Meta/TikTok
- **Retry exponentiel** : 5 tentatives avec backoff
- **Cleanup** : `removeOnComplete: 1000`, `removeOnFail: 5000`

```ts
new Worker('publish-posts', handler, {
  connection,
  concurrency: 5,
  limiter: { max: 30, duration: 60_000 },   // 30 jobs / minute par worker
})
```

### 8.2 Redis comme cache hot

```
Hot keys mises en cache (TTL 60s) :
  workspace:<id>:plan        → plan + limites
  workspace:<id>:credits     → solde temps réel
  user:<id>:abilities        → cache CASL
  product:<id>               → fiche produit (invalidé sur write)
```

### 8.3 Quand sortir Redis du VPS

Plus rare que Postgres (Redis est très léger). Mais si gros volume BullMQ :
- **Upstash Redis** (~10 €/mois pour 10 GB, pay-per-request)
- **Redis Cloud**

---

## 9. Scalabilité des workers

### 9.1 worker-publisher (Meta/TikTok)

Stateless, scaling trivial :
```yaml
worker-publisher:
  deploy:
    replicas: 3
```
BullMQ distribue automatiquement les jobs entre les instances.

### 9.2 worker-higgsfield

Stateless aussi. Polling :
- 1 worker peut poller ~200 jobs en parallèle
- À 1000 jobs concurrents → 2-3 instances

Optimisation future : remplacer le polling par des **webhooks Higgsfield** (quand disponibles).

### 9.3 worker-whatsapp

Sticky par session (cf. § 6.4). Chaque worker porte ~50-100 sessions simultanées max (limite RAM Baileys ~10 MB/session + buffers).

Pour 1 000 sessions actives → 10 instances `worker-whatsapp`.

---

## 10. Scalabilité du frontend

### 10.1 Build optimisations Vite

- **Code splitting** par route (lazy import)
- **Tree shaking** automatique
- **Brotli/Gzip** dans Nginx (déjà configuré)
- **Asset hashing** + cache `immutable`

### 10.2 CDN

Cloudflare devant `adforge.com` :
- Cache HTML léger (5 min)
- Cache assets `*.js`, `*.css` (1 an, immutable)
- Brotli + HTTP/3

### 10.3 Image optimization

Pour les médias produits :
- Upload original sur R2
- Génération de variantes via Cloudflare Images (option payante) ou worker custom
- Servir le `webp` adapté à la taille du viewport (`srcset`)

### 10.4 Tailwind + 21st.dev

- Purge automatique en prod (Vite + Tailwind v4)
- Pas de CSS-in-JS runtime (zéro overhead)

---

## 11. Quand changer d'infrastructure

| Métrique | Seuil | Action |
|---|---|---|
| Workspaces actifs | < 500 | KVM 4 single host ✅ |
| Workspaces actifs | 500-2000 | KVM 8 + DB externalisée (Neon/VPS dédié) |
| Workspaces actifs | 2000-10000 | Multi-host Docker Swarm + load balancer Cloudflare |
| Workspaces actifs | 10000+ | Kubernetes (DOKS, GKE, ou Hetzner Cloud) |
| Sessions WhatsApp | > 100 | 2 workers WhatsApp |
| Sessions WhatsApp | > 500 | 5+ workers WhatsApp + sharding consistent |
| Posts publiés / jour | > 5000 | 2+ workers publisher |
| Jobs Higgsfield / heure | > 100 | 2+ workers higgsfield |
| RAM postgres > 6 GB | — | Externaliser DB |
| Redis > 1 GB en RAM | — | Externaliser Redis |
| Latence Cameroun ↔ EU | > 500 ms p95 | Edge worker ou CDN aggressive caching |

### Migration path Hostinger → Kubernetes

1. **Étape 1 — Externaliser DB + Redis** : Neon + Upstash. VPS Hostinger garde web + api + workers
2. **Étape 2 — Multi-host** : 2 VPS, Docker Swarm avec Traefik en mode swarm
3. **Étape 3 — K8s** : Hetzner Cloud, DigitalOcean Kubernetes, ou Scaleway Kapsule
4. **Étape 4 — Edge** : Cloudflare Workers devant l'API pour rate limiting + cache

À chaque étape, **rien dans le code applicatif ne change**. C'est l'orchestration qui évolue.

---

## Récapitulatif des ports/adapters par couche

```
┌──────────────────────────────────────────────────────────────────────┐
│  FRONTEND (apps/web)                                                 │
│                                                                      │
│  Domaine ──→ ProductGateway (PORT)                                   │
│              ↑                                                       │
│              implements                                              │
│              │                                                       │
│              HttpProductGateway (ADAPTER) ──→ HttpProvider (PORT)    │
│                                                ↑                     │
│                                                FetchHttpProvider     │
│                                                MockHttpProvider      │
└──────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────┐
│  BACKEND (apps/api)                                                  │
│                                                                      │
│  Domaine ──→ ProductRepositoryPort     ←── DrizzleProductRepository  │
│         ──→ VideoGenerationPort        ←── HiggsfieldAdapter         │
│         ──→ LLMPort                    ←── OpenRouterAdapter         │
│         ──→ StoragePort                ←── R2StorageAdapter          │
│         ──→ BillingPort                ←── StripeAdapter / CinetPay  │
│         ──→ MailPort                   ←── NodemailerAdapter         │
│         ──→ QueuePort                  ←── BullMQQueueAdapter        │
│         ──→ CachePort                  ←── RedisCacheAdapter         │
└──────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────┐
│  WORKER WHATSAPP (apps/worker-whatsapp)                              │
│                                                                      │
│  BotService ──→ WhatsAppGateway        ←── BaileysAdapter            │
│             ──→ LLMPort                 ←── OpenRouterAdapter        │
│             ──→ AudioTranscriptionPort  ←── WhisperAdapter           │
│             ──→ TextToSpeechPort        ←── OpenAITtsAdapter         │
│             ──→ ProductRepositoryPort   ←── DrizzleProductRepository │
└──────────────────────────────────────────────────────────────────────┘
```

**Tout ce qui touche le monde extérieur passe par un port.** Conséquence : on peut faire évoluer l'infrastructure indépendamment de la logique métier, et tester massivement sans dépendre du réseau.
