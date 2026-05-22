# Error Codes — Référence

> Chaque erreur métier a un code string unique, préfixé par le module. Le frontend traduit ces codes via i18n (`t(error.message)`). Le backend ne retourne **jamais** un message humain directement — uniquement le code, que le frontend localise.

---

## Format standard

```json
{
  "statusCode": 409,
  "message": "auth.emailAlreadyUsed",
  "errors": {}
}
```

- `statusCode` : HTTP status
- `message` : code d'erreur machine (= clé i18n)
- `errors` : map champ → messages (validation uniquement, status 400)

---

## Auth (`auth.*`)

| Code | HTTP | Quand |
|---|---|---|
| `auth.emailAlreadyUsed` | 409 | Signup avec email existant |
| `auth.invalidCredentials` | 401 | Email ou mot de passe incorrect |
| `auth.emailNotVerified` | 401 | Tentative login sans email vérifié |
| `auth.totpRequired` | 401 | 2FA activé mais `totpCode` non fourni |
| `auth.totpInvalid` | 401 | Code TOTP incorrect |
| `auth.accountBanned` | 403 | Compte banni par super admin |
| `auth.tokenExpired` | 401 | Access token expiré (frontend → refresh) |
| `auth.refreshTokenInvalid` | 401 | Refresh token invalide ou révoqué |
| `auth.sessionRevoked` | 401 | Session révoquée manuellement |
| `auth.resetTokenExpired` | 400 | Token reset password expiré (>1h) |
| `auth.resetTokenUsed` | 400 | Token reset déjà consommé |
| `auth.verificationTokenExpired` | 400 | Token vérification email expiré (>24h) |
| `auth.verificationTokenUsed` | 400 | Email déjà vérifié |
| `auth.passwordSameAsCurrent` | 400 | Nouveau mot de passe identique à l'ancien |
| `auth.unauthorized` | 401 | Pas de Bearer token ou token invalide |
| `auth.forbidden` | 403 | Rôle insuffisant pour cette action |
| `auth.rateLimitExceeded` | 429 | Trop de tentatives (login, forgot) |

---

## Workspaces (`workspace.*`)

| Code | HTTP | Quand |
|---|---|---|
| `workspace.notFound` | 404 | Workspace inexistant ou user n'y a pas accès |
| `workspace.quotaExceeded` | 403 | Plan limité à N workspaces, quota atteint |
| `workspace.nameAlreadyUsed` | 409 | Nom de workspace déjà pris par ce user |
| `workspace.cannotDeleteActive` | 400 | Tentative suppression workspace avec abonnement actif |
| `workspace.memberAlreadyExists` | 409 | Invitation d'un membre déjà présent |
| `workspace.cannotRemoveOwner` | 400 | Tentative de retirer le owner |
| `workspace.inviteExpired` | 400 | Lien d'invitation expiré (>7j) |
| `workspace.roleInsufficient` | 403 | Action requiert admin/owner, user est editor/viewer |
| `workspace.suspended` | 403 | Workspace suspendu par super admin |

---

## Products (`product.*`)

| Code | HTTP | Quand |
|---|---|---|
| `product.notFound` | 404 | Produit inexistant dans ce workspace |
| `product.skuAlreadyUsed` | 409 | SKU déjà utilisé dans le workspace |
| `product.importInvalidFormat` | 400 | CSV d'import mal formaté |
| `product.importPartialFailure` | 207 | Import partiel (certains succès, certains échecs) |
| `product.embeddingGenerationFailed` | 500 | Échec génération embeddings (OpenRouter down) |

---

## Videos (`video.*`)

| Code | HTTP | Quand |
|---|---|---|
| `video.notFound` | 404 | Job vidéo inexistant |
| `video.insufficientCredits` | 402 | Pas assez de crédits Higgsfield |
| `video.modelNotSupported` | 400 | Modèle Higgsfield inconnu |
| `video.invalidDuration` | 400 | Durée hors limites du modèle |
| `video.generationFailed` | 500 | Higgsfield a retourné une erreur |
| `video.generationTimeout` | 504 | Polling max atteint sans complétion |
| `video.alreadyCompleted` | 400 | Tentative retry sur un job déjà completed |
| `video.quotaExceeded` | 403 | Plan limite vidéos/mois atteinte |

---

## WhatsApp (`whatsapp.*`)

| Code | HTTP | Quand |
|---|---|---|
| `whatsapp.sessionNotFound` | 404 | Session inexistante |
| `whatsapp.sessionDisconnected` | 400 | Session déconnectée, QR à rescanner |
| `whatsapp.sessionLimitReached` | 403 | Nombre max de sessions par plan atteint |
| `whatsapp.contactNotFound` | 404 | Contact inexistant |
| `whatsapp.messageDeliveryFailed` | 500 | Échec envoi (Baileys error) |
| `whatsapp.rateLimitExceeded` | 429 | 100 msg/h par session dépassé (anti-ban) |
| `whatsapp.broadcastNotFound` | 404 | Broadcast inexistant |
| `whatsapp.broadcastAlreadySent` | 400 | Broadcast déjà envoyé |
| `whatsapp.broadcastEmpty` | 400 | Broadcast sans destinataires (filtre vide) |
| `whatsapp.botDisabled` | 400 | Bot désactivé dans les settings workspace |
| `whatsapp.transcriptionFailed` | 500 | Whisper API down ou fichier audio corrompu |

---

## Social (`social.*`)

| Code | HTTP | Quand |
|---|---|---|
| `social.accountNotFound` | 404 | Compte social inexistant |
| `social.accountDisconnected` | 400 | Token expiré + refresh échoué |
| `social.tokenRefreshFailed` | 500 | Impossible de rafraîchir le token Meta/TikTok |
| `social.publishFailed` | 500 | Publication échouée côté Meta/TikTok |
| `social.invalidMediaFormat` | 400 | Vidéo non compatible (ratio, durée, codec) |
| `social.postNotFound` | 404 | Post inexistant |
| `social.postAlreadyPublished` | 400 | Tentative modifier un post déjà publié |
| `social.platformNotSupported` | 400 | Plateforme non gérée |
| `social.permissionDenied` | 403 | Scope OAuth insuffisant côté Meta/TikTok |
| `social.duplicateAccount` | 409 | Compte social déjà connecté dans ce workspace |

---

## Campaigns (`campaign.*`)

| Code | HTTP | Quand |
|---|---|---|
| `campaign.notFound` | 404 | Campagne inexistante |
| `campaign.invalidDateRange` | 400 | `startDate > endDate` |
| `campaign.noChannelsSelected` | 400 | Aucun canal sélectionné |
| `campaign.productRequired` | 400 | Produit non associé pour génération |

---

## Billing (`billing.*`)

| Code | HTTP | Quand |
|---|---|---|
| `billing.planNotFound` | 404 | Plan inexistant |
| `billing.alreadySubscribed` | 409 | Workspace déjà sur un plan payant |
| `billing.noActiveSubscription` | 400 | Tentative cancel sans abonnement actif |
| `billing.paymentFailed` | 402 | Paiement Stripe/CinetPay refusé |
| `billing.webhookSignatureInvalid` | 400 | Signature webhook Stripe/CinetPay invalide |
| `billing.invoiceNotFound` | 404 | Facture inexistante |
| `billing.currencyMismatch` | 400 | Devise du plan ≠ devise du mode de paiement |
| `billing.trialExpired` | 403 | Période d'essai terminée, pas de plan actif |

---

## Notifications (`notification.*`)

| Code | HTTP | Quand |
|---|---|---|
| `notification.notFound` | 404 | Notification inexistante |

---

## Super Admin (`admin.*`)

| Code | HTTP | Quand |
|---|---|---|
| `admin.userNotFound` | 404 | User inexistant |
| `admin.cannotBanSelf` | 400 | Tentative ban de son propre compte |
| `admin.cannotDeleteSuperAdmin` | 400 | Tentative supprimer un autre super admin |
| `admin.impersonationDenied` | 403 | Non super_admin tente d'impersonifier |

---

## Système

| Code | HTTP | Quand |
|---|---|---|
| `validation_error` | 400 | Body Zod invalide (le champ `errors` contient le détail) |
| `internal_server_error` | 500 | Erreur non gérée (Sentry capturée) |
| `rate_limit_exceeded` | 429 | Rate limit global Throttle NestJS |
| `service_unavailable` | 503 | Tiers down (Higgsfield, Stripe, etc.) — retry possible |

---

## Pattern usage — frontend

```ts
// Dans rejectWithValue d'un createAppAsyncThunk
catch (e) {
  if (e instanceof ApiError) {
    return rejectWithValue({ message: e.code, errors: e.fieldErrors })
  }
  return rejectWithValue({ message: 'internal_server_error' })
}

// Dans un composant
const error = useAppSelector(selectAuthError)
if (error === 'auth.totpRequired') {
  // afficher le champ TOTP
} else if (error) {
  Notify.error(t(error))   // t() traduit le code en message lisible
}
```

## Pattern usage — backend

```ts
// Toujours utiliser les exceptions NestJS typées avec le code comme message
throw new ConflictException('auth.emailAlreadyUsed')
throw new UnauthorizedException('auth.invalidCredentials')
throw new NotFoundException('product.notFound')
throw new ForbiddenException('workspace.roleInsufficient')
throw new BadRequestException('video.invalidDuration')

// Pour 402 (pas d'exception NestJS native)
throw new HttpException('video.insufficientCredits', HttpStatus.PAYMENT_REQUIRED)
```
