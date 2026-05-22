# Runbooks — Procédures d'incident

> Chaque section = 1 incident type. Lire de haut en bas : diagnostic → action → vérification → post-mortem.
> Tous les commandes sont exécutées en SSH sur le VPS prod (`ssh adforge@vps -p 2222`, puis `cd ~/adforge/infra`).

---

## 1. API down (502/503)

**Symptôme** : UptimeRobot alerte, frontend affiche erreur réseau.

```bash
# Diagnostic
docker compose ps                                         # api "unhealthy" ou "exited" ?
docker compose logs --tail=200 api | grep -iE "error|fatal|crash|OOM"

# Si container crashed / exited
docker compose restart api
docker compose logs -f --tail=50 api                      # attendre "Listening on 3000"

# Si OOM killed (mémoire)
docker stats --no-stream                                  # vérifier usage RAM
docker compose down api && docker compose up -d api       # restart propre
# Si récurrent : augmenter --memory dans compose ou optimiser le code

# Vérification
curl -s https://api.adforge.com/healthz | jq .            # status: ok ?
```

---

## 2. PostgreSQL down

**Symptôme** : API logs "ECONNREFUSED 5432" ou "too many connections".

```bash
# Diagnostic
docker compose ps postgres                                # running / healthy ?
docker compose logs --tail=100 postgres | grep -iE "error|fatal|shutdown"

# Restart
docker compose restart postgres
sleep 10
docker compose exec postgres pg_isready -U adforge        # should say "accepting connections"

# Si corruption (FATAL: could not open file)
# 1. STOP everything
docker compose stop api worker-whatsapp worker-publisher worker-higgsfield
# 2. Restore backup
~/scripts/restore-postgres.sh /home/adforge/backups/postgres/adforge_LATEST.sql.gz
# 3. Restart
docker compose up -d

# Too many connections
docker compose exec postgres psql -U adforge -c "SELECT count(*) FROM pg_stat_activity;"
# Si > 90 → tuer les connexions idle
docker compose exec postgres psql -U adforge -c \
  "SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE state = 'idle' AND query_start < now() - interval '10 min';"
```

---

## 3. Redis down

**Symptôme** : API logs "ECONNREFUSED 6379", BullMQ jobs stuck.

```bash
docker compose restart redis
sleep 5
docker compose exec redis redis-cli -a "$REDIS_PASSWORD" ping    # PONG ?

# Si data persistence corrompue
docker compose stop redis
docker volume rm adforge_redis_data                              # ⚠️ perte data non critique (cache, sessions, queues)
docker compose up -d redis
```

---

## 4. Worker WhatsApp crash / déconnexion

**Symptôme** : messages entrants non traités, bot ne répond plus.

```bash
# Diagnostic
docker compose logs --tail=200 worker-whatsapp | grep -iE "error|disconnect|close|timed out"

# Restart simple
docker compose restart worker-whatsapp

# Si session Baileys corrompue (auth state invalid)
# Identifier la session problématique dans les logs
docker compose exec postgres psql -U adforge -c \
  "UPDATE whatsapp_sessions SET auth_state = NULL, status = 'disconnected' WHERE id = '<session_uuid>';"
docker compose restart worker-whatsapp
# → L'user devra rescanner le QR depuis l'UI

# Si TOUTES les sessions crash (ex: breaking change Baileys)
# Vérifier si mise à jour Baileys nécessaire
docker compose exec worker-whatsapp cat /app/node_modules/@whiskeysockets/baileys/package.json | grep version
# Comparer avec https://github.com/WhiskeySockets/Baileys/releases
```

---

## 5. Worker Higgsfield bloqué (jobs stuck)

**Symptôme** : vidéos restent en "processing" indéfiniment.

```bash
# Diagnostic
docker compose logs --tail=100 worker-higgsfield | grep -iE "error|timeout|429|5[0-9]{2}"

# Vérifier les jobs stuck
docker compose exec redis redis-cli -a "$REDIS_PASSWORD" \
  LLEN bull:higgsfield:active                                    # combien de jobs actifs ?

# Si Higgsfield API down (429 ou 5xx)
# → Rien à faire, le worker retry automatiquement. Attendre.
# Vérifier status Higgsfield : https://status.higgsfield.ai

# Si jobs vraiment stuck (> 15 min sans mouvement)
# Option 1 : restart worker (les jobs actifs sont re-enqueuées)
docker compose restart worker-higgsfield

# Option 2 : purger la queue et marquer les jobs failed en DB
docker compose exec postgres psql -U adforge -c \
  "UPDATE video_jobs SET status = 'failed', failure_reason = 'worker_restart', updated_at = NOW() WHERE status = 'processing' AND updated_at < NOW() - INTERVAL '15 minutes';"
docker compose exec redis redis-cli -a "$REDIS_PASSWORD" DEL bull:higgsfield:active
docker compose restart worker-higgsfield
```

---

## 6. Quota Higgsfield épuisé

**Symptôme** : erreur `video.insufficientCredits` pour tous les users.

```bash
# Vérifier le solde côté Higgsfield
# → Aller sur https://app.higgsfield.ai/billing
# ou via API si dispo

# Court terme : bloquer les nouvelles générations
docker compose exec postgres psql -U adforge -c \
  "INSERT INTO feature_flags (key, value) VALUES ('video_generation_paused', 'true') ON CONFLICT (key) DO UPDATE SET value = 'true';"

# Recharger les crédits Higgsfield (carte bancaire)
# Puis remettre le flag à false

# Communiquer aux users (si > 1h d'indisponibilité)
# → Notification in-app "La génération vidéo est temporairement indisponible"
```

---

## 7. Migration Drizzle cassée en prod

**Symptôme** : migrator container "exited(1)", API ne démarre pas.

```bash
# Diagnostic
docker compose logs migrator                              # voir l'erreur SQL exacte

# Si migration SQL syntaxiquement correcte mais data-incompatible
# 1. Rollback la migration (créer un fichier SQL inverse)
# 2. Appliquer manuellement

# Si migration destructive (DROP qui n'aurait pas dû passer)
# 1. STOP TOUT
docker compose stop api worker-whatsapp worker-publisher worker-higgsfield
# 2. Restaurer le backup PRE-DEPLOY
~/scripts/restore-postgres.sh /home/adforge/backups/postgres/adforge_PRE_DEPLOY.sql.gz
# 3. Rollback l'image à la version précédente
export IMAGE_TAG=sha-<previous_commit>
docker compose up -d
```

---

## 8. Stripe webhook down

**Symptôme** : paiements validés côté Stripe mais pas reflétés dans AdForge.

```bash
# Vérifier les logs webhook
docker compose logs --tail=500 api | grep -i "stripe\|webhook"

# Dashboard Stripe → Developers → Webhooks → Events
# Vérifier si events montrent "pending" ou "failed"

# Si endpoint down temporairement : Stripe retry auto (jusqu'à 72h)
# Rien à faire, les events seront re-envoyés

# Si signature invalide (secret changé ?)
# Vérifier STRIPE_WEBHOOK_SECRET dans .env.prod vs Stripe Dashboard
grep STRIPE_WEBHOOK_SECRET .env.prod
# Comparer avec : Stripe Dashboard → Developers → Webhooks → Signing secret

# Replay manuel d'un event
# Stripe Dashboard → Developers → Webhooks → Event → "Resend"
```

---

## 9. Certificat TLS expiré

**Symptôme** : navigateur "NET::ERR_CERT_DATE_INVALID".

```bash
# Traefik renouvelle auto via Let's Encrypt. Si échec :
docker compose logs traefik | grep -i "acme\|cert\|renew\|error"

# Vérifier le fichier acme.json
docker compose exec traefik cat /letsencrypt/acme.json | jq '.le.Certificates[].domain'

# Forcer renouvellement
docker compose restart traefik
sleep 30
curl -vI https://adforge.com 2>&1 | grep "expire date"

# Si Let's Encrypt bloqué (rate limit 5 certs/semaine/domaine)
# → Attendre. Ou utiliser un certificat staging LE temporairement.
```

---

## 10. Disque plein

**Symptôme** : erreurs "No space left on device", containers qui crash.

```bash
# Diagnostic
df -h                                                      # quel volume est plein ?
du -sh /var/lib/docker/                                    # Docker prend combien ?
docker system df                                           # détail par type

# Nettoyage
docker image prune -af --filter "until=72h"                # images non utilisées > 3j
docker system prune -af --volumes                          # ⚠️ ATTENTION : supprime les volumes orphelins
# Plus safe :
docker image prune -af
docker builder prune -af

# Rotation des logs
docker compose logs --tail=1 api 2>&1 | wc -c             # taille logs
# Si logs énormes : vérifier que log rotation est configurée dans compose
# driver: json-file, max-size: 10m, max-file: 5

# Purge backups anciens
find /home/adforge/backups/postgres -name "*.sql.gz" -mtime +14 -delete
```

---

## 11. Rollback complet

**Quand** : déploiement cassé, impossible à fix rapidement.

```bash
# 1. Identifier le SHA stable précédent
git log --oneline main | head -10

# 2. Backup DB actuelle (si des données ont été écrites entre-temps)
~/scripts/backup-postgres.sh

# 3. Rollback images
export IMAGE_TAG=sha-<sha_stable>
docker compose -f docker-compose.prod.yml --env-file .env.prod pull
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d

# 4. Si la migration Drizzle du deploy cassé a altéré le schema :
# Restaurer le backup d'AVANT le deploy
docker compose stop api worker-whatsapp worker-publisher worker-higgsfield
~/scripts/restore-postgres.sh /home/adforge/backups/postgres/adforge_<TIMESTAMP_AVANT>.sql.gz
docker compose up -d

# 5. Vérifier
curl -s https://api.adforge.com/healthz | jq .
```

---

## 12. Communication incident

| Délai | Action |
|---|---|
| < 5 min | Page status mise à jour (UptimeRobot ou custom) |
| < 15 min | Notification in-app banner si impact utilisateurs |
| < 30 min | Email si downtime prolongé |
| < 24h | Post-mortem interne (cause, timeline, actions) |
| < 7j | Post-mortem public si incident majeur (> 1h d'indisponibilité) |

### Template post-mortem

```markdown
# Incident — [titre court]
**Date** : YYYY-MM-DD HH:MM UTC
**Durée** : X minutes
**Impact** : [ex. "Génération vidéo indisponible pour tous les workspaces"]
**Sévérité** : P1/P2/P3

## Timeline
- HH:MM — Alerte UptimeRobot reçue
- HH:MM — Diagnostic : [cause]
- HH:MM — Action corrective : [quoi]
- HH:MM — Service restauré

## Cause racine
[1-2 phrases]

## Ce qui a bien fonctionné
- Alerte reçue en < 2 min
- Backup récent disponible

## Ce qui a mal fonctionné
- Pas de test d'intégration couvrant ce cas

## Actions correctives
- [ ] Ajouter test X (assigné, date limite)
- [ ] Améliorer monitoring Y
```
