# Variables d'environnement — Référence complète

> Source de vérité unique. Chaque variable utilisée dans le projet DOIT être listée ici. Toute variable ajoutée dans le code est ajoutée ici **dans le même commit**.

---

## Convention

- **Nommage** : `SCREAMING_SNAKE_CASE`
- **Frontend Vite** : préfixe `VITE_` obligatoire pour exposer au browser (jamais de secret avec ce préfixe)
- **Fichiers** : `.env` (dev local), `.env.staging`, `.env.prod` (VPS, chmod 600)
- **Gestion secrets** : `openssl rand -hex 64` pour JWT/encryption, `openssl rand -base64 32` pour TOKEN_ENCRYPTION_KEY
- **Validation au boot** : Zod schema sur `process.env` (cf. `apps/api/src/config/env.schema.ts`)

---

## Général

| Variable | Requis | Défaut | Description |
|---|---|---|---|
| `NODE_ENV` | ✅ | `development` | `development` / `staging` / `production` |
| `LOG_LEVEL` | — | `info` | `debug` / `info` / `warn` / `error` |
| `PORT` | — | `3000` | Port d'écoute de l'API NestJS |
| `COOKIE_DOMAIN` | ✅ prod | — | Domaine cookie refresh (`.adforge.com` en prod) |
| `CORS_ORIGINS` | ✅ prod | `http://localhost:5173` | Origines CORS séparées par virgule |

---

## Base de données

| Variable | Requis | Défaut | Description |
|---|---|---|---|
| `DATABASE_URL` | ✅ | — | `postgresql://user:pass@host:5432/db` |
| `DATABASE_POOL_MIN` | — | `2` | Connexions pool minimum |
| `DATABASE_POOL_MAX` | — | `10` (dev) / `20` (prod) | Connexions pool maximum |

---

## Redis

| Variable | Requis | Défaut | Description |
|---|---|---|---|
| `REDIS_URL` | ✅ | — | `redis://:password@host:6379` |

---

## Authentification & Sécurité

| Variable | Requis | Défaut | Description | Sensible |
|---|---|---|---|---|
| `JWT_ACCESS_SECRET` | ✅ | — | Secret HMAC SHA-256 pour access token (≥ 64 hex) | 🔒 |
| `JWT_REFRESH_SECRET` | ✅ | — | Secret HMAC SHA-256 pour refresh token (≥ 64 hex) | 🔒 |
| `JWT_ACCESS_TTL` | — | `15m` | Durée access token (ms ou format `15m`) |  |
| `JWT_REFRESH_TTL` | — | `30d` | Durée refresh token |  |
| `TOKEN_ENCRYPTION_KEY` | ✅ | — | Clé AES-256-GCM pour chiffrer tokens tiers en DB (32 bytes base64) | 🔒 |
| `BCRYPT_ROUNDS` | — | `12` | Rounds bcrypt (12 min en prod) |  |

**Génération** :
```bash
openssl rand -hex 64    # JWT_ACCESS_SECRET, JWT_REFRESH_SECRET
openssl rand -base64 32 # TOKEN_ENCRYPTION_KEY
```

---

## Email (Nodemailer)

| Variable | Requis | Défaut | Description | Sensible |
|---|---|---|---|---|
| `SMTP_HOST` | ✅ | — | `localhost` (Mailhog dev) / `smtp-relay.brevo.com` (prod) |  |
| `SMTP_PORT` | — | `1025` (dev) / `587` (prod) | Port SMTP |  |
| `SMTP_USER` | — | — | Username SMTP | 🔒 |
| `SMTP_PASS` | — | — | Password SMTP | 🔒 |
| `SMTP_FROM` | ✅ | — | `AdForge <noreply@adforge.com>` |  |
| `SMTP_SECURE` | — | `false` | `true` pour TLS direct (port 465) |  |

---

## Higgsfield (vidéo IA)

| Variable | Requis | Défaut | Description | Sensible |
|---|---|---|---|---|
| `HIGGSFIELD_API_KEY` | ✅ | — | Clé API Higgsfield | 🔒 |
| `HIGGSFIELD_API_URL` | — | `https://api.higgsfield.ai` | URL base (override pour tests) |  |
| `HIGGSFIELD_POLL_INTERVAL_MS` | — | `10000` | Intervalle polling job status (ms) |  |
| `HIGGSFIELD_POLL_MAX_ATTEMPTS` | — | `60` | Max tentatives (10s × 60 = 10 min timeout) |  |
| `USE_FAKE_VIDEO_ADAPTER` | — | `false` | `true` → utilise FakeVideoAdapter (dev) |  |

---

## OpenRouter (LLM)

| Variable | Requis | Défaut | Description | Sensible |
|---|---|---|---|---|
| `OPENROUTER_API_KEY` | ✅ | — | Clé API OpenRouter | 🔒 |
| `OPENROUTER_BASE_URL` | — | `https://openrouter.ai/api/v1` | URL base |  |
| `LLM_BOT_MODEL` | — | `anthropic/claude-sonnet-4` | Modèle pour le bot WhatsApp |  |
| `LLM_CAPTION_MODEL` | — | `anthropic/claude-haiku-4` | Modèle pour génération captions |  |
| `LLM_EMBEDDING_MODEL` | — | `openai/text-embedding-3-small` | Modèle embeddings RAG |  |
| `USE_FAKE_LLM_ADAPTER` | — | `false` | `true` → réponses canned (dev) |  |

---

## Whisper (transcription audio)

| Variable | Requis | Défaut | Description | Sensible |
|---|---|---|---|---|
| `WHISPER_API_URL` | — | `https://api.openai.com/v1/audio/transcriptions` | URL Whisper |  |
| `WHISPER_API_KEY` | ✅ | — | Clé OpenAI (ou dedicated Whisper) | 🔒 |

---

## TTS (Text-to-Speech)

| Variable | Requis | Défaut | Description | Sensible |
|---|---|---|---|---|
| `TTS_PROVIDER` | — | `openai` | `openai` ou `elevenlabs` |  |
| `TTS_OPENAI_API_KEY` | — | — | Clé OpenAI pour TTS | 🔒 |
| `TTS_ELEVENLABS_API_KEY` | — | — | Clé ElevenLabs (premium) | 🔒 |
| `TTS_DEFAULT_VOICE` | — | `nova` | Voix par défaut (OpenAI: nova/alloy/echo/fable/onyx/shimmer) |  |

---

## Meta Graph (Instagram + Facebook)

| Variable | Requis | Défaut | Description | Sensible |
|---|---|---|---|---|
| `META_APP_ID` | ✅ | — | App ID Facebook Developer |  |
| `META_APP_SECRET` | ✅ | — | App Secret | 🔒 |
| `META_WEBHOOK_VERIFY_TOKEN` | ✅ | — | Token de vérification webhooks Meta | 🔒 |
| `META_GRAPH_VERSION` | — | `v20.0` | Version Graph API |  |
| `USE_FAKE_SOCIAL_PUBLISHER` | — | `false` | `true` → skip publication (dev) |  |

---

## TikTok

| Variable | Requis | Défaut | Description | Sensible |
|---|---|---|---|---|
| `TIKTOK_CLIENT_KEY` | ✅ | — | Client key TikTok Developer |  |
| `TIKTOK_CLIENT_SECRET` | ✅ | — | Client secret | 🔒 |

---

## Stripe (paiement carte)

| Variable | Requis | Défaut | Description | Sensible |
|---|---|---|---|---|
| `STRIPE_SECRET_KEY` | ✅ | — | `sk_test_...` (dev) / `sk_live_...` (prod) | 🔒 |
| `STRIPE_PUBLISHABLE_KEY` | ✅ | — | `pk_test_...` / `pk_live_...` (exposé au frontend) |  |
| `STRIPE_WEBHOOK_SECRET` | ✅ | — | `whsec_...` webhook endpoint secret | 🔒 |
| `STRIPE_PRICING_TABLE_ID` | — | — | ID Pricing Table Stripe (si utilisé) |  |

---

## CinetPay (Mobile Money XAF)

| Variable | Requis | Défaut | Description | Sensible |
|---|---|---|---|---|
| `CINETPAY_API_KEY` | ✅ | — | Clé API CinetPay | 🔒 |
| `CINETPAY_SITE_ID` | ✅ | — | Site ID CinetPay |  |
| `CINETPAY_SECRET_KEY` | ✅ | — | Secret pour HMAC webhooks | 🔒 |
| `CINETPAY_NOTIFY_URL` | ✅ | — | URL callback webhook (`https://api.adforge.com/webhooks/cinetpay`) |  |
| `CINETPAY_RETURN_URL` | ✅ | — | URL retour post-paiement (`https://adforge.com/billing/callback`) |  |
| `USE_FAKE_BILLING_ADAPTER` | — | `false` | `true` → skip CinetPay (mais Stripe test mode reste actif) |  |

---

## WhatsApp / Baileys

| Variable | Requis | Défaut | Description |
|---|---|---|---|
| `WHATSAPP_MAX_SESSIONS_PER_WORKER` | — | `50` | Max sessions Baileys par worker |
| `WHATSAPP_MESSAGES_PER_HOUR_LIMIT` | — | `100` | Anti-ban : max messages sortants par session/heure |
| `WHATSAPP_TYPING_DELAY_MS` | — | `1500` | Simulation typing avant réponse (ms) |
| `USE_FAKE_WHATSAPP_ADAPTER` | — | `false` | `true` → FakeWhatsAppAdapter sans connexion réelle |

---

## Cloudflare R2 (S3-compatible storage)

| Variable | Requis | Défaut | Description | Sensible |
|---|---|---|---|---|
| `R2_ACCOUNT_ID` | ✅ | — | Cloudflare Account ID |  |
| `R2_ACCESS_KEY_ID` | ✅ | — | Access Key | 🔒 |
| `R2_SECRET_ACCESS_KEY` | ✅ | — | Secret Key | 🔒 |
| `R2_BUCKET_NAME` | ✅ | — | `adforge-media` (prod) / `adforge-staging-media` (staging) |  |
| `R2_PUBLIC_URL` | ✅ | — | `https://cdn.adforge.com` (custom domain) |  |
| `R2_ENDPOINT` | — | auto | `https://<account_id>.r2.cloudflarestorage.com` |  |
| `R2_PRESIGNED_URL_TTL` | — | `900` | TTL presigned upload URLs (secondes) |  |

---

## Monitoring

| Variable | Requis | Défaut | Description |
|---|---|---|---|
| `SENTRY_API_DSN` | ✅ prod | — | DSN Sentry pour l'API |
| `SENTRY_WEB_DSN` | ✅ prod | — | DSN Sentry pour le frontend (= `VITE_SENTRY_DSN`) |
| `SENTRY_WORKER_DSN` | ✅ prod | — | DSN Sentry pour les workers |
| `SENTRY_ENVIRONMENT` | — | `NODE_ENV` | Override environment Sentry |

---

## Frontend uniquement (préfixe `VITE_`)

| Variable | Requis | Défaut | Description |
|---|---|---|---|
| `VITE_API_URL` | ✅ | `http://localhost:3000` | URL base de l'API |
| `VITE_SENTRY_DSN` | — | — | DSN Sentry frontend |
| `VITE_STRIPE_PUBLISHABLE_KEY` | ✅ | — | Clé publique Stripe |

⚠️ **Jamais** de secret dans une variable `VITE_*` — elles sont injectées dans le bundle JS visible par tous.

---

## Toggles adapters (dev / simulation)

| Variable | Défaut | Effet |
|---|---|---|
| `USE_FAKE_VIDEO_ADAPTER` | `false` | Higgsfield → FakeVideoAdapter |
| `USE_FAKE_LLM_ADAPTER` | `false` | OpenRouter → FakeLLMAdapter |
| `USE_FAKE_WHATSAPP_ADAPTER` | `false` | Baileys → FakeWhatsAppAdapter |
| `USE_FAKE_SOCIAL_PUBLISHER` | `false` | Meta/TikTok → FakeSocialPublisher |
| `USE_FAKE_BILLING_ADAPTER` | `false` | CinetPay → FakeBillingAdapter (Stripe reste en test mode) |

En dev, mettre tous à `true` dans `.env` pour coder sans clés API.

---

## Docker Compose / infra

| Variable | Requis | Défaut | Description |
|---|---|---|---|
| `POSTGRES_DB` | ✅ | — | Nom de la DB PostgreSQL |
| `POSTGRES_USER` | ✅ | — | User PostgreSQL |
| `POSTGRES_PASSWORD` | ✅ | — | Password PostgreSQL |
| `REDIS_PASSWORD` | ✅ | — | Password Redis |
| `GITHUB_REPO` | ✅ | — | `tonpseudo/adforge` (pour GHCR image path) |
| `IMAGE_TAG` | — | `latest` | Tag d'image Docker (`sha-abc1234` en prod) |
| `LETSENCRYPT_EMAIL` | ✅ prod | — | Email pour Let's Encrypt |

---

## Validation au boot (NestJS)

```ts
// apps/api/src/config/env.schema.ts
import { z } from 'zod'

export const envSchema = z.object({
  NODE_ENV: z.enum(['development', 'staging', 'production']),
  PORT: z.coerce.number().default(3000),
  DATABASE_URL: z.string().url(),
  REDIS_URL: z.string().url(),
  JWT_ACCESS_SECRET: z.string().min(32),
  JWT_REFRESH_SECRET: z.string().min(32),
  TOKEN_ENCRYPTION_KEY: z.string().min(20),
  SMTP_HOST: z.string().min(1),
  SMTP_PORT: z.coerce.number().default(587),
  SMTP_FROM: z.string().min(1),
  HIGGSFIELD_API_KEY: z.string().min(1),
  OPENROUTER_API_KEY: z.string().min(1),
  STRIPE_SECRET_KEY: z.string().startsWith('sk_'),
  STRIPE_WEBHOOK_SECRET: z.string().startsWith('whsec_'),
  R2_BUCKET_NAME: z.string().min(1),
  R2_ACCESS_KEY_ID: z.string().min(1),
  R2_SECRET_ACCESS_KEY: z.string().min(1),
  // optionnels via .default() ou .optional()
  USE_FAKE_VIDEO_ADAPTER: z.string().transform(v => v === 'true').default('false'),
  USE_FAKE_LLM_ADAPTER: z.string().transform(v => v === 'true').default('false'),
  USE_FAKE_WHATSAPP_ADAPTER: z.string().transform(v => v === 'true').default('false'),
  USE_FAKE_SOCIAL_PUBLISHER: z.string().transform(v => v === 'true').default('false'),
})

export type Env = z.infer<typeof envSchema>
```

```ts
// apps/api/src/main.ts (au boot)
import { envSchema } from './config/env.schema'
const env = envSchema.parse(process.env)
// crash immédiat si variable manquante
```
