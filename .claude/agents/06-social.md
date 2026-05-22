# Feature : Réseaux Sociaux (Meta + TikTok)

> Connexion OAuth des comptes, composition de posts multi-plateforme, programmation, calendrier éditorial.

---

## 1. User stories

- Connecter une Page Facebook, un compte Instagram Business, un compte TikTok Business
- Composer un post avec preview spécifique par plateforme
- Planifier sur date+heure+timezone, ou en récurrent
- Publier sur N comptes en un clic
- Calendrier éditorial drag&drop
- Voir les insights post-publication (likes, vues, partages)

---

## 2. Modèle de données

```ts
export const socialAccounts = pgTable('social_accounts', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  platform: socialPlatformEnum('platform').notNull(),   // facebook | instagram | tiktok
  accountId: text('account_id').notNull(),               // Page ID, IG Business ID, TikTok user ID
  accountName: text('account_name').notNull(),
  accessToken: text('access_token').notNull(),           // chiffré AES-256-GCM
  tokenIv: text('token_iv').notNull(),
  tokenAuthTag: text('token_auth_tag').notNull(),
  tokenExpiresAt: timestamp('token_expires_at'),
  refreshToken: text('refresh_token'),                   // si TikTok ou refresh long-lived
  connectedById: uuid('connected_by_id').notNull().references(() => users.id),
  isActive: boolean('is_active').default(true).notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
}, (t) => ({
  unique: uniqueIndex('social_accounts_unique').on(t.workspaceId, t.platform, t.accountId),
}))

export const posts = pgTable('posts', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  campaignId: uuid('campaign_id').references(() => campaigns.id, { onDelete: 'set null' }),
  productId: uuid('product_id').references(() => products.id, { onDelete: 'set null' }),
  title: text('title'),
  caption: text('caption'),
  hashtags: text('hashtags').array().default(sql`'{}'::text[]`).notNull(),
  mediaUrls: text('media_urls').array().default(sql`'{}'::text[]`).notNull(),
  videoJobId: uuid('video_job_id').references(() => videoJobs.id, { onDelete: 'set null' }),
  format: contentFormatEnum('format').default('feed_post').notNull(),
  status: postStatusEnum('status').default('draft').notNull(),
  scheduledAt: timestamp('scheduled_at'),
  publishedAt: timestamp('published_at'),
  targetAccountIds: uuid('target_account_ids').array().default(sql`'{}'::uuid[]`).notNull(),
  externalPostIds: jsonb('external_post_ids').$type<Record<string, string>>(),    // { facebook: 'fb_id', instagram: 'ig_id' }
  insights: jsonb('insights').$type<PostInsights>(),
  bullJobId: text('bull_job_id'),
  failureReason: text('failure_reason'),
  retryCount: integer('retry_count').default(0).notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
}, (t) => ({
  scheduledIdx: index('posts_scheduled_idx').on(t.scheduledAt),
  statusIdx: index('posts_status_idx').on(t.status),
}))

interface PostInsights {
  facebook?: { reach: number; impressions: number; engagement: number }
  instagram?: { reach: number; impressions: number; saves: number; reelsViews?: number }
  tiktok?: { views: number; likes: number; comments: number; shares: number; completionRate?: number }
}
```

---

## 3. Endpoints API

```
GET    /oauth/meta/start                       → 302 (redirect to Meta)
GET    /oauth/meta/callback                    → 302 (redirect to frontend)
GET    /oauth/tiktok/start                     → 302
GET    /oauth/tiktok/callback                  → 302

GET    /social/accounts                        → 200
DELETE /social/accounts/:id                    → 204 (révoque + clean tokens)
POST   /social/accounts/:id/refresh-token      → 200 (refresh long-lived)

POST   /posts                                  → 201 (draft)
GET    /posts?status=&from=&to=&accountId=     → 200
GET    /posts/:id                              → 200
PATCH  /posts/:id                              → 200
DELETE /posts/:id                              → 204

POST   /posts/:id/publish                      → 200 (publie immédiatement)
POST   /posts/:id/schedule                     → 200 { scheduledAt }
POST   /posts/:id/cancel                       → 200 (annule programmation)
POST   /posts/:id/retry                        → 200 (re-tenter publication)

GET    /posts/calendar?from=&to=               → 200 (vue calendrier)
GET    /posts/:id/insights                     → 200 (force refresh insights)

POST   /webhooks/meta                          → 200 (incoming webhooks)
GET    /webhooks/meta                          → 200 (verification challenge)
```

---

## 4. Ports + Adapters

```ts
// apps/api/src/modules/social/domain/ports/social-publisher.port.ts
export interface PublishParams {
  account: SocialAccount        // déjà déchiffré
  caption: string
  mediaUrls: string[]
  format: 'feed_post' | 'reel' | 'story' | 'carousel'
}

export interface SocialPublisherPort {
  platform: 'facebook' | 'instagram' | 'tiktok'
  publish(params: PublishParams): Promise<{ externalPostId: string }>
  fetchInsights(account: SocialAccount, externalPostId: string): Promise<PostInsights[keyof PostInsights]>
}

export const SOCIAL_PUBLISHER_FACEBOOK = Symbol('SOCIAL_PUBLISHER_FACEBOOK')
export const SOCIAL_PUBLISHER_INSTAGRAM = Symbol('SOCIAL_PUBLISHER_INSTAGRAM')
export const SOCIAL_PUBLISHER_TIKTOK = Symbol('SOCIAL_PUBLISHER_TIKTOK')
```

3 adapters indépendants : `MetaFacebookPublisher`, `MetaInstagramPublisher`, `TikTokPublisher`. Chacun isolé, testable.

### Multiplexer dans le worker-publisher

```ts
// apps/worker-publisher/src/publisher.service.ts
@Injectable()
export class PublisherService {
  constructor(
    @Inject(SOCIAL_PUBLISHER_FACEBOOK) private fb: SocialPublisherPort,
    @Inject(SOCIAL_PUBLISHER_INSTAGRAM) private ig: SocialPublisherPort,
    @Inject(SOCIAL_PUBLISHER_TIKTOK) private tt: SocialPublisherPort,
    @Inject(CRYPTO_SERVICE) private crypto: CryptoService,
    @Inject(STORAGE_PORT) private storage: StoragePort,
  ) {}

  async publishPost(postId: string): Promise<void> {
    const post = await this.repo.findById(postId)
    const accounts = await this.accountsRepo.findManyByIds(post.targetAccountIds)

    const externalIds: Record<string, string> = {}

    for (const account of accounts) {
      const publisher = this.pickPublisher(account.platform)
      // Déchiffrement à l'instant T (jamais persisté en clair)
      const decryptedToken = this.crypto.decrypt(account.accessToken, account.tokenIv, account.tokenAuthTag)
      const decryptedAccount = { ...account, accessToken: decryptedToken }

      try {
        const { externalPostId } = await publisher.publish({
          account: decryptedAccount,
          caption: post.caption ?? '',
          mediaUrls: post.mediaUrls,
          format: post.format,
        })
        externalIds[account.platform] = externalPostId
      } catch (err) {
        // Retry géré par BullMQ
        throw err
      }
    }

    await this.repo.markPublished(postId, externalIds)
  }

  private pickPublisher(platform: string): SocialPublisherPort {
    switch (platform) {
      case 'facebook':  return this.fb
      case 'instagram': return this.ig
      case 'tiktok':    return this.tt
      default: throw new Error(`Unsupported platform: ${platform}`)
    }
  }
}
```

---

## 5. Flow Instagram (2-step container/publish)

```
1. POST https://graph.facebook.com/v21.0/{ig-user-id}/media
   ?caption=...
   &media_type=REELS                    (ou IMAGE/VIDEO/CAROUSEL)
   &video_url=https://cdn.adforge.com/...mp4
   &access_token=<page_access_token>
   → { id: <container_id> }

2. Polling status :
   GET /{container_id}?fields=status_code
   → status_code: IN_PROGRESS | FINISHED | ERROR
   (poll toutes les 10s, max 5 min)

3. POST /{ig-user-id}/media_publish
   ?creation_id=<container_id>
   &access_token=<page_access_token>
   → { id: <ig_media_id> }
```

---

## 6. Flow TikTok (Inbox upload)

```
1. POST /v2/post/publish/inbox/video/init/
   { source: 'PULL_FROM_URL', video_url: 'https://cdn.adforge.com/...mp4' }
   → { publish_id, upload_url? }

2. Polling status :
   POST /v2/post/publish/status/fetch/
   { publish_id }
   → status: PROCESSING | SEND_TO_USER_INBOX | PUBLISH_COMPLETE | FAILED

3. (Si SEND_TO_USER_INBOX → l'user valide manuellement dans TikTok mobile)
   (Si scope video.publish accordé → direct post, pas d'inbox)
```

---

## 7. OAuth Meta (extrait NestJS)

```ts
@Controller('oauth/meta')
export class MetaOAuthController {
  @Get('start')
  @UseGuards(JwtAuthGuard)
  start(@Req() req: Request, @Res() res: Response) {
    const state = this.signedState({ userId: req.user!.id, workspaceId: req.workspaceId! })
    const url = new URL('https://www.facebook.com/v21.0/dialog/oauth')
    url.searchParams.set('client_id', process.env.META_APP_ID!)
    url.searchParams.set('redirect_uri', process.env.META_REDIRECT_URI!)
    url.searchParams.set('state', state)
    url.searchParams.set('scope', 'pages_manage_posts,pages_read_engagement,instagram_basic,instagram_content_publish,business_management')
    res.redirect(url.toString())
  }

  @Get('callback')
  async callback(@Query('code') code: string, @Query('state') state: string, @Res() res: Response) {
    const { userId, workspaceId } = this.verifyState(state)

    // 1. Short-lived user token
    const shortToken = await this.metaService.exchangeCodeForToken(code)

    // 2. Long-lived (60 jours)
    const longToken = await this.metaService.exchangeForLongLived(shortToken)

    // 3. Lister les Pages
    const pages = await this.metaService.listPages(longToken)

    // 4. Pour chaque page, récupérer le page_access_token et le compte IG associé
    for (const page of pages) {
      const enc = this.crypto.encrypt(page.access_token)
      await this.accountsRepo.upsert({
        workspaceId, platform: 'facebook',
        accountId: page.id, accountName: page.name,
        accessToken: enc.ciphertext, tokenIv: enc.iv, tokenAuthTag: enc.authTag,
        tokenExpiresAt: dayjs().add(60, 'day').toDate(),
        connectedById: userId,
      })

      // IG attaché
      const ig = await this.metaService.fetchInstagramAccount(page.id, page.access_token)
      if (ig) {
        const encIg = this.crypto.encrypt(page.access_token)   // même token
        await this.accountsRepo.upsert({
          workspaceId, platform: 'instagram',
          accountId: ig.id, accountName: ig.username,
          accessToken: encIg.ciphertext, tokenIv: encIg.iv, tokenAuthTag: encIg.authTag,
          connectedById: userId,
        })
      }
    }

    res.redirect(`https://adforge.com/social/accounts?connected=meta`)
  }
}
```

---

## 8. Frontend (calendrier éditorial)

```tsx
// apps/web/src/features/social/infra/ui/pages/CalendarPage.tsx
const CalendarPage = () => {
  const posts = useAppSelector(selectScheduledPosts)
  const dispatch = useAppDispatch()

  useEffect(() => {
    dispatch(listScheduledPosts({ from: startOfMonth, to: endOfMonth }))
  }, [dispatch])

  const onDrop = async (postId: string, newDate: Date) => {
    await dispatch(reschedulePost({ id: postId, scheduledAt: newDate.toISOString() }))
  }

  return <CalendarGrid posts={posts} onDrop={onDrop} />
}
```

Drag&drop via `@dnd-kit/core`. Couleur par plateforme + filtre par compte.

---

## 9. Cas limites

| Cas | Comportement |
|---|---|
| Token expiré (refresh fail) | Marquer `isActive: false`, email user, demander reconnexion OAuth |
| Meta App Review pas terminée | Bloquer publication réelle, mode sandbox uniquement |
| IG 2-step : container error | Retry 3× avec backoff, sinon `failed` |
| TikTok inbox mode (sans direct post) | Notif user "Va valider dans l'app mobile" |
| Vidéo > 1 GB | Refuser à l'upload R2 (signed URL Content-Length) |
| Post sur 5 comptes, 1 fail | Marquer `partial`, log les success + retry-able pour les fails |
| Webhook IG `feed` non vérifié | Vérifier `X-Hub-Signature-256` (cf. **07-SECURITE.md § 9**) |

---

## 10. Tests

```ts
describe('meta-oauth', () => {
  it('exchanges code for long-lived token')
  it('encrypts page_access_token before saving')
  it('lists pages and attached IG accounts')
})

describe('publisher.publishPost', () => {
  it('publishes to all target accounts')
  it('records externalPostIds')
  it('marks partial if some accounts fail')
  it('retries on 5xx with backoff')
})

describe('insights polling', () => {
  it('updates insights jsonb 24h after publication')
})
```
