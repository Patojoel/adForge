# Feature : Abonnements & Facturation

> Cycle de vie complet : plans, checkout (Stripe/CinetPay), webhooks, quotas, overages, top-ups, factures.

---

## 1. User stories

- Choisir un plan (Free, Starter, Pro, Business, Custom)
- Payer mensuel ou annuel (-20%)
- Payer par carte (Stripe) ou Mobile Money (CinetPay)
- Voir sa consommation en temps réel (vidéos, messages, comptes connectés)
- Upgrade/downgrade en cours de cycle (pro-rata)
- Acheter des packs de crédits (top-up) pay-as-you-go
- Recevoir une facture par email après chaque paiement
- Annuler avec délai de grâce jusqu'à fin de cycle
- Mettre à jour le moyen de paiement (Customer Portal Stripe)

---

## 2. Modèle de données

Tables `plans`, `subscriptions`, `credits`, `creditTransactions` déjà dans **02-ARCHITECTURE.md § 5**. Ajouts :

```ts
export const invoices = pgTable('invoices', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  subscriptionId: uuid('subscription_id').references(() => subscriptions.id, { onDelete: 'set null' }),
  provider: billingProviderEnum('provider').notNull(),
  providerInvoiceId: text('provider_invoice_id'),
  number: varchar('number', { length: 32 }).notNull().unique(),   // AdForge invoice number : ADF-2026-00001
  amountCents: integer('amount_cents').notNull(),
  currency: varchar('currency', { length: 3 }).notNull(),
  taxCents: integer('tax_cents').default(0).notNull(),
  status: varchar('status', { length: 16 }).notNull(),    // 'pending' | 'paid' | 'failed' | 'refunded'
  paidAt: timestamp('paid_at'),
  pdfUrl: text('pdf_url'),
  items: jsonb('items').$type<InvoiceItem[]>(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
}, (t) => ({ workspaceIdx: index('invoices_workspace_idx').on(t.workspaceId) }))

export const couponCodes = pgTable('coupon_codes', {
  id: uuid('id').primaryKey().defaultRandom(),
  code: varchar('code', { length: 32 }).notNull().unique(),
  percentOff: integer('percent_off'),                   // 20 = -20%
  amountOffCents: integer('amount_off_cents'),
  validFrom: timestamp('valid_from').notNull(),
  validUntil: timestamp('valid_until'),
  maxRedemptions: integer('max_redemptions'),
  redemptionsCount: integer('redemptions_count').default(0).notNull(),
  appliesToPlanCodes: text('applies_to_plan_codes').array(),
  isActive: boolean('is_active').default(true).notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
})

export const usageCounters = pgTable('usage_counters', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  periodStart: timestamp('period_start').notNull(),
  periodEnd: timestamp('period_end').notNull(),
  videosGenerated: integer('videos_generated').default(0).notNull(),
  messagesSent: integer('messages_sent').default(0).notNull(),
  postsPublished: integer('posts_published').default(0).notNull(),
  socialAccountsConnected: integer('social_accounts_connected').default(0).notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
}, (t) => ({ unique: uniqueIndex('usage_workspace_period_unique').on(t.workspaceId, t.periodStart) }))

interface InvoiceItem {
  description: string
  quantity: number
  unitAmountCents: number
}
```

---

## 3. Endpoints API

```
GET    /billing/plans                                 → 200 (publique, no auth)
GET    /billing/subscription                          → 200 (workspace courant)
POST   /billing/checkout                              → 200 { url }
  body: { planCode, cycle, provider: 'stripe'|'cinetpay', couponCode? }

POST   /billing/portal                                → 200 { url } (Stripe Customer Portal)
POST   /billing/subscription/cancel                   → 204 (cancelAtPeriodEnd: true)
POST   /billing/subscription/resume                   → 200 (annule l'annulation)
POST   /billing/subscription/upgrade                  → 200 { newPlanCode, cycle }

GET    /billing/invoices                              → 200
GET    /billing/invoices/:id/pdf                      → 200 (stream PDF)

GET    /billing/credits                               → 200 { balance, transactions }
POST   /billing/credits/topup                         → 200 { checkoutUrl }
  body: { packCode: 'credits_1k'|'credits_5k'|..., provider }

GET    /billing/usage                                 → 200 { videosUsed, messagesUsed, … }

POST   /webhooks/stripe                               → 200 (signature verify)
POST   /webhooks/cinetpay                             → 200 (HMAC verify)
```

---

## 4. Ports + Adapters

```ts
// apps/api/src/modules/billing/domain/ports/billing.port.ts
export interface CheckoutParams {
  workspaceId: string
  customerEmail: string
  customerName: string
  planCode: string
  cycle: 'monthly' | 'yearly'
  couponCode?: string
  successUrl: string
  cancelUrl: string
}

export interface BillingPort {
  provider: 'stripe' | 'cinetpay'
  createCheckout(params: CheckoutParams): Promise<{ url: string }>
  createTopupCheckout(params: TopupCheckoutParams): Promise<{ url: string }>
  cancelSubscription(providerSubscriptionId: string, atPeriodEnd: boolean): Promise<void>
  updateSubscription(providerSubscriptionId: string, newPriceId: string): Promise<void>
  createCustomerPortalSession(providerCustomerId: string, returnUrl: string): Promise<{ url: string }>
  verifyWebhookSignature(rawBody: string, signature: string): unknown    // returns parsed event
}

export const BILLING_PORT_STRIPE = Symbol('BILLING_PORT_STRIPE')
export const BILLING_PORT_CINETPAY = Symbol('BILLING_PORT_CINETPAY')
```

Le `BillingService` choisit l'adapter selon `provider`. Aucune dépendance directe à `stripe` ou `cinetpay` dans le domaine.

---

## 5. Stripe webhook handler

```ts
// apps/api/src/modules/billing/infrastructure/webhooks/stripe.controller.ts
@Controller('webhooks/stripe')
export class StripeWebhookController {
  constructor(
    @Inject(BILLING_PORT_STRIPE) private readonly stripe: BillingPort,
    private readonly billingService: BillingService,
  ) {}

  @Post()
  @HttpCode(200)
  async handle(@Req() req: RawBodyRequest<Request>, @Headers('stripe-signature') sig: string) {
    let event: Stripe.Event
    try {
      event = this.stripe.verifyWebhookSignature(req.rawBody!.toString(), sig) as Stripe.Event
    } catch {
      throw new BadRequestException('Invalid signature')
    }

    // Idempotency
    const seen = await this.cache.get(`stripe:event:${event.id}`)
    if (seen) return { received: true }
    await this.cache.set(`stripe:event:${event.id}`, 1, 7 * 24 * 3600)

    switch (event.type) {
      case 'customer.subscription.created':
      case 'customer.subscription.updated':
        await this.billingService.syncSubscriptionFromStripe(event.data.object)
        break
      case 'customer.subscription.deleted':
        await this.billingService.markCanceled(event.data.object)
        break
      case 'invoice.payment_succeeded':
        await this.billingService.recordPayment(event.data.object)
        break
      case 'invoice.payment_failed':
        await this.billingService.markPastDue(event.data.object)
        break
    }
    return { received: true }
  }
}
```

---

## 6. CinetPay : récurrence manuelle

CinetPay ne supporte pas les abonnements natifs. Stratégie :

```ts
// apps/api/src/modules/billing/infrastructure/cron/cinetpay-renewal.cron.ts
@Cron('0 9 * * *')   // tous les jours à 9h
async sendRenewalLinks() {
  const subs = await this.subscriptionsRepo.findExpiringIn(3)    // J-3
  for (const sub of subs.filter((s) => s.provider === 'cinetpay')) {
    const { url } = await this.cinetpay.createCheckout({
      workspaceId: sub.workspaceId,
      // … plan + customer info
      successUrl: `https://adforge.com/billing/success?sub=${sub.id}`,
      cancelUrl: `https://adforge.com/billing`,
    })

    await this.mail.send({
      to: workspace.owner.email,
      subject: 'Renouvellement AdForge — Action requise',
      html: renderRenewalEmail({ url, expiresAt: sub.currentPeriodEnd }),
    })
  }
}

@Cron('0 9 * * *')
async markPastDueAndCanceled() {
  // J0 sans paiement → past_due
  await this.subscriptionsRepo.markPastDueIfNotRenewed()
  // J+7 toujours past_due → canceled
  await this.subscriptionsRepo.cancelStalePastDue(7)
}
```

---

## 7. Quotas guard (NestJS)

```ts
// apps/api/src/core/quota/quota.guard.ts
@Injectable()
export class QuotaGuard implements CanActivate {
  constructor(
    private readonly reflector: Reflector,
    private readonly usageRepo: UsageRepositoryPort,
    private readonly subRepo: SubscriptionRepositoryPort,
  ) {}

  async canActivate(ctx: ExecutionContext): Promise<boolean> {
    const metric = this.reflector.get<UsageMetric>(QUOTA_METRIC_KEY, ctx.getHandler())
    if (!metric) return true

    const req = ctx.switchToHttp().getRequest()
    const sub = await this.subRepo.findByWorkspace(req.workspaceId)
    if (!sub) throw new ForbiddenException('No active subscription')

    const usage = await this.usageRepo.findCurrentPeriod(req.workspaceId)
    const limit = sub.plan[`max${capitalize(metric)}`] as number

    if (limit > 0 && usage[metric] >= limit) {
      throw new HttpException({
        code: 'QUOTA_EXCEEDED',
        metric,
        used: usage[metric],
        limit,
        upgradeUrl: 'https://adforge.com/billing',
      }, 402)
    }
    return true
  }
}

// Usage
@Post('jobs')
@UseGuards(JwtAuthGuard, WorkspaceGuard, QuotaGuard)
@QuotaMetric('videosGenerated')
createVideoJob() { ... }
```

---

## 8. Frontend (page abonnement)

```tsx
// apps/web/src/features/subscription/infra/ui/pages/SubscriptionPage.tsx
const SubscriptionPage = () => {
  const sub = useAppSelector(selectCurrentSubscription)
  const usage = useAppSelector(selectUsage)
  const dispatch = useAppDispatch()
  const { t } = useTranslation()

  useEffect(() => {
    dispatch(fetchSubscription())
    dispatch(fetchUsage())
  }, [dispatch])

  const handleUpgrade = async (planCode: string) => {
    const { url } = await dispatch(createCheckout({
      planCode, cycle: 'monthly', provider: detectProvider(),
    })).unwrap()
    window.location.href = url
  }

  return (
    <div className="space-y-6">
      <CurrentPlanCard subscription={sub} />
      <UsageBars usage={usage} limits={sub?.plan} />
      <PlansGrid currentPlanCode={sub?.plan.code} onSelect={handleUpgrade} />
      <Button onClick={openPortal}>{t('billing.managePayment')}</Button>
    </div>
  )
}
```

---

## 9. Génération de facture PDF

À la réception de `invoice.payment_succeeded` :
1. Générer le PDF (utiliser `pdfkit` ou `puppeteer` selon préférence)
2. Upload R2 sous `workspaces/<id>/invoices/<invoice_id>.pdf`
3. Email l'user avec le lien
4. Sauvegarder `pdfUrl` dans la table `invoices`

```ts
// apps/api/src/modules/billing/infrastructure/pdf/invoice-pdf.service.ts
async generate(invoice: Invoice, workspace: Workspace): Promise<Buffer> {
  // Template MJML + html2pdf, ou puppeteer
  // Inclut : logo workspace, numéro, items, total, TVA, dates
}
```

---

## 10. Cas limites

| Cas | Comportement |
|---|---|
| Paiement échoué (`invoice.payment_failed`) | `status: past_due`, banner UI + email |
| 3 échecs consécutifs | Stripe annule auto, AdForge → `canceled` |
| Upgrade en cours de cycle | Stripe calcule pro-rata automatiquement |
| Downgrade | Effectif à fin de cycle (pas immédiat) |
| Coupon expiré | Rejeté côté backend avant Stripe |
| Top-up CinetPay + abonnement Stripe | Cohabitent, deux providers possibles |
| Quota atteint en plein workflow | 402 avec UI proposant top-up ou upgrade |
| Devise XAF vs EUR | Convertir avec taux fixe configurable (table `exchange_rates`) ou via Stripe Tax |

---

## 11. Tests

```ts
describe('checkout', () => {
  it('routes to Stripe for EUR/USD, CinetPay for XAF')
  it('applies coupon discount')
  it('returns 400 if plan not found')
})

describe('webhook stripe', () => {
  it('verifies signature, rejects bad ones')
  it('is idempotent (same event.id processed once)')
  it('updates subscription on customer.subscription.updated')
  it('records audit log on payment')
})

describe('quota guard', () => {
  it('blocks video creation when videosGenerated >= maxVideosPerMonth')
  it('passes if limit = 0 (unlimited)')
})
```
