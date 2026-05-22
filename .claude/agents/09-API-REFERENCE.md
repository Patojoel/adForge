# API Reference

> Base URL : `https://api.adforge.com` (prod) / `http://localhost:3000` (dev)
>
> Toutes les routes authentifiées nécessitent `Authorization: Bearer <accessToken>`. Les routes scoped workspace nécessitent en plus `X-Workspace-Id: <uuid>`.

---

## Convention de réponse

### Succès

```json
// Objet unique
{ "id": "uuid", "name": "...", "createdAt": "2026-01-01T00:00:00Z" }

// Liste paginée
{ "items": [...], "total": 42, "page": 1, "limit": 20 }
```

### Erreurs

```json
// Validation (400)
{ "statusCode": 400, "message": "validation_error", "errors": { "email": ["Invalid email"], "priceCents": ["Must be positive"] } }

// Erreur métier (400-409)
{ "statusCode": 409, "message": "auth.emailAlreadyUsed" }

// Non authentifié (401)
{ "statusCode": 401, "message": "auth.unauthorized" }

// Interdit (403)
{ "statusCode": 403, "message": "auth.forbidden" }

// Non trouvé (404)
{ "statusCode": 404, "message": "product.notFound" }

// Erreur serveur (500)
{ "statusCode": 500, "message": "internal_server_error" }
```

---

## Auth (`/auth`)

| Méthode | Endpoint | Auth | Body | Réponse | Codes |
|---|---|---|---|---|---|
| POST | `/auth/signup` | — | `{ email, password, firstName, lastName, language }` | `{ userId }` | 201, 400, 409 |
| POST | `/auth/login` | — | `{ email, password, totpCode? }` | `{ accessToken, user }` + Set-Cookie refresh | 200, 401 |
| POST | `/auth/refresh` | cookie | — | `{ accessToken, user }` + Set-Cookie refresh | 200, 401 |
| POST | `/auth/logout` | Bearer | — | — | 204 |
| POST | `/auth/forgot-password` | — | `{ email }` | — | 204 (idempotent) |
| POST | `/auth/reset-password` | — | `{ token, password }` | — | 204, 400 |
| POST | `/auth/verify-email` | — | `{ token }` | — | 204, 400 |
| GET | `/auth/me` | Bearer | — | `{ user }` | 200 |
| GET | `/auth/2fa/setup` | Bearer | — | `{ secret, qrCodeUrl }` | 200 |
| POST | `/auth/2fa/enable` | Bearer | `{ totpCode }` | — | 204, 400 |
| POST | `/auth/2fa/disable` | Bearer | `{ totpCode }` | — | 204, 400 |
| GET | `/auth/sessions` | Bearer | — | `Session[]` | 200 |
| DELETE | `/auth/sessions/:id` | Bearer | — | — | 204 |

---

## Workspaces (`/workspaces`)

| Méthode | Endpoint | Auth | Body | Réponse | Codes |
|---|---|---|---|---|---|
| GET | `/workspaces` | Bearer | — | `Workspace[]` | 200 |
| POST | `/workspaces` | Bearer | `{ name, industry?, timezone? }` | `Workspace` | 201, 400, 403 (quota) |
| GET | `/workspaces/:id` | Bearer + WS | — | `Workspace` | 200, 404 |
| PATCH | `/workspaces/:id` | Bearer + WS | `{ name?, logoUrl?, timezone? }` | `Workspace` | 200, 400 |
| DELETE | `/workspaces/:id` | Bearer + WS | — | — | 204, 403 |
| POST | `/workspaces/:id/invite` | Bearer + WS | `{ email, role }` | `{ inviteId }` | 201, 400, 409 |
| GET | `/workspaces/:id/members` | Bearer + WS | — | `Member[]` | 200 |
| PATCH | `/workspaces/:id/members/:userId` | Bearer + WS | `{ role }` | `Member` | 200 |
| DELETE | `/workspaces/:id/members/:userId` | Bearer + WS | — | — | 204 |

---

## Products (`/products`)

> Toutes les routes : `Bearer + X-Workspace-Id`

| Méthode | Endpoint | Body / Query | Réponse | Codes |
|---|---|---|---|---|
| GET | `/products` | `?page=1&limit=20&search=&tags=` | `Paginated<Product>` | 200 |
| GET | `/products/:id` | — | `Product` | 200, 404 |
| POST | `/products` | `{ name, description, priceCents, currency, imageUrls, tags?, sku?, externalUrl?, botContext?, isActiveInBot? }` | `Product` | 201, 400 |
| PATCH | `/products/:id` | Partial product fields | `Product` | 200, 400, 404 |
| DELETE | `/products/:id` | — | — | 204, 404 |
| POST | `/products/import` | `multipart/form-data` file CSV | `{ imported: number, errors: ImportError[] }` | 200, 400 |
| POST | `/products/:id/embeddings` | — | `{ count }` | 201 (re-génère les embeddings RAG) |

---

## Videos (`/videos`)

> Toutes les routes : `Bearer + X-Workspace-Id`

| Méthode | Endpoint | Body / Query | Réponse | Codes |
|---|---|---|---|---|
| GET | `/videos/jobs` | `?page&limit&status&productId` | `Paginated<VideoJob>` | 200 |
| GET | `/videos/jobs/:id` | — | `VideoJob` | 200, 404 |
| POST | `/videos/jobs` | `{ productId?, model, prompt, duration?, aspectRatio?, medias? }` | `VideoJob` | 201, 400, 402 (crédits) |
| POST | `/videos/jobs/:id/retry` | — | `VideoJob` | 200, 400, 404 |
| DELETE | `/videos/jobs/:id` | — | — | 204 |
| GET | `/videos/estimate` | `?model&duration&aspectRatio` | `{ credits }` | 200 |
| GET | `/videos/pricing` | — | `HiggsfieldPricing[]` | 200 |

---

## WhatsApp (`/whatsapp`)

> Toutes les routes : `Bearer + X-Workspace-Id`

| Méthode | Endpoint | Body / Query | Réponse | Codes |
|---|---|---|---|---|
| GET | `/whatsapp/sessions` | — | `WhatsAppSession[]` | 200 |
| POST | `/whatsapp/sessions` | `{ phoneLabel? }` | `{ sessionId, qrCodeUrl }` | 201 |
| DELETE | `/whatsapp/sessions/:id` | — | — | 204 |
| GET | `/whatsapp/contacts` | `?page&limit&search&tag` | `Paginated<WhatsAppContact>` | 200 |
| GET | `/whatsapp/contacts/:id` | — | `WhatsAppContact` | 200, 404 |
| PATCH | `/whatsapp/contacts/:id` | `{ tags?, notes? }` | `WhatsAppContact` | 200 |
| GET | `/whatsapp/messages` | `?contactId&page&limit` | `Paginated<WhatsAppMessage>` | 200 |
| POST | `/whatsapp/messages/send` | `{ contactId, sessionId, type, content }` | `WhatsAppMessage` | 201, 400 |
| GET | `/whatsapp/broadcasts` | `?page&limit&status` | `Paginated<Broadcast>` | 200 |
| POST | `/whatsapp/broadcasts` | `{ name, messageTemplate, schedule, recipientFilter }` | `Broadcast` | 201 |
| POST | `/whatsapp/broadcasts/:id/send` | — | `{ sent, failed }` | 200, 400 |
| PATCH | `/whatsapp/broadcasts/:id` | Partial | `Broadcast` | 200 |
| DELETE | `/whatsapp/broadcasts/:id` | — | — | 204 |
| GET | `/whatsapp/bot/config` | — | `BotConfig` | 200 |
| PUT | `/whatsapp/bot/config` | `{ enabled, systemPrompt, ... }` | `BotConfig` | 200 |

---

## Social (`/social`)

> Toutes les routes : `Bearer + X-Workspace-Id`

| Méthode | Endpoint | Body / Query | Réponse | Codes |
|---|---|---|---|---|
| GET | `/social/accounts` | — | `SocialAccount[]` | 200 |
| POST | `/social/accounts/connect/meta` | `{ code }` (OAuth callback) | `SocialAccount` | 201 |
| POST | `/social/accounts/connect/tiktok` | `{ code }` | `SocialAccount` | 201 |
| DELETE | `/social/accounts/:id` | — | — | 204 |
| POST | `/social/accounts/:id/refresh` | — | `SocialAccount` | 200 |
| GET | `/social/posts` | `?page&limit&status&platform&accountId` | `Paginated<SocialPost>` | 200 |
| GET | `/social/posts/:id` | — | `SocialPost` | 200, 404 |
| POST | `/social/posts` | `{ accountIds[], caption, videoJobId?, scheduledAt?, platforms[] }` | `SocialPost` | 201, 400 |
| PATCH | `/social/posts/:id` | Partial (si statut = draft/scheduled) | `SocialPost` | 200 |
| DELETE | `/social/posts/:id` | — | — | 204 |
| POST | `/social/posts/:id/publish` | — | `SocialPost` | 200, 400 |
| GET | `/social/posts/:id/insights` | — | `PostInsights` | 200 |

---

## Campaigns (`/campaigns`)

> Toutes les routes : `Bearer + X-Workspace-Id`

| Méthode | Endpoint | Body / Query | Réponse | Codes |
|---|---|---|---|---|
| GET | `/campaigns` | `?page&limit&status` | `Paginated<Campaign>` | 200 |
| GET | `/campaigns/:id` | — | `Campaign` (avec posts liés) | 200, 404 |
| POST | `/campaigns` | `{ name, productId, startDate, endDate, channels[], frequency, prompt }` | `Campaign` | 201, 400 |
| PATCH | `/campaigns/:id` | Partial | `Campaign` | 200 |
| DELETE | `/campaigns/:id` | — | — | 204 |
| POST | `/campaigns/:id/generate` | — | `{ generatedPosts: number }` | 200 |
| GET | `/campaigns/calendar` | `?month&year` | `CalendarEntry[]` | 200 |

---

## Billing (`/billing`)

> Routes : `Bearer + X-Workspace-Id`

| Méthode | Endpoint | Body / Query | Réponse | Codes |
|---|---|---|---|---|
| GET | `/billing/subscription` | — | `Subscription \| null` | 200 |
| POST | `/billing/checkout/stripe` | `{ planId, interval }` | `{ checkoutUrl }` | 200, 400 |
| POST | `/billing/checkout/cinetpay` | `{ planId, interval }` | `{ paymentUrl }` | 200, 400 |
| POST | `/billing/subscription/cancel` | — | `Subscription` | 200, 400 |
| POST | `/billing/subscription/resume` | — | `Subscription` | 200, 400 |
| GET | `/billing/invoices` | `?page&limit` | `Paginated<Invoice>` | 200 |
| GET | `/billing/invoices/:id/pdf` | — | PDF blob | 200, 404 |
| GET | `/billing/credits` | — | `{ balance, usageThisMonth }` | 200 |
| GET | `/billing/plans` | — | `Plan[]` | 200 (public, no auth) |

### Webhooks (pas d'auth Bearer — vérification signature)

| Méthode | Endpoint | Vérification | Codes |
|---|---|---|---|
| POST | `/webhooks/stripe` | `stripe.webhooks.constructEvent` (rawBody) | 200 |
| POST | `/webhooks/cinetpay` | HMAC SHA-256 `timingSafeEqual` | 200 |
| POST | `/webhooks/meta` | `X-Hub-Signature-256` HMAC | 200 |
| GET | `/webhooks/meta` | Verify Token challenge | 200 |

---

## Analytics (`/analytics`)

> Routes : `Bearer + X-Workspace-Id`

| Méthode | Endpoint | Query | Réponse | Codes |
|---|---|---|---|---|
| GET | `/analytics/dashboard` | `?period=30d` | `DashboardStats` | 200 |
| GET | `/analytics/videos` | `?period&productId` | `VideoStats` | 200 |
| GET | `/analytics/social` | `?period&platform` | `SocialStats` | 200 |
| GET | `/analytics/whatsapp` | `?period` | `WhatsAppStats` | 200 |
| GET | `/analytics/revenue` | `?period` | `RevenueStats` | 200 |
| GET | `/analytics/export` | `?format=csv&type&period` | CSV blob | 200 |

---

## Notifications (`/notifications`)

> Routes : `Bearer` (pas de workspace ID — notifs sont par user)

| Méthode | Endpoint | Body / Query | Réponse | Codes |
|---|---|---|---|---|
| GET | `/notifications` | `?page&limit&unreadOnly=false` | `Paginated<Notification>` | 200 |
| PATCH | `/notifications/:id/read` | — | `Notification` | 200 |
| POST | `/notifications/read-all` | — | — | 204 |
| GET | `/notifications/preferences` | — | `NotificationPreferences` | 200 |
| PUT | `/notifications/preferences` | `{ email: {...}, inApp: {...} }` | `NotificationPreferences` | 200 |

---

## Settings (`/settings`)

> Routes : `Bearer + X-Workspace-Id`

| Méthode | Endpoint | Body / Query | Réponse | Codes |
|---|---|---|---|---|
| GET | `/settings/workspace` | — | `WorkspaceSettings` | 200 |
| PUT | `/settings/workspace` | `{ defaults, brandKit, botDefaults }` | `WorkspaceSettings` | 200 |
| GET | `/settings/api-keys` | — | `ApiKey[]` | 200 |
| POST | `/settings/api-keys` | `{ name, scopes[] }` | `{ apiKey, secret }` | 201 (secret affiché UNE fois) |
| DELETE | `/settings/api-keys/:id` | — | — | 204 |
| GET | `/settings/webhooks` | — | `WebhookEndpoint[]` | 200 |
| POST | `/settings/webhooks` | `{ url, events[], secret? }` | `WebhookEndpoint` | 201 |
| DELETE | `/settings/webhooks/:id` | — | — | 204 |

---

## Super Admin (`/admin`)

> Routes : `Bearer` (pas de X-Workspace-Id) + `globalRole = super_admin`

| Méthode | Endpoint | Body / Query | Réponse | Codes |
|---|---|---|---|---|
| GET | `/admin/users` | `?page&limit&search&role` | `Paginated<AdminUser>` | 200 |
| GET | `/admin/users/:id` | — | `AdminUserDetail` | 200 |
| PATCH | `/admin/users/:id` | `{ globalRole?, banned? }` | `AdminUser` | 200 |
| DELETE | `/admin/users/:id` | — | — | 204 |
| POST | `/admin/users/:id/impersonate` | — | `{ accessToken }` | 200 |
| GET | `/admin/workspaces` | `?page&limit&search` | `Paginated<AdminWorkspace>` | 200 |
| GET | `/admin/workspaces/:id` | — | `AdminWorkspaceDetail` | 200 |
| PATCH | `/admin/workspaces/:id` | `{ suspended? }` | `AdminWorkspace` | 200 |
| GET | `/admin/stats` | — | `PlatformStats` | 200 |
| GET | `/admin/audit-logs` | `?page&limit&userId&action&from&to` | `Paginated<AuditLog>` | 200 |
| GET | `/admin/plans` | — | `Plan[]` | 200 |
| POST | `/admin/plans` | `{ name, ... }` | `Plan` | 201 |
| PUT | `/admin/plans/:id` | Full plan | `Plan` | 200 |

---

## Système

| Méthode | Endpoint | Auth | Réponse |
|---|---|---|---|
| GET | `/healthz` | — | `{ status: 'ok', version: 'sha-abc', uptime: 12345 }` |
| GET | `/docs` | — | Swagger UI (dev/staging uniquement) |

---

## Pagination (convention)

Query params : `?page=1&limit=20`

Réponse :
```json
{
  "items": [...],
  "total": 142,
  "page": 1,
  "limit": 20
}
```

`page` commence à **1** (pas 0). `limit` max = 100.
