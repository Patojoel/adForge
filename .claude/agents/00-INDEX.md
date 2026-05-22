# Features — Index & conventions partagées

> Un fichier par module. Chacun est **auto-suffisant** mais **ne duplique pas** ce qui est déjà dans `02-ARCHITECTURE.md` (HttpProvider, store, hooks typés, patterns d'inversion). Lis l'architecture **avant** d'entamer une feature.

## Liste des fichiers

| # | Fichier | Module | Phase |
|---|---|---|---|
| 01 | [01-auth.md](./01-auth.md) | Authentification & Comptes | 0 |
| 02 | [02-workspaces.md](./02-workspaces.md) | Workspaces & Multi-tenant | 0 |
| 03 | [03-products.md](./03-products.md) | Catalogue Produits | 1 |
| 04 | [04-videos.md](./04-videos.md) | Génération Vidéo IA (Higgsfield) | 1 |
| 05 | [05-whatsapp.md](./05-whatsapp.md) | WhatsApp Bot | 2 |
| 06 | [06-social.md](./06-social.md) | Réseaux Sociaux (Meta + TikTok) | 1 |
| 07 | [07-campaigns.md](./07-campaigns.md) | Campagnes & Calendrier éditorial | 1 |
| 08 | [08-billing.md](./08-billing.md) | Abonnements & Facturation | 3 |
| 09 | [09-analytics.md](./09-analytics.md) | Analytics & Reporting | 5 |
| 10 | [10-notifications.md](./10-notifications.md) | Notifications & Emails | 1+ |
| 11 | [11-super-admin.md](./11-super-admin.md) | Super Admin | 3 |
| 12 | [12-settings.md](./12-settings.md) | Paramètres | 0+ |

## Structure type d'un fichier feature

Chaque fichier respecte la même grille :

1. **Périmètre** — ce que la feature fait, ce qu'elle ne fait pas
2. **User stories** — du point de vue utilisateur
3. **Schemas Zod** (`packages/shared-zod/`) — source de vérité types FE/BE
4. **Domaine** — entities + ports (interfaces TS, zéro dépendance framework)
5. **Backend NestJS** — handlers (application), repository Drizzle (infra), controller (HTTP)
6. **Frontend RTK** — gateway port + adapter HTTP + slice (entity adapter + currentId) + selectors dédiés + usecases (command/response/usecase) + composants
7. **Routes API** — endpoints, méthodes, body, response, codes
8. **Flux principaux** — séquences end-to-end
9. **Tests** — unit (usecase avec MockHttpProvider / InMemoryRepository), integration NestJS, E2E Playwright
10. **Critères de done** — checklist binaire pour merger

## Conventions absolues (rappel)

- **Aucun appel HTTP direct** dans les composants ou services métier. Tout passe par `HttpProvider`.
- **Entity Adapter** + `currentId` sur toutes les collections de listes/détail.
- **Selectors dédiés** dans `<feature>Selectors.ts`. Jamais en inline dans les composants.
- **snake_case → camelCase** : transformation dans le gateway HTTP, jamais dans les composants.
- **Zod first** : schemas avant types (`z.infer<typeof schema>`).
- **`workspaceId`** : implicite via header `X-Workspace-Id`, validé par `WorkspaceGuard` côté backend.
- **CASL** : `@CheckPolicies` sur toutes les routes mutantes.
- **i18n** : `useTranslation()` partout, JAMAIS de string en dur en JSX.

## Définitions communes

```ts
// packages/shared-types/src/common.ts
export interface Paginated<T> {
  items: T[]
  total: number
  page: number
  limit: number
}

export interface BaseEntity {
  id: string
  workspaceId: string
  createdAt: string
  updatedAt: string
}

export interface ApiError {
  message: string
  status: number
  errors?: Record<string, string[]>   // validation field errors
}
```

```ts
// packages/shared-zod/src/common.ts
import { z } from 'zod'

export const paginationSchema = z.object({
  page: z.coerce.number().int().min(1).default(1),
  limit: z.coerce.number().int().min(1).max(100).default(20),
})

export const uuidSchema = z.string().uuid()
export const cuidSchema = z.string().regex(/^c[a-z0-9]{24}$/)
export const phoneSchema = z.string().regex(/^\+?[0-9]{8,15}$/)
```
