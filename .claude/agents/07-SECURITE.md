# 07 — Sécurité : du plus simple au plus complexe

> Cheminement progressif de la sécurité, niveau par niveau. Chaque niveau **valide tout ce qui précède** et ajoute une couche. À mettre en place dans l'ordre — ne pas sauter de niveau.

---

## Sommaire

- [Niveau 1 — HTTPS partout & secrets en env](#niveau-1--https-partout--secrets-en-env)
- [Niveau 2 — Authentification robuste](#niveau-2--authentification-robuste)
- [Niveau 3 — Validation stricte des entrées](#niveau-3--validation-stricte-des-entrées)
- [Niveau 4 — Rate limiting & brute-force protection](#niveau-4--rate-limiting--brute-force-protection)
- [Niveau 5 — RBAC + ABAC strict](#niveau-5--rbac--abac-strict)
- [Niveau 6 — Isolation multi-tenant](#niveau-6--isolation-multi-tenant)
- [Niveau 7 — Chiffrement des données sensibles](#niveau-7--chiffrement-des-données-sensibles)
- [Niveau 8 — Audit logs & traçabilité](#niveau-8--audit-logs--traçabilité)
- [Niveau 9 — Webhooks signés](#niveau-9--webhooks-signés)
- [Niveau 10 — Sécurité frontend (CSP, XSS, CSRF)](#niveau-10--sécurité-frontend-csp-xss-csrf)
- [Niveau 11 — Secrets management avancé](#niveau-11--secrets-management-avancé)
- [Niveau 12 — WAF / DDoS / observabilité sécurité](#niveau-12--waf--ddos--observabilité-sécurité)
- [Niveau 13 — RGPD / conformité](#niveau-13--rgpd--conformité)
- [Niveau 14 — Cap vers SOC 2 / ISO 27001](#niveau-14--cap-vers-soc-2--iso-27001)
- [Checklist par déploiement](#checklist-par-déploiement)

---

## Niveau 1 — HTTPS partout & secrets en env

### Le minimum vital

- [ ] **HTTPS forcé** sur tous les sous-domaines (Traefik + Let's Encrypt) → cf. **03-VPS-DOCKER-DEPLOIEMENT.md § 9**
- [ ] HTTP → HTTPS redirect automatique
- [ ] HSTS header : `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`
- [ ] Tous les secrets **hors du code** → fichier `.env.prod` chmod 600
- [ ] `.env*` listés dans `.gitignore`
- [ ] Pre-commit hook (`gitleaks`, `trufflehog`) pour bloquer les commits avec secrets
- [ ] Rotation prévue : tous les 90 jours pour les secrets critiques

### HSTS via Traefik

```yaml
labels:
  - traefik.http.middlewares.security-headers.headers.stsSeconds=63072000
  - traefik.http.middlewares.security-headers.headers.stsIncludeSubdomains=true
  - traefik.http.middlewares.security-headers.headers.stsPreload=true
  - traefik.http.middlewares.security-headers.headers.contentTypeNosniff=true
  - traefik.http.middlewares.security-headers.headers.browserXssFilter=true
  - traefik.http.middlewares.security-headers.headers.frameDeny=true
  - traefik.http.middlewares.security-headers.headers.referrerPolicy=strict-origin-when-cross-origin
  - traefik.http.routers.web.middlewares=security-headers,www-redirect
```

### Pre-commit hook

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.0
    hooks:
      - id: gitleaks
```

---

## Niveau 2 — Authentification robuste

### Choix de techno

- **Mot de passe** : bcrypt (12 rounds), JAMAIS MD5/SHA-1/SHA-2 nu
- **Tokens** : JWT signés HS256 (clés ≥ 64 caractères aléatoires) — RS256 si tu veux séparer signing/verifying
- **Access token** : courte durée (15 min)
- **Refresh token** : longue durée (30 j) en **httpOnly cookie** Secure, SameSite=Lax

### Storage des tokens

| Type | Où | Pourquoi |
|---|---|---|
| Access token | Mémoire React (Redux state, jamais persisté) | Vol XSS impossible si bien isolé |
| Refresh token | httpOnly cookie Secure | Inaccessible au JS |
| **JAMAIS** | localStorage | Vulnérable à XSS |

### Refresh flow

```
1. Login → access (15 min, body) + refresh (30 j, httpOnly cookie)
2. Access expire → 401 sur une requête API
3. Frontend appelle POST /auth/refresh (avec cookie auto)
4. Backend vérifie le refresh + rotation (nouveau refresh + nouveau access)
5. Frontend reprend la requête initiale
```

### Rotation du refresh token

À chaque refresh, le **vieux** refresh est invalidé en DB. Si un refresh révoqué est réutilisé → signal de vol → invalider toutes les sessions de l'user.

### 2FA TOTP (à activer dès qu'on a des paiements)

- Stocker `twofa_secret` chiffré (cf. Niveau 7)
- Génération QR avec `speakeasy` + `qrcode`
- Code à 6 chiffres validé à chaque login après le mot de passe
- Codes de récupération (10 codes one-shot, hashés bcrypt)

### Sessions actives

Table `sessions` :
```ts
sessions = {
  id, userId, refreshTokenHash, userAgent, ip,
  lastUsedAt, createdAt, expiresAt, revokedAt
}
```

Page `Profil → Sécurité` qui liste + permet de révoquer.

---

## Niveau 3 — Validation stricte des entrées

### Zod partout

```ts
// packages/shared-zod/src/product.ts
export const createProductSchema = z.object({
  name: z.string().min(1).max(200).trim(),
  description: z.string().min(10).max(5000),
  priceCents: z.number().int().min(0).max(1_000_000_000),
  currency: z.enum(['EUR', 'USD', 'XAF', 'XOF']),
  imageUrls: z.array(z.string().url()).max(10),
})
```

### NestJS ZodValidationPipe

```ts
// apps/api/src/core/http/zod-validation.pipe.ts
import { PipeTransform, BadRequestException, Injectable } from '@nestjs/common'
import { ZodSchema } from 'zod'

@Injectable()
export class ZodValidationPipe implements PipeTransform {
  constructor(private readonly schema: ZodSchema) {}

  transform(value: unknown) {
    const result = this.schema.safeParse(value)
    if (!result.success) {
      throw new BadRequestException({
        message: 'Validation failed',
        errors: result.error.flatten().fieldErrors,
      })
    }
    return result.data
  }
}
```

### Règles strictes
- ❌ **Jamais** de `any` ou `as unknown as X` après une frontière (HTTP, DB read, message queue)
- ✅ Tout payload entrant est parsé avec Zod
- ✅ Tout payload sortant est typé via les types inférés de Drizzle ou des DTOs explicites
- ✅ Sanitization automatique : `.trim()` les strings, normaliser les emails (`.toLowerCase()`)

### Validation côté frontend

Mêmes schémas Zod via `@hookform/resolvers/zod` + RHF.
**La validation côté backend reste la source de vérité** — le frontend ne fait que l'UX.

---

## Niveau 4 — Rate limiting & brute-force protection

### NestJS Throttler

```ts
// apps/api/src/app.module.ts
import { ThrottlerModule, ThrottlerGuard } from '@nestjs/throttler'

@Module({
  imports: [
    ThrottlerModule.forRoot([
      { name: 'short', ttl: 1000, limit: 10 },     // 10 req / sec
      { name: 'medium', ttl: 60000, limit: 100 },  // 100 / min
      { name: 'long', ttl: 3600000, limit: 1000 }, // 1000 / heure
    ]),
  ],
  providers: [{ provide: APP_GUARD, useClass: ThrottlerGuard }],
})
```

### Endpoints sensibles plus stricts

```ts
@Post('login')
@Throttle({ short: { limit: 5, ttl: 60000 } })   // 5 / min
login(@Body() dto: LoginDto) { ... }

@Post('forgot-password')
@Throttle({ short: { limit: 3, ttl: 3600000 } }) // 3 / heure
forgotPassword(@Body() dto: ForgotDto) { ... }
```

### Stockage Redis (multi-instance)

```ts
import { ThrottlerStorageRedisService } from '@nest-lab/throttler-storage-redis'

ThrottlerModule.forRoot({
  storage: new ThrottlerStorageRedisService(process.env.REDIS_URL),
})
```

### Backoff exponentiel sur mots de passe ratés

Compteur `failed_login_attempts` par email :
- 3 échecs → attendre 30 s
- 5 échecs → attendre 5 min
- 10 échecs → attendre 1 h
- 20 échecs → notifier l'user par email + verrouiller

### Traefik rate limit (couche réseau)

```yaml
- traefik.http.middlewares.api-ratelimit.ratelimit.average=100
- traefik.http.middlewares.api-ratelimit.ratelimit.burst=200
```

---

## Niveau 5 — RBAC + ABAC strict

### Rôles globaux + workspace

Cf. **02-ARCHITECTURE.md § 4.7**.

```
Rôles globaux : super_admin, support, customer
Rôles workspace : owner, admin, editor, viewer
```

### Règles CASL fines

```ts
// editor peut update seulement les ressources qu'il a créées
can('update', 'Product', { workspaceId, ownerId: user.id })

// viewer ne peut que lire
can('read', 'all', { workspaceId })

// publisher : un editor peut publier seulement sur les comptes qu'il a connectés
can('publish', 'SocialAccount', { workspaceId, connectedById: user.id })
```

### Vérification à 2 niveaux

```
1. Route guard : @CheckPolicies((ab) => ab.can('update', 'Product'))
2. Resource guard : dans le handler, ré-vérifier avec l'instance chargée
   if (!ability.can('update', subject('Product', product))) throw ForbiddenException
```

Le niveau 2 protège contre les **IDORs** (Insecure Direct Object References).

### Refus par défaut

CASL en mode `cannot('manage', 'all')` par défaut → seuls les `can` explicites passent.

---

## Niveau 6 — Isolation multi-tenant

### Discipline absolue

**Aucune requête Drizzle sans `workspaceId`.**

```ts
// ❌ INTERDIT
const product = await db.select().from(products).where(eq(products.id, id))

// ✅ OBLIGATOIRE
const product = await db.select().from(products)
  .where(and(eq(products.id, id), eq(products.workspaceId, workspaceId)))
```

### Tests automatisés de "cross-tenant leak"

```ts
// apps/api/test/security/multitenant.e2e-spec.ts
it('user A cannot read products of workspace B', async () => {
  const userA = await createUser({ workspaceId: 'A' })
  const productB = await createProduct({ workspaceId: 'B' })

  const res = await request(app)
    .get(`/products/${productB.id}`)
    .set('Authorization', `Bearer ${userA.token}`)
    .set('X-Workspace-Id', 'A')

  expect(res.status).toBe(404)   // pas 200, pas 403 → 404 (info leak min)
})
```

### Row Level Security (RLS) — niveau optionnel avancé

PostgreSQL RLS comme **deuxième défense** :
```sql
ALTER TABLE products ENABLE ROW LEVEL SECURITY;

CREATE POLICY workspace_isolation ON products
  USING (workspace_id = current_setting('app.current_workspace_id')::uuid);
```

L'API définit `SET LOCAL app.current_workspace_id = '...'` au début de chaque transaction. Même si le code applicatif a un bug, RLS bloque la fuite.

### Audit cross-tenant trimestriel

Script qui parcourt les logs et compte les requêtes où `userWorkspaceIds` ne contient pas le `X-Workspace-Id` utilisé → 0 doit être la cible.

---

## Niveau 7 — Chiffrement des données sensibles

### Données à chiffrer en DB

| Donnée | Pourquoi |
|---|---|
| `social_accounts.access_token` | Token OAuth Meta/TikTok |
| `users.twofa_secret` | TOTP secret |
| `whatsapp_sessions.auth_state` | Credentials Baileys |
| `payment_methods.last4` (optionnel) | PII |

### AES-256-GCM (authentifié)

```ts
// apps/api/src/core/crypto/crypto.service.ts
import { Injectable } from '@nestjs/common'
import { randomBytes, createCipheriv, createDecipheriv } from 'node:crypto'

@Injectable()
export class CryptoService {
  private readonly key: Buffer

  constructor() {
    const k = process.env.TOKEN_ENCRYPTION_KEY
    if (!k) throw new Error('TOKEN_ENCRYPTION_KEY missing')
    this.key = Buffer.from(k, 'base64')
    if (this.key.length !== 32) throw new Error('Key must be 32 bytes (base64)')
  }

  encrypt(plaintext: string): { ciphertext: string; iv: string; authTag: string } {
    const iv = randomBytes(12)
    const cipher = createCipheriv('aes-256-gcm', this.key, iv)
    const enc = Buffer.concat([cipher.update(plaintext, 'utf8'), cipher.final()])
    const authTag = cipher.getAuthTag()
    return {
      ciphertext: enc.toString('base64'),
      iv: iv.toString('base64'),
      authTag: authTag.toString('base64'),
    }
  }

  decrypt(ciphertext: string, iv: string, authTag: string): string {
    const decipher = createDecipheriv('aes-256-gcm', this.key, Buffer.from(iv, 'base64'))
    decipher.setAuthTag(Buffer.from(authTag, 'base64'))
    const dec = Buffer.concat([
      decipher.update(Buffer.from(ciphertext, 'base64')),
      decipher.final(),
    ])
    return dec.toString('utf8')
  }
}
```

### Génération de la clé

```bash
openssl rand -base64 32 > .secrets/token-encryption-key.txt
# → variable TOKEN_ENCRYPTION_KEY
```

### Rotation de la clé

Au moins une fois par an, ou immédiatement si compromission :
1. Générer une nouvelle clé `TOKEN_ENCRYPTION_KEY_NEW`
2. Migration : pour chaque ligne chiffrée, déchiffrer avec l'ancienne clé, rechiffrer avec la nouvelle
3. Remplacer `TOKEN_ENCRYPTION_KEY` par `TOKEN_ENCRYPTION_KEY_NEW`
4. Redémarrer

### Backups chiffrés

Les `pg_dump` doivent être chiffrés avant upload R2 :
```bash
pg_dump ... | gzip | openssl enc -aes-256-cbc -salt -pbkdf2 -pass file:.backup_key > backup.sql.gz.enc
```

---

## Niveau 8 — Audit logs & traçabilité

### Table dédiée

Cf. schema Drizzle (**02-ARCHITECTURE.md § 5**) — table `audit_logs`.

### Événements à logger

- `auth.login.success` / `auth.login.failure`
- `auth.password_changed`
- `auth.2fa_enabled` / `auth.2fa_disabled`
- `subscription.created` / `subscription.canceled`
- `workspace.member_added` / `workspace.member_removed` / `workspace.role_changed`
- `super_admin.impersonate.start` / `super_admin.impersonate.end`
- `super_admin.user_deleted`
- `super_admin.plan_modified`
- `social_account.connected` / `social_account.disconnected`
- `payment.success` / `payment.failure`
- `data_export.requested` / `data_export.completed`
- `account.deletion_requested`

### Décorator + Interceptor NestJS

```ts
// apps/api/src/core/audit/audit.decorator.ts
export const AUDIT_KEY = 'audit'
export const Audit = (action: string) => SetMetadata(AUDIT_KEY, action)

// audit.interceptor.ts
@Injectable()
export class AuditInterceptor implements NestInterceptor {
  constructor(
    private readonly reflector: Reflector,
    private readonly auditService: AuditService,
  ) {}

  intercept(ctx: ExecutionContext, next: CallHandler) {
    const action = this.reflector.get<string>(AUDIT_KEY, ctx.getHandler())
    if (!action) return next.handle()
    const req = ctx.switchToHttp().getRequest()

    return next.handle().pipe(
      tap(() => this.auditService.log({
        userId: req.user?.id,
        workspaceId: req.workspaceId,
        action,
        ip: req.ip,
        userAgent: req.headers['user-agent'],
        metadata: { params: req.params, query: req.query },
      })),
    )
  }
}
```

### Immuabilité

- Aucune route ne permet de modifier ou supprimer un audit log
- Backup quotidien dédié des audit logs vers R2 dans un bucket WORM (write once read many)

---

## Niveau 9 — Webhooks signés

### Stripe

```ts
// apps/api/src/modules/billing/infrastructure/webhooks/stripe.controller.ts
@Post('webhooks/stripe')
@HttpCode(200)
async handle(@Req() req: RawBodyRequest<Request>, @Headers('stripe-signature') sig: string) {
  let event: Stripe.Event
  try {
    event = this.stripe.webhooks.constructEvent(req.rawBody!, sig, process.env.STRIPE_WEBHOOK_SECRET!)
  } catch (err) {
    throw new BadRequestException('Invalid signature')
  }
  // … process event
}
```

NestJS doit être configuré avec `rawBody: true` :
```ts
const app = await NestFactory.create(AppModule, { rawBody: true })
```

### CinetPay (HMAC SHA-256)

```ts
function verifyCinetPay(rawBody: string, signature: string): boolean {
  const expected = crypto
    .createHmac('sha256', process.env.CINETPAY_SECRET_KEY!)
    .update(rawBody)
    .digest('hex')
  return crypto.timingSafeEqual(Buffer.from(expected), Buffer.from(signature))
}
```

### Meta (App Secret Proof)

Vérifier `X-Hub-Signature-256` :
```ts
const expectedSig = 'sha256=' + crypto
  .createHmac('sha256', process.env.META_APP_SECRET!)
  .update(rawBody)
  .digest('hex')
if (!timingSafeEqual(Buffer.from(expectedSig), Buffer.from(req.headers['x-hub-signature-256']))) {
  throw new BadRequestException()
}
```

### Idempotency

Tout webhook peut être délivré plusieurs fois. Stocker `event.id` (ou hash du payload) dans Redis avec TTL 7 jours et ignorer les doublons.

---

## Niveau 10 — Sécurité frontend (CSP, XSS, CSRF)

### Content Security Policy

```nginx
add_header Content-Security-Policy "
  default-src 'self';
  script-src 'self';
  style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;
  font-src 'self' https://fonts.gstatic.com;
  img-src 'self' data: blob: https://cdn.adforge.com https://*.r2.dev;
  media-src 'self' blob: https://cdn.adforge.com;
  connect-src 'self' https://api.adforge.com wss://api.adforge.com https://*.sentry.io;
  frame-ancestors 'none';
  base-uri 'self';
  form-action 'self';
" always;
```

### XSS

- **Jamais** de `dangerouslySetInnerHTML` sauf sur contenu **sanitizé** via `DOMPurify`
- Templates MJML compilés en HTML avec échappement automatique
- Inputs Markdown user → rendu via `marked` + sanitizer

### CSRF

- Cookies en **SameSite=Lax** (refresh token) → protège la plupart des cas
- L'API n'accepte les requêtes mutantes que via JWT Bearer en header (jamais en cookie)
- Pour les webhooks externes (Stripe, Meta), signatures HMAC (cf. Niveau 9)

### Clickjacking

`frame-ancestors 'none'` (CSP) + `X-Frame-Options: DENY` (déjà dans Traefik headers middleware)

### Subresource Integrity

Si on charge un script externe (rare), utiliser SRI :
```html
<script src="https://cdn.example.com/lib.js"
        integrity="sha384-...."
        crossorigin="anonymous"></script>
```

### Dépendances

- `pnpm audit` dans la CI (échec si vuln critique)
- Snyk ou Dependabot ouvrent des PRs automatiques sur les mises à jour sécurité

---

## Niveau 11 — Secrets management avancé

### Étape 1 : `.env.prod` chmod 600 (niveau 1) ✅
### Étape 2 : Vault / Doppler / Infisical

Quand l'équipe grossit, abandonner le fichier plat :
- **Doppler** (SaaS, simple, $0 pour startups) — sync auto vers Docker, GitHub Actions, CI
- **Infisical** (open-source, self-hostable)
- **HashiCorp Vault** (lourd mais ultime)

Avantages :
- Audit trail "qui a accédé à quel secret"
- Rotation centralisée
- Plus de secret dans un fichier qui traîne

### Étape 3 : Per-environment isolation

- 1 instance Doppler par env (dev, staging, prod)
- 1 service account par worker
- Aucune lecture cross-env

---

## Niveau 12 — WAF / DDoS / observabilité sécurité

### Cloudflare WAF (gratuit niveau Free déjà)

- Activer "Bot Fight Mode"
- Activer "Browser Integrity Check"
- Règle custom : bloquer les requêtes avec User-Agent vide ou suspect
- Page Rules : challenge sur `/login`, `/signup` si > 10 req/min depuis une même IP

### DDoS protection

Cloudflare Free : protection L3/L4 incluse.
Pour L7 plus poussé : Cloudflare Pro (~20 $/mois).

### Fail2ban côté VPS

Déjà configuré (cf. **03-VPS-DOCKER-DEPLOIEMENT.md § 3.3**) pour le SSH.

### Sentry + alertes

- Alerte sur taux d'erreur 401/403 anormal → tentative de brute-force
- Alerte sur erreurs `ForbiddenException` répétées d'un user → escalade
- Alerte sur erreurs de signature webhook → service tiers compromis ou config drift

### Honeypots

Endpoint factice `/admin/login.php` qui ne fait rien sauf logger l'IP → ban auto Fail2ban.

---

## Niveau 13 — RGPD / conformité

### Privacy by design

- **Données minimales** : ne stocker que ce qui est strictement nécessaire
- **Durée de conservation** :
  - Messages WhatsApp : 12 mois max par défaut (configurable par workspace)
  - Logs d'audit : 24 mois
  - Sessions inactives : 90 jours puis purge
- Cron de purge automatique

### Droits utilisateurs

- **Accès** : endpoint `GET /me/export` qui génère un ZIP de toutes les données (profil + workspaces + produits + messages)
- **Effacement** : page `Paramètres → Compte → Supprimer mon compte` (avec confirmation email + délai de 30 j de grâce)
- **Rectification** : déjà couvert (édition profil + workspace)
- **Portabilité** : export JSON standard

### Page suppression compte (obligatoire Meta + TikTok)

URL publique `https://adforge.com/data-deletion` avec :
- Formulaire (email + raison)
- Création d'un ticket
- Email de confirmation
- Suppression effective sous 30 jours

### Sous-traitants (DPA)

Liste publique des sous-traitants utilisés :
- Hostinger (hébergement EU)
- Cloudflare (CDN + R2)
- Stripe, CinetPay (paiement)
- Higgsfield, OpenRouter, OpenAI, ElevenLabs (IA)
- Meta, TikTok (publication)
- Brevo (email)
- Sentry (monitoring)

Signer un DPA (Data Processing Agreement) avec chacun (le formulaire est dispo dans tous leurs dashboards).

### Cookies

Bannière de consentement (uniquement si on ajoute des cookies analytics non-essentiels). Pour le MVP : pas de tracking → pas de bannière requise.

### Notification de breach

En cas de fuite : notification CNIL sous 72h + utilisateurs concernés. Préparer un template prêt à l'emploi (incident response runbook).

---

## Niveau 14 — Cap vers SOC 2 / ISO 27001

À atteindre quand tu vends à des clients enterprise.

### Pré-requis qu'on a déjà gagnés en respectant les niveaux 1-13
- Auth forte (✅ Niveau 2)
- RBAC + ABAC (✅ Niveau 5)
- Audit logs (✅ Niveau 8)
- Chiffrement at-rest (✅ Niveau 7) et in-transit (✅ Niveau 1)
- Backups testés (✅ déploiement)
- RGPD (✅ Niveau 13)

### Pré-requis additionnels SOC 2
- **Politique formelle de sécurité** (document signé par les fondateurs)
- **Plan de continuité d'activité** (BCP) + tests de DR
- **Onboarding/offboarding employés** : checklist d'accès
- **Revue trimestrielle des accès** : qui a accès à quoi, justifier
- **Background checks** sur nouveaux embauchés (avec leur consentement)
- **Awareness training** annuel (anti-phishing, gestion mots de passe)
- **Penetration test** annuel par un tiers
- **Vulnerability scan** mensuel

### Outils qui automatisent SOC 2
- **Vanta**, **Drata**, **Tugboat Logic** : ~500-2000 $/mois, audit-ready en 3-6 mois
- Audit certifiant par CPA agréé : ~15-30 k$ la première année

### À viser
- **SOC 2 Type 1** dès qu'on signe le premier contrat enterprise (~6 mois de prep)
- **SOC 2 Type 2** un an plus tard (preuve sur 12 mois)
- **ISO 27001** si on cible des marchés européens enterprise/public sector

---

## Checklist par déploiement

À cocher **avant chaque mise en prod** :

### Code
- [ ] Pas de secret dans le diff (gitleaks check)
- [ ] `pnpm audit` sans vuln critique
- [ ] Tests sécurité multitenant verts
- [ ] Validation Zod sur toute nouvelle route
- [ ] Decorator `@CheckPolicies` sur toute route mutante
- [ ] Decorator `@Audit` sur toute action sensible

### Infra
- [ ] Variables d'env nouvelles ajoutées au `.env.prod` du VPS
- [ ] Backup PostgreSQL pris dans les 1h
- [ ] Healthchecks Docker actifs
- [ ] Sentry reçoit les events test

### Tiers
- [ ] Webhooks signatures vérifiées (test avec faux payload → 400)
- [ ] Rate limiting actif (tester avec 200 req/s → 429)
- [ ] CSP testé (Chrome DevTools console → 0 violation)

### Post-deploy
- [ ] Smoke test : login → publication → paiement
- [ ] Logs sans erreurs critiques dans les 10 min
- [ ] Métriques UptimeRobot ok

---

## Récap : la pyramide de sécurité AdForge

```
                         ┌─────────────────────────────┐
                         │  Niveau 14 — SOC 2 / ISO    │   Enterprise
                         └─────────────────────────────┘
                       ┌─────────────────────────────────┐
                       │  Niveau 13 — RGPD               │   Légal
                       └─────────────────────────────────┘
                     ┌─────────────────────────────────────┐
                     │  Niveau 12 — WAF / DDoS / monitoring│   Production
                     └─────────────────────────────────────┘
                   ┌─────────────────────────────────────────┐
                   │  Niveau 11 — Secrets management         │
                   └─────────────────────────────────────────┘
                 ┌─────────────────────────────────────────────┐
                 │  Niveau 10 — Sécurité frontend              │
                 └─────────────────────────────────────────────┘
               ┌─────────────────────────────────────────────────┐
               │  Niveau 9 — Webhooks signés                     │
               └─────────────────────────────────────────────────┘
             ┌─────────────────────────────────────────────────────┐
             │  Niveau 8 — Audit logs                              │
             └─────────────────────────────────────────────────────┘
           ┌─────────────────────────────────────────────────────────┐
           │  Niveau 7 — Chiffrement données sensibles               │
           └─────────────────────────────────────────────────────────┘
         ┌─────────────────────────────────────────────────────────────┐
         │  Niveau 6 — Multi-tenant isolation                          │
         └─────────────────────────────────────────────────────────────┘
       ┌─────────────────────────────────────────────────────────────────┐
       │  Niveau 5 — RBAC + ABAC                                         │
       └─────────────────────────────────────────────────────────────────┘
     ┌─────────────────────────────────────────────────────────────────────┐
     │  Niveau 4 — Rate limiting / brute force                             │
     └─────────────────────────────────────────────────────────────────────┘
   ┌─────────────────────────────────────────────────────────────────────────┐
   │  Niveau 3 — Validation Zod stricte                                      │
   └─────────────────────────────────────────────────────────────────────────┘
 ┌─────────────────────────────────────────────────────────────────────────────┐
 │  Niveau 2 — Auth robuste (JWT + bcrypt + 2FA)                               │
 └─────────────────────────────────────────────────────────────────────────────┘
┌───────────────────────────────────────────────────────────────────────────────┐
│  Niveau 1 — HTTPS + secrets en env                                            │
└───────────────────────────────────────────────────────────────────────────────┘
```

Chaque niveau s'appuie sur les précédents. **Tu peux toujours t'arrêter à un niveau** : c'est valide. Mais ne **saute jamais** un niveau (impossible de faire Niveau 6 sans Niveau 5).

Pour le **MVP**, viser **niveaux 1-9** est suffisant pour lancer en production. Les niveaux 10-14 se construisent au fil de la croissance.
