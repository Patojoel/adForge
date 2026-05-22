# Feature : Paramètres

> Configuration unifiée : workspace, profil, intégrations, API publique, webhooks sortants.

---

## 1. User stories

- Modifier le workspace (nom, logo, langue, brand kit)
- Modifier son profil (avatar, nom, téléphone, timezone, langue, mot de passe, 2FA)
- Voir les sessions actives, en révoquer une
- Configurer les notifications par catégorie
- Générer des API keys (scopes restreints)
- Configurer des webhooks sortants
- Voir la doc API Swagger
- Gérer les intégrations (Zapier, Make, Shopify futur)

---

## 2. Modèle de données

```ts
export const apiKeys = pgTable('api_keys', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  name: text('name').notNull(),
  keyPrefix: varchar('key_prefix', { length: 12 }).notNull(),       // 'adf_live_'
  keyHash: text('key_hash').notNull(),                              // bcrypt du reste
  scopes: text('scopes').array().notNull(),                          // ['products:read', 'videos:write']
  lastUsedAt: timestamp('last_used_at'),
  expiresAt: timestamp('expires_at'),
  createdById: uuid('created_by_id').notNull().references(() => users.id),
  revokedAt: timestamp('revoked_at'),
  createdAt: timestamp('created_at').defaultNow().notNull(),
}, (t) => ({ workspaceIdx: index('api_keys_workspace_idx').on(t.workspaceId) }))

export const integrations = pgTable('integrations', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  type: varchar('type', { length: 32 }).notNull(),        // 'shopify' | 'woocommerce' | 'zapier' | 'ga4' | 'meta_pixel'
  config: jsonb('config'),                                 // tokens chiffrés inclus
  isActive: boolean('is_active').default(true).notNull(),
  lastSyncedAt: timestamp('last_synced_at'),
  createdAt: timestamp('created_at').defaultNow().notNull(),
})
```

---

## 3. Endpoints API

```
# Profil (déjà couvert par /me dans 01-auth.md)
GET    /me                                  → 200
PATCH  /me                                  → 200
PATCH  /me/password                         → 204
GET    /me/sessions                         → 200
DELETE /me/sessions/:id                     → 204

# Workspace settings (déjà couvert par 02-workspaces.md)
GET    /workspaces/:id                      → 200
PATCH  /workspaces/:id                      → 200
PATCH  /workspaces/:id/brand-kit            → 200

# API Keys
GET    /settings/api-keys                   → 200 (sans la clé en clair, juste prefix + scopes)
POST   /settings/api-keys                   → 201 { fullKey } (montré 1 seule fois)
DELETE /settings/api-keys/:id               → 204

# Webhooks (déjà couvert dans 10-notifications.md)

# Intégrations
GET    /settings/integrations               → 200
POST   /settings/integrations/:type/connect → 201 (varie selon type)
DELETE /settings/integrations/:id           → 204
POST   /settings/integrations/:id/sync      → 202 (force resync)
```

---

## 4. API Keys (sécurité)

### Génération

```ts
// apps/api/src/modules/settings/application/commands/create-api-key.handler.ts
async execute(cmd: CreateApiKeyCommand): Promise<{ id: string; fullKey: string; prefix: string }> {
  const rawKey = crypto.randomBytes(32).toString('base64url')
  const prefix = 'adf_live_'
  const fullKey = `${prefix}${rawKey}`
  const keyHash = await bcrypt.hash(fullKey, 12)

  const apiKey = await this.repo.create({
    workspaceId: cmd.workspaceId,
    name: cmd.name,
    keyPrefix: prefix,
    keyHash,
    scopes: cmd.scopes,
    expiresAt: cmd.expiresAt,
    createdById: cmd.userId,
  })

  return { id: apiKey.id, fullKey, prefix }
}
```

> `fullKey` est retournée UNE SEULE FOIS au moment de la création. L'UI doit le rendre visible avec "copier" + warning "Tu ne pourras plus le voir".

### Vérification (middleware/guard)

```ts
// apps/api/src/core/auth/api-key.guard.ts
@Injectable()
export class ApiKeyGuard implements CanActivate {
  constructor(private readonly repo: ApiKeyRepositoryPort) {}

  async canActivate(ctx: ExecutionContext): Promise<boolean> {
    const req = ctx.switchToHttp().getRequest()
    const auth = req.headers.authorization
    if (!auth?.startsWith('Bearer adf_')) return false

    const fullKey = auth.replace('Bearer ', '')
    const prefix = fullKey.slice(0, 9)

    // Find candidates by prefix (rapide grâce à l'index)
    const candidates = await this.repo.findByPrefix(prefix)
    for (const candidate of candidates) {
      if (candidate.revokedAt) continue
      if (candidate.expiresAt && candidate.expiresAt < new Date()) continue
      if (await bcrypt.compare(fullKey, candidate.keyHash)) {
        await this.repo.touchLastUsed(candidate.id)
        req.apiKey = candidate
        req.workspaceId = candidate.workspaceId
        return true
      }
    }
    throw new UnauthorizedException('Invalid API key')
  }
}
```

### Scopes

```ts
// Decorator
@RequireApiScopes('products:read', 'products:write')
@Get('products/:id')
get() { ... }

// Guard
const required = this.reflector.get<string[]>(SCOPES_KEY, ctx.getHandler())
if (!required.every((s) => req.apiKey.scopes.includes(s))) throw new ForbiddenException()
```

Scopes par feature :
```
products:read, products:write
videos:read, videos:write
posts:read, posts:write, posts:publish
whatsapp:read, whatsapp:write
analytics:read
billing:read
```

---

## 5. Documentation API Swagger

NestJS génère auto avec `@nestjs/swagger` :

```ts
// apps/api/src/main.ts
const config = new DocumentBuilder()
  .setTitle('AdForge API')
  .setDescription('REST API for AdForge platform')
  .setVersion('1.0')
  .addBearerAuth()
  .addServer('https://api.adforge.com')
  .build()

const document = SwaggerModule.createDocument(app, config)
SwaggerModule.setup('docs', app, document, {
  swaggerOptions: { persistAuthorization: true },
})
```

Accessible sur `https://api.adforge.com/docs`.

---

## 6. Frontend (profil + sessions)

```tsx
// apps/web/src/features/settings/infra/ui/pages/SecurityPage.tsx
const SecurityPage = () => {
  const sessions = useAppSelector(selectAllSessions)
  const currentSessionId = useAppSelector((s) => s.auth.currentSessionId)
  const dispatch = useAppDispatch()
  const { t } = useTranslation()

  useEffect(() => { dispatch(listSessions()) }, [dispatch])

  return (
    <div className="space-y-6">
      <ChangePasswordForm />
      <TwoFactorSection />
      <div>
        <h3 className="text-lg font-semibold mb-3">{t('settings.activeSessions')}</h3>
        <ul className="space-y-2">
          {sessions.map((s) => (
            <SessionCard
              key={s.id}
              session={s}
              isCurrent={s.id === currentSessionId}
              onRevoke={() => dispatch(revokeSession(s.id))}
            />
          ))}
        </ul>
      </div>
    </div>
  )
}
```

---

## 7. Intégration Shopify (futur, phase 5)

```ts
// apps/api/src/modules/integrations/infrastructure/external/shopify.adapter.ts
export class ShopifyAdapter {
  async oauthStart(workspaceId: string): Promise<string> {
    // redirect URL Shopify OAuth
  }

  async oauthCallback(code: string, shop: string): Promise<{ accessToken: string }> {
    // exchange code → access token
    // stocker chiffré dans integrations.config
  }

  async syncProducts(integration: Integration): Promise<{ created: number; updated: number }> {
    // GET /admin/api/2024-01/products.json
    // upsert dans products table (link via externalUrl ou external_id)
  }
}
```

---

## 8. Cas limites

| Cas | Comportement |
|---|---|
| API key avec scope trop large | Refuser la création si user n'a pas le rôle suffisant |
| API key révoquée mais cache token | Le guard vérifie `revokedAt` à chaque requête |
| Token Shopify expiré | Refresh auto si supporté, sinon désactiver l'intégration + email |
| Webhook intégration externe down | Retry exponentiel (cf. 10-notifications.md § 7) |
| User change langue en cours d'utilisation | Reload i18n sans rafraîchir la page |
| User change timezone | Reformater les dates affichées via dayjs |

---

## 9. Tests

```ts
describe('api-keys', () => {
  it('returns full key only on create')
  it('hashes key with bcrypt')
  it('rejects requests after revocation')
  it('enforces required scopes')
})

describe('settings UI', () => {
  it('shows session as current with badge')
  it('confirms before revoking current session')
})
```
