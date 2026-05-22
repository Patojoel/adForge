# 04 — Services externes & intégrations

> Liste exhaustive des services tiers utilisés par AdForge, avec **configuration de A à Z** pour chacun : pourquoi, comment créer le compte, où récupérer les clés, scopes nécessaires, webhooks, coûts.

---

## Sommaire

1. [Higgsfield (vidéo & image IA)](#1-higgsfield-vidéo--image-ia)
2. [OpenRouter (LLM unifié)](#2-openrouter-llm-unifié)
3. [OpenAI Whisper (transcription audio)](#3-openai-whisper-transcription-audio)
4. [OpenAI TTS / ElevenLabs (synthèse vocale)](#4-openai-tts--elevenlabs-synthèse-vocale)
5. [Meta Graph API (Facebook + Instagram)](#5-meta-graph-api-facebook--instagram)
6. [TikTok Content Posting API](#6-tiktok-content-posting-api)
7. [Stripe (paiements internationaux)](#7-stripe-paiements-internationaux)
8. [CinetPay (Mobile Money Afrique)](#8-cinetpay-mobile-money-afrique)
9. [Cloudflare R2 (storage médias)](#9-cloudflare-r2-storage-médias)
10. [Brevo / Resend (SMTP transactionnel)](#10-brevo--resend-smtp-transactionnel)
11. [Sentry (monitoring erreurs)](#11-sentry-monitoring-erreurs)
12. [UptimeRobot (uptime monitoring)](#12-uptimerobot-uptime-monitoring)
13. [Récap variables d'environnement](#13-récap-variables-denvironnement)

---

## 1. Higgsfield (vidéo & image IA)

### Rôle dans AdForge
Génération de toutes les vidéos commerciales et photos produit (Marketing Studio, Seedance, Kling, Veo, Soul Characters, Product Photoshoot).

### Création du compte
1. https://higgsfield.ai → S'inscrire (compte business recommandé)
2. Souscrire au plan **Higgsfield Pro** (~45 €/mois) — minimum pour MCP + API
3. Settings → API → **Generate API Key**

### Configuration
```env
HIGGSFIELD_API_KEY=hf_xxx
HIGGSFIELD_BASE_URL=https://api.higgsfield.ai/v1
```

### Architecture côté AdForge
- **Adapter** : `apps/api/src/modules/video/infrastructure/external/higgsfield.adapter.ts` implémente le port `VideoGenerationPort`
- **Worker** : `worker-higgsfield` poll les jobs toutes les 5s et met à jour la DB
- **Pricing dynamique** : chaque modèle a un `markupMultiplier` configurable dans la table `higgsfield_pricing` (admin/pricing UI)

### Modèles disponibles & coûts approximatifs
| Modèle | Type | Crédits approx | Markup AdForge suggéré |
|---|---|---|---|
| `seedance_2_0` | Vidéo 5s | 30 | × 1.4 |
| `kling3_0` | Vidéo 5s | 50 | × 1.5 |
| `kling-v2-5-turbo` | Vidéo rapide | 20 | × 1.4 |
| `veo-3-preview` | Vidéo premium | 80 | × 1.6 |
| `marketing_studio_ugc` | UGC complet | 100 | × 1.3 |
| `marketing_studio_unboxing` | Unboxing | 100 | × 1.3 |
| `product_photoshoot_*` | Photo produit | 5-15 | × 1.5 |
| `soul_train` | Train avatar | 200 | × 1.2 (one-shot) |

### Pre-flight cost check
Avant chaque génération, AdForge appelle l'API avec `get_cost: true` pour vérifier le coût exact et le déduire du quota.

```ts
// apps/api/src/modules/video/application/commands/generate-video.handler.ts
const { cost } = await this.higgsfieldPort.estimateCost(params)
const pricing = await this.pricingRepo.findByModel(params.model)
const adforgeCredits = Math.ceil(cost * pricing.markupMultiplier / 10000)

const balance = await this.creditsRepo.getBalance(workspaceId)
if (balance < adforgeCredits) {
  throw new InsufficientCreditsException({ required: adforgeCredits, available: balance })
}
```

### Webhooks
Higgsfield ne propose pas (encore) de webhooks. Le worker `worker-higgsfield` poll toutes les 5 secondes. Quand l'API supportera des webhooks, remplacer le polling.

### Documentation
- API REST : https://docs.higgsfield.ai
- MCP : `https://mcp.higgsfield.ai` (utilisable depuis Claude/Cursor)

---

## 2. OpenRouter (LLM unifié)

### Rôle dans AdForge
- Génération de captions, hooks, hashtags, scripts vidéo
- Conversations du **bot WhatsApp** (Claude, GPT-4, Gemini, Llama au choix)
- Résumés automatiques de conversations
- Génération de plans éditoriaux

### Pourquoi OpenRouter
- 1 seule clé API → 200+ modèles (Anthropic, OpenAI, Google, Meta, Mistral, Cohere…)
- Failover automatique entre fournisseurs
- Routing intelligent prix/latence
- Pas besoin de gérer N comptes fournisseurs

### Création du compte
1. https://openrouter.ai → Sign up
2. Settings → Credits → recharger (min 10 $)
3. Keys → **Create new key** → restreindre par cents max si besoin

### Configuration
```env
OPENROUTER_API_KEY=sk-or-v1-xxx
OPENROUTER_BASE_URL=https://openrouter.ai/api/v1
```

### Modèles recommandés par usage
| Usage | Modèle | Raison |
|---|---|---|
| Bot WhatsApp customer support | `anthropic/claude-sonnet-4` | Excellent en français, ton naturel |
| Génération captions FR/EN | `anthropic/claude-haiku-4.5` | Rapide, bon marché |
| Plans éditoriaux complexes | `anthropic/claude-opus-4.7` | Raisonnement long |
| Résumé conversations | `openai/gpt-4o-mini` | Coût/qualité optimal |
| Génération prompt vidéo | `anthropic/claude-haiku-4.5` | Concis et structuré |
| Embeddings (RAG produit) | `openai/text-embedding-3-small` | Standard, peu cher |

### Configurabilité par workspace
Settings → Bot WhatsApp → Modèle (dropdown). Override par le super admin via `admin/config`.

### Compatibilité API
OpenRouter est compatible OpenAI SDK. On utilise `openai` npm package avec `baseURL`.

```ts
// apps/api/src/core/llm/openrouter.adapter.ts
import OpenAI from 'openai'
import { Injectable } from '@nestjs/common'

@Injectable()
export class OpenRouterAdapter implements LLMPort {
  private readonly client: OpenAI

  constructor() {
    this.client = new OpenAI({
      apiKey: process.env.OPENROUTER_API_KEY,
      baseURL: process.env.OPENROUTER_BASE_URL,
      defaultHeaders: {
        'HTTP-Referer': 'https://adforge.com',
        'X-Title': 'AdForge',
      },
    })
  }

  async chat(params: ChatParams): Promise<ChatResult> {
    const completion = await this.client.chat.completions.create({
      model: params.model,
      messages: params.messages,
      max_tokens: params.maxTokens,
      temperature: params.temperature,
    })
    return {
      content: completion.choices[0].message.content ?? '',
      tokensUsed: completion.usage?.total_tokens ?? 0,
      costUsd: this.computeCost(completion.usage, params.model),
    }
  }
}
```

### Coûts (ordre de grandeur)
- Claude Sonnet 4 : ~3 $/M input, ~15 $/M output
- GPT-4o-mini : ~0,15 $/M input, ~0,60 $/M output
- 1 000 conversations bot moyennes ≈ 5-10 $

---

## 3. OpenAI Whisper (transcription audio)

### Rôle dans AdForge
Transcription des messages audio WhatsApp entrants → texte → injection dans le contexte du bot.

### Création du compte
1. https://platform.openai.com
2. Billing → ajouter une carte
3. API Keys → **Create new secret key** (limiter au scope `audio.transcriptions` si projet dédié)

### Configuration
```env
OPENAI_API_KEY=sk-xxx
```

### Endpoint utilisé
- Modèle : `whisper-1`
- Coût : ~0,006 $/min → un message audio de 30s ≈ 0,003 $

### Adapter port

```ts
// apps/worker-whatsapp/src/core/ai/transcription.port.ts
export interface AudioTranscriptionPort {
  transcribe(audioBuffer: Buffer, mimeType: string, language?: string): Promise<{
    text: string
    language: string
  }>
}

// apps/worker-whatsapp/src/core/ai/whisper.adapter.ts
import OpenAI from 'openai'
import { toFile } from 'openai/uploads'

export class OpenAIWhisperAdapter implements AudioTranscriptionPort {
  constructor(private readonly client = new OpenAI({ apiKey: process.env.OPENAI_API_KEY })) {}

  async transcribe(buffer: Buffer, mimeType: string, language?: string) {
    const ext = mimeType.split('/')[1] ?? 'ogg'
    const file = await toFile(buffer, `audio.${ext}`)
    const result = await this.client.audio.transcriptions.create({
      file,
      model: 'whisper-1',
      language,
      response_format: 'verbose_json',
    })
    return { text: result.text, language: result.language ?? 'fr' }
  }
}
```

### Alternative
Deepgram (~0,004 $/min, plus rapide) si volume très élevé. Le port reste identique, on remplace l'adapter.

---

## 4. OpenAI TTS / ElevenLabs (synthèse vocale)

### Rôle dans AdForge
Le bot WhatsApp peut **répondre en vocal** (option par workspace).

### OpenAI TTS (par défaut)
- Modèle : `tts-1` ou `tts-1-hd`
- Voix : `alloy`, `echo`, `fable`, `onyx`, `nova`, `shimmer`
- Coût : ~15 $/M caractères (≈ 0,015 $ par message vocal)

```ts
const audio = await openai.audio.speech.create({
  model: 'tts-1',
  voice: 'nova',
  input: response,
  response_format: 'opus',   // best pour WhatsApp voice notes
})
const buffer = Buffer.from(await audio.arrayBuffer())
await this.whatsapp.sendAudio(jid, buffer)
```

### ElevenLabs (premium, voix clonées)
1. https://elevenlabs.io → Starter ($5/mois, 30k chars)
2. Profile → API Key
3. (Optionnel) Voice Lab → cloner une voix d'avatar de marque

```env
ELEVENLABS_API_KEY=xxx
ELEVENLABS_VOICE_ID=xxx
```

### Choix au niveau workspace
Settings → Bot WhatsApp → Voix : "Standard (OpenAI)" / "Premium (ElevenLabs)" / "Désactivée"

---

## 5. Meta Graph API (Facebook + Instagram)

### Rôle dans AdForge
Publication automatique sur **Facebook Pages** et **Instagram Business** (posts, reels, stories, carrousels).

### 5.1 Création de l'app Meta

1. https://developers.facebook.com
2. **My Apps** → **Create App**
3. Type : **Business**
4. Nom : "AdForge Production"

### 5.2 Produits à ajouter

- **Facebook Login for Business** (OAuth)
- **Instagram Graph API**
- **Pages API**

### 5.3 Permissions à demander (App Review)

| Permission | Usage |
|---|---|
| `pages_show_list` | Lister les Pages FB de l'utilisateur |
| `pages_read_engagement` | Insights de Pages |
| `pages_manage_posts` | Publier sur Pages FB |
| `pages_manage_metadata` | Webhooks Pages |
| `instagram_basic` | Lister comptes IG Business |
| `instagram_content_publish` | Publier sur IG |
| `instagram_manage_insights` | Stats IG |
| `business_management` | Multi-Pages management |

⚠️ Ces permissions exigent **App Review** par Meta (1-4 semaines). Préparer :
- Vidéo démo (Loom 2-3 min) montrant le flow d'utilisation
- Politique de confidentialité publiée (`https://adforge.com/privacy`)
- Conditions d'utilisation (`https://adforge.com/terms`)
- URL de suppression de compte (`https://adforge.com/data-deletion`)

### 5.4 OAuth Redirect URI

Settings → Basic → App Domains : `adforge.com`
Facebook Login → Settings → Valid OAuth Redirect URIs :
```
https://api.adforge.com/oauth/meta/callback
```

### 5.5 Webhooks

Webhooks → **Pages**, **Instagram** :
- Callback URL : `https://api.adforge.com/webhooks/meta`
- Verify Token : string aléatoire → `META_WEBHOOK_VERIFY_TOKEN`
- Subscriptions :
  - `feed`, `mention`, `videos` pour Pages
  - `comments`, `mentions`, `story_insights` pour Instagram

### 5.6 Configuration
```env
META_APP_ID=xxx
META_APP_SECRET=xxx
META_WEBHOOK_VERIFY_TOKEN=xxx
META_GRAPH_VERSION=v21.0
META_REDIRECT_URI=https://api.adforge.com/oauth/meta/callback
```

### 5.7 Token de longue durée

Quand un user connecte sa Page :
1. Reçoit `short_lived_user_token` (1h)
2. Backend l'échange contre `long_lived_user_token` (60 jours) via `/oauth/access_token?grant_type=fb_exchange_token`
3. Récupère `page_access_token` (hérite de la durée du long-lived user token)
4. **Stocke chiffré (AES-256-GCM)** dans `social_accounts.access_token`
5. Cron de rafraîchissement à J-7 avant expiration

### 5.8 Flow de publication

#### Instagram (2 étapes)
```
POST /{ig-user-id}/media
  ?caption=...&media_type=REELS&video_url=https://cdn.adforge.com/...
→ { id: <container-id> }

[poll status jusqu'à FINISHED — max 5 min]

POST /{ig-user-id}/media_publish
  ?creation_id=<container-id>
→ { id: <ig-media-id> }
```

#### Facebook (1 étape)
```
POST /{page-id}/videos
  ?file_url=...&description=...&access_token=<page_access_token>
→ { id: <fb-post-id> }
```

### 5.9 Limites importantes
- Max 50 posts par jour par compte IG Business
- Vidéos : 1080×1920 max (reels), 60s pour reels classiques, 90s pour reels avancés
- Backoff sur 4xx → retry exponentiel BullMQ

---

## 6. TikTok Content Posting API

### Rôle dans AdForge
Publier des vidéos sur TikTok depuis le calendrier éditorial.

### 6.1 Création de l'app

1. https://developers.tiktok.com
2. **Manage apps** → **Connect an app**
3. Type : "Sandbox" pour dev, "Production" après audit
4. Renseigner :
   - Category : Content Creation Tools
   - Privacy Policy : `https://adforge.com/privacy`
   - Terms : `https://adforge.com/terms`

### 6.2 Produits à ajouter

- **Login Kit** (OAuth)
- **Content Posting API**

### 6.3 Scopes nécessaires

```
user.info.basic
user.info.profile
video.upload
video.publish
```

### 6.4 Redirect URI

```
https://api.adforge.com/oauth/tiktok/callback
```

### 6.5 Configuration
```env
TIKTOK_CLIENT_KEY=xxx
TIKTOK_CLIENT_SECRET=xxx
TIKTOK_REDIRECT_URI=https://api.adforge.com/oauth/tiktok/callback
```

### 6.6 Flow de publication

```
1. Initialize upload:
   POST /v2/post/publish/inbox/video/init/
   → { publish_id, upload_url }

2. Upload video chunks (PUT upload_url):
   PUT <upload_url>
   Headers: Content-Range, Content-Length
   Body: video bytes

3. Status polling:
   POST /v2/post/publish/status/fetch/
   { publish_id }
   → status: PROCESSING_UPLOAD | SEND_TO_USER_INBOX | FAILED
```

Par défaut, TikTok publie dans l'**inbox** de l'utilisateur (validation manuelle requise depuis l'app mobile).

### 6.7 Demande Direct Post

Une fois l'app validée en production, demander **explicitement** le scope `video.publish` pour le **Direct Post** (publication automatique sans confirmation user).

---

## 7. Stripe (paiements internationaux)

### Rôle dans AdForge
Abonnements mensuels/annuels + paiements à l'usage (crédits Higgsfield overage) pour les clients hors zone CinetPay.

### 7.1 Création du compte

1. https://dashboard.stripe.com/register
2. KYC business : SIREN/RCCM ou équivalent, RIB
3. Mode **Live** activé après vérification

### 7.2 Configuration des produits

Dashboard → Products → **Add product** pour chaque plan :
- AdForge Starter
- AdForge Pro
- AdForge Business

Chacun avec 2 prix : monthly et yearly (-20%).

### 7.3 Webhooks

Dashboard → Developers → Webhooks → **Add endpoint** :
- URL : `https://api.adforge.com/webhooks/stripe`
- Events à écouter :
  - `customer.subscription.created`
  - `customer.subscription.updated`
  - `customer.subscription.deleted`
  - `invoice.payment_succeeded`
  - `invoice.payment_failed`
  - `checkout.session.completed`
  - `customer.created`
  - `customer.updated`

Copier le **Signing secret** (`whsec_...`) → `STRIPE_WEBHOOK_SECRET`.

```env
STRIPE_SECRET_KEY=sk_live_xxx
STRIPE_PUBLISHABLE_KEY=pk_live_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx
```

Les `priceId` de chaque plan sont stockés **en base** dans la table `plans` (modifiables par le super admin), pas en variables d'env.

### 7.4 Vérification de signature webhook (NestJS)

```ts
// apps/api/src/main.ts
const app = await NestFactory.create(AppModule, { rawBody: true })
```

```ts
// apps/api/src/modules/billing/infrastructure/webhooks/stripe.controller.ts
@Controller('webhooks/stripe')
export class StripeWebhookController {
  constructor(private readonly stripeService: StripeService) {}

  @Post()
  @HttpCode(200)
  async handle(@Req() req: RawBodyRequest<Request>, @Headers('stripe-signature') sig: string) {
    const event = this.stripeService.constructEvent(req.rawBody!, sig)
    await this.stripeService.handleEvent(event)
    return { received: true }
  }
}
```

### 7.5 Customer Portal

Settings → Billing → Customer portal → ON.

```ts
const session = await stripe.billingPortal.sessions.create({
  customer: workspace.stripeCustomerId,
  return_url: 'https://adforge.com/billing',
})
return { url: session.url }
```

### 7.6 Stripe Tax

Activer **Stripe Tax** pour gérer auto la TVA UE/UK/US. Renseigner ton numéro de TVA intracommunautaire si applicable.

---

## 8. CinetPay (Mobile Money Afrique)

### Rôle dans AdForge
Permet aux clients d'Afrique francophone de payer via :
- Orange Money, MTN Mobile Money, Moov Money, Wave
- Cartes bancaires locales (Visa, Mastercard)

Couverture : Cameroun, Côte d'Ivoire, Sénégal, Mali, Togo, Burkina Faso, Bénin, Niger, Guinée.

### 8.1 Création du compte

1. https://cinetpay.com → Inscription
2. KYC (RCCM, NIU, RIB) — validation manuelle 2-5 jours ouvrés
3. Compte activé → accès au dashboard

### 8.2 Configuration

Dashboard → Mon compte → Intégrations → **Récupérer mes clés** :

```env
CINETPAY_API_KEY=xxx
CINETPAY_SITE_ID=xxx
CINETPAY_SECRET_KEY=xxx     # HMAC webhook
CINETPAY_BASE_URL=https://api-checkout.cinetpay.com/v2
CINETPAY_NOTIFY_URL=https://api.adforge.com/webhooks/cinetpay
CINETPAY_RETURN_URL=https://adforge.com/billing/success
```

### 8.3 Flow de paiement

```
1. Backend → POST /payment (CinetPay)
   {
     apikey, site_id,
     transaction_id: "ADF_<workspace_id>_<timestamp>",
     amount, currency: "XAF",
     description, return_url, notify_url,
     customer_name, customer_email, customer_phone,
     channels: "MOBILE_MONEY,CREDIT_CARD"
   }
   → { payment_url, payment_token }

2. Frontend redirect vers payment_url
3. Client paie via Orange Money / MTN / Carte
4. CinetPay redirect → return_url avec transaction_id
5. CinetPay POST → notify_url (webhook signé)

6. Backend webhook vérifie HMAC + check status :
   POST /payment/check (CinetPay)
   { apikey, site_id, transaction_id }
   → { code: "00", message: "OPERATION_SUCCES", data: {...} }

7. Si SUCCESS → activer l'abonnement / créditer
```

### 8.4 Vérification signature webhook

```ts
import crypto from 'node:crypto'

function verifyCinetpaySignature(rawBody: string, signature: string, secret: string): boolean {
  const expected = crypto.createHmac('sha256', secret).update(rawBody).digest('hex')
  if (expected.length !== signature.length) return false
  return crypto.timingSafeEqual(Buffer.from(expected), Buffer.from(signature))
}
```

### 8.5 Récurrence (abonnements)

CinetPay **ne gère pas nativement** les abonnements mensuels comme Stripe. Stratégie AdForge :

1. Premier paiement = checkout standard
2. Cron quotidien : pour chaque `subscription` proche d'expiration (J-3), envoyer email + SMS WhatsApp avec lien de paiement pré-rempli
3. Si paiement non reçu à J0 → status `past_due`
4. Si toujours rien à J+7 → status `canceled`

### 8.6 Devise

Devise principale : **XAF** (Franc CFA, Cameroun/Centre). Prix locaux fixés par le super admin dans la table `plans` (champs `priceMonthlyCents` et `currency`).

---

## 9. Cloudflare R2 (storage médias)

### Rôle dans AdForge
Stockage de tous les médias : images produits, vidéos générées Higgsfield, audios WhatsApp, factures PDF, logos workspaces. Compatible S3, **égress gratuit**.

### 9.1 Création

1. https://dash.cloudflare.com → R2 → **Create bucket**
2. Nom : `adforge-media`
3. Location : Automatic (multi-region)

### 9.2 Custom domain (CDN)

R2 → Bucket → Settings → **Custom Domains** → Add `cdn.adforge.com`.

Configurer le DNS Cloudflare :
- CNAME `cdn` → `public.r2.dev` (automatique)

### 9.3 Clé API S3-compatible

R2 → Manage API Tokens → **Create API Token** :
- Permissions : `Object Read & Write` sur le bucket `adforge-media`
- Copier `Access Key ID` et `Secret Access Key`

```env
R2_ACCOUNT_ID=xxx
R2_ACCESS_KEY_ID=xxx
R2_SECRET_ACCESS_KEY=xxx
R2_BUCKET=adforge-media
R2_PUBLIC_URL=https://cdn.adforge.com
R2_ENDPOINT=https://${R2_ACCOUNT_ID}.r2.cloudflarestorage.com
```

### 9.4 Adapter Storage

```ts
// apps/api/src/core/storage/storage.port.ts
export interface StoragePort {
  upload(key: string, body: Buffer | Readable, contentType: string): Promise<{ url: string }>
  getSignedUploadUrl(key: string, contentType: string, expiresInSeconds?: number): Promise<{ url: string; publicUrl: string }>
  delete(key: string): Promise<void>
  exists(key: string): Promise<boolean>
}

// apps/api/src/core/storage/r2.adapter.ts
import { S3Client, PutObjectCommand, DeleteObjectCommand, HeadObjectCommand } from '@aws-sdk/client-s3'
import { getSignedUrl } from '@aws-sdk/s3-request-presigner'

@Injectable()
export class R2StorageAdapter implements StoragePort {
  private readonly s3: S3Client
  private readonly bucket = process.env.R2_BUCKET!
  private readonly publicBase = process.env.R2_PUBLIC_URL!

  constructor() {
    this.s3 = new S3Client({
      region: 'auto',
      endpoint: process.env.R2_ENDPOINT,
      credentials: {
        accessKeyId: process.env.R2_ACCESS_KEY_ID!,
        secretAccessKey: process.env.R2_SECRET_ACCESS_KEY!,
      },
    })
  }

  async upload(key: string, body: Buffer, contentType: string) {
    await this.s3.send(new PutObjectCommand({
      Bucket: this.bucket, Key: key, Body: body, ContentType: contentType,
      CacheControl: 'public, max-age=31536000, immutable',
    }))
    return { url: `${this.publicBase}/${key}` }
  }

  async getSignedUploadUrl(key: string, contentType: string, expiresInSeconds = 600) {
    const cmd = new PutObjectCommand({ Bucket: this.bucket, Key: key, ContentType: contentType })
    const url = await getSignedUrl(this.s3, cmd, { expiresIn: expiresInSeconds })
    return { url, publicUrl: `${this.publicBase}/${key}` }
  }

  async delete(key: string) {
    await this.s3.send(new DeleteObjectCommand({ Bucket: this.bucket, Key: key }))
  }

  async exists(key: string): Promise<boolean> {
    try { await this.s3.send(new HeadObjectCommand({ Bucket: this.bucket, Key: key })); return true }
    catch { return false }
  }
}
```

### 9.5 Convention de nommage

```
adforge-media/
├── workspaces/<workspace_id>/
│   ├── logo.png
│   ├── brand-kit/
│   ├── products/<product_id>/<image_id>.webp
│   ├── videos/<job_id>.mp4
│   ├── whatsapp/<session_id>/<message_id>.ogg
│   └── invoices/<invoice_id>.pdf
└── system/
    └── email-attachments/
```

### 9.6 Coûts
- Storage : 0,015 $/GB/mois → 50 GB ≈ 0,75 $/mois
- Operations classe A (write) : 4,50 $/M
- **Egress : gratuit** (différenciateur clé vs AWS S3)

---

## 10. Brevo / Resend (SMTP transactionnel)

### 10.1 Brevo (recommandé, free tier généreux)

1. https://www.brevo.com → Inscription gratuite
2. **300 emails/jour gratuit** (largement suffisant pour MVP)
3. Senders & IP → Add a sender → vérifier `no-reply@adforge.com`
4. SMTP & API → SMTP → récupérer les identifiants

```env
SMTP_HOST=smtp-relay.brevo.com
SMTP_PORT=587
SMTP_USER=xxx
SMTP_PASS=xxx
SMTP_FROM=AdForge <no-reply@adforge.com>
```

### 10.2 Configuration DNS (SPF + DKIM + DMARC)

Chez ton registrar :
```
TXT  @           "v=spf1 include:spf.brevo.com -all"
TXT  brevo._domainkey  "<value fournie par Brevo>"
TXT  _dmarc      "v=DMARC1; p=quarantine; rua=mailto:dmarc@adforge.com"
```

### 10.3 Module Nodemailer NestJS

```ts
// apps/api/src/core/mail/mail.service.ts
import { Injectable, OnModuleInit } from '@nestjs/common'
import nodemailer, { Transporter } from 'nodemailer'

@Injectable()
export class MailService implements OnModuleInit {
  private transporter!: Transporter

  onModuleInit() {
    this.transporter = nodemailer.createTransport({
      host: process.env.SMTP_HOST,
      port: Number(process.env.SMTP_PORT),
      secure: false,    // STARTTLS
      auth: { user: process.env.SMTP_USER!, pass: process.env.SMTP_PASS! },
    })
  }

  async send(params: { to: string; subject: string; html: string; text?: string }) {
    return this.transporter.sendMail({
      from: process.env.SMTP_FROM,
      to: params.to,
      subject: params.subject,
      html: params.html,
      text: params.text,
    })
  }
}
```

### 10.4 Templates MJML

Stocker les templates dans `apps/api/src/core/mail/templates/*.mjml`, compiler en HTML à la volée avec `mjml`.

### 10.5 Alternative : Resend

Si tu préfères une UX plus moderne (~3 000 emails/mois gratuit) :
1. https://resend.com
2. API Key
3. SDK officiel `resend` npm

Le port `MailPort` reste identique, on change l'adapter.

---

## 11. Sentry (monitoring erreurs)

### Rôle
Capture des exceptions backend, frontend, workers. Stack trace, breadcrumbs, user context.

### Création
1. https://sentry.io → Sign up (free tier : 5k events/mois)
2. Create Project → **JavaScript / Node** pour backend, **React** pour frontend
3. Récupérer le DSN

```env
SENTRY_DSN_API=https://xxx@sentry.io/xxx
SENTRY_DSN_WEB=https://xxx@sentry.io/yyy
SENTRY_DSN_WORKER=https://xxx@sentry.io/zzz
```

### Intégration NestJS

```ts
// apps/api/src/main.ts
import * as Sentry from '@sentry/node'
import { ProfilingIntegration } from '@sentry/profiling-node'

Sentry.init({
  dsn: process.env.SENTRY_DSN_API,
  environment: process.env.NODE_ENV,
  integrations: [new ProfilingIntegration()],
  tracesSampleRate: 0.1,
  profilesSampleRate: 0.1,
})

// Global exception filter
app.useGlobalFilters(new SentryExceptionFilter())
```

### Intégration React

```tsx
// apps/web/src/main.tsx
import * as Sentry from '@sentry/react'

Sentry.init({
  dsn: import.meta.env.VITE_SENTRY_DSN,
  environment: import.meta.env.MODE,
  integrations: [Sentry.browserTracingIntegration(), Sentry.replayIntegration()],
  tracesSampleRate: 0.1,
  replaysSessionSampleRate: 0.1,
  replaysOnErrorSampleRate: 1.0,
})
```

---

## 12. UptimeRobot (uptime monitoring)

### Création
1. https://uptimerobot.com → Sign up (free : 50 monitors, ping toutes les 5 min)
2. Add New Monitor → HTTPS :
   - `https://adforge.com` (frontend)
   - `https://api.adforge.com/healthz` (backend)
   - `https://traefik.adforge.com` (proxy)

### Alertes
Configurer :
- Email
- WhatsApp (via webhook → ton propre numéro)
- Slack / Discord (channel `#ops`)

---

## 13. Récap variables d'environnement

| Variable | Service | Obtention | Critique |
|---|---|---|---|
| `HIGGSFIELD_API_KEY` | Higgsfield | Dashboard → API | ⚠️ Coût |
| `OPENROUTER_API_KEY` | OpenRouter | Settings → Keys | ⚠️ Coût |
| `OPENAI_API_KEY` | OpenAI | platform.openai.com | ⚠️ Coût |
| `ELEVENLABS_API_KEY` | ElevenLabs | Profile → API | Optionnel |
| `META_APP_ID` / `META_APP_SECRET` | Meta | developers.facebook.com | Public + Secret |
| `META_WEBHOOK_VERIFY_TOKEN` | Meta | Random (généré) | Secret |
| `TIKTOK_CLIENT_KEY` / `TIKTOK_CLIENT_SECRET` | TikTok | developers.tiktok.com | Public + Secret |
| `STRIPE_SECRET_KEY` | Stripe | Dashboard → API keys | ⚠️ Secret strict |
| `STRIPE_WEBHOOK_SECRET` | Stripe | Webhooks → Endpoint | Secret |
| `CINETPAY_API_KEY` / `CINETPAY_SITE_ID` / `CINETPAY_SECRET_KEY` | CinetPay | Mon compte → Intégrations | Secret |
| `R2_ACCESS_KEY_ID` / `R2_SECRET_ACCESS_KEY` | Cloudflare | R2 → API Tokens | Secret |
| `SMTP_USER` / `SMTP_PASS` | Brevo | SMTP & API | Secret |
| `SENTRY_DSN_*` | Sentry | Project Settings → Client Keys | Public (DSN) |
| `JWT_ACCESS_SECRET` / `JWT_REFRESH_SECRET` | Interne | `openssl rand -hex 64` | ⚠️ Secret max |
| `TOKEN_ENCRYPTION_KEY` | Interne | `openssl rand -base64 32` | ⚠️ Secret max |
| `POSTGRES_PASSWORD` / `REDIS_PASSWORD` | Interne | `openssl rand -base64 32` | ⚠️ Secret max |
