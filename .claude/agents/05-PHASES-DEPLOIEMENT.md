# 05 — Phases de déploiement & roadmap MVP

> Roadmap pragmatique pour livrer un MVP commercialisable en **10-12 semaines** (1 dev full-stack senior à temps plein, ou 2 devs mi-temps). Chaque phase a des critères de sortie clairs : avant de passer à la suivante, **tout doit fonctionner**.

---

## Vue d'ensemble

| Phase | Durée | Livrable | Status MVP |
|---|---|---|---|
| **Phase 0** : Fondations | 1-2 sem | Monorepo, DB, Auth, Infrastructure dev | ⚙️ Prérequis |
| **Phase 1** : Core Produit + Higgsfield | 3-4 sem | Catalogue + Studio vidéo + Comptes sociaux + Publication | ✅ MVP minimum |
| **Phase 2** : WhatsApp Bot | 2-3 sem | Baileys + Bot OpenRouter + Listes diffusion + Inbox | ✅ MVP commercial |
| **Phase 3** : Facturation + Multi-tenant | 2 sem | Stripe + CinetPay + Quotas + Super Admin | ✅ Lancement payant |
| **Phase 4** : Production-Ready | 1-2 sem | VPS, CI/CD, monitoring, backups, sécurité | ✅ Mise en prod |
| **Phase 5+** : Post-MVP | continu | Analytics, intégrations, scaling | 🚀 Croissance |

**MVP minimum livrable** = Phase 0 + 1 + 4 (peut commercialiser sans WhatsApp et sans facturation auto, en mode "manuel").
**MVP commercial complet** = Phase 0 + 1 + 2 + 3 + 4.

---

## Phase 0 — Fondations (1-2 semaines)

> Tout ce qui n'est **pas visible** par l'utilisateur mais sans quoi rien ne marche.

### 0.1 Setup du monorepo (jour 1-2)
- [ ] Initialiser le repo Git
- [ ] Configurer pnpm-workspace.yaml + turbo.json
- [ ] Créer la structure `apps/` et `packages/`
- [ ] Setup ESLint + Prettier + TypeScript strict (`packages/shared-config`)
- [ ] Premier commit, GitHub repo créé

### 0.2 Base de données (jour 2-3)
- [ ] `docker-compose.yml` dev avec PostgreSQL + pgvector + Redis + Mailhog
- [ ] Initialiser `packages/db` avec Drizzle
- [ ] Écrire le schema complet (cf. 02-ARCHITECTURE.md § 5)
- [ ] Générer la migration initiale
- [ ] Appliquer + vérifier dans Drizzle Studio

### 0.3 Backend NestJS skeleton (jour 3-5)
- [ ] `apps/api` : init NestJS
- [ ] Module core : `DrizzleService`, `RedisService`, `MailService`
- [ ] Health endpoint `/healthz`
- [ ] Middleware logging + correlationId
- [ ] Validation pipe Zod
- [ ] Filter d'exceptions global → réponses JSON standardisées

### 0.4 Authentification (jour 5-8)
- [ ] Module `auth` : signup, login, refresh, logout
- [ ] Bcrypt password hashing (12 rounds)
- [ ] JWT access (15 min) + refresh (30 j en httpOnly cookie)
- [ ] Email de vérification (Nodemailer + Mailhog dev)
- [ ] Reset password (token Redis TTL 1h)
- [ ] `JwtAuthGuard` global pour les routes protégées
- [ ] Seed initial : 1 super admin

### 0.5 Multi-tenant + RBAC + ABAC (jour 8-10)
- [ ] Module `workspace` : CRUD workspaces, invitations, membres
- [ ] `WorkspaceGuard` qui lit `X-Workspace-Id` header
- [ ] CASL `AbilityFactory` avec les rôles : `super_admin`, `owner`, `admin`, `editor`, `viewer`
- [ ] `PoliciesGuard` + decorator `@CheckPolicies()`
- [ ] Tests d'intégration : un editor ne peut pas supprimer un produit dont il n'est pas owner

### 0.6 Frontend skeleton (jour 10-12)
- [ ] `apps/web` : init Vite + React + TypeScript + Tailwind
- [ ] shadcn/ui + 21st.dev setup
- [ ] React Router v6 avec routes publiques + privées
- [ ] Store Redux Toolkit configuré + `extraArgument` avec `HttpProvider`
- [ ] `FetchHttpProvider` complet (auth, workspace, error handling)
- [ ] Pages login + signup fonctionnelles
- [ ] Layout principal avec Sidebar (sans contenu encore)
- [ ] i18n (react-i18next) FR + EN

### ✅ Critères de sortie Phase 0
- Un utilisateur peut s'inscrire, vérifier son email, se connecter
- Il peut créer un workspace, inviter un membre
- Les guards backend bloquent un user non autorisé
- Le frontend redirige vers `/login` si pas de session
- `pnpm dev` lance tout en local sans erreur
- `pnpm typecheck` et `pnpm lint` passent

---

## Phase 1 — Core Produit + Higgsfield (3-4 semaines)

> La proposition de valeur centrale : catalogue produits → génération vidéo IA → publication.

### 1.1 Catalogue Produits (semaine 1)
- [ ] Module backend `product` : CRUD complet avec Drizzle
- [ ] Storage R2 : upload d'images depuis le frontend (signed URL)
- [ ] Frontend : pages liste, détail, création, édition
- [ ] Slice Redux avec `createEntityAdapter` + `currentId`
- [ ] Form avec React Hook Form + Zod (`createProductSchema` partagé)
- [ ] Import CSV basique
- [ ] Tests E2E : créer un produit avec 3 images

### 1.2 Higgsfield intégration backend (semaine 2)
- [ ] Module backend `video` : modules domain/application/infrastructure
- [ ] `HiggsfieldAdapter` implémente `VideoGenerationPort`
- [ ] Endpoint `POST /videos/jobs` : crée un `video_job`, appelle Higgsfield, retourne le jobId
- [ ] Endpoint `GET /videos/jobs/:id` : statut + outputUrl si terminé
- [ ] `worker-higgsfield` : poll les jobs `pending`/`processing` toutes les 5s
- [ ] Quand `completed`, télécharge la vidéo et la pousse sur R2 + thumbnail
- [ ] Sauvegarde du score de viralité

### 1.3 Studio vidéo frontend (semaine 2-3)
- [ ] Page `/videos/studio` : assistant de génération
- [ ] Étape 1 : choix du type (Marketing Studio modes, modèles directs, photo produit)
- [ ] Étape 2 : sélection du produit (depuis le catalogue)
- [ ] Étape 3 : génération du prompt assistée (OpenRouter)
- [ ] Étape 4 : preview cost + lancement
- [ ] Page `/videos/jobs` : liste avec statut en temps réel (polling)
- [ ] Player vidéo intégré dans le détail du job

### 1.4 Soul Characters (semaine 3)
- [ ] Module `soul-character` : CRUD
- [ ] Upload 5-20 photos + appel Higgsfield train
- [ ] Polling du training (peut prendre 10 min)
- [ ] Page `/videos/souls` : liste avec preview et bouton "Marquer par défaut"
- [ ] Sélection d'un soul dans le studio vidéo

### 1.5 Comptes sociaux + OAuth (semaine 3-4)
- [ ] OAuth Facebook : `/oauth/meta/start` + `/oauth/meta/callback`
- [ ] Échange du token court → long-lived
- [ ] Récupération des Pages FB + comptes IG Business
- [ ] Chiffrement AES-256-GCM du `access_token` avant stockage
- [ ] OAuth TikTok : flow équivalent
- [ ] Page `/social/accounts` : liste des comptes connectés + bouton "Connecter"

### 1.6 Publication (semaine 4)
- [ ] `MetaPublisher` : Instagram 2-step container/publish, Facebook 1-step
- [ ] `TikTokPublisher` : inbox upload + polling
- [ ] Endpoint `POST /posts` : créer un post draft
- [ ] Endpoint `POST /posts/:id/publish` : publier immédiatement → BullMQ
- [ ] Endpoint `POST /posts/:id/schedule` : planifier
- [ ] `worker-publisher` : consumer BullMQ qui appelle le bon publisher
- [ ] Calendrier éditorial basique (vue liste + filtre par statut)

### ✅ Critères de sortie Phase 1
- Un user peut : créer un produit → générer une vidéo Higgsfield → la voir → connecter sa Page FB → publier la vidéo
- Un user peut planifier un post pour dans 1h et le voir publié au bon moment
- Les jobs Higgsfield se mettent à jour en temps réel dans l'UI
- Tous les médias sont stockés sur R2 et servis via CDN

---

## Phase 2 — WhatsApp Bot (2-3 semaines)

### 2.1 Worker WhatsApp + Baileys (semaine 1)
- [ ] `apps/worker-whatsapp` : init NestJS standalone
- [ ] `BaileysAdapter` implémente `WhatsAppGateway`
- [ ] Endpoint API `POST /whatsapp/sessions` : créer une session + retourner QR code
- [ ] Endpoint API `GET /whatsapp/sessions/:id/qr` : récupérer le QR (server-sent events)
- [ ] Persistance des auth credentials Baileys dans volume Docker
- [ ] Auto-reconnexion en cas de disconnect
- [ ] Page frontend `/whatsapp/sessions` : QR + statut

### 2.2 Réception et inbox (semaine 1-2)
- [ ] `onMessage` handler : persiste tous les messages entrants en DB
- [ ] Module `whatsapp-contact` : auto-création à la 1ère interaction
- [ ] Module `whatsapp-message` : CRUD + index par contact
- [ ] Page `/whatsapp/inbox` : vue WhatsApp-like (liste conversations + détail)
- [ ] WebSocket pour temps réel (Socket.IO ou NestJS Gateway)
- [ ] Tags + notes sur les contacts

### 2.3 Bot conversationnel (semaine 2)
- [ ] `OpenRouterAdapter` configuré
- [ ] `BotService` : construit le contexte (produit actif + FAQ + historique) → appelle LLM
- [ ] Stratégie `ProductContextStrategy` : injecte les données du produit sélectionné
- [ ] Toggle on/off bot par contact (escalade manuelle)
- [ ] Page config `/whatsapp/bot` : choix du modèle, persona, produit actif

### 2.4 Capacités multimédia (semaine 2-3)
- [ ] Audio entrant : download → Whisper → texte → bot
- [ ] Audio sortant : bot text → OpenAI TTS → envoi Baileys
- [ ] Envoi d'images depuis le catalogue produit
- [ ] Envoi de vidéos depuis Higgsfield jobs

### 2.5 Listes de diffusion (semaine 3)
- [ ] Module `broadcast` : CRUD listes
- [ ] Filtres contacts (tags, opt-in, dernière activité)
- [ ] Scheduling : date unique, cron récurrent, planning annuel
- [ ] Worker BullMQ : enfile les messages avec rate-limit (max X/min)
- [ ] Tracking : envoyés, livrés, lus
- [ ] Statuts WhatsApp planifiés (même logique)

### 2.6 Résumé conversations (semaine 3)
- [ ] Endpoint `POST /whatsapp/conversations/:id/summary` → OpenRouter résume
- [ ] Affichage dans la sidebar de l'inbox

### ✅ Critères de sortie Phase 2
- Un user scanne le QR → son numéro WhatsApp est connecté
- Un client envoie un message → le bot répond en utilisant le contexte produit
- Un client envoie un audio → le bot transcrit, comprend, répond en audio
- Un user crée une liste de diffusion programmée pour vendredi 18h → elle s'exécute
- Un user passe en mode humain → le bot s'arrête pour ce contact

---

## Phase 3 — Facturation + Multi-tenant (2 semaines)

### 3.1 Plans + Abonnements (semaine 1)
- [ ] Module `plan` + `subscription`
- [ ] Seed des 4 plans (Free, Starter, Pro, Business) en base
- [ ] Sync Stripe products/prices avec la table `plans`
- [ ] Adapter `StripeBillingAdapter` implémente `BillingPort`
- [ ] Page `/billing/subscription` : afficher le plan actuel + bouton upgrade
- [ ] Checkout Stripe (redirect to Stripe Checkout)
- [ ] Webhook `customer.subscription.*` → met à jour la DB
- [ ] Customer Portal Stripe pour gérer le moyen de paiement

### 3.2 CinetPay (semaine 1)
- [ ] Adapter `CinetPayBillingAdapter` implémente `BillingPort`
- [ ] Détection IP → suggestion du provider (Stripe vs CinetPay)
- [ ] Endpoint `/billing/cinetpay/checkout` → génère payment_url
- [ ] Webhook `/webhooks/cinetpay` avec vérif HMAC
- [ ] Cron de relance manuelle pour les abonnements proches d'expiration

### 3.3 Quotas + Pay-as-you-go (semaine 1-2)
- [ ] Compteurs en temps réel : `videos_used_this_month`, `messages_used`, etc.
- [ ] Middleware `QuotaGuard` qui vérifie avant chaque action coûteuse
- [ ] Module `credits` + `creditTransactions`
- [ ] Pre-flight Higgsfield cost check + déduction
- [ ] Alerts à 80%, 90%, 100% (email + in-app)
- [ ] Top-up packs (1k, 5k, 10k, 50k crédits) via Stripe + CinetPay

### 3.4 Super Admin (semaine 2)
- [ ] Pages `/admin/*` accessibles uniquement aux `super_admin`
- [ ] Dashboard global (MRR, ARR, top consommateurs)
- [ ] CRUD users (impersonation, reset password, ban)
- [ ] CRUD workspaces (suspension, override quotas)
- [ ] CRUD plans (modifier prix, limites)
- [ ] CRUD Higgsfield pricing (markup par modèle)
- [ ] Audit logs : recherche + filtres
- [ ] Maintenance mode toggle

### ✅ Critères de sortie Phase 3
- Un user souscrit au plan Starter via Stripe → son workspace est upgraded automatiquement
- Un user camerounais paie via Orange Money CinetPay → idem
- Si un user atteint son quota de vidéos → blocage doux + proposition d'upgrade ou top-up
- Le super admin peut modifier le prix d'un plan → reflet immédiat sur Stripe
- Le super admin peut suspendre un workspace en cliquant un bouton

---

## Phase 4 — Production-Ready (1-2 semaines)

### 4.1 VPS Hostinger (jour 1-2)
- [ ] Commande KVM 4
- [ ] Hardening SSH + UFW + Fail2ban
- [ ] Installation Docker
- [ ] DNS configurés

### 4.2 Docker production (jour 2-4)
- [ ] Dockerfiles multi-stage finalisés (web, api, migrator, ×3 workers)
- [ ] `docker-compose.prod.yml` complet
- [ ] Traefik + Let's Encrypt
- [ ] `.env.prod` rempli (tous secrets générés via openssl)
- [ ] Build + push GHCR
- [ ] Premier déploiement manuel
- [ ] Migrations Drizzle appliquées par le service `migrator`
- [ ] Seed initial en prod

### 4.3 CI/CD GitHub Actions (jour 4-5)
- [ ] Workflow `ci.yml` : tests sur PR
- [ ] Workflow `deploy.yml` : build matrix + deploy SSH sur push `main`
- [ ] Secrets GitHub configurés
- [ ] Premier déploiement automatique vert

### 4.4 Monitoring (jour 5-7)
- [ ] Sentry intégré (api + web + workers)
- [ ] UptimeRobot configuré
- [ ] Logs Docker avec rotation
- [ ] Healthchecks Docker actifs
- [ ] Backups PostgreSQL toutes les 6h (cron)

### 4.5 Sécurité finale (jour 7-9)
- [ ] Tous les secrets en variables d'env (audit)
- [ ] Chiffrement AES-256-GCM des tokens OAuth en DB
- [ ] Rate limiting NestJS (`@nestjs/throttler`)
- [ ] Helmet headers
- [ ] CORS strict
- [ ] CSP configuré côté frontend
- [ ] Audit pnpm + Snyk

### 4.6 Documentation (jour 9-10)
- [ ] README setup local
- [ ] Documentation OpenAPI Swagger
- [ ] Politique de confidentialité + CGU publiées
- [ ] URL de suppression de compte fonctionnelle (RGPD)

### ✅ Critères de sortie Phase 4
- L'app est accessible sur `https://adforge.com`
- Un push sur `main` déploie automatiquement
- Sentry reçoit les events
- UptimeRobot ping toutes les 5 min
- Un backup PostgreSQL est généré et stocké sur R2 (et restaurable)
- `https://api.adforge.com/docs` affiche Swagger

---

## Phase 5+ — Post-MVP (continu)

### Analytics avancées
- Dashboard global avec Recharts
- Insights Meta/TikTok via webhooks
- Sentiment WhatsApp
- Export CSV/PDF

### Optimisations
- Cache Redis multilayer (cf. 06-SCALABILITE.md)
- CDN configuré agressivement
- DB partitioning si nécessaire

### Nouvelles intégrations
- Shopify / WooCommerce (sync produits bidirectionnel)
- Zapier / Make webhooks
- WhatsApp Cloud API (alternative à Baileys pour clients enterprise)

### Mobile
- App PWA installable
- Notifications push

### Scaling
- Lecture replica PostgreSQL
- Multiple worker-whatsapp instances (sticky par session)
- Migration vers Kubernetes si > 1000 workspaces actifs

---

## Minimum absolu pour déployer (phase squelette)

> Si tu veux **mettre quelque chose en ligne le plus vite possible** pour valider l'idée avec des early users, voici le squelette minimum à viser sur 4 semaines :

### Squelette 4 semaines (no WhatsApp, no billing auto)

| Semaine | Focus |
|---|---|
| 1 | Phase 0 condensée (monorepo + auth + workspaces) |
| 2 | Catalogue produits + intégration Higgsfield (1 modèle seulement, ex. Seedance) |
| 3 | OAuth Meta + publication Instagram + calendrier liste simple |
| 4 | Déploiement VPS + domaine + paiement manuel (virement / lien Stripe Payment Link sans abonnement) |

À ce stade :
- Pas de bot WhatsApp (juste lien WhatsApp vers ton numéro)
- Pas de facturation auto (tu encaisses manuellement)
- Pas de TikTok (Meta only)
- Pas de super admin UI (tu modifies en SQL)
- Pas de CinetPay (tu collectes via Wave/MTN manuellement)

**Objectif** : 5-10 early adopters qui testent et payent à la main. Tu valides la valeur perçue, **puis** tu construis la facturation auto et le bot.

---

## Ordre de priorité si délai serré

Si tu dois **couper** des features, l'ordre de coupe recommandé :

1. **TikTok** (Meta suffit pour 80% des cas)
2. **Soul Characters** (Marketing Studio sans avatar marche)
3. **Recurring broadcasts** (broadcast one-shot suffit)
4. **Bot audio** (texte seul d'abord)
5. **CinetPay** (Stripe seul, mais limite les clients africains)
6. **Super Admin UI** (CRUD via SQL ou Drizzle Studio en attendant)

Ne JAMAIS couper :
- **Auth + multi-tenant + RBAC/ABAC** (impossible à rajouter proprement plus tard)
- **HttpProvider abstrait** (rajouter ça après = réécrire tout le data layer)
- **Backups + monitoring** (perte de données = mort du projet)
- **HTTPS + secrets management** (sécurité = non-négociable)
