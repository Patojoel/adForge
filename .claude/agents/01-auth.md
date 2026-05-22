# Feature : Authentification & Comptes

> Module socle. Tout le reste en dépend. À implémenter **en premier** (Phase 0).

---

## 1. User stories

- En tant que visiteur, je peux créer un compte avec email + mot de passe
- En tant que user, je dois vérifier mon email avant de me connecter
- En tant que user, je peux me connecter via Google ou Facebook (OAuth)
- En tant que user, je peux activer la 2FA TOTP pour sécuriser mon compte
- En tant que user, je peux voir mes sessions actives et révoquer une session distante
- En tant que user, je reçois un email à chaque connexion depuis un nouvel appareil
- En tant que user, je peux réinitialiser mon mot de passe
- En tant que user, je peux changer ma langue (FR/EN), timezone, avatar

---

## 2. Modèle de données (Drizzle)

```ts
// packages/db/src/schema.ts (extraits)
export const users = pgTable('users', {
  id: uuid('id').primaryKey().defaultRandom(),
  email: varchar('email', { length: 255 }).notNull().unique(),
  passwordHash: text('password_hash').notNull(),
  firstName: text('first_name'),
  lastName: text('last_name'),
  avatarUrl: text('avatar_url'),
  phone: varchar('phone', { length: 32 }),
  language: varchar('language', { length: 8 }).default('fr').notNull(),
  timezone: varchar('timezone', { length: 64 }).default('Africa/Douala').notNull(),
  globalRole: globalRoleEnum('global_role').default('customer').notNull(),
  emailVerifiedAt: timestamp('email_verified_at'),
  twofaSecret: text('twofa_secret'),       // chiffré AES-256-GCM
  twofaEnabled: boolean('twofa_enabled').default(false).notNull(),
  lastLoginAt: timestamp('last_login_at'),
  createdAt: timestamp('created_at').defaultNow().notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
})

export const sessions = pgTable('sessions', {
  id: uuid('id').primaryKey().defaultRandom(),
  userId: uuid('user_id').notNull().references(() => users.id, { onDelete: 'cascade' }),
  refreshTokenHash: text('refresh_token_hash').notNull(),
  userAgent: text('user_agent'),
  ipAddress: varchar('ip_address', { length: 45 }),
  lastUsedAt: timestamp('last_used_at').defaultNow().notNull(),
  expiresAt: timestamp('expires_at').notNull(),
  revokedAt: timestamp('revoked_at'),
  createdAt: timestamp('created_at').defaultNow().notNull(),
})

export const emailVerificationTokens = pgTable('email_verification_tokens', {
  token: varchar('token', { length: 128 }).primaryKey(),
  userId: uuid('user_id').notNull().references(() => users.id, { onDelete: 'cascade' }),
  expiresAt: timestamp('expires_at').notNull(),
  consumedAt: timestamp('consumed_at'),
})

export const passwordResetTokens = pgTable('password_reset_tokens', {
  token: varchar('token', { length: 128 }).primaryKey(),
  userId: uuid('user_id').notNull().references(() => users.id, { onDelete: 'cascade' }),
  expiresAt: timestamp('expires_at').notNull(),
  consumedAt: timestamp('consumed_at'),
})

export const failedLoginAttempts = pgTable('failed_login_attempts', {
  id: uuid('id').primaryKey().defaultRandom(),
  email: varchar('email', { length: 255 }).notNull(),
  ipAddress: varchar('ip_address', { length: 45 }),
  attemptedAt: timestamp('attempted_at').defaultNow().notNull(),
}, (t) => ({
  emailIdx: index('failed_login_email_idx').on(t.email, t.attemptedAt),
}))
```

---

## 3. Endpoints API (NestJS)

```
POST   /auth/signup                 → 201 Created
POST   /auth/login                  → 200 + access + refresh cookie
POST   /auth/refresh                → 200 + new access + rotation refresh
POST   /auth/logout                 → 204
POST   /auth/verify-email           → 200 { token }
POST   /auth/forgot-password        → 204
POST   /auth/reset-password         → 204 { token, newPassword }
POST   /auth/2fa/setup              → 200 { qrCodeDataUrl, secret } (auth required)
POST   /auth/2fa/verify             → 200 (active la 2FA)
POST   /auth/2fa/disable            → 200 (password required)

GET    /me                          → 200 { user }
PATCH  /me                          → 200 { user }
PATCH  /me/password                 → 204
GET    /me/sessions                 → 200 [{ session }]
DELETE /me/sessions/:id             → 204

GET    /oauth/google/start          → 302
GET    /oauth/google/callback       → 302 → frontend
GET    /oauth/facebook/start        → 302
GET    /oauth/facebook/callback     → 302 → frontend
```

---

## 4. Schémas Zod partagés

```ts
// packages/shared-zod/src/auth.ts
export const signupSchema = z.object({
  email: z.string().email().toLowerCase().trim(),
  password: z.string().min(12).max(128)
    .regex(/[A-Z]/, 'Une majuscule requise')
    .regex(/[a-z]/, 'Une minuscule requise')
    .regex(/[0-9]/, 'Un chiffre requis'),
  firstName: z.string().min(1).max(64).trim(),
  lastName: z.string().min(1).max(64).trim(),
  language: z.enum(['fr', 'en']).default('fr'),
})

export const loginSchema = z.object({
  email: z.string().email().toLowerCase().trim(),
  password: z.string().min(1),
  twofaCode: z.string().regex(/^\d{6}$/).optional(),
})

export const resetPasswordSchema = z.object({
  token: z.string().min(40),
  newPassword: z.string().min(12).max(128),
})

export type SignupInput = z.infer<typeof signupSchema>
export type LoginInput = z.infer<typeof loginSchema>
```

---

## 5. Frontend (RTK + hexagonal)

### Slice avec entity adapter pour les sessions

```ts
// apps/web/src/features/auth/slices/authSlice.ts
interface AuthState {
  currentUser: User | null
  status: 'idle' | 'loading' | 'authenticated' | 'unauthenticated'
  error: string | null
}

const initialState: AuthState = {
  currentUser: null,
  status: 'idle',
  error: null,
}

const authSlice = createSlice({
  name: 'auth',
  initialState,
  reducers: {
    clearAuth: (state) => {
      state.currentUser = null
      state.status = 'unauthenticated'
    },
  },
  extraReducers: (builder) => {
    builder
      .addCase(login.fulfilled, (state, action) => {
        state.currentUser = action.payload.user
        state.status = 'authenticated'
      })
      .addCase(fetchCurrentUser.fulfilled, (state, action) => {
        state.currentUser = action.payload
        state.status = 'authenticated'
      })
      .addCase(logout.fulfilled, (state) => {
        state.currentUser = null
        state.status = 'unauthenticated'
      })
  },
})
```

### Sessions séparées avec Entity Adapter

```ts
// apps/web/src/features/auth/slices/sessionsSlice.ts
export const sessionsAdapter = createEntityAdapter<Session>({
  sortComparer: (a, b) => b.lastUsedAt.localeCompare(a.lastUsedAt),
})

const sessionsSlice = createSlice({
  name: 'sessions',
  initialState: sessionsAdapter.getInitialState({ currentId: null as string | null, loading: false }),
  reducers: {
    setCurrentSessionId: (state, action: PayloadAction<string | null>) => {
      state.currentId = action.payload
    },
  },
  extraReducers: (b) => {
    b.addCase(listSessions.fulfilled, (s, a) => sessionsAdapter.setAll(s, a.payload))
     .addCase(revokeSession.fulfilled, (s, a) => sessionsAdapter.removeOne(s, a.payload))
  },
})
```

---

## 6. Cas limites à gérer

| Cas | Comportement attendu |
|---|---|
| Email déjà inscrit | 409 Conflict + message générique (anti-énumération) |
| Mot de passe trop faible | 400 + détails de la règle violée |
| 5 échecs de login en 5 min | 429 Too Many Requests + délai de 5 min |
| Token de vérif expiré | 410 Gone + lien pour renvoi |
| Refresh token volé (déjà utilisé) | Invalider TOUTES les sessions de l'user + email d'alerte |
| 2FA activée + code manquant | 401 avec `code: 'TWOFA_REQUIRED'` |
| OAuth → email déjà inscrit en password | Proposer le link manuel (login password puis link OAuth) |
| User supprime son compte mais a une subscription active | Bloquer ou annuler la subscription d'abord |

---

## 7. Tests à écrire (Vitest)

```ts
describe('auth.signup', () => {
  it('hashes password with bcrypt 12 rounds')
  it('sends verification email')
  it('rejects email already used (case-insensitive)')
  it('rejects weak password')
  it('creates audit log entry')
})

describe('auth.login', () => {
  it('returns access + refresh on valid credentials')
  it('rejects if email not verified')
  it('requires 2FA code when enabled')
  it('records failed attempt and rate-limits after 5')
  it('rotates refresh token on each use')
})

describe('auth.refresh', () => {
  it('invalidates old refresh after use')
  it('detects reuse of revoked refresh → invalidates all sessions')
})
```

---

## 8. Sécurité

Cf. **07-SECURITE.md** niveaux 2, 3, 4, 8 :
- bcrypt 12 rounds (`PasswordHasher` port)
- JWT HS256, access 15 min, refresh 30 j httpOnly Secure SameSite=Lax
- Rate limiting agressif sur `/auth/*`
- Audit log : `auth.login.success`, `auth.login.failure`, `auth.password_changed`, `auth.2fa_enabled`
- Email de notification sur nouvelle session (UA + IP)
