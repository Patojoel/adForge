# Feature : WhatsApp Bot

> Bot conversationnel multi-tenant via Baileys + OpenRouter, avec contexte produit (RAG), audio in/out (Whisper + TTS), inbox, listes de diffusion programmées, statuts, résumés.

---

## 1. User stories

- Scanner un QR code pour lier un numéro WhatsApp
- Le bot répond automatiquement avec contexte produit (FAQ + RAG)
- Le bot lit les audios entrants (Whisper) et peut répondre en vocal (TTS)
- Inbox unifiée pour reprendre en humain
- Listes de diffusion programmées (date unique, cron, planning annuel)
- Statuts WhatsApp planifiés
- Résumé auto d'une conversation (LLM)
- Tagging, opt-in/opt-out, score d'engagement

---

## 2. Modèle de données

```ts
export const whatsappSessions = pgTable('whatsapp_sessions', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  phoneNumber: varchar('phone_number', { length: 32 }),
  displayName: text('display_name'),
  status: whatsappSessionStatusEnum('status').default('pending_qr').notNull(),
  authStatePath: text('auth_state_path').notNull(),     // volume Docker /app/auth_sessions/<id>
  authStateEncrypted: text('auth_state_encrypted'),     // backup chiffré en DB
  workerInstance: varchar('worker_instance', { length: 32 }),    // sticky sharding
  lastSeenAt: timestamp('last_seen_at'),
  createdAt: timestamp('created_at').defaultNow().notNull(),
})

export const whatsappContacts = pgTable('whatsapp_contacts', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  sessionId: uuid('session_id').notNull().references(() => whatsappSessions.id, { onDelete: 'cascade' }),
  jid: varchar('jid', { length: 64 }).notNull(),       // 237691234567@s.whatsapp.net
  pushName: text('push_name'),
  notes: text('notes'),
  tags: text('tags').array().default(sql`'{}'::text[]`).notNull(),
  optIn: boolean('opt_in').default(true).notNull(),
  engagementScore: integer('engagement_score').default(0).notNull(),
  isBotEnabled: boolean('is_bot_enabled').default(true).notNull(),
  activeProductId: uuid('active_product_id').references(() => products.id, { onDelete: 'set null' }),
  lastInteractionAt: timestamp('last_interaction_at'),
  createdAt: timestamp('created_at').defaultNow().notNull(),
}, (t) => ({ unique: uniqueIndex('whatsapp_contacts_unique').on(t.workspaceId, t.jid) }))

export const whatsappMessages = pgTable('whatsapp_messages', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  sessionId: uuid('session_id').notNull().references(() => whatsappSessions.id, { onDelete: 'cascade' }),
  contactId: uuid('contact_id').notNull().references(() => whatsappContacts.id, { onDelete: 'cascade' }),
  direction: varchar('direction', { length: 8 }).notNull(),       // 'in' | 'out'
  messageType: varchar('message_type', { length: 16 }).notNull(),  // text | image | video | audio | document
  text: text('text'),
  mediaUrl: text('media_url'),
  audioTranscript: text('audio_transcript'),
  isFromBot: boolean('is_from_bot').default(false).notNull(),
  whatsappMessageId: text('whatsapp_message_id'),
  createdAt: timestamp('created_at').defaultNow().notNull(),
})

export const broadcasts = pgTable('broadcasts', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  sessionId: uuid('session_id').notNull().references(() => whatsappSessions.id, { onDelete: 'cascade' }),
  name: text('name').notNull(),
  text: text('text'),
  mediaUrl: text('media_url'),
  contactFilters: jsonb('contact_filters').$type<ContactFilters>(),
  schedule: jsonb('schedule').$type<Schedule>().notNull(),
  status: broadcastStatusEnum('status').default('draft').notNull(),
  totalRecipients: integer('total_recipients').default(0).notNull(),
  sentCount: integer('sent_count').default(0).notNull(),
  deliveredCount: integer('delivered_count').default(0).notNull(),
  readCount: integer('read_count').default(0).notNull(),
  bullJobId: text('bull_job_id'),
  createdAt: timestamp('created_at').defaultNow().notNull(),
})

interface ContactFilters {
  tags?: string[]
  optInOnly?: boolean
  lastInteractionAfter?: string
  excludeBotEnabledFalse?: boolean
}

interface Schedule {
  type: 'one_shot' | 'cron' | 'yearly_plan'
  oneShotAt?: string                // ISO datetime
  cron?: string                     // "0 18 * * 5"
  cronTimezone?: string             // "Africa/Douala"
  endsAt?: string
  maxPerHour?: number               // rate limit anti-spam
}
```

---

## 3. Endpoints API

```
POST   /whatsapp/sessions                       → 201 { sessionId, qrCode (SSE stream) }
GET    /whatsapp/sessions                       → 200
DELETE /whatsapp/sessions/:id                   → 204 (logout + clean auth state)
GET    /whatsapp/sessions/:id/qr                → SSE stream (QR refresh toutes les 30s)

GET    /whatsapp/contacts?search=&tag=...       → 200 { items, total }
GET    /whatsapp/contacts/:id                   → 200
PATCH  /whatsapp/contacts/:id                   → 200 (tags, notes, optIn, activeProductId)
DELETE /whatsapp/contacts/:id                   → 204

GET    /whatsapp/conversations                  → 200 (groupé par contact, dernier message)
GET    /whatsapp/conversations/:contactId       → 200 { messages[] } (paginated)
POST   /whatsapp/conversations/:contactId/send  → 200 (envoyer message manuel)
POST   /whatsapp/conversations/:contactId/toggle-bot → 200 (on/off)
POST   /whatsapp/conversations/:contactId/summary → 200 { summary, intent, sentiment }

POST   /whatsapp/broadcasts                     → 201
GET    /whatsapp/broadcasts                     → 200
GET    /whatsapp/broadcasts/:id                 → 200 (avec stats)
PATCH  /whatsapp/broadcasts/:id                 → 200
DELETE /whatsapp/broadcasts/:id                 → 204 (annule BullMQ job)

POST   /whatsapp/status                         → 201 (statut WhatsApp Stories)
GET    /whatsapp/status                         → 200

POST   /whatsapp/templates                      → 201
GET    /whatsapp/templates                      → 200
```

---

## 4. Architecture du worker-whatsapp

```
apps/worker-whatsapp/src/
├── main.ts
├── core/
│   ├── baileys/
│   │   └── baileys.adapter.ts          # implements WhatsAppGateway
│   ├── ai/
│   │   ├── openrouter.adapter.ts        # implements LLMPort
│   │   ├── whisper.adapter.ts           # implements AudioTranscriptionPort
│   │   └── tts.adapter.ts               # implements TextToSpeechPort
│   └── db/                              # mêmes Drizzle service que l'API
└── modules/
    ├── session/                         # lifecycle, QR, reconnect
    ├── inbox/                           # persistance messages
    ├── bot/
    │   ├── domain/
    │   │   ├── BotResponseStrategy.ts   # port
    │   │   └── ProductContext.ts
    │   ├── strategies/
    │   │   └── ProductContextStrategy.ts
    │   └── bot.service.ts
    ├── broadcasts/                      # consume BullMQ
    └── status/                          # statuts schedulés
```

---

## 5. Port `WhatsAppGateway`

```ts
// apps/worker-whatsapp/src/core/baileys/whatsapp.gateway.port.ts
export interface IncomingMessage {
  sessionId: string
  fromJid: string
  pushName?: string
  messageId: string
  type: 'text' | 'image' | 'video' | 'audio' | 'document'
  text?: string
  mediaBuffer?: Buffer
  mediaMimetype?: string
  timestamp: number
}

export interface OutgoingMessage {
  to: string
  type: 'text' | 'image' | 'video' | 'audio' | 'document'
  text?: string
  mediaUrl?: string
  caption?: string
}

export interface WhatsAppGateway {
  startSession(sessionId: string): Promise<{ qrCode?: string }>
  endSession(sessionId: string): Promise<void>
  sendMessage(sessionId: string, msg: OutgoingMessage): Promise<{ messageId: string }>
  sendStatus(sessionId: string, content: OutgoingMessage): Promise<void>
  fetchContacts(sessionId: string): Promise<Array<{ jid: string; name: string }>>
  onMessage(handler: (msg: IncomingMessage) => Promise<void>): void
  onSessionStatusChange(handler: (sessionId: string, status: WaSessionStatus) => void): void
}
```

`BaileysAdapter` aujourd'hui, `CloudApiAdapter` plus tard sans toucher au domaine.

---

## 6. Flow message entrant → bot

```
[WhatsApp client envoie un audio]
    │
    ▼
BaileysAdapter.onMessage → IncomingMessage
    │
    ├─ Si message audio :
    │     1. WhisperAdapter.transcribe(buffer) → text
    │     2. Inject text dans le pipeline
    │
    ├─ Persist whatsappMessage (direction: 'in')
    ├─ Update whatsappContact.lastInteractionAt + engagementScore
    │
    ▼
BotService.handleIncoming(contactId, text)
    │
    1. Charger contact + activeProduct + FAQs
    2. Si !isBotEnabled → return (laissé à l'humain)
    3. Embed text avec OpenAI embeddings
    4. Cosine search top-5 FAQs (pgvector)
    5. Build system prompt :
         - Brand Kit (ton, langue)
         - Active product : nom, description, prix, botContext
         - Top FAQs
         - Récents messages (10 derniers)
    6. OpenRouterAdapter.chat({ messages, model: <workspace bot model> })
    7. Si workspace.botVoiceMode === 'audio':
         TtsAdapter.synthesize(response) → buffer opus
         WhatsAppGateway.sendMessage({ type: 'audio', mediaBuffer })
       Sinon :
         WhatsAppGateway.sendMessage({ type: 'text', text: response })
    8. Persist whatsappMessage (direction: 'out', isFromBot: true)
```

---

## 7. Broadcasts schedulés (BullMQ)

```ts
// apps/api/src/modules/whatsapp/application/commands/schedule-broadcast.handler.ts
async execute(cmd: ScheduleBroadcastCommand) {
  const broadcast = await this.repo.create({ ...cmd, status: 'scheduled' })

  if (cmd.schedule.type === 'one_shot') {
    const job = await this.queue.add('broadcasts', 'send-broadcast', { broadcastId: broadcast.id }, {
      delay: new Date(cmd.schedule.oneShotAt!).getTime() - Date.now(),
    })
    await this.repo.update(broadcast.id, { bullJobId: job.id })
  } else if (cmd.schedule.type === 'cron') {
    const job = await this.queue.add('broadcasts', 'send-broadcast', { broadcastId: broadcast.id }, {
      repeat: { pattern: cmd.schedule.cron, tz: cmd.schedule.cronTimezone, endDate: cmd.schedule.endsAt },
    })
    await this.repo.update(broadcast.id, { bullJobId: job.id })
  } else if (cmd.schedule.type === 'yearly_plan') {
    // Génère un cron "0 18 * * 5" + endsAt = now + 1 year
    // ... idem que cron
  }
}
```

### Consumer worker-publisher (broadcasts)

```ts
// apps/worker-whatsapp/src/modules/broadcasts/broadcast.consumer.ts
@Processor('broadcasts')
export class BroadcastConsumer {
  @Process('send-broadcast')
  async handle(job: Job<{ broadcastId: string }>) {
    const broadcast = await this.repo.findById(job.data.broadcastId)
    if (!broadcast) return

    const contacts = await this.contactsRepo.findFiltered(broadcast.workspaceId, broadcast.contactFilters)
    await this.repo.update(broadcast.id, { status: 'running', totalRecipients: contacts.length })

    const maxPerHour = broadcast.schedule.maxPerHour ?? 60
    const delayMs = Math.floor(3_600_000 / maxPerHour)

    for (const contact of contacts) {
      await this.whatsapp.sendMessage(broadcast.sessionId, {
        to: contact.jid,
        type: broadcast.mediaUrl ? 'image' : 'text',
        text: broadcast.text,
        mediaUrl: broadcast.mediaUrl,
      })
      await this.repo.incrementSent(broadcast.id)
      await sleep(delayMs)
    }

    await this.repo.update(broadcast.id, { status: 'completed' })
  }
}
```

---

## 8. Frontend (inbox temps réel)

WebSocket via Socket.IO :
- Connexion : `wss://api.adforge.com/whatsapp` avec JWT
- Subscribe par `workspaceId`
- Events : `message:new`, `message:status_changed`, `session:status_changed`

```ts
// apps/web/src/features/whatsapp/listeners/whatsappListeners.ts
import { io } from 'socket.io-client'

const socket = io(`${API_URL}/whatsapp`, {
  auth: { token: getAccessToken() },
  query: { workspaceId: getActiveWorkspaceId() },
})

socket.on('message:new', (msg) => {
  store.dispatch(messageReceived(msg))
})
```

Inbox UI : liste conversations à gauche (sortée par dernier message), détail conversation à droite. Toggle "Bot ON/OFF" par contact.

---

## 9. Cas limites

| Cas | Comportement |
|---|---|
| QR scan timeout | Refresh auto toutes les 30s |
| Session déconnectée par l'user dans WhatsApp mobile | `status: disconnected`, notification email |
| Worker crash → session perdue | Auth state persisté en volume, restart auto |
| 100 messages reçus en 1s (flood) | Queue interne (rate limit Baileys), traités séquentiellement |
| Audio > 16 MB | Refuser transcription, répondre "audio trop long" |
| Whisper down | Fallback : demander reformulation texte |
| OpenRouter down | Fallback : escalade humaine (notif inbox) |
| Broadcast à 10 000 contacts | Rate limit 60/h par défaut → 7 jours d'exécution |
| Contact bloque le bot WhatsApp | Capturer 401/403 Baileys → marquer `is_bot_enabled: false` + opt-out |

---

## 10. Tests

```ts
describe('bot.handleIncoming', () => {
  it('uses active product context')
  it('skips if isBotEnabled false')
  it('transcribes audio with Whisper before processing')
  it('responds in audio if voiceMode = audio')
  it('escalates if LLM uncertain (low confidence)')
})

describe('broadcast.schedule', () => {
  it('cron yearly: registers BullMQ repeat job')
  it('respects maxPerHour rate limit')
  it('skips opted-out contacts')
})
```
