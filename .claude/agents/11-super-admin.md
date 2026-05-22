# Feature : Super Admin

> Espace réservé aux utilisateurs avec `globalRole = 'super_admin'`. CRUD complet sur tout, configuration de la plateforme, audit logs, impersonation.

---

## 1. User stories

- Voir le tableau de bord global (MRR, ARR, top consommateurs)
- Lister, modifier, suspendre, supprimer n'importe quel utilisateur ou workspace
- Impersonate (login as) un user pour debug
- Modifier les plans (limites, prix) → sync auto avec Stripe
- Modifier le pricing Higgsfield (markup par modèle)
- Créer des codes promo
- Consulter les audit logs
- Activer le mode maintenance (banner global, écriture bloquée)
- Gérer la config plateforme (variables d'env exposables, feature flags)
- Répondre aux tickets support

---

## 2. Modèle de données

Tables déjà couvertes : `users` (globalRole), `workspaces` (isSuspended), `plans`, `higgsfieldPricing`, `couponCodes`, `auditLogs`. Ajouts :

```ts
export const platformConfig = pgTable('platform_config', {
  key: varchar('key', { length: 64 }).primaryKey(),
  value: jsonb('value').notNull(),
  description: text('description'),
  isSensitive: boolean('is_sensitive').default(false).notNull(),    // masque dans l'UI
  updatedById: uuid('updated_by_id').references(() => users.id),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
})

export const featureFlags = pgTable('feature_flags', {
  key: varchar('key', { length: 64 }).primaryKey(),
  description: text('description'),
  enabledGlobally: boolean('enabled_globally').default(false).notNull(),
  enabledForWorkspaceIds: uuid('enabled_for_workspace_ids').array().default(sql`'{}'::uuid[]`).notNull(),
  rolloutPercentage: integer('rollout_percentage').default(0).notNull(),    // 0-100
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
})

export const supportTickets = pgTable('support_tickets', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').references(() => workspaces.id, { onDelete: 'set null' }),
  userId: uuid('user_id').references(() => users.id, { onDelete: 'set null' }),
  email: varchar('email', { length: 255 }).notNull(),
  subject: text('subject').notNull(),
  body: text('body').notNull(),
  category: varchar('category', { length: 32 }),
  status: varchar('status', { length: 16 }).default('open').notNull(),    // open | in_progress | resolved | closed
  assignedToId: uuid('assigned_to_id').references(() => users.id),
  createdAt: timestamp('created_at').defaultNow().notNull(),
  resolvedAt: timestamp('resolved_at'),
})

export const supportTicketMessages = pgTable('support_ticket_messages', {
  id: uuid('id').primaryKey().defaultRandom(),
  ticketId: uuid('ticket_id').notNull().references(() => supportTickets.id, { onDelete: 'cascade' }),
  authorUserId: uuid('author_user_id').references(() => users.id),
  isFromCustomer: boolean('is_from_customer').notNull(),
  body: text('body').notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
})

export const impersonationLogs = pgTable('impersonation_logs', {
  id: uuid('id').primaryKey().defaultRandom(),
  superAdminId: uuid('super_admin_id').notNull().references(() => users.id),
  targetUserId: uuid('target_user_id').notNull().references(() => users.id),
  reason: text('reason').notNull(),
  startedAt: timestamp('started_at').defaultNow().notNull(),
  endedAt: timestamp('ended_at'),
})
```

---

## 3. Endpoints API

Toutes les routes sont préfixées `/admin/*` et nécessitent `globalRole === 'super_admin'`.

```
GET    /admin/dashboard                        → 200 { mrr, arr, totalWorkspaces, topConsumers, signupsLast30d }

GET    /admin/users?search=&role=               → 200 (paginated)
GET    /admin/users/:id                         → 200
PATCH  /admin/users/:id                         → 200 (modifier role, name, etc.)
DELETE /admin/users/:id                         → 204 (soft delete)
POST   /admin/users/:id/reset-password          → 200 (envoie email reset)
POST   /admin/users/:id/ban                     → 200 { reason }
POST   /admin/users/:id/impersonate             → 200 { accessToken, refreshToken } (audit log mandatory)
POST   /admin/impersonate/end                   → 204

GET    /admin/workspaces?search=                → 200
GET    /admin/workspaces/:id                    → 200 (members, sub, usage)
PATCH  /admin/workspaces/:id                    → 200 (suspend, name)
DELETE /admin/workspaces/:id                    → 204
POST   /admin/workspaces/:id/credits-grant      → 200 { credits, reason }
POST   /admin/workspaces/:id/quota-override     → 200 (override limites pour 1 mois)

GET    /admin/plans                             → 200
POST   /admin/plans                             → 201 (sync Stripe product/price)
PATCH  /admin/plans/:id                         → 200 (sync Stripe price si changement)
DELETE /admin/plans/:id                         → 204 (uniquement si 0 subscription active)

GET    /admin/higgsfield-pricing                → 200
PATCH  /admin/higgsfield-pricing/:model         → 200 { markupBps }

GET    /admin/coupons                           → 200
POST   /admin/coupons                           → 201
DELETE /admin/coupons/:id                       → 204

GET    /admin/audit-logs?from=&to=&action=&userId= → 200 (paginated, recherche full-text)

GET    /admin/config                            → 200 (filtre les isSensitive)
PATCH  /admin/config/:key                       → 200 (audit log mandatory)

GET    /admin/feature-flags                     → 200
PATCH  /admin/feature-flags/:key                → 200

POST   /admin/maintenance-mode                  → 200 { enabled, message }

GET    /admin/support/tickets?status=           → 200
GET    /admin/support/tickets/:id               → 200 (avec messages)
POST   /admin/support/tickets/:id/reply         → 201
PATCH  /admin/support/tickets/:id/status        → 200
```

---

## 4. Guard `SuperAdminGuard`

```ts
// apps/api/src/core/auth/super-admin.guard.ts
@Injectable()
export class SuperAdminGuard implements CanActivate {
  canActivate(ctx: ExecutionContext): boolean {
    const req = ctx.switchToHttp().getRequest()
    if (req.user?.globalRole !== 'super_admin') {
      throw new ForbiddenException('Super admin only')
    }
    return true
  }
}

// Usage
@Controller('admin/users')
@UseGuards(JwtAuthGuard, SuperAdminGuard)
export class AdminUserController { … }
```

Cette guard remplace `WorkspaceGuard` (le super admin n'a pas besoin de workspace context).

---

## 5. Impersonation (sécurité maximale)

```ts
@Post('users/:id/impersonate')
@UseGuards(JwtAuthGuard, SuperAdminGuard)
@Audit('super_admin.impersonate.start')
async impersonate(
  @Param('id', ParseUUIDPipe) targetUserId: string,
  @Body() body: { reason: string },
  @Req() req: Request,
) {
  if (!body.reason || body.reason.length < 10) {
    throw new BadRequestException('Reason required (min 10 chars)')
  }
  const target = await this.usersRepo.findById(targetUserId)
  if (!target) throw new NotFoundException()
  if (target.globalRole === 'super_admin') {
    throw new ForbiddenException('Cannot impersonate another super admin')
  }

  // Token spécial avec claim `impersonatedBy`
  const accessToken = this.jwtService.sign({
    sub: targetUserId,
    impersonatedBy: req.user!.id,
    impersonationLogId: '...',
  }, { expiresIn: '1h' })       // courte durée

  await this.impersonationLogsRepo.create({
    superAdminId: req.user!.id,
    targetUserId,
    reason: body.reason,
  })

  // Notif email au target user
  await this.mail.send({
    to: target.email,
    subject: 'Connexion par notre équipe support',
    template: 'impersonation-notice',
    variables: { reason: body.reason, supportEmail: 'support@adforge.com' },
  })

  return { accessToken, expiresIn: 3600 }
}
```

**Sur chaque requête authentifiée** : si `impersonatedBy` est présent dans le JWT, l'inclure dans tous les audit logs.

---

## 6. Frontend (super admin uniquement)

Les routes `/admin/*` ne sont accessibles que si `user.globalRole === 'super_admin'`. La sidebar les affiche conditionnellement (cf. **02-ARCHITECTURE.md § 7** — composant `Sidebar` avec `requireGlobalRole`).

### Page utilisateurs avec entity adapter

```ts
// apps/web/src/features/admin/users/slices/adminUserSlice.ts
export const adminUsersAdapter = createEntityAdapter<AdminUser>({
  sortComparer: (a, b) => b.createdAt.localeCompare(a.createdAt),
})

const slice = createSlice({
  name: 'adminUsers',
  initialState: adminUsersAdapter.getInitialState({
    currentId: null as string | null,
    total: 0, page: 1, search: '',
    loading: false,
  }),
  reducers: {
    setCurrentAdminUserId: (s, a: PayloadAction<string | null>) => { s.currentId = a.payload },
    setSearch: (s, a: PayloadAction<string>) => { s.search = a.payload; s.page = 1 },
  },
  extraReducers: (b) => {
    b.addCase(listAdminUsers.fulfilled, (s, a) => {
      adminUsersAdapter.setAll(s, a.payload.items)
      s.total = a.payload.total
      s.page = a.payload.page
    })
    .addCase(banAdminUser.fulfilled, (s, a) => adminUsersAdapter.upsertOne(s, a.payload))
    .addCase(deleteAdminUser.fulfilled, (s, a) => adminUsersAdapter.removeOne(s, a.payload))
  },
})
```

### Bouton Impersonate avec modal de raison

```tsx
const ImpersonateButton = ({ userId }: { userId: string }) => {
  const [reason, setReason] = useState('')
  const dispatch = useAppDispatch()
  const navigate = useNavigate()

  const handleImpersonate = async () => {
    if (reason.length < 10) return
    const { accessToken } = await dispatch(impersonateUser({ userId, reason })).unwrap()
    setImpersonationToken(accessToken)
    navigate('/')
  }
  return <Dialog>…</Dialog>
}
```

### Banner d'impersonation persistante

Quand l'admin est en mode impersonation, banner rouge en haut : "Vous êtes connecté en tant que X. [Quitter]"

---

## 7. Sync Stripe lors d'une modif de plan

```ts
// apps/api/src/modules/admin/application/commands/update-plan.handler.ts
async execute(cmd: UpdatePlanCommand): Promise<Plan> {
  const plan = await this.planRepo.findById(cmd.id)
  if (!plan) throw new NotFoundException()

  // Update local
  const updated = await this.planRepo.update(cmd.id, cmd.patch)

  // Sync Stripe si prix changé
  if (cmd.patch.priceMonthlyCents !== undefined || cmd.patch.priceYearlyCents !== undefined) {
    // Stripe ne permet pas de modifier un prix → archive l'ancien + crée nouveau
    if (cmd.patch.priceMonthlyCents !== undefined && plan.stripePriceMonthlyId) {
      await this.stripeAdapter.archivePrice(plan.stripePriceMonthlyId)
      const newPrice = await this.stripeAdapter.createPrice({
        productId: plan.stripeProductId!,
        unitAmount: cmd.patch.priceMonthlyCents,
        currency: plan.currency.toLowerCase(),
        recurring: 'month',
      })
      await this.planRepo.update(cmd.id, { stripePriceMonthlyId: newPrice.id })
    }
    // idem yearly
  }

  return updated
}
```

> Les abonnements existants gardent l'ancien `priceId` jusqu'à leur renouvellement. Optionnel : "migrer" les subscriptions en cours via une opération admin explicite.

---

## 8. Cas limites

| Cas | Comportement |
|---|---|
| Super admin tente de se supprimer | Bloqué (forbidden) si dernier super admin |
| Super admin impersonate un autre super admin | Bloqué (forbidden) |
| Suppression workspace avec subscription active | Demander confirmation + annuler la sub d'abord |
| Modification d'un plan utilisé par 1000 subs | Plans figés pour les subs actives, nouveau prix pour les nouveaux |
| Maintenance mode activé | API renvoie 503 sauf pour `/healthz` et `/admin/*` |
| Suppression d'un code promo utilisé | Soft delete (`isActive: false`) |

---

## 9. Tests

```ts
describe('admin guard', () => {
  it('rejects non-super-admin → 403')
  it('passes for super_admin globally')
})

describe('impersonation', () => {
  it('requires reason >= 10 chars')
  it('rejects impersonation of super_admin')
  it('logs to impersonation_logs and audit_logs')
  it('sends email notification to target')
  it('embeds impersonatedBy claim in token')
})

describe('plan update', () => {
  it('archives old Stripe price and creates new on price change')
  it('keeps existing subscriptions on legacy price')
})
```
