# 01 — Fonctionnalités du projet AdForge

> Document exhaustif des fonctionnalités, modules et sous-modules. Sert de référence pour la phase d'implémentation et le design UI/UX.

---

## Sommaire

1. [Authentification & Comptes](#1-module-authentification--comptes)
2. [Workspaces & Multi-tenant](#2-module-workspaces--multi-tenant)
3. [Catalogue Produits](#3-module-catalogue-produits)
4. [Génération Vidéo IA (Higgsfield)](#4-module-génération-vidéo-ia-higgsfield)
5. [WhatsApp Bot](#5-module-whatsapp-bot)
6. [Réseaux Sociaux (Meta + TikTok)](#6-module-réseaux-sociaux-meta--tiktok)
7. [Campagnes & Calendrier éditorial](#7-module-campagnes--calendrier-éditorial)
8. [Abonnements & Facturation](#8-module-abonnements--facturation)
9. [Analytics & Reporting](#9-module-analytics--reporting)
10. [Notifications & Emails](#10-module-notifications--emails)
11. [Super Admin](#11-module-super-admin)
12. [Paramètres](#12-module-paramètres)
13. [Mapping de la sidebar](#mapping-final-de-la-sidebar)

---

## 1. Module Authentification & Comptes

### 1.1 Inscription / Connexion
- Inscription par email + mot de passe (bcrypt, 12 rounds)
- Vérification d'email via lien signé (token JWT 24h)
- Connexion avec JWT (access 15 min + refresh 30 j en httpOnly cookie)
- **OAuth Social Login** : Google, Facebook (Passport.js)
- "Mot de passe oublié" → reset avec token signé Redis (TTL 1 h)
- Magic Link (phase 2)

### 1.2 Sécurité du compte
- 2FA TOTP (authenticator app) — `speakeasy` + QR code
- Liste des sessions actives (User-Agent + IP + dernière activité)
- Révocation de session distante
- Historique de connexion (audit log immuable)
- Notification email à chaque login depuis un nouvel appareil

### 1.3 Profil utilisateur
- Avatar (upload R2 + crop), prénom, nom, téléphone, langue
- Préférences (timezone, format date, notifications)
- Lien vers les Workspace(s) de l'utilisateur

### 1.4 Gestion des rôles (RBAC) + ABAC
- **Rôles globaux** : `super_admin`, `support`, `customer`
- **Rôles workspace** : `owner`, `admin`, `editor`, `viewer`
- **ABAC** : règles fines via CASL (ex. "un editor peut publier seulement sur les comptes sociaux qu'il a connectés")
- Invitation par email d'un membre dans un workspace
- Acceptation d'invitation avec création de compte ou rattachement

---

## 2. Module Workspaces & Multi-tenant

### 2.1 Workspaces
- Création (nom, logo, secteur d'activité, langue principale)
- Switch de workspace dans la sidebar (utilisateur peut appartenir à plusieurs)
- Chaque workspace possède **son propre abonnement** Stripe/CinetPay
- Suspension / archivage (super admin uniquement)

### 2.2 Brand Kit
- Couleurs primaires/secondaires (color picker + HEX)
- Logo principal + variantes (R2 upload)
- Police d'écriture (Google Fonts list)
- Ton de communication (présélections : "professionnel", "fun", "expert", "premium", "amical")
- Hashtags récurrents
- Réutilisé automatiquement dans Higgsfield Marketing Studio

### 2.3 Membres & permissions
- Liste des membres (rôle, dernière activité)
- Modification des rôles
- Retrait d'un membre
- Logs d'activité par membre

---

## 3. Module Catalogue Produits

### 3.1 Gestion des produits
- CRUD : nom, description longue, prix, devise, SKU, catégorie, tags
- Galerie d'images (R2, max 10, drag & drop reorder)
- Vidéos produit (max 5)
- Variantes : taille, couleur, matière (clé/valeur libre)
- État du stock (optionnel)
- Lien externe (Shopify, WooCommerce, etc.)

### 3.2 Import / Export
- Import CSV avec mapping de colonnes
- Import depuis URL (scraping basique titre/description/images)
- Export CSV / JSON pour backup

### 3.3 Contexte produit pour le bot WhatsApp
- Champ "Contexte conversationnel" (texte long) injecté dans le prompt système du bot
- FAQ produit (liste Q/R)
- Objections fréquentes & réponses (vector embedding pour RAG via pgvector)
- Toggle "Activer ce produit dans le bot WhatsApp"

---

## 4. Module Génération Vidéo IA (Higgsfield)

### 4.1 Studio de génération
- Sélection du type de média :
  - **Vidéo Marketing Studio** : UGC, UGC how-to, unboxing, product showcase, product review, TV spot, virtual try-on, wild card
  - **Vidéo Generation directe** : Seedance 2.0, Kling 3.0, Kling Turbo, Veo 3
  - **Photo produit** : product_shot, lifestyle_scene, hero_banner, social_carousel, ad_creative_pack, pinterest_pin, virtual_model_tryout, conceptual_product
- Sélection du produit dans le catalogue → injection auto image + description
- Sélection de l'**avatar Soul Character** (si entraîné)
- Génération du prompt assistée par OpenRouter (Claude/GPT-4)
- Aspect ratio : 9:16, 16:9, 1:1, 4:5
- Durée : 3-15 secondes

### 4.2 Soul Characters (avatars IA réutilisables)
- Création : upload 5-20 photos d'un visage
- Entraînement Higgsfield (~10 min, polling status)
- Nommage et description de l'avatar
- Marquage "Avatar par défaut" du workspace
- Réutilisation dans toutes les vidéos UGC

### 4.3 Tracking & jobs
- Liste des jobs (en cours, terminés, échoués)
- Polling status toutes les 5s (worker dédié)
- Aperçu vidéo + score de viralité (Higgsfield Virality Predictor)
- Téléchargement, partage, ajout à un post

### 4.4 Comptabilité crédits Higgsfield
- Affichage du solde crédits consommés / restants
- **Estimation du coût avant lancement** (Higgsfield `get_cost: true`)
- Blocage si quota mensuel dépassé pour le plan en cours
- Historique des transactions crédits
- **Pricing dynamique** : chaque modèle Higgsfield a un `costMultiplier` configurable par le super admin

---

## 5. Module WhatsApp Bot

### 5.1 Connexion WhatsApp (Baileys via adapter)
- Liaison du numéro via QR code (scan depuis l'app mobile)
- Statut de session : actif, déconnecté, reconnexion en cours
- Reconnexion automatique avec retry exponentiel
- Multi-device (plusieurs numéros par workspace)
- **Architecture adapter** : interface `WhatsAppGateway` → `BaileysAdapter` aujourd'hui, `CloudApiAdapter` plus tard sans toucher au domaine

### 5.2 Bot IA conversationnel (OpenRouter)
- Choix du modèle : Claude Sonnet 4, GPT-4o, Gemini, Llama 3.3 (via OpenRouter)
- **Contexte produit** : sélection d'un produit → le bot répond avec ses données
- **RAG** : embeddings pgvector des descriptions produits + FAQ + objections
- Support multilingue (détection auto langue du client)
- Personnalité paramétrable (formelle, amicale, vendeuse)
- Mode "Bot + Humain" : escalade automatique si le bot ne sait pas

### 5.3 Capacités multimédia
- **Lecture audio entrant** : transcription via OpenAI Whisper (ou Deepgram)
- **Réponse audio** : génération via OpenAI TTS (ou ElevenLabs) → envoi vocal Baileys
- **Envoi d'images** : pioche dans la galerie produit ou dans les médias générés Higgsfield
- **Envoi de vidéos** : depuis le catalogue Higgsfield
- **Réponse textuelle** : formatage WhatsApp (gras `*texte*`, italique `_texte_`, listes)
- **Stickers, emojis, réactions** : supportés Baileys
- **Documents** : envoi de PDF (catalogue, devis)

### 5.4 Statuts WhatsApp (Stories)
- Planification de statuts (image, vidéo, texte)
- Récurrence : quotidien, hebdomadaire, mensuel
- Aperçu avant publication
- Calendrier des statuts à venir

### 5.5 Listes de diffusion
- Création de listes (segments de contacts)
- Filtres : tag, dernière interaction, ville, langue
- Composition du message (texte + média)
- **Scheduling complexe** :
  - Date unique
  - Récurrent : cron-like (jour de la semaine, heure)
  - Planning annuel (ex. tous les vendredis à 18 h pendant un an)
  - Limitation anti-spam (max X messages/heure)
- Suivi : envoyés, livrés, lus, répondus

### 5.6 Gestion des contacts
- Import depuis carnet WhatsApp (Baileys)
- Tags personnalisés (max 20 par contact)
- Notes manuelles
- Score d'engagement automatique
- Marquage opt-in / opt-out (RGPD)
- Recherche full-text dans les contacts

### 5.7 Conversations & inbox
- Vue inbox unifiée (toutes conversations, par contact)
- Reprise manuelle (passer du bot → humain en un clic)
- Tagging de conversation
- **Résumé automatique** d'une conversation : OpenRouter génère résumé + intent + sentiment
- Export conversation (PDF, JSON)

### 5.8 Quick replies & templates
- Bibliothèque de réponses rapides (raccourcis clavier)
- Templates de relance (panier abandonné, post-achat, anniversaire)
- Triggers automatiques (nouveau contact → message de bienvenue)

---

## 6. Module Réseaux Sociaux (Meta + TikTok)

### 6.1 Connexion des comptes
- **Facebook Pages** : OAuth Meta, multi-pages par workspace
- **Instagram Business** : OAuth via Facebook (compte Business obligatoire)
- **TikTok Business** : OAuth TikTok Business API
- Stockage des access tokens (**chiffrés AES-256-GCM** en base)
- Refresh automatique des tokens longue durée (60 jours Meta)
- Statut : connecté, expiré, révoqué

### 6.2 Publication
- Composition du post : caption, hashtags, médias
- Aperçu par plateforme (rendu IG vs FB vs TikTok)
- **Formats supportés** :
  - Facebook : feed photo, feed video, story
  - Instagram : feed photo, feed video, reel, carousel, story
  - TikTok : video feed, video reel
- Sélection multi-comptes (publier le même post sur N pages/comptes)
- Mention de comptes, géolocalisation (IG/FB)

### 6.3 Programmation
- Publier maintenant
- Planifier (date + heure + timezone)
- Recurring (post hebdomadaire récurrent)
- File d'attente intelligente (best-time-to-post par audience)
- Brouillons sauvegardés

### 6.4 Calendrier éditorial
- Vue mois / semaine / liste
- Drag & drop pour déplacer un post programmé
- Code couleur par plateforme et campagne
- Filtres par compte, par campagne, par statut

### 6.5 Suivi des publications
- Statut : brouillon, programmé, en cours, publié, échoué
- Logs d'erreur (Meta error codes, TikTok error codes)
- Re-tentative manuelle
- Récupération automatique des insights post-publication (likes, vues, commentaires, partages)

---

## 7. Module Campagnes & Calendrier éditorial

### 7.1 Campagnes
- CRUD : nom, objectif (sell, awareness, engagement), période, budget estimé
- Association de posts à une campagne
- Association de produits à une campagne
- Tags et notes

### 7.2 Vue Kanban des contenus
- Colonnes : Idées → Brouillons → En production → Programmés → Publiés
- Drag & drop entre colonnes
- Cards avec aperçu visuel

### 7.3 Génération automatique de calendrier
- Brief : "Lance la campagne X sur 30 jours, 5 posts/semaine, mix UGC + showcase"
- OpenRouter génère un plan éditorial complet (dates + types de contenu)
- Validation manuelle avant exécution

---

## 8. Module Abonnements & Facturation

### 8.1 Plans (configurables par super admin)
- **Free** : 1 workspace, 5 vidéos/mois, 1 compte social, 100 messages bot
- **Starter** : 1 workspace, 30 vidéos/mois, 3 comptes sociaux, 1k messages bot, 1 numéro WhatsApp
- **Pro** : 3 workspaces, 100 vidéos/mois, 10 comptes sociaux, 10k messages bot, 3 numéros WhatsApp
- **Business** : workspaces illimités, 500 vidéos/mois, comptes illimités, messages illimités
- **Custom** : sur devis (super admin)

### 8.2 Passerelles de paiement
- **Stripe** : cartes internationales (Visa, Mastercard, Amex), Apple Pay, Google Pay
- **CinetPay** : Mobile Money MTN, Orange Money, Moov, Wave, cartes locales (Cameroun, Côte d'Ivoire, Sénégal, Mali, Togo, Burkina, Bénin, Niger, Guinée)
- Sélection auto-suggérée selon la géolocalisation IP du client

### 8.3 Cycles de facturation
- Mensuel
- Annuel (-20 % de remise)
- Pro-rata lors d'upgrade en cours de cycle
- Coupons / codes promo (création super admin)

### 8.4 Quotas & overages
- Compteurs en temps réel : vidéos générées, messages envoyés, comptes connectés
- **Overage Higgsfield** :
  - Chaque génération est trackée avec son coût Higgsfield réel
  - Markup configurable par le super admin (ex. coût × 1.4)
  - Au-delà du quota inclus, facturation au crédit (pay-as-you-go)
  - Alerte à 80 %, 90 %, 100 % du quota
- Blocage doux à 110 % (re-essayer après upgrade ou recharge)

### 8.5 Recharge de crédits (top-up)
- Achat de packs de crédits (1k, 5k, 10k, 50k)
- Crédits non-périmables (durée 12 mois)
- Affichage du solde dans la topbar

### 8.6 Factures & historique
- Génération automatique de factures PDF (entête personnalisée par super admin)
- Téléchargement, envoi par email
- Historique complet des transactions
- Récap mensuel de consommation détaillée

### 8.7 Dashboard d'abonnement (côté client)
- Plan actuel + date de renouvellement
- Consommation en temps réel (vidéos, messages, comptes)
- Upgrade / downgrade en un clic
- Annulation (avec confirmation et délai de grâce jusqu'à fin de cycle)
- Mise à jour du moyen de paiement

---

## 9. Module Analytics & Reporting

### 9.1 Dashboard principal
- KPIs : posts publiés, taux d'engagement moyen, croissance followers, conversions WhatsApp
- Graphiques (Recharts) : évolution sur 7/30/90 jours
- Top 5 contenus performants
- Heatmap des heures de publication optimales

### 9.2 Analytics par plateforme
- **Meta** : reach, impressions, engagement rate, follower growth
- **Instagram** : reels views, story exits, saves
- **TikTok** : views, completion rate, shares, comments
- Récupération via webhooks ou polling périodique

### 9.3 Analytics WhatsApp
- Volume conversations / jour
- Temps de réponse moyen (bot vs humain)
- Taux de résolution sans intervention humaine
- Sentiment global (positif / neutre / négatif)
- Produits les plus discutés

### 9.4 Reports exportables
- PDF mensuel automatique (envoi email)
- Export CSV des datas brutes
- Webhooks pour intégration externe (Zapier, Make)

---

## 10. Module Notifications & Emails

### 10.1 Notifications in-app
- Cloche dans la topbar avec compteur
- Liste des notifications (lues / non lues)
- Catégories : système, social, whatsapp, facturation, équipe
- Préférences fines par catégorie (email / in-app / les deux)

### 10.2 Emails transactionnels (Nodemailer côté backend)
- Bienvenue + vérification email
- Reset password
- Confirmation paiement, échec paiement
- Invitation membre workspace
- Alertes de quota
- Récap hebdomadaire / mensuel
- Templates HTML responsive (MJML compilé)

### 10.3 Notifications push (phase 2)
- Web Push (PWA) pour alertes critiques (échec publication, message client urgent)

---

## 11. Module Super Admin

> Accessible uniquement aux utilisateurs avec rôle global `super_admin`.

### 11.1 Tableau de bord global
- Nb total workspaces, utilisateurs, MRR, ARR
- Workspaces actifs vs inactifs (30 j)
- Top consommateurs Higgsfield
- Graphique des inscriptions et churns

### 11.2 Gestion des utilisateurs
- **CRUD complet** sur tous les utilisateurs (lecture, modification, suppression, ajout)
- Impersonation (login as) avec audit log
- Reset password forcé
- Bannissement

### 11.3 Gestion des workspaces
- CRUD complet
- Vue détail : membres, abonnement, consommation, médias générés
- Suspension / réactivation
- Override de quota (ajout manuel de crédits)

### 11.4 Gestion des plans & tarifs
- CRUD des plans (Free, Starter, Pro, Business, Custom)
- Modification des limites (vidéos/mois, comptes, messages)
- Modification des prix (Stripe products sync auto)
- Création de codes promo

### 11.5 Gestion du pricing Higgsfield
- Configuration du **markup** par modèle Higgsfield :
  - `seedance_2_0` → coût × 1.4
  - `kling3_0` → coût × 1.5
  - `marketing_studio_ugc` → coût × 1.3
- Override par workspace (négociation enterprise)

### 11.6 Audit logs
- Toutes les actions sensibles loggées : connexion super admin, modif plan, impersonation, suppression compte
- Recherche full-text + filtres date/user/action

### 11.7 Configuration plateforme
- Variables d'environnement modifiables (clés API tiers)
- Feature flags (activer/désactiver TikTok, etc.)
- Maintenance mode (bandeau global)
- Status page interne

### 11.8 Support & tickets
- Liste des demandes de support
- Réponse par email depuis l'interface
- Catégorisation des tickets

---

## 12. Module Paramètres

### 12.1 Paramètres workspace
- Informations générales (nom, logo, langue)
- Brand kit
- Membres et invitations
- Comptes sociaux connectés
- Numéros WhatsApp
- Webhooks sortants (URL custom pour events)

### 12.2 Paramètres compte utilisateur
- Profil
- Sécurité (mot de passe, 2FA, sessions)
- Notifications
- Langue & timezone

### 12.3 Intégrations
- Zapier / Make (via webhooks)
- Shopify / WooCommerce (sync produits, phase 2)
- Google Analytics / Meta Pixel (tracking)

### 12.4 API & Webhooks
- Génération de clés API (scopes restreints)
- Documentation API (Swagger auto-générée NestJS)
- Webhooks sortants configurables (post.published, message.received, etc.)

---

## Mapping final de la sidebar

> Voir **02-ARCHITECTURE.md** § "Sidebar avec menus déroulants" pour le composant React complet.

| Module parent | Sous-modules (dropdown au clic) |
|---|---|
| Dashboard | Vue d'ensemble, Activité récente |
| Produits | Catalogue, Variantes, Import, Contextes bot |
| Vidéos IA | Studio, Soul Characters, Mes générations, Crédits |
| WhatsApp | Inbox, Bot config, Contacts, Listes diffusion, Statuts, Templates |
| Réseaux sociaux | Comptes, Calendrier, Publications, Brouillons |
| Campagnes | Liste, Calendrier, Kanban |
| Analytics | Vue globale, Par plateforme, WhatsApp, Exports |
| Facturation | Mon abonnement, Crédits, Factures, Méthodes de paiement |
| Équipe | Membres, Invitations, Rôles |
| Paramètres | Workspace, Profil, Intégrations, API |
| Super Admin* | Dashboard global, Users, Workspaces, Plans, Pricing, Audit, Config |

\* Visible uniquement pour `super_admin`.
