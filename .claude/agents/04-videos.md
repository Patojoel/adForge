# Feature : Génération Vidéo IA (Higgsfield)

> Cœur de la proposition de valeur. Studio multi-modèles + Soul Characters + tracking + facturation crédits.

---

## 1. User stories

- Studio : choisir un mode (Marketing Studio UGC, Seedance, Kling, Veo, photo produit)
- Sélectionner un produit du catalogue → injection auto image + description
- Sélectionner un Soul Character (avatar IA réutilisable) si UGC
- Génération assistée du prompt par OpenRouter
- Voir le coût en crédits AdForge **avant** lancement (pre-flight cost)
- Voir le job en temps réel (pending → processing → completed)
- Score de viralité affiché
- Téléchargement + ajout direct à un post social

---

## 2. Modèle de données

```ts
export const soulCharacters = pgTable('soul_characters', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  name: text('name').notNull(),
  higgsReferenceId: text('higgs_reference_id').notNull(),
  photoUrls: text('photo_urls').array().notNull(),
  trainingStatus: varchar('training_status', { length: 16 }).default('pending').notNull(),
  isDefault: boolean('is_default').default(false).notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
})

export const videoJobs = pgTable('video_jobs', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  productId: uuid('product_id').references(() => products.id, { onDelete: 'set null' }),
  higgsJobId: text('higgs_job_id'),
  higgsModel: varchar('higgs_model', { length: 64 }).notNull(),
  prompt: text('prompt').notNull(),
  inputImageUrl: text('input_image_url'),
  soulId: uuid('soul_id').references(() => soulCharacters.id, { onDelete: 'set null' }),
  aspectRatio: varchar('aspect_ratio', { length: 8 }).default('9:16').notNull(),
  durationSeconds: integer('duration_seconds'),
  status: videoJobStatusEnum('status').default('pending').notNull(),
  outputUrl: text('output_url'),
  thumbnailUrl: text('thumbnail_url'),
  costCredits: integer('cost_credits').default(0).notNull(),
  viralityScore: integer('virality_score'),
  metadata: jsonb('metadata'),
  failureReason: text('failure_reason'),
  createdAt: timestamp('created_at').defaultNow().notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
}, (t) => ({
  workspaceIdx: index('video_jobs_workspace_idx').on(t.workspaceId),
  statusIdx: index('video_jobs_status_idx').on(t.status),
}))

export const higgsfieldPricing = pgTable('higgsfield_pricing', {
  id: uuid('id').primaryKey().defaultRandom(),
  model: varchar('model', { length: 64 }).notNull().unique(),
  baseCreditsHiggsfield: integer('base_credits_higgsfield').notNull(),
  markupBps: integer('markup_bps').default(14000).notNull(),    // 14000 = ×1.4
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
})
```

---

## 3. Endpoints API

```
POST   /videos/jobs/cost                 → 200 { credits } (pre-flight)
POST   /videos/jobs                      → 201 { jobId } (déduit les crédits, lance Higgsfield)
GET    /videos/jobs?status=...            → 200 { items, total }
GET    /videos/jobs/:id                  → 200 (polling côté UI 5s)
DELETE /videos/jobs/:id                  → 204 (cancel + refund si pending)

POST   /videos/souls                     → 201 (upload 5-20 photos + train Higgsfield)
GET    /videos/souls                     → 200
GET    /videos/souls/:id                 → 200 (avec status training)
PATCH  /videos/souls/:id                 → 200 (set isDefault, rename)
DELETE /videos/souls/:id                 → 204

POST   /videos/generate-prompt           → 200 { prompt } (OpenRouter assist)
GET    /videos/credits                   → 200 { balance, transactions }
```

---

## 4. Port + Adapter Higgsfield

```ts
// apps/api/src/modules/video/domain/ports/video-generation.port.ts
export interface VideoGenerationPort {
  estimateCost(params: GenerateVideoParams): Promise<{ credits: number }>
  generate(params: GenerateVideoParams): Promise<{ externalJobId: string }>
  getStatus(externalJobId: string): Promise<VideoJobStatus>
  trainSoul(params: TrainSoulParams): Promise<{ soulId: string }>
  getSoulStatus(soulId: string): Promise<{ status: 'training' | 'ready' | 'failed' }>
}

export const VIDEO_GENERATION_PORT = Symbol('VIDEO_GENERATION_PORT')
```

L'adapter `HiggsfieldAdapter` appelle l'API Higgsfield via le `HttpProvider` côté backend (oui, le port HTTP existe aussi côté NestJS pour les services externes — cf. **06-SCALABILITE.md**).

---

## 5. Flow de génération (end-to-end)

```
[UI Studio]
   │  user fills form → submit
   ▼
POST /videos/jobs/cost         ─→ HiggsfieldAdapter.estimateCost (get_cost: true)
   │                                │
   │                            pricingRepo.findByModel(model)
   │                                │
   │  ◄────  credits = ceil(higgsCost × markupBps / 10000)
   ▼
POST /videos/jobs
   ├── Vérif quota / crédits insuffisants → 402 Payment Required
   ├── creditTransactions.insert({ delta: -credits, reason: 'video_generation' })
   ├── creditsRepo.decrement(workspaceId, credits)
   ├── videoJob.insert({ status: 'pending', costCredits })
   ├── HiggsfieldAdapter.generate(...) → externalJobId
   ├── videoJob.update({ higgsJobId, status: 'processing' })
   └── return { jobId }

[Worker higgsfield] (polling toutes les 5s)
   for each job in 'pending' | 'processing':
     status = adapter.getStatus(higgsJobId)
     if completed:
       download video → upload R2 → outputUrl
       generate thumbnail → upload R2 → thumbnailUrl
       videoJob.update({ status: 'completed', outputUrl, thumbnailUrl, viralityScore })
       emit VideoGeneratedEvent
     if failed:
       videoJob.update({ status: 'failed', failureReason })
       creditTransactions.insert({ delta: +credits, reason: 'refund_failed_video' })
       creditsRepo.increment(workspaceId, credits)

[UI]
   GET /videos/jobs/:id  (polling 5s) → completedness → player vidéo
```

---

## 6. Frontend (RTK + entity adapter)

```ts
// apps/web/src/features/video/slices/videoSlice.ts
export const videoJobsAdapter = createEntityAdapter<VideoJob>({
  sortComparer: (a, b) => b.createdAt.localeCompare(a.createdAt),
})

const videoSlice = createSlice({
  name: 'videos',
  initialState: videoJobsAdapter.getInitialState({
    currentId: null as string | null,
    creditsBalance: 0,
    estimatedCost: null as number | null,
    loading: false,
    error: null as string | null,
  }),
  reducers: {
    setCurrentVideoJobId: (state, action: PayloadAction<string | null>) => {
      state.currentId = action.payload
    },
    setEstimatedCost: (state, action: PayloadAction<number | null>) => {
      state.estimatedCost = action.payload
    },
  },
  extraReducers: (b) => {
    b.addCase(listVideoJobs.fulfilled, (s, a) => videoJobsAdapter.setAll(s, a.payload.items))
     .addCase(getVideoJobById.fulfilled, (s, a) => videoJobsAdapter.upsertOne(s, a.payload))
     .addCase(createVideoJob.fulfilled, (s, a) => {
       videoJobsAdapter.addOne(s, a.payload)
       s.currentId = a.payload.id
     })
     .addCase(estimateVideoCost.fulfilled, (s, a) => { s.estimatedCost = a.payload.credits })
     .addCase(fetchCreditsBalance.fulfilled, (s, a) => { s.creditsBalance = a.payload.balance })
  },
})
```

### Polling propre via RTK listener middleware

```ts
// apps/web/src/features/video/listeners/videoListeners.ts
startListening({
  matcher: isAnyOf(createVideoJob.fulfilled, getVideoJobById.fulfilled),
  effect: async (action, api) => {
    const job = action.payload
    if (job.status === 'pending' || job.status === 'processing') {
      api.cancelActiveListeners()
      while (true) {
        await api.delay(5000)
        const updated = await api.dispatch(getVideoJobById(job.id)).unwrap()
        if (updated.status === 'completed' || updated.status === 'failed') break
      }
    }
  },
})
```

---

## 7. Cas limites

| Cas | Comportement |
|---|---|
| Quota mensuel atteint | 402 + UI propose upgrade ou top-up crédits |
| Higgsfield down (5xx) | Retry exponentiel, sinon `failed` + refund crédits |
| Job en `processing` depuis > 30 min | Marqué `failed` + refund, audit log |
| Soul training échoue | Refund + email user, soul marqué `failed` |
| User cancel un job déjà completed | 409, on ne refund pas |
| Pre-flight cost différent du coût réel | Réconcilier dans la `creditTransactions`, log warning |

---

## 8. Tests

```ts
describe('video.estimateCost', () => {
  it('returns Higgsfield cost × workspace markup')
  it('uses default markup if no pricing override')
})

describe('video.create', () => {
  it('blocks if credits insufficient → 402')
  it('decrements credits before calling Higgsfield')
  it('refunds credits if Higgsfield call fails immediately')
})

describe('worker-higgsfield', () => {
  it('uploads completed video to R2')
  it('refunds credits on failed job')
  it('skips terminal-status jobs')
})
```
