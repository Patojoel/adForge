# Glossaire — Termes métier AdForge

> Termes spécifiques au domaine e-commerce camerounais, à la stack technique, et au produit AdForge. Utile pour les prompts LLM, les nouvelles recrues, et la documentation.

---

## Domaine e-commerce Cameroun

| Terme | Définition |
|---|---|
| **F CFA / XAF** | Franc CFA de l'Afrique Centrale (CEMAC). Devise principale d'AdForge. 1 EUR ≈ 655 XAF. Pas de centimes (prix en entier). En DB : `priceCents` stocke en centimes quand même pour cohérence multi-devise |
| **XOF** | Franc CFA de l'Afrique de l'Ouest (UEMOA). Même valeur que XAF mais zone différente. Supporté comme devise secondaire |
| **Mobile Money** | Paiement via téléphone mobile. Principaux opérateurs Cameroun : **Orange Money** (OM), **MTN Mobile Money** (MoMo), **Express Union**. Géré par CinetPay |
| **CinetPay** | Passerelle de paiement Mobile Money et cartes pour l'Afrique. Pas d'abonnements récurrents → récurrence gérée manuellement par AdForge |
| **Broadcast** | Envoi de message WhatsApp en masse à une liste de contacts filtrés (par tags, dernière activité, etc.). Pas du spam : contacts opt-in uniquement |
| **Bot WhatsApp** | Assistant IA automatisé qui répond aux messages WhatsApp entrants. Alimenté par OpenRouter (Claude Sonnet 4) + RAG produit (pgvector) |
| **RAG** | Retrieval-Augmented Generation. Le bot cherche les produits pertinents via similarité vectorielle avant de répondre |
| **Vocal WhatsApp** | Message audio .ogg Opus envoyé par WhatsApp. Transcrit par Whisper avant traitement LLM |

---

## Produit AdForge

| Terme | Définition |
|---|---|
| **Workspace** | Espace de travail multi-tenant. 1 workspace = 1 boutique/marque. Un user peut avoir plusieurs workspaces. Chaque donnée métier est scopée par `workspaceId` |
| **Produit** | Article e-commerce : nom, description, prix, images, vidéos, tags. Peut avoir un `botContext` (contexte supplémentaire pour le bot WhatsApp) |
| **Video Job** | Demande de génération vidéo IA. Statuts : pending → processing → completed / failed. Lié à un produit (optionnel) et à un modèle Higgsfield |
| **Social Post** | Publication planifiée ou publiée sur Instagram/Facebook/TikTok. Statuts : draft → scheduled → publishing → published / failed |
| **Campaign** | Campagne éditoriale regroupant plusieurs posts sur une période. Génère automatiquement les posts via LLM + Higgsfield |
| **Session WhatsApp** | Connexion Baileys à un numéro WhatsApp. Nécessite scan QR initial. Auth state chiffré en DB |
| **Contact WhatsApp** | Personne ayant échangé avec le workspace via WhatsApp. Tags et notes pour segmentation |
| **Brand Kit** | Kit de marque du workspace : logo, couleurs, polices, ton. Utilisé pour les templates email et les prompts de génération |
| **Calendrier éditorial** | Vue calendrier des posts planifiés sur le mois. Aide à visualiser la fréquence de publication |

---

## Stack technique

| Terme | Définition |
|---|---|
| **Architecture hexagonale** | aka Ports & Adapters. Le domaine (logique métier) ne dépend de rien. Les ports (interfaces) définissent les contrats. Les adapters (implémentations) connectent le domaine au monde extérieur (HTTP, DB, tiers) |
| **Port** | Interface TypeScript pure dans `domain/ports/`. Pas de dépendance framework |
| **Adapter** | Implémentation concrète d'un port dans `infrastructure/`. Ex : `DrizzleProductRepository` implémente `ProductRepositoryPort` |
| **Entity Adapter** | Utilitaire RTK (`createEntityAdapter`) pour normaliser les collections dans le store Redux : `{ ids: string[], entities: Record<string, T> }`. Toujours avec `currentId` |
| **currentId** | Pattern AdForge : chaque slice avec entity adapter a un `currentId: string \| null` qui pointe vers la ressource active (détail, édition). Sélection via `setCurrentXxxId`, lecture via `selectCurrentXxx` |
| **Usecase triplet** | Convention frontend : chaque action = 3 fichiers : `command.ts` (input), `response.ts` (output), `usecase.ts` (`createAppAsyncThunk`) |
| **HttpProvider** | Abstraction HTTP centralisée. Tous les appels API passent par cette interface. Jamais `fetch` ou `axios` direct |
| **FakeAdapter** | Adapter qui simule un tiers sans appel réseau. Toggle via `USE_FAKE_*`. Permet de coder sans clés API |
| **Drizzle ORM** | ORM TypeScript type-safe pour PostgreSQL. Pas d'auto-migration : génération SQL + review manuelle |
| **pgvector** | Extension PostgreSQL pour stocker et requêter des vecteurs (embeddings). Utilisé pour le RAG bot WhatsApp |
| **Baileys** | Library JavaScript non-officielle pour WhatsApp Web. Fork maintenu : `@whiskeysockets/baileys` |
| **BullMQ** | Queue de jobs Redis pour Node.js. Gère les workers (WhatsApp, publisher Meta/TikTok, Higgsfield polling) |
| **CASL** | Library d'autorisation pour Node.js. Définit les abilities (can/cannot) par rôle. Utilisé avec ABAC (attribute-based access control) |
| **Turbo** | Outil de build monorepo (Turborepo). Orchestre `dev`, `build`, `test`, `lint` en parallèle avec cache |
| **GHCR** | GitHub Container Registry. Héberge les images Docker du projet |
| **Traefik** | Reverse proxy avec découverte automatique via labels Docker. Gère TLS via Let's Encrypt |

---

## Rôles utilisateur

| Rôle | Scope | Droits |
|---|---|---|
| `super_admin` | Global | Tout. Impersonation, gestion plans, feature flags, audit logs |
| `support` | Global | Lecture workspaces, lecture audit logs. Pas de modification |
| `customer` | Global | Accès à ses workspaces uniquement |
| `owner` | Workspace | Tout dans le workspace. Facturation. Suppression workspace |
| `admin` | Workspace | Gestion membres, settings, intégrations. Pas de facturation |
| `editor` | Workspace | CRUD produits, vidéos, posts, WhatsApp. Pas de settings/membres |
| `viewer` | Workspace | Lecture seule. Analytics. Pas de création/modification |

---

## Abréviations

| Abr. | Signification |
|---|---|
| WS | Workspace |
| WA | WhatsApp |
| IG | Instagram |
| FB | Facebook |
| TT | TikTok |
| DI | Dependency Injection |
| RTK | Redux Toolkit |
| RHF | React Hook Form |
| E2E | End-to-End (tests Playwright) |
| IDOR | Insecure Direct Object Reference (faille cross-tenant) |
| TOTP | Time-based One-Time Password (2FA) |
| CSP | Content Security Policy |
| SCA | Strong Customer Authentication (3D Secure) |
