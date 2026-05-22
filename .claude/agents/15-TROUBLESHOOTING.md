# Troubleshooting — Problèmes courants

> Problèmes fréquents en dev et prod, diagnostiqués par symptôme. Cherche ton symptôme, applique la solution.

---

## Dev local

### `pnpm dev` crash avec "port already in use"

```bash
lsof -ti:3000 | xargs kill -9    # API
lsof -ti:5173 | xargs kill -9    # Vite
pnpm dev
```

### Docker Compose : PostgreSQL "password authentication failed"

Le volume a été créé avec un ancien mot de passe.
```bash
docker compose -f infra/docker-compose.yml down -v    # ⚠️ supprime les données
docker compose -f infra/docker-compose.yml up -d
pnpm --filter @adforge/db migrate
pnpm --filter @adforge/api seed
```

### Migration Drizzle : "relation already exists"

Tu as appliqué la migration manuellement puis relancé `migrate`. Drizzle Kit track les migrations dans `drizzle/__drizzle_migrations`. Vérifier dans Drizzle Studio que la table de tracking est cohérente. Si désynchronisé en dev local, le plus rapide est de recréer le volume Docker.

### TypeScript : "Cannot find module '@/...'"

Vérifier `tsconfig.json` paths :
```json
{ "compilerOptions": { "paths": { "@/*": ["./src/*"] } } }
```
Et le `vite.config.ts` :
```ts
resolve: { alias: { '@': path.resolve(__dirname, './src') } }
```

### Tailwind : classes ignorées en build

Vérifier `tailwind.config.ts` content :
```ts
content: ['./src/**/*.{ts,tsx}', '../../packages/ui-kit/src/**/*.{ts,tsx}']
```
En monorepo, les packages externes doivent être dans le `content`.

### React Hook Form : validation ne se déclenche pas

Vérifier que `zodResolver` est bien importé et passé :
```ts
const form = useForm<T>({ resolver: zodResolver(schema) })
```
Si `mode: 'onBlur'` est configuré, la validation ne se déclenche qu'au blur, pas au submit.

### `createAppAsyncThunk` n'existe pas

C'est un helper custom, pas natif RTK. Vérifier que `apps/web/src/config/createAppAsyncThunk.ts` existe et exporte :
```ts
import { createAsyncThunk } from '@reduxjs/toolkit'
import type { RootState, AppDispatch, ExtraArgument } from './store'
export const createAppAsyncThunk = createAsyncThunk.withTypes<{
  state: RootState; dispatch: AppDispatch; extra: ExtraArgument; rejectValue: { message: string }
}>()
```

---

## Baileys / WhatsApp

### Session se déconnecte après quelques heures

Causes probables :
1. **IP instable** : Baileys est sensible aux changements d'IP. En dev local derrière un VPN, désactiver le VPN.
2. **Multi-device conflict** : le même numéro est connecté ailleurs. Aller dans WhatsApp mobile → Appareils connectés → supprimer les sessions inconnues.
3. **Rate limit WhatsApp** : trop de messages envoyés. Vérifier `WHATSAPP_MESSAGES_PER_HOUR_LIMIT`.

Solution : rescanner le QR. Si récurrent, vérifier que `authState` est bien persisté chiffré en DB (pas en fichier local).

### QR code ne s'affiche pas dans le frontend

Le WebSocket entre le worker et l'API doit être fonctionnel. Vérifier :
1. Worker whatsapp est running : `docker compose ps worker-whatsapp`
2. Redis est accessible : `docker compose exec redis redis-cli ping`
3. Le frontend écoute le bon channel WebSocket

### Messages audio non transcrits

1. Vérifier `WHISPER_API_KEY` est set
2. Vérifier que ffmpeg est installé dans l'image worker-whatsapp (`apk add ffmpeg`)
3. Tester manuellement : `curl -X POST https://api.openai.com/v1/audio/transcriptions -H "Authorization: Bearer $WHISPER_API_KEY" -F file=@test.ogg -F model=whisper-1`

---

## Higgsfield / Vidéos

### Erreur "insufficient credits" alors que le plan a des crédits

Le système vérifie les crédits AdForge (table `subscriptions.credits_remaining`), pas les crédits Higgsfield directement. Vérifier que le plan du workspace a bien des crédits restants. Si c'est un problème de sync, vérifier le cron de réconciliation.

### Job vidéo bloqué en "processing" > 15 min

1. Vérifier si Higgsfield est down : https://status.higgsfield.ai
2. Vérifier les logs worker : `docker compose logs --tail=100 worker-higgsfield`
3. Si le polling s'est arrêté, restart le worker : `docker compose restart worker-higgsfield`
4. Si Higgsfield confirme que le job est completed mais notre DB est still "processing" → mismatch d'`externalJobId`. Vérifier en DB.

### Vidéo générée mais pas visible dans l'UI

Vérifier que `outputUrl` dans `video_jobs` pointe vers R2 et que le fichier existe :
```bash
curl -I "https://cdn.adforge.com/workspaces/<ws>/videos/<job_id>.mp4"
```
Si 404 : le worker n'a pas uploadé. Vérifier `R2_ACCESS_KEY_ID` et `R2_SECRET_ACCESS_KEY`.

---

## Meta / TikTok

### "OAuthException: Invalid token" après publication

Le token Meta expire après 60 jours. Le cron de refresh J-7 a peut-être échoué. Vérifier :
```sql
SELECT id, platform, token_expires_at, last_refresh_at FROM social_accounts WHERE workspace_id = '<ws>';
```
Si expiré : l'utilisateur doit reconnecter le compte (OAuth flow).

### Instagram publish : "Media creation failed"

Causes fréquentes :
1. **Ratio vidéo** : IG Reels exige 9:16. Vérifier le ratio de la vidéo Higgsfield.
2. **Durée** : max 90s pour Reels, 60s pour Stories.
3. **Taille** : max 100 MB.
4. **Codec** : H.264 + AAC. Vérifier le format MP4.

### TikTok : "Review pending" en sandbox

L'app TikTok est en mode sandbox. Les publications ne sont visibles que par les comptes test. Pour passer en production : TikTok Developer Portal → App Review.

---

## Stripe / CinetPay

### Webhook Stripe retourne 400

1. `rawBody` activé ? → `NestFactory.create(AppModule, { rawBody: true })` dans `main.ts`
2. `STRIPE_WEBHOOK_SECRET` correct ? → comparer `.env.prod` et Stripe Dashboard
3. Si tu as recréé l'endpoint webhook dans Stripe, le signing secret a changé

### Paiement CinetPay "en attente" indéfiniment

CinetPay webhook peut être lent (jusqu'à 5 min). Si >15 min, vérifier :
1. `CINETPAY_NOTIFY_URL` pointe bien vers l'API prod (pas localhost)
2. Le firewall (UFW) autorise les requêtes entrantes sur 443
3. Le log API montre bien la réception du webhook

---

## Drizzle / PostgreSQL

### `pnpm --filter @adforge/db generate` ne détecte pas de changement

Tu as modifié `schema.ts` mais Drizzle Kit ne voit pas de diff. Vérifier :
1. `drizzle.config.ts` pointe vers le bon fichier schema
2. Le type de la colonne est supporté (ex: `vector()` nécessite le plugin pgvector)

### Queries lentes (>1s)

1. Vérifier les indexes : `EXPLAIN ANALYZE <query>` dans psql
2. Ajouter un index si sequential scan sur grande table
3. Vérifier que les relations `with: { ... }` ne font pas N+1

```sql
-- Queries les plus lentes (si pg_stat_statements activé)
SELECT query, mean_exec_time, calls FROM pg_stat_statements ORDER BY mean_exec_time DESC LIMIT 10;
```

---

## Build / CI

### GitHub Actions : "Error: Process completed with exit code 137"

Exit 137 = OOM killed. Le runner n'a pas assez de RAM. Solutions :
1. Réduire le parallélisme : `pnpm test --maxWorkers=2`
2. Utiliser `ubuntu-latest` (7 GB RAM) au lieu de `ubuntu-20.04`
3. Splitter les tests en jobs séparés

### Image Docker trop grosse (>1 GB)

Multi-stage build mal configuré. Vérifier :
1. Le stage `runtime` copie uniquement `dist/` + `node_modules`, pas le code source
2. `pnpm install --prod` dans le stage runtime (pas les devDependencies)
3. Base Alpine (`node:20-alpine`) et pas Debian

### `pnpm install` échoue en CI avec "ERR_PNPM_LOCKFILE_MISSING_DEPENDENCY"

Le lockfile est désynchronisé. En local : `pnpm install --no-frozen-lockfile` puis commit `pnpm-lock.yaml`. En CI, c'est toujours `--frozen-lockfile`.
