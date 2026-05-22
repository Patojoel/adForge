# Feature : Workspaces & Multi-tenant

> Pilier de l'isolation. Chaque ressource (produit, vidéo, compte social, message…) est rattachée à un `workspaceId`. Aucun accès cross-workspace possible.

---

## 1. User stories

- En tant qu'user, je crée un workspace (premier workspace auto à l'inscription)
- En tant que owner, j'invite des membres par email avec un rôle
- En tant que membre, je passe d'un workspace à l'autre dans la sidebar
- En tant qu'owner, je configure le Brand Kit (couleurs, logo, ton)
- En tant qu'owner, je transfère la propriété à un autre membre
- En tant qu'owner, je supprime le workspace (avec confirmation typée du slug)

---

## 2. Modèle de données

```ts
export const workspaces = pgTable('workspaces', {
  id: uuid('id').primaryKey().defaultRandom(),
  name: text('name').notNull(),
  slug: varchar('slug', { length: 64 }).notNull().unique(),
  ownerId: uuid('owner_id').notNull().references(() => users.id, { onDelete: 'restrict' }),
  industry: text('industry'),
  language: varchar('language', { length: 8 }).default('fr').notNull(),
  logoUrl: text('logo_url'),
  brandKit: jsonb('brand_kit').$type<BrandKit>(),
  isSuspended: boolean('is_suspended').default(false).notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
})

export const workspaceMembers = pgTable('workspace_members', {
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  userId: uuid('user_id').notNull().references(() => users.id, { onDelete: 'cascade' }),
  role: workspaceRoleEnum('role').notNull(),     // owner | admin | editor | viewer
  joinedAt: timestamp('joined_at').defaultNow().notNull(),
}, (t) => ({ pk: primaryKey({ columns: [t.workspaceId, t.userId] }) }))

export const workspaceInvitations = pgTable('workspace_invitations', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  email: varchar('email', { length: 255 }).notNull(),
  role: workspaceRoleEnum('role').notNull(),
  invitedById: uuid('invited_by_id').notNull().references(() => users.id),
  token: varchar('token', { length: 128 }).notNull().unique(),
  expiresAt: timestamp('expires_at').notNull(),
  acceptedAt: timestamp('accepted_at'),
  createdAt: timestamp('created_at').defaultNow().notNull(),
})

export interface BrandKit {
  colors: { primary: string; secondary: string; accent: string }
  fonts: { heading: string; body: string }
  tone: 'professional' | 'friendly' | 'expert' | 'premium' | 'casual'
  hashtags?: string[]
  logoUrl?: string
}
```

---

## 3. Endpoints API

```
GET    /workspaces                                  → 200 (workspaces de l'user)
POST   /workspaces                                  → 201
GET    /workspaces/:id                              → 200
PATCH  /workspaces/:id                              → 200 (admin+)
DELETE /workspaces/:id                              → 204 (owner only)
PATCH  /workspaces/:id/brand-kit                    → 200 (admin+)
POST   /workspaces/:id/transfer                     → 200 { newOwnerId } (owner)

GET    /workspaces/:id/members                      → 200
PATCH  /workspaces/:id/members/:userId              → 200 { role } (admin+)
DELETE /workspaces/:id/members/:userId              → 204 (admin+)

POST   /workspaces/:id/invitations                  → 201 { email, role } (admin+)
GET    /workspaces/:id/invitations                  → 200
DELETE /workspaces/:id/invitations/:invId           → 204
POST   /invitations/:token/accept                   → 200 (any user)
```

---

## 4. Guards critiques

### WorkspaceGuard (toujours actif)

Cf. **02-ARCHITECTURE.md § 4.8**. Lit `X-Workspace-Id`, vérifie appartenance, expose `req.workspaceId`.

### PoliciesGuard (CASL)

```ts
// Exemples
@CheckPolicies((ab) => ab.can('update', 'Workspace'))           // admin+
@CheckPolicies((ab) => ab.can('delete', 'Workspace'))           // owner only
@CheckPolicies((ab) => ab.can('manage', 'WorkspaceMember'))     // admin+
```

---

## 5. Frontend

### WorkspaceSwitcher (sidebar)

Stocke `activeWorkspaceId` dans :
- localStorage `adforge:active-workspace`
- État Redux (synced from localStorage au boot)

Au changement de workspace :
- Reset des slices `products`, `videos`, `whatsapp`, etc. (action globale `workspaceChanged`)
- Reload des données du nouveau workspace
- L'`X-Workspace-Id` du `FetchHttpProvider` pointe vers `getActiveWorkspaceId()`

### Brand Kit Editor

Form RHF + Zod (`brandKitSchema`). Picker couleur (shadcn) + dropdown fonts Google.

---

## 6. Cas limites

| Cas | Comportement |
|---|---|
| User supprimé alors qu'owner d'un workspace | `onDelete: 'restrict'` → bloque, force transfert avant |
| Dernier admin retiré | Forbidden, garantir ≥ 1 admin |
| Slug déjà pris | Suggérer alternative `acme-corp-2` |
| Invitation envoyée 2× | Réutiliser l'invitation existante (update expiresAt) |
| User accepte invitation mais email différent | Match par token, peu importe l'email actuel |
| Workspace suspendu | Read-only pour tous, banner global |

---

## 7. Tests

```ts
describe('workspace isolation', () => {
  it('user from workspace A cannot read products of workspace B → 404')
  it('user without role → 403 on any endpoint')
  it('viewer cannot create product → 403')
  it('editor can create but not delete product of another editor → 403')
})

describe('invitations', () => {
  it('sends email with signed token')
  it('expires after 7 days')
  it('cannot accept twice')
})
```
