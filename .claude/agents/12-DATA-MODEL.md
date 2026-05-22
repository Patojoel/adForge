# Data Model — Schéma relationnel complet

> Source de vérité technique : `packages/db/src/schema.ts`. Ce document fournit une vue d'ensemble lisible, un ERD Mermaid, et des notes sur chaque table.

---

## ERD — Vue d'ensemble

```mermaid
erDiagram
    users ||--o{ workspace_members : "belongs to"
    users ||--o{ sessions : "has"
    users ||--o{ notifications : "receives"

    workspaces ||--o{ workspace_members : "has"
    workspaces ||--o{ products : "contains"
    workspaces ||--o{ video_jobs : "owns"
    workspaces ||--o{ whatsapp_sessions : "has"
    workspaces ||--o{ whatsapp_contacts : "has"
    workspaces ||--o{ whatsapp_messages : "contains"
    workspaces ||--o{ broadcasts : "schedules"
    workspaces ||--o{ social_accounts : "connects"
    workspaces ||--o{ social_posts : "publishes"
    workspaces ||--o{ campaigns : "runs"
    workspaces ||--o{ subscriptions : "1 active"
    workspaces ||--o{ invoices : "pays"
    workspaces ||--o{ product_embeddings : "indexes"
    workspaces ||--o{ workspace_settings : "configures"

    products ||--o{ video_jobs : "generates from"
    products ||--o{ product_embeddings : "vectorizes"

    video_jobs ||--o{ social_posts : "used in"

    social_accounts ||--o{ social_posts : "posts via"

    whatsapp_sessions ||--o{ whatsapp_messages : "sends/receives"
    whatsapp_contacts ||--o{ whatsapp_messages : "exchanges"
    whatsapp_contacts ||--o{ broadcast_recipients : "receives"

    broadcasts ||--o{ broadcast_recipients : "targets"

    campaigns ||--o{ social_posts : "groups"

    subscriptions ||--|| plans : "based on"
    invoices ||--|| subscriptions : "belongs to"
```

---

## Tables — Par domaine

### Auth & Users (5 tables)

| Table | PK | Multi-tenant | Description |
|---|---|---|---|
| `users` | `id` uuid | Non (global) | Comptes utilisateurs. `globalRole` = super_admin / support / customer |
| `sessions` | `id` uuid | Non (lié à user) | Sessions refresh token. `revokedAt` pour invalidation |
| `email_verification_tokens` | `token` varchar | Non | Tokens vérification email, TTL 24h |
| `password_reset_tokens` | `token` varchar | Non | Tokens reset password, TTL 1h |
| `failed_login_attempts` | `id` uuid | Non | Tracking brute force, index `(email, attemptedAt)` |

### Workspaces (3 tables)

| Table | PK | Multi-tenant | Description |
|---|---|---|---|
| `workspaces` | `id` uuid | Non (c'est le tenant) | Espaces de travail. `slug` unique |
| `workspace_members` | `(workspaceId, userId)` | Oui | Rôles : owner / admin / editor / viewer |
| `workspace_settings` | `id` uuid | Oui | Config JSON : defaults, brand kit, bot defaults |

### Catalogue produits (2 tables)

| Table | PK | Multi-tenant | Description |
|---|---|---|---|
| `products` | `id` uuid | ✅ `workspaceId` | Produits e-commerce. `priceCents` integer. Tags JSONB array |
| `product_embeddings` | `id` uuid | ✅ `workspaceId` | Vecteurs 1536D (pgvector) pour RAG bot WhatsApp. Index HNSW cosine |

### Vidéos (2 tables)

| Table | PK | Multi-tenant | Description |
|---|---|---|---|
| `video_jobs` | `id` uuid | ✅ `workspaceId` | Jobs Higgsfield. Status : pending → processing → completed/failed. `externalJobId` = ID Higgsfield |
| `higgsfield_pricing` | `id` uuid | Non (global) | Grille tarifaire Higgsfield par modèle. Géré par super admin |

### WhatsApp (5 tables)

| Table | PK | Multi-tenant | Description |
|---|---|---|---|
| `whatsapp_sessions` | `id` uuid | ✅ `workspaceId` | Sessions Baileys. `authState` chiffré AES-256-GCM |
| `whatsapp_contacts` | `id` uuid | ✅ `workspaceId` | Contacts WhatsApp. `phone` unique par workspace. Tags JSONB |
| `whatsapp_messages` | `id` uuid | ✅ `workspaceId` | Messages entrants/sortants. `direction` = in/out. `mediaUrl` si média |
| `broadcasts` | `id` uuid | ✅ `workspaceId` | Campagnes broadcast. `schedule` JSONB (once/cron/yearly) |
| `broadcast_recipients` | `id` uuid | ✅ `workspaceId` | Destinataires par broadcast. Status : pending → sent → delivered → read → failed |

### Social (2 tables)

| Table | PK | Multi-tenant | Description |
|---|---|---|---|
| `social_accounts` | `id` uuid | ✅ `workspaceId` | Comptes Meta/TikTok connectés. `accessToken` + `refreshToken` chiffrés AES-256-GCM |
| `social_posts` | `id` uuid | ✅ `workspaceId` | Posts planifiés/publiés. Status : draft → scheduled → publishing → published → failed |

### Campagnes (1 table)

| Table | PK | Multi-tenant | Description |
|---|---|---|---|
| `campaigns` | `id` uuid | ✅ `workspaceId` | Campagnes éditoriales regroupant plusieurs posts. Dates, fréquence, prompt |

### Billing (3 tables)

| Table | PK | Multi-tenant | Description |
|---|---|---|---|
| `plans` | `id` uuid | Non (global) | Plans tarifaires. `priceCentsMonthly`, `priceCentsYearly`, limites (vidéos, sessions WA, etc.) |
| `subscriptions` | `id` uuid | ✅ `workspaceId` | 1 abonnement actif par workspace. `provider` = stripe/cinetpay. `externalId` = sub Stripe |
| `invoices` | `id` uuid | ✅ `workspaceId` | Factures. `status` = pending → paid → failed. `pdfUrl` lien R2 |

### Notifications (1 table)

| Table | PK | Multi-tenant | Description |
|---|---|---|---|
| `notifications` | `id` uuid | Par `userId` (pas workspaceId) | Notifs in-app. `type`, `title`, `body`, `readAt`, `metadata` JSONB |

### Système (2 tables)

| Table | PK | Multi-tenant | Description |
|---|---|---|---|
| `audit_logs` | `id` uuid | Optionnel `workspaceId` | Logs d'audit immuables. `action`, `userId`, `ip`, `metadata` JSONB |
| `feature_flags` | `key` varchar | Non (global) | Flags ON/OFF (ex: `video_generation_paused`). Géré par super admin |

---

## Colonnes communes

Toute table métier avec `workspaceId` suit ce pattern :

```ts
id: uuid('id').primaryKey().defaultRandom(),
workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
// ... champs métier ...
createdAt: timestamp('created_at').defaultNow().notNull(),
updatedAt: timestamp('updated_at').defaultNow().notNull(),
```

---

## Indexes critiques

| Table | Index | Type | Pourquoi |
|---|---|---|---|
| `products` | `(workspaceId)` | btree | Toute query filtre par workspace |
| `products` | `(workspaceId, name) GIN` | trigram | Recherche full-text |
| `product_embeddings` | `(embedding)` HNSW cosine | vector | Similarité RAG |
| `video_jobs` | `(workspaceId, status)` | btree | Dashboard : "mes vidéos en cours" |
| `whatsapp_messages` | `(workspaceId, contactId, createdAt)` | btree | Inbox : conversation triée |
| `social_posts` | `(workspaceId, scheduledAt)` | btree | Calendrier éditorial |
| `audit_logs` | `(userId, action, createdAt)` | btree | Recherche admin |
| `sessions` | `(userId, revokedAt)` | btree | Sessions actives |
| `broadcast_recipients` | `(broadcastId, contactId)` UNIQUE | btree | Pas de doublon |
| `subscriptions` | `(workspaceId)` UNIQUE WHERE active | partial | 1 seul abo actif par WS |

---

## Relations Drizzle importantes

```ts
export const productsRelations = relations(products, ({ one, many }) => ({
  workspace: one(workspaces, { fields: [products.workspaceId], references: [workspaces.id] }),
  videoJobs: many(videoJobs),
  embeddings: many(productEmbeddings),
}))

export const videoJobsRelations = relations(videoJobs, ({ one }) => ({
  workspace: one(workspaces, { fields: [videoJobs.workspaceId], references: [workspaces.id] }),
  product: one(products, { fields: [videoJobs.productId], references: [products.id] }),
}))

export const workspaceMembersRelations = relations(workspaceMembers, ({ one }) => ({
  user: one(users, { fields: [workspaceMembers.userId], references: [users.id] }),
  workspace: one(workspaces, { fields: [workspaceMembers.workspaceId], references: [workspaces.id] }),
}))
```

---

## Champs chiffrés (AES-256-GCM)

| Table | Colonne | Contenu |
|---|---|---|
| `users` | `twofaSecret` | Secret TOTP pour Google Authenticator |
| `social_accounts` | `accessToken` | Token OAuth Meta/TikTok |
| `social_accounts` | `refreshToken` | Refresh token Meta/TikTok |
| `whatsapp_sessions` | `authState` | Credentials Baileys (clés Signal) |

Tous manipulés via `CryptoService.encryptString()` / `decryptString()`. Jamais log, jamais exposé en API.

---

## Champs JSONB typés

| Table | Colonne | Type TS |
|---|---|---|
| `products` | `imageUrls` | `string[]` |
| `products` | `videoUrls` | `string[]` |
| `products` | `tags` | `string[]` |
| `broadcasts` | `schedule` | `BroadcastSchedule` (once/cron/yearly) |
| `broadcasts` | `recipientFilter` | `RecipientFilter` (tags, lastActiveAfter, etc.) |
| `workspace_settings` | `data` | `WorkspaceSettingsData` |
| `notifications` | `metadata` | `Record<string, unknown>` |
| `audit_logs` | `metadata` | `Record<string, unknown>` |
