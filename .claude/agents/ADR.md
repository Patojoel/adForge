# Architecture Decision Records (ADR)

> Chaque décision architecturale significative est documentée ici avec le contexte, les alternatives considérées, et la raison du choix. Format léger (solo dev).

---

## ADR-001 : Drizzle ORM au lieu de Prisma

**Date** : 2026-01  
**Statut** : Accepté

**Contexte** : il faut un ORM TypeScript type-safe pour PostgreSQL avec support pgvector.

**Alternatives** :
- **Prisma** : très populaire, excellent DX, mais : migrations auto-gérées (pas de contrôle SQL), pas de support natif pgvector, client lourd (WASM engine), verrouillage fort sur le schema.
- **Drizzle** : type-safe natif, SQL-like API, migrations SQL générées et éditables manuellement, support pgvector via extension, léger, pas de runtime engine.
- **Kysely** : query builder pur, pas d'ORM features (relations, seeds).
- **TypeORM** : legacy, types moins fiables, pattern Active Record.

**Décision** : **Drizzle**. Le contrôle sur les migrations SQL est crucial pour un SaaS multi-tenant (zero-downtime, CONCURRENTLY). Le support pgvector natif est un bonus. Le DX est excellent avec `InferSelectModel` et les relations declaratives.

**Conséquences** : pas de migrations auto-push. Chaque migration doit être revue manuellement. `CREATE INDEX CONCURRENTLY` à ajouter à la main.

---

## ADR-002 : RTK + Entity Adapter au lieu de Zustand

**Date** : 2026-01  
**Statut** : Accepté

**Contexte** : gestion d'état frontend pour un SaaS multi-feature avec 12 modules.

**Alternatives** :
- **Zustand** : simple, léger, peu de boilerplate. Mais : pas de normalisation intégrée, pas de middleware structured (listener), difficulté à scale avec 12+ stores.
- **RTK** : entity adapter (normalisation auto), createAppAsyncThunk typé, listener middleware pour side-effects, Redux DevTools, écosystème mature.
- **React Query / TanStack** : excellent pour cache serveur, mais ne gère pas le state complexe local (entity selection, draft, modal state).

**Décision** : **RTK + Entity Adapter**. La normalisation via entity adapter + `currentId` pattern est naturelle pour un CRUD multi-feature. Le listener middleware remplace élégamment les sagas pour les side-effects. DevTools indispensable pour un projet de cette taille.

**Conséquences** : boilerplate plus important que Zustand (usecase triplet, selectors dédiés, slice). Justifié par la maintenabilité sur 12 modules.

---

## ADR-003 : Architecture hexagonale stricte (FE + BE)

**Date** : 2026-01  
**Statut** : Accepté

**Contexte** : le projet intègre 8+ services tiers (Higgsfield, OpenRouter, Meta, TikTok, Stripe, CinetPay, Baileys, R2). Il faut pouvoir les remplacer ou les mocker sans toucher la logique métier.

**Décision** : ports & adapters strict. Le domaine (entities, ports interfaces) ne connaît aucun framework ni SDK tiers. Chaque dépendance externe passe par un port injecté via DI (NestJS côté back, `extraArgument` côté front).

**Conséquences** : plus de fichiers (port + adapter + fake), mais : testabilité maximale (InMemory stubs), dev sans clés API (FakeAdapters), possibilité de changer Stripe par Paddle sans toucher un handler.

---

## ADR-004 : PostgreSQL dockerisé local et prod (pas Neon/Supabase)

**Date** : 2026-01  
**Statut** : Accepté

**Contexte** : besoin de PostgreSQL 16 + pgvector. Budget MVP limité.

**Alternatives** :
- **Neon** : serverless PG, scaling auto, branching. Mais : coût imprévisible en prod, latence variable (cold start), pas de contrôle direct.
- **Supabase** : PG managé + auth + storage. Mais : vendor lock-in, auth intégrée incompatible avec notre auth custom JWT.
- **RDS / Cloud SQL** : managed, fiable. Mais : ~50-100€/mois minimum, overkill pour MVP.
- **Docker local + VPS** : contrôle total, coût fixe, pgvector natif.

**Décision** : **Docker local + VPS prod**. Image `pgvector/pgvector:pg16`. Coût VPS KVM 4 = ~30€/mois tout inclus. Tuning possible. Backups manuels R2.

**Conséquences** : responsabilité des backups, du monitoring, du tuning. Acceptable pour un solo dev sur MVP. Migration vers managed possible à la scale (ADR révisable).

---

## ADR-005 : NestJS au lieu d'Express pur ou Fastify

**Date** : 2026-01  
**Statut** : Accepté

**Contexte** : API backend TypeScript, 12 modules, auth, RBAC, DI, validation, queues.

**Alternatives** :
- **Express** : minimal, flexible. Mais : pas de DI natif, pas de structure, pas de decorators.
- **Fastify** : performant, schema-based. Mais : DI à ajouter, moins d'écosystème RBAC.
- **NestJS** : DI natif, modules, guards/interceptors/pipes, intégration BullMQ, Passport, CASL.

**Décision** : **NestJS**. Le système de modules correspond naturellement à l'architecture hexagonale. DI intégrée pour l'injection des ports. Guards pour RBAC/ABAC. Pipes pour validation Zod. L'overhead de performance vs Fastify est négligeable pour notre scale.

---

## ADR-006 : Baileys au lieu de l'API Cloud WhatsApp officielle

**Date** : 2026-01  
**Statut** : Accepté

**Contexte** : le bot WhatsApp doit envoyer/recevoir des messages, gérer des contacts, et faire du broadcast.

**Alternatives** :
- **WhatsApp Cloud API** (officielle) : fiable, supporté. Mais : coût par message (~0.05 USD/msg en Afrique), Business Verification obligatoire, délai d'approval 2-8 semaines, pas de messages personnels.
- **Baileys** (non-officiel) : gratuit, multi-session, accès aux contacts. Mais : risque de ban, maintenance communautaire, breaking changes WA.

**Décision** : **Baileys** pour le MVP. Coût zéro par message = critique pour le marché camerounais (clients sensibles au prix). Anti-ban : 100 msg/h, typing simulation, read receipts.

**Conséquences** : risque de ban WhatsApp. Migration vers Cloud API planifiable si le business scale (ADR révisable). Les ports `WhatsAppSessionPort` et `WhatsAppMessagingPort` abstraient l'implémentation → changement transparent.

---

## ADR-007 : CinetPay + Stripe (dual payment)

**Date** : 2026-01  
**Statut** : Accepté

**Contexte** : le marché cible (Cameroun) utilise principalement Mobile Money, mais la diaspora et les clients internationaux utilisent des cartes.

**Décision** : double passerelle. CinetPay pour Mobile Money XAF, Stripe pour cartes internationales. Récurrence CinetPay gérée manuellement (cron J-3 + reminder).

---

## ADR-008 : Monorepo Turborepo + pnpm

**Date** : 2026-01  
**Statut** : Accepté

**Contexte** : 1 API + 1 frontend + 3 workers + 3 packages partagés.

**Alternatives** : multi-repo (trop de friction sync), Nx (overkill, config lourde), Lerna (abandonné), Turborepo (léger, cache, parallélisme).

**Décision** : **Turborepo + pnpm workspaces**. pnpm pour la gestion de dépendances (strict, fast, disk-efficient). Turbo pour l'orchestration (`dev`, `build`, `test` en parallèle avec cache).

---

## ADR-009 : VPS Hostinger KVM 4 au lieu de cloud functions

**Date** : 2026-01  
**Statut** : Accepté

**Contexte** : 3 workers long-running (Baileys WebSocket, BullMQ polling), PostgreSQL + Redis, le tout avec un budget ≤ 50€/mois.

**Décision** : **VPS KVM 4** (4 vCPU, 16 GB RAM, ~30€/mois). Docker Compose orchestre tout. Scaling vertical suffisant pour MVP. Pas de serverless car : Baileys nécessite connexion persistante, BullMQ workers sont long-running, PostgreSQL local est plus rapide qu'un managed distant.

---

## ADR-010 : Zod partagé FE/BE (packages/shared-zod)

**Date** : 2026-01  
**Statut** : Accepté

**Contexte** : la validation doit être identique côté client (React Hook Form) et côté serveur (NestJS Pipe). Dupliquer les schemas = source de désync.

**Décision** : un package `shared-zod` avec les schemas partagés. Le frontend infère les types (`z.infer<typeof schema>`), le backend valide via `ZodValidationPipe`. Single source of truth.
