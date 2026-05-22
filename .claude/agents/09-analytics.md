# Feature : Analytics & Reporting

> Dashboards multi-plateforme, insights post-publication, métriques WhatsApp, exports.

---

## 1. User stories

- Dashboard global : KPIs, courbes 7/30/90j, top contenus
- Analytics par plateforme (Meta, IG, TikTok)
- Analytics WhatsApp (volume, temps de réponse, taux résolution bot, sentiment)
- Heatmap des meilleures heures de publication
- Export CSV des données brutes
- Rapport PDF mensuel envoyé par email

---

## 2. Modèle de données

```ts
export const analyticsEvents = pgTable('analytics_events', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  eventType: varchar('event_type', { length: 64 }).notNull(),    // 'post.published', 'video.generated', 'message.received', etc.
  resourceId: uuid('resource_id'),
  metadata: jsonb('metadata'),
  occurredAt: timestamp('occurred_at').defaultNow().notNull(),
}, (t) => ({
  workspaceIdx: index('analytics_events_workspace_idx').on(t.workspaceId, t.occurredAt),
  typeIdx: index('analytics_events_type_idx').on(t.eventType),
}))

// Agrégats journaliers pré-calculés (cron) pour des dashboards ultra-rapides
export const dailyMetrics = pgTable('daily_metrics', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  day: timestamp('day').notNull(),                  // truncated to date
  videosGenerated: integer('videos_generated').default(0).notNull(),
  postsPublished: integer('posts_published').default(0).notNull(),
  messagesIn: integer('messages_in').default(0).notNull(),
  messagesOut: integer('messages_out').default(0).notNull(),
  botResolvedCount: integer('bot_resolved_count').default(0).notNull(),
  humanEscalatedCount: integer('human_escalated_count').default(0).notNull(),
  avgResponseTimeSeconds: integer('avg_response_time_seconds'),
}, (t) => ({
  unique: uniqueIndex('daily_metrics_unique').on(t.workspaceId, t.day),
}))

export const reportSchedules = pgTable('report_schedules', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  frequency: varchar('frequency', { length: 16 }).notNull(),    // 'weekly' | 'monthly'
  recipients: text('recipients').array().notNull(),
  isActive: boolean('is_active').default(true).notNull(),
  lastSentAt: timestamp('last_sent_at'),
})
```

---

## 3. Endpoints API

```
GET /analytics/overview?from=&to=                  → 200 { totals, series, topContent }
GET /analytics/platforms/:platform?from=&to=       → 200 (insights agrégés)
GET /analytics/whatsapp?from=&to=                  → 200 { volume, responseTime, sentiment }
GET /analytics/heatmap?platform=                   → 200 (best-time-to-post)
GET /analytics/exports/csv?from=&to=&type=         → 200 stream CSV
POST /analytics/reports/schedule                   → 201
GET  /analytics/reports/schedule                   → 200
```

---

## 4. EventBus pour collecter les événements

```ts
// apps/api/src/core/events/analytics.listener.ts
@Injectable()
export class AnalyticsListener {
  constructor(
    @Inject(ANALYTICS_REPOSITORY) private readonly repo: AnalyticsRepositoryPort,
  ) {}

  @OnEvent('post.published')
  async onPostPublished(event: PostPublishedEvent) {
    await this.repo.recordEvent({
      workspaceId: event.workspaceId,
      eventType: 'post.published',
      resourceId: event.postId,
      metadata: { platform: event.platform, accountId: event.accountId },
    })
  }

  @OnEvent('video.generated')
  async onVideoGenerated(e: VideoGeneratedEvent) {
    await this.repo.recordEvent({
      workspaceId: e.workspaceId, eventType: 'video.generated',
      resourceId: e.videoJobId, metadata: { model: e.model, costCredits: e.costCredits },
    })
  }

  @OnEvent('whatsapp.message.in')
  async onIncomingMessage(e: IncomingWaMessageEvent) {
    await this.repo.recordEvent({
      workspaceId: e.workspaceId, eventType: 'message.in',
      resourceId: e.messageId, metadata: { contactId: e.contactId, messageType: e.messageType },
    })
  }
}
```

---

## 5. Cron d'agrégation journalière

```ts
// apps/worker-publisher/src/modules/analytics/daily-aggregate.cron.ts
@Cron('15 1 * * *')   // 01h15 chaque nuit
async aggregateYesterday() {
  const yesterday = dayjs().subtract(1, 'day').startOf('day')

  const workspaceIds = await this.workspacesRepo.listActiveIds()

  for (const workspaceId of workspaceIds) {
    const events = await this.analyticsRepo.findEventsForDay(workspaceId, yesterday.toDate())
    const metrics = computeMetricsFromEvents(events)
    await this.metricsRepo.upsertDay({ workspaceId, day: yesterday.toDate(), ...metrics })
  }
}
```

`computeMetricsFromEvents` :
- count par eventType
- temps de réponse moyen = avg(out.createdAt - in.createdAt) pour les paires conversation
- bot resolved = (in followed by out from bot without human intervention dans les 30 min suivantes)

---

## 6. Polling insights post-publication

```ts
// apps/worker-publisher/src/modules/social/insights-refresh.cron.ts
@Cron('0 */6 * * *')   // toutes les 6h
async refreshRecentPostInsights() {
  const posts = await this.postsRepo.findPublishedInLast30Days()
  for (const post of posts) {
    for (const [platform, externalId] of Object.entries(post.externalPostIds ?? {})) {
      const account = await this.accountsRepo.findByWorkspaceAndPlatform(post.workspaceId, platform)
      if (!account) continue
      const publisher = this.pickPublisher(platform)
      try {
        const insights = await publisher.fetchInsights(account, externalId)
        await this.postsRepo.updateInsights(post.id, platform, insights)
      } catch (err) {
        // log, retry plus tard
      }
    }
  }
}
```

---

## 7. Sentiment WhatsApp (LLM)

```ts
// apps/worker-whatsapp/src/modules/sentiment/sentiment.cron.ts
@Cron('0 */2 * * *')
async classifyRecentMessages() {
  const messages = await this.messagesRepo.findUnclassifiedRecent(500)
  for (const batch of chunk(messages, 20)) {
    const result = await this.llm.chat({
      model: 'openai/gpt-4o-mini',
      messages: [
        { role: 'system', content: 'Classify each message as positive/neutral/negative. Return JSON.' },
        { role: 'user', content: JSON.stringify(batch.map((m) => ({ id: m.id, text: m.text }))) },
      ],
      responseFormat: 'json_object',
    })
    const parsed = sentimentBatchSchema.parse(JSON.parse(result.content))
    for (const item of parsed.results) {
      await this.messagesRepo.updateSentiment(item.id, item.sentiment)
    }
  }
}
```

---

## 8. Frontend (Dashboard)

```tsx
// apps/web/src/features/analytics/infra/ui/pages/AnalyticsPage.tsx
import { LineChart, Line, XAxis, YAxis, Tooltip, ResponsiveContainer } from 'recharts'

const AnalyticsPage = () => {
  const overview = useAppSelector(selectAnalyticsOverview)
  const dispatch = useAppDispatch()
  const { t } = useTranslation()
  const [range, setRange] = useState<'7d'|'30d'|'90d'>('30d')

  useEffect(() => {
    dispatch(fetchOverview({ range }))
  }, [dispatch, range])

  return (
    <div className="space-y-6">
      <RangeSelector value={range} onChange={setRange} />
      <KpiGrid totals={overview?.totals} />

      <Card>
        <CardHeader><CardTitle>{t('analytics.engagementOverTime')}</CardTitle></CardHeader>
        <CardContent className="h-72">
          <ResponsiveContainer>
            <LineChart data={overview?.series ?? []}>
              <XAxis dataKey="day" />
              <YAxis />
              <Tooltip />
              <Line type="monotone" dataKey="engagement" />
            </LineChart>
          </ResponsiveContainer>
        </CardContent>
      </Card>

      <TopContent items={overview?.topContent ?? []} />
    </div>
  )
}
```

---

## 9. Cas limites

| Cas | Comportement |
|---|---|
| Workspace nouveau (< 1 jour) | Dashboard "Pas encore de données, publie ton premier post !" |
| Insights Meta indisponibles (24h post-publi) | Re-poll plus tard |
| Sentiment ambigu | Default `neutral` |
| Export CSV > 100 MB | Stream + job async + email avec lien R2 |
| Métriques sur 1 an | Pagination, vues pré-agrégées (`monthly_metrics`) |

---

## 10. Tests

```ts
describe('analytics aggregation', () => {
  it('counts events by type correctly')
  it('computes avg response time from message pairs')
  it('handles empty days (0 events)')
})

describe('insights polling', () => {
  it('skips posts older than 30 days')
  it('handles platform token expired (refresh first)')
})
```
