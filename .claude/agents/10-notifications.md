# Feature : Notifications & Emails

> Système unifié : in-app, email (Nodemailer SMTP), push (PWA future), webhooks sortants.

---

## 1. User stories

- Cloche de notifications dans la topbar avec compteur unread
- Préférences fines par catégorie (email / in-app / les deux / aucun)
- Email transactionnels (signup, reset password, payment, alertes quota)
- Récap hebdomadaire / mensuel automatique
- Webhooks sortants configurables (intégration Zapier, Make)

---

## 2. Modèle de données

```ts
export const notifications = pgTable('notifications', {
  id: uuid('id').primaryKey().defaultRandom(),
  userId: uuid('user_id').notNull().references(() => users.id, { onDelete: 'cascade' }),
  workspaceId: uuid('workspace_id').references(() => workspaces.id, { onDelete: 'cascade' }),
  category: varchar('category', { length: 32 }).notNull(),    // 'system' | 'social' | 'whatsapp' | 'billing' | 'team'
  type: varchar('type', { length: 64 }).notNull(),            // 'post.published', 'quota.warning_80', 'invite.received', …
  title: text('title').notNull(),
  message: text('message').notNull(),
  payload: jsonb('payload'),
  link: text('link'),                                          // /posts/abc123
  readAt: timestamp('read_at'),
  createdAt: timestamp('created_at').defaultNow().notNull(),
}, (t) => ({
  userIdx: index('notifications_user_idx').on(t.userId, t.createdAt),
  unreadIdx: index('notifications_unread_idx').on(t.userId).where(sql`read_at IS NULL`),
}))

export const notificationPreferences = pgTable('notification_preferences', {
  userId: uuid('user_id').notNull().references(() => users.id, { onDelete: 'cascade' }),
  category: varchar('category', { length: 32 }).notNull(),
  emailEnabled: boolean('email_enabled').default(true).notNull(),
  inAppEnabled: boolean('in_app_enabled').default(true).notNull(),
  pushEnabled: boolean('push_enabled').default(false).notNull(),
}, (t) => ({ pk: primaryKey({ columns: [t.userId, t.category] }) }))

export const emailLogs = pgTable('email_logs', {
  id: uuid('id').primaryKey().defaultRandom(),
  to: varchar('to', { length: 255 }).notNull(),
  subject: text('subject').notNull(),
  template: varchar('template', { length: 64 }).notNull(),
  status: varchar('status', { length: 16 }).notNull(),    // 'sent' | 'failed' | 'bounced'
  errorMessage: text('error_message'),
  sentAt: timestamp('sent_at').defaultNow().notNull(),
})

export const outboundWebhooks = pgTable('outbound_webhooks', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  url: text('url').notNull(),
  events: text('events').array().notNull(),               // ['post.published', 'message.received']
  secret: text('secret').notNull(),                       // pour signer le payload HMAC
  isActive: boolean('is_active').default(true).notNull(),
  failureCount: integer('failure_count').default(0).notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
})
```

---

## 3. Endpoints API

```
GET    /notifications?unread=true&limit=20     → 200 { items, unreadCount }
POST   /notifications/:id/read                 → 204
POST   /notifications/read-all                 → 204
DELETE /notifications/:id                      → 204

GET    /notifications/preferences              → 200
PATCH  /notifications/preferences              → 200 (bulk update)

POST   /webhooks/outbound                      → 201 { url, events[] }
GET    /webhooks/outbound                      → 200
PATCH  /webhooks/outbound/:id                  → 200
DELETE /webhooks/outbound/:id                  → 204
POST   /webhooks/outbound/:id/test             → 200 (envoie un event de test)
```

---

## 4. Ports

```ts
// apps/api/src/core/mail/mail.port.ts
export interface MailPort {
  send(params: {
    to: string | string[]
    subject: string
    template: string
    variables: Record<string, unknown>
  }): Promise<{ messageId: string }>
}

// apps/api/src/core/notifications/notification.port.ts
export interface NotificationPort {
  notify(params: {
    userId: string
    workspaceId?: string
    category: NotificationCategory
    type: string
    title: string
    message: string
    link?: string
    payload?: Record<string, unknown>
  }): Promise<void>
}
```

Le `NotificationService` (adapter par défaut) :
1. Insert dans `notifications` (in-app) si pref activée
2. Envoie email (`MailPort`) si pref email activée
3. Push (futur)
4. WebSocket emit pour temps réel UI
5. Déclenche les webhooks sortants matchant `events`

---

## 5. Nodemailer adapter

```ts
// apps/api/src/core/mail/nodemailer.adapter.ts
@Injectable()
export class NodemailerAdapter implements MailPort {
  private transporter!: Transporter
  private templates = new Map<string, (vars: Record<string, unknown>) => { subject?: string; html: string; text: string }>()

  onModuleInit() {
    this.transporter = nodemailer.createTransport({
      host: process.env.SMTP_HOST,
      port: Number(process.env.SMTP_PORT),
      secure: false,
      auth: { user: process.env.SMTP_USER!, pass: process.env.SMTP_PASS! },
    })
    this.loadTemplates()
  }

  async send(params: SendParams) {
    const renderer = this.templates.get(params.template)
    if (!renderer) throw new Error(`Template "${params.template}" not found`)
    const rendered = renderer(params.variables)
    try {
      const info = await this.transporter.sendMail({
        from: process.env.SMTP_FROM,
        to: params.to,
        subject: rendered.subject ?? params.subject,
        html: rendered.html,
        text: rendered.text,
      })
      await this.logsRepo.create({ to: String(params.to), subject: params.subject, template: params.template, status: 'sent' })
      return { messageId: info.messageId }
    } catch (err) {
      await this.logsRepo.create({ to: String(params.to), subject: params.subject, template: params.template, status: 'failed', errorMessage: (err as Error).message })
      throw err
    }
  }

  private loadTemplates() {
    // Charge tous les .mjml de apps/api/src/core/mail/templates/
    // Compile une fois via mjml2html
  }
}
```

---

## 6. WebSocket pour notifications temps réel

```ts
// apps/api/src/core/notifications/notifications.gateway.ts
@WebSocketGateway({ namespace: '/notifications', cors: { origin: process.env.FRONTEND_ORIGIN } })
@UseGuards(WsJwtGuard)
export class NotificationsGateway {
  @WebSocketServer() server!: Server

  emitToUser(userId: string, event: string, payload: unknown) {
    this.server.to(`user:${userId}`).emit(event, payload)
  }

  @SubscribeMessage('subscribe')
  handleSubscribe(@ConnectedSocket() client: Socket, @MessageBody() data: { userId: string }) {
    client.join(`user:${data.userId}`)
  }
}
```

Côté frontend, listener middleware met à jour le store dès qu'un event arrive.

---

## 7. Webhooks sortants signés

```ts
// apps/api/src/modules/notifications/application/dispatch-webhook.handler.ts
async dispatch(workspaceId: string, eventType: string, payload: unknown) {
  const webhooks = await this.webhooksRepo.findActiveByEvent(workspaceId, eventType)
  for (const webhook of webhooks) {
    const body = JSON.stringify({ event: eventType, workspaceId, payload, timestamp: Date.now() })
    const signature = crypto.createHmac('sha256', webhook.secret).update(body).digest('hex')

    await this.queue.enqueue('outbound-webhooks', 'send', {
      webhookId: webhook.id, url: webhook.url, body, signature,
    }, {
      attempts: 5,
      backoff: { type: 'exponential', delay: 5_000 },
    })
  }
}

// Consumer
async send(job: Job<{ webhookId: string; url: string; body: string; signature: string }>) {
  const res = await fetch(job.data.url, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', 'X-AdForge-Signature': job.data.signature },
    body: job.data.body,
  })
  if (!res.ok) {
    await this.webhooksRepo.incrementFailure(job.data.webhookId)
    if (webhook.failureCount > 20) {
      await this.webhooksRepo.deactivate(job.data.webhookId)
      // Email l'owner
    }
    throw new Error(`Webhook ${job.data.url} failed with ${res.status}`)
  }
}
```

---

## 8. Frontend (cloche)

```tsx
// apps/web/src/features/notifications/infra/ui/components/NotificationBell.tsx
const NotificationBell = () => {
  const { unread, items } = useAppSelector(selectNotifications)
  const dispatch = useAppDispatch()

  return (
    <DropdownMenu>
      <DropdownMenuTrigger>
        <BellIcon className="h-5 w-5" />
        {unread > 0 && <Badge className="absolute -top-1 -right-1">{unread}</Badge>}
      </DropdownMenuTrigger>
      <DropdownMenuContent className="w-80">
        <NotificationList items={items} onItemClick={(n) => dispatch(markAsRead(n.id))} />
      </DropdownMenuContent>
    </DropdownMenu>
  )
}
```

Slice avec entity adapter pour la liste, `unreadCount` séparé.

---

## 9. Cas limites

| Cas | Comportement |
|---|---|
| User opt-out email global | Ignorer toutes les prefs `emailEnabled: true` |
| Email bounce (hard) | Marquer user.emailVerified = false, demander re-vérif |
| Email rate limit Brevo (300/j gratuit) | Queue → throttle ou upgrade plan |
| Webhook URL revient 401 systématiquement | Désactiver après 20 échecs |
| Notification créée pour user banni | Pas créée |
| 1000 notifications par user (vieilles) | Auto-archive après 90 jours |

---

## 10. Tests

```ts
describe('notify', () => {
  it('respects user preferences (email off, in-app on)')
  it('emits WebSocket event for in-app')
  it('logs email status')
})

describe('webhook dispatch', () => {
  it('signs body with HMAC SHA-256')
  it('retries exponentially on 5xx')
  it('deactivates webhook after 20 failures')
})
```
