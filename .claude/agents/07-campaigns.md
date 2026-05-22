# Feature : Campagnes & Calendrier éditorial

> Regroupement de posts autour d'un objectif marketing. Vues Kanban + Calendrier + génération automatique de plan éditorial.

---

## 1. User stories

- Créer une campagne (nom, objectif, période, budget estimé)
- Associer des posts et des produits
- Vue Kanban (Idées → Brouillons → Production → Programmés → Publiés)
- Drag & drop entre colonnes
- Vue Calendrier filtrable par campagne et plateforme
- Génération automatique de plan éditorial via LLM ("Lance la campagne X sur 30j, 5 posts/sem, mix UGC + showcase")

---

## 2. Modèle de données

```ts
export const campaigns = pgTable('campaigns', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  name: text('name').notNull(),
  description: text('description'),
  objective: varchar('objective', { length: 32 }),        // 'sell' | 'awareness' | 'engagement' | 'launch'
  startDate: timestamp('start_date'),
  endDate: timestamp('end_date'),
  budgetCents: integer('budget_cents'),
  budgetCurrency: varchar('budget_currency', { length: 3 }),
  isActive: boolean('is_active').default(true).notNull(),
  tags: text('tags').array().default(sql`'{}'::text[]`).notNull(),
  createdById: uuid('created_by_id').notNull().references(() => users.id),
  createdAt: timestamp('created_at').defaultNow().notNull(),
})

export const campaignProducts = pgTable('campaign_products', {
  campaignId: uuid('campaign_id').notNull().references(() => campaigns.id, { onDelete: 'cascade' }),
  productId: uuid('product_id').notNull().references(() => products.id, { onDelete: 'cascade' }),
}, (t) => ({ pk: primaryKey({ columns: [t.campaignId, t.productId] }) }))

// Kanban columns ordering (workspace-level, customizable)
export const kanbanColumns = pgTable('kanban_columns', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  name: text('name').notNull(),
  position: integer('position').notNull(),
  mappedPostStatus: postStatusEnum('mapped_post_status'),       // map vers 'draft' | 'scheduled' | …
})
```

> Les posts ont déjà `campaignId` dans leur schema (cf. features/06-social.md).

---

## 3. Endpoints API

```
GET    /campaigns                        → 200 { items, total }
POST   /campaigns                        → 201
GET    /campaigns/:id                    → 200 (avec posts + products joints)
PATCH  /campaigns/:id                    → 200
DELETE /campaigns/:id                    → 204 (set null sur posts.campaignId)

POST   /campaigns/:id/products           → 200 { productIds[] } (link)
DELETE /campaigns/:id/products/:productId → 204

GET    /campaigns/:id/kanban             → 200 { columns: [{ id, name, posts[] }] }
PATCH  /posts/:id/move                   → 200 { columnId } (drag&drop)

POST   /campaigns/:id/generate-plan      → 202 { jobId } (LLM async)
GET    /campaigns/:id/generate-plan/:jobId → 200 { status, plan }
```

---

## 4. Schéma Zod

```ts
export const createCampaignSchema = z.object({
  name: z.string().min(1).max(200).trim(),
  description: z.string().max(2000).optional(),
  objective: z.enum(['sell', 'awareness', 'engagement', 'launch']).optional(),
  startDate: z.string().datetime().optional(),
  endDate: z.string().datetime().optional(),
  budgetCents: z.number().int().min(0).optional(),
  budgetCurrency: z.enum(['EUR', 'USD', 'XAF']).optional(),
  tags: z.array(z.string()).max(10).optional(),
}).refine(
  (d) => !d.startDate || !d.endDate || new Date(d.startDate) < new Date(d.endDate),
  { message: 'endDate doit être après startDate', path: ['endDate'] },
)

export const generatePlanSchema = z.object({
  durationDays: z.number().int().min(7).max(365),
  postsPerWeek: z.number().int().min(1).max(21),
  productIds: z.array(z.string().uuid()).min(1).max(10),
  contentMix: z.array(z.object({
    format: z.enum(['ugc', 'unboxing', 'product_showcase', 'tutorial', 'review']),
    weight: z.number().min(0).max(1),
  })),
  targetPlatforms: z.array(z.enum(['facebook', 'instagram', 'tiktok'])).min(1),
  tone: z.enum(['professional', 'friendly', 'expert', 'casual']).optional(),
})
```

---

## 5. Frontend — Kanban (RTK + entity adapter)

```ts
// apps/web/src/features/campaign/slices/campaignSlice.ts
export const campaignsAdapter = createEntityAdapter<Campaign>({
  sortComparer: (a, b) => b.createdAt.localeCompare(a.createdAt),
})

const campaignSlice = createSlice({
  name: 'campaigns',
  initialState: campaignsAdapter.getInitialState({
    currentId: null as string | null,
    kanbanColumns: [] as KanbanColumn[],
    loading: false,
  }),
  reducers: {
    setCurrentCampaignId: (s, a: PayloadAction<string | null>) => { s.currentId = a.payload },
    movePostLocally: (s, a: PayloadAction<{ postId: string; fromColId: string; toColId: string }>) => {
      // Optimistic update du Kanban
      const from = s.kanbanColumns.find((c) => c.id === a.payload.fromColId)
      const to = s.kanbanColumns.find((c) => c.id === a.payload.toColId)
      if (!from || !to) return
      const idx = from.posts.findIndex((p) => p.id === a.payload.postId)
      if (idx < 0) return
      const [post] = from.posts.splice(idx, 1)
      to.posts.unshift(post)
    },
  },
  extraReducers: (b) => {
    b.addCase(listCampaigns.fulfilled, (s, a) => campaignsAdapter.setAll(s, a.payload))
     .addCase(getCampaignById.fulfilled, (s, a) => {
       campaignsAdapter.upsertOne(s, a.payload.campaign)
       s.kanbanColumns = a.payload.kanban
       s.currentId = a.payload.campaign.id
     })
     .addCase(movePost.rejected, (s, _a, _err, meta) => {
       // Rollback (réutiliser meta.arg pour annuler le move local)
     })
  },
})
```

### Composant KanbanBoard

```tsx
// apps/web/src/features/campaign/infra/ui/components/KanbanBoard.tsx
import { DndContext, type DragEndEvent } from '@dnd-kit/core'

export const KanbanBoard = () => {
  const columns = useAppSelector(selectKanbanColumns)
  const dispatch = useAppDispatch()
  const { t } = useTranslation()

  const handleDragEnd = (event: DragEndEvent) => {
    const { active, over } = event
    if (!over || active.id === over.id) return
    const fromColId = active.data.current?.columnId as string
    const toColId = over.id as string
    if (fromColId === toColId) return

    dispatch(movePostLocally({ postId: String(active.id), fromColId, toColId }))
    dispatch(movePost({ postId: String(active.id), columnId: toColId }))
  }

  return (
    <DndContext onDragEnd={handleDragEnd}>
      <div className="flex gap-4 overflow-x-auto p-4">
        {columns.map((col) => (
          <KanbanColumn key={col.id} column={col} />
        ))}
      </div>
    </DndContext>
  )
}
```

---

## 6. Génération automatique de plan éditorial (LLM)

```ts
// apps/api/src/modules/campaign/application/commands/generate-plan.handler.ts
@Injectable()
export class GeneratePlanHandler {
  constructor(
    @Inject(LLM_PORT) private readonly llm: LLMPort,
    @Inject(CAMPAIGN_REPOSITORY) private readonly repo: CampaignRepositoryPort,
    @Inject(QUEUE_PORT) private readonly queue: QueuePort,
  ) {}

  async execute(cmd: GeneratePlanCommand): Promise<{ jobId: string }> {
    const jobId = await this.queue.enqueue('plans', 'generate-plan', {
      campaignId: cmd.campaignId,
      workspaceId: cmd.workspaceId,
      params: cmd.params,
    })
    return { jobId }
  }
}

// Consumer (dans worker-publisher ou un nouveau worker dédié)
async generatePlan(job: Job<GeneratePlanData>) {
  const products = await this.productsRepo.findMany({ ids: job.data.params.productIds })
  const totalPosts = Math.floor(job.data.params.durationDays / 7) * job.data.params.postsPerWeek

  const result = await this.llm.chat({
    model: 'anthropic/claude-sonnet-4',
    messages: [
      { role: 'system', content: PLAN_SYSTEM_PROMPT },
      { role: 'user', content: JSON.stringify({
        products: products.map(({ name, description, priceCents }) => ({ name, description, priceCents })),
        durationDays: job.data.params.durationDays,
        totalPosts,
        contentMix: job.data.params.contentMix,
        platforms: job.data.params.targetPlatforms,
        tone: job.data.params.tone,
      }) },
    ],
    maxTokens: 8000,
    temperature: 0.6,
    responseFormat: 'json_object',
  })

  const plan = planSchema.parse(JSON.parse(result.content))    // Zod safety
  // Crée des posts en draft pour chaque entrée du plan
  for (const item of plan.posts) {
    await this.postsRepo.create({
      workspaceId: job.data.workspaceId,
      campaignId: job.data.campaignId,
      productId: item.productId,
      caption: item.caption,
      hashtags: item.hashtags,
      format: item.format,
      status: 'draft',
      scheduledAt: item.scheduledAt,
      targetAccountIds: [],   // user choisira
    })
  }
}
```

---

## 7. Cas limites

| Cas | Comportement |
|---|---|
| Campagne avec dates passées | Autorisé (rétrospective), mais avertir |
| Suppression campagne avec posts en cours | `set null` sur posts.campaignId, posts continuent |
| Drag&drop d'un post programmé → "Brouillons" | Annule la programmation (BullMQ cancel) |
| Plan LLM retourne JSON invalide | Retry avec prompt corrigé, sinon fail le job |
| 100 posts générés à valider | Vue dédiée "à valider" + bulk validation |

---

## 8. Tests

```ts
describe('campaign CRUD', () => {
  it('rejects endDate before startDate')
  it('cascades campaignId to null on posts when deleted')
})

describe('kanban', () => {
  it('moves post between columns + updates DB status')
  it('rolls back optimistic update on API failure')
})

describe('generate-plan', () => {
  it('produces N posts matching durationDays × postsPerWeek')
  it('respects content mix weights')
})
```
