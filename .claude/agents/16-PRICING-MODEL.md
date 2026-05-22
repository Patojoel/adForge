# Pricing Model — Logique interne

> Comment AdForge facture ses clients, gère les crédits Higgsfield, et maintient ses marges. Ce document est interne — jamais exposé aux utilisateurs.

---

## Plans

### Structure

| Plan | Prix/mois XAF | Prix/mois EUR | Vidéos/mois | Sessions WA | Workspaces | Membres | Stockage |
|---|---|---|---|---|---|---|---|
| **Free** | 0 | 0 | 3 | 1 | 1 | 1 | 500 MB |
| **Starter** | 15 000 | ~23€ | 20 | 2 | 2 | 3 | 5 GB |
| **Pro** | 45 000 | ~69€ | 80 | 5 | 5 | 10 | 25 GB |
| **Business** | 120 000 | ~183€ | 250 | 15 | 10 | 25 | 100 GB |
| **Enterprise** | Sur devis | Sur devis | Illimité | Illimité | Illimité | Illimité | Illimité |

Prix annuel = prix mensuel × 10 (2 mois offerts).

### Stockage en DB

```ts
// table plans
{
  id: 'plan_starter',
  name: 'Starter',
  priceCentsMonthly: 1500000,       // 15 000 XAF en centimes
  priceCentsYearly: 15000000,       // 150 000 XAF (10 mois)
  currency: 'XAF',
  maxVideosPerMonth: 20,
  maxWhatsappSessions: 2,
  maxWorkspaces: 2,
  maxMembersPerWorkspace: 3,
  maxStorageBytes: 5368709120,       // 5 GB
  features: ['video_generation', 'whatsapp_bot', 'social_publish', 'analytics_basic'],
}
```

---

## Crédits Higgsfield — Modèle de marge

### Coût Higgsfield (estimé, variable selon le plan souscrit auprès de Higgsfield)

| Modèle | Coût Higgsfield/vidéo (approx) | Durée typique |
|---|---|---|
| `seedance_2_0` | ~0.05 - 0.15 USD | 5-10s |
| `kling3_0` | ~0.10 - 0.30 USD | 5-15s |
| `marketing_studio_video` | ~0.20 - 0.50 USD | 10-30s |

### Marge AdForge

AdForge ne refacture **pas** les crédits Higgsfield à l'unité. Les vidéos sont **incluses** dans le plan avec une limite mensuelle. Le coût Higgsfield est absorbé par AdForge.

**Calcul de rentabilité par plan** :

```
Starter : 15 000 XAF/mois = ~23 €
  20 vidéos × ~0.15 USD/vidéo = ~3 USD de coût Higgsfield
  Coût infra (part) = ~2 €
  Marge brute ≈ 18 €/mois/workspace (78%)

Pro : 45 000 XAF/mois = ~69 €
  80 vidéos × ~0.15 USD = ~12 USD
  Coût infra (part) = ~5 €
  Marge brute ≈ 52 €/mois (75%)
```

### Contrôle des coûts

1. **Pre-flight `get_cost: true`** avant chaque génération → afficher le coût estimé à l'utilisateur
2. **Compteur mensuel** : `video_jobs_this_month` incrémenté à chaque job, reset le 1er du mois
3. **Hard limit** : si `video_jobs_this_month >= plan.maxVideosPerMonth` → erreur `video.quotaExceeded`
4. **Alerte super admin** : si coût Higgsfield total > seuil configurable (ex. 500 USD/mois)

---

## Stripe vs CinetPay — Double passerelle

### Pourquoi deux passerelles

| Critère | Stripe | CinetPay |
|---|---|---|
| Devise | EUR, USD, XOF | **XAF**, XOF |
| Méthodes | Carte bancaire, Apple Pay | **Mobile Money** (OM, MoMo, EU), carte |
| Récurrence | Abonnements natifs | ❌ Pas de récurrence |
| Cible | Diaspora, international | **Cameroun local** |
| Frais | ~2.9% + 0.30€ | ~3-5% variable |

### Logique de choix

Le frontend propose les 2 options. L'utilisateur choisit. Côté backend :

```ts
// POST /billing/checkout/stripe → crée un Stripe Checkout session
// POST /billing/checkout/cinetpay → crée un payment CinetPay

// Le subscription est créée dans NOTRE DB avec provider = 'stripe' | 'cinetpay'
```

### Récurrence CinetPay (manuel)

CinetPay n'a pas d'abonnements. AdForge gère la récurrence :

1. **Cron quotidien** (23h UTC) : identifie les subscriptions CinetPay expirant dans ≤ 3 jours
2. **J-3** : notification email + in-app "Votre abonnement expire le XX. Renouvelez maintenant."
3. **J-1** : rappel push
4. **J+0 (expiration)** : passage en `grace_period` (3 jours supplémentaires, features actives mais banner warning)
5. **J+3** : suspension du workspace si pas de paiement
6. **J+30** : données conservées mais workspace inaccessible
7. **J+90** : données supprimées (RGPD)

### Factures

Générées automatiquement à chaque paiement réussi :
- Stockées en PDF dans R2 (`workspaces/<ws>/invoices/<invoice_id>.pdf`)
- Envoyées par email
- Accessibles dans l'UI `/billing/invoices`
- Contenu : nom workspace, plan, période, montant TTC, méthode de paiement

---

## Essai gratuit

- **Durée** : 14 jours à partir de la création du workspace
- **Fonctionnalités** : équivalent plan Pro (pour que l'utilisateur teste tout)
- **Limites** : 10 vidéos, 2 sessions WA, 2 GB stockage
- **Pas de carte requise** pour commencer l'essai
- **Fin de période** : passage automatique au plan Free (pas de facturation surprise)
- **Notification** : J-3 email "Votre essai se termine", J+0 email "Essai terminé, upgrader"

---

## Upgrades / Downgrades

### Upgrade immédiat

L'utilisateur paie la différence au prorata de la période restante.

```
Reste 15 jours sur Starter (15 000 XAF/30j = 500 XAF/j)
Upgrade vers Pro (45 000 XAF/30j = 1 500 XAF/j)
Crédit Starter : 15 × 500 = 7 500 XAF
Coût Pro restant : 15 × 1 500 = 22 500 XAF
À payer : 22 500 - 7 500 = 15 000 XAF
```

### Downgrade en fin de période

Le downgrade prend effet à la fin de la période en cours. L'utilisateur garde les features du plan actuel jusqu'à expiration.

Si les limites du nouveau plan sont dépassées (ex: 80 vidéos ce mois, downgrade vers Starter qui en permet 20), les données sont conservées mais les nouvelles créations sont bloquées.

---

## Anti-abus

1. **Free plan** : rate limit strict (3 vidéos/mois, 100 messages WA/jour, 1 post social/jour)
2. **Détection multi-compte** : si même email/téléphone crée > 3 workspaces Free → flag super admin
3. **Stripe Radar** : activé pour détection fraude carte
4. **CinetPay** : vérification côté serveur obligatoire après chaque webhook
5. **IP-based** : > 10 signups/jour depuis la même IP → captcha + review
