# Feature : Catalogue Produits

> Donnée centrale du SaaS. Chaque vidéo IA, post social et conversation WhatsApp peut être ancrée à un produit.

---

## 1. User stories

- CRUD produits (nom, description, prix, devise, SKU, images, vidéos, tags)
- Variantes (taille, couleur, matière)
- Import CSV avec mapping de colonnes
- Import via scraping URL (titre + description + 1ère image)
- Export CSV / JSON
- Champ "Contexte bot WhatsApp" + FAQ (utilisé par le RAG)
- Toggle "Actif dans bot"

---

## 2. Modèle de données

```ts
export const products = pgTable('products', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  name: text('name').notNull(),
  description: text('description'),
  sku: varchar('sku', { length: 64 }),
  priceCents: integer('price_cents').default(0).notNull(),
  currency: varchar('currency', { length: 3 }).default('XAF').notNull(),
  imageUrls: text('image_urls').array().default(sql`'{}'::text[]`).notNull(),
  videoUrls: text('video_urls').array().default(sql`'{}'::text[]`).notNull(),
  tags: text('tags').array().default(sql`'{}'::text[]`).notNull(),
  externalUrl: text('external_url'),
  botContext: text('bot_context'),
  isActiveInBot: boolean('is_active_in_bot').default(false).notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
}, (t) => ({
  workspaceIdx: index('products_workspace_idx').on(t.workspaceId),
  nameSearch: index('products_name_search').on(t.name),
}))

export const productVariants = pgTable('product_variants', {
  id: uuid('id').primaryKey().defaultRandom(),
  productId: uuid('product_id').notNull().references(() => products.id, { onDelete: 'cascade' }),
  name: text('name').notNull(),                  // ex. "Taille L"
  sku: varchar('sku', { length: 64 }),
  priceCentsOverride: integer('price_cents_override'),
  stock: integer('stock'),
  attributes: jsonb('attributes').$type<Record<string, string>>(),    // { size: 'L', color: 'red' }
})

export const productFaqs = pgTable('product_faqs', {
  id: uuid('id').primaryKey().defaultRandom(),
  productId: uuid('product_id').notNull().references(() => products.id, { onDelete: 'cascade' }),
  question: text('question').notNull(),
  answer: text('answer').notNull(),
  embedding: vector('embedding', { dimensions: 1536 }),  // pgvector pour RAG
  createdAt: timestamp('created_at').defaultNow().notNull(),
}, (t) => ({
  productIdx: index('product_faqs_product_idx').on(t.productId),
  embeddingIdx: index('product_faqs_embedding_idx')
    .using('hnsw', t.embedding.op('vector_cosine_ops')),
}))
```

> `vector()` nécessite pgvector et `import { vector } from 'drizzle-orm/pg-core'`.

---

## 3. Endpoints API

```
GET    /products?page=1&limit=20&search=...        → 200 { items, total, page }
GET    /products/:id                                → 200
POST   /products                                    → 201
PATCH  /products/:id                                → 200
DELETE /products/:id                                → 204

POST   /products/:id/variants                       → 201
DELETE /products/:id/variants/:variantId            → 204

POST   /products/:id/faqs                           → 201 (génère embedding async)
DELETE /products/:id/faqs/:faqId                    → 204

POST   /products/import/csv                         → 202 { jobId }
POST   /products/import/url                         → 200 (scraping inline)
GET    /products/export.csv                         → 200 (stream CSV)

POST   /products/upload-url                         → 200 { uploadUrl, publicUrl }
```

L'upload-url retourne une signed URL R2 pour upload direct depuis le browser.

---

## 4. Schémas Zod

```ts
// packages/shared-zod/src/product.ts
export const createProductSchema = z.object({
  name: z.string().min(1).max(200).trim(),
  description: z.string().min(10).max(5000).optional(),
  sku: z.string().max(64).optional(),
  priceCents: z.number().int().min(0).max(1_000_000_000),
  currency: z.enum(['EUR', 'USD', 'XAF', 'XOF']),
  imageUrls: z.array(z.string().url()).max(10),
  videoUrls: z.array(z.string().url()).max(5).optional(),
  tags: z.array(z.string().min(1).max(32)).max(20).optional(),
  externalUrl: z.string().url().optional(),
  botContext: z.string().max(10_000).optional(),
  isActiveInBot: z.boolean().default(false),
})

export const updateProductSchema = createProductSchema.partial()

export type CreateProductInput = z.infer<typeof createProductSchema>
```

---

## 5. Frontend

Toute la structure de référence se trouve dans **02-ARCHITECTURE.md § 3** (HttpProductGateway, ProductSlice avec entityAdapter + currentId, ProductListPage, etc.).

### Workflow upload image

```ts
// 1. Demander une signed URL au backend
const { uploadUrl, publicUrl } = await dispatch(requestUploadUrl({ contentType: 'image/webp' })).unwrap()

// 2. Upload direct du browser vers R2 (PAS via le backend)
await fetch(uploadUrl, { method: 'PUT', body: file, headers: { 'Content-Type': 'image/webp' } })

// 3. Patch le produit avec la nouvelle URL publique
await dispatch(updateProduct({ id, patch: { imageUrls: [...current, publicUrl] } }))
```

---

## 6. Cas limites

| Cas | Comportement |
|---|---|
| Upload image > 10 MB | Refusé côté signed URL (Content-Length max R2) |
| Image format non supporté | Backend rejette, frontend valide aussi |
| SKU déjà existant dans le workspace | 409 Conflict |
| Suppression produit utilisé par un post programmé | Cascade `set null` sur `posts.productId` + warning UI |
| Import CSV avec 5000 lignes | Job BullMQ async, notification quand terminé |
| Scraping URL : robots.txt bloque | Fallback : remplir manuellement |
| Embedding FAQ : OpenAI down | Retry exponentiel, embedding nullable temporairement |

---

## 7. RAG (Retrieval Augmented Generation) côté bot

Quand le bot reçoit une question :
1. Embed la question (text-embedding-3-small)
2. Cosine similarity sur `product_faqs.embedding` du produit actif
3. Top 5 FAQ injectées dans le system prompt OpenRouter

```sql
SELECT question, answer
FROM product_faqs
WHERE product_id = $1
ORDER BY embedding <=> $2::vector
LIMIT 5;
```

---

## 8. Tests

```ts
describe('products CRUD', () => {
  it('creates with valid payload')
  it('rejects price < 0')
  it('lists paginated, scoped to workspace')
  it('search by name (ILIKE)')
})

describe('products multi-tenant', () => {
  it('user from workspace A cannot read product of B → 404')
  it('editor can update only own products')
})

describe('products embeddings', () => {
  it('generates embedding on FAQ create')
  it('cosine search returns most similar FAQ first')
})
```
