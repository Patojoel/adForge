# Design System — AdForge

> Stack : **Tailwind CSS v4** + **shadcn/ui** + **21st.dev** (composants premium) + **Lucide React** (icônes). Tout vit dans `packages/ui-kit/` (composants partagés) et `apps/web/src/components/ui/` (shadcn copié).

---

## Palette (tokens semantic shadcn)

```css
/* apps/web/src/styles/globals.css */
:root {
  --background: 0 0% 100%;           /* blanc */
  --foreground: 222.2 84% 4.9%;      /* quasi-noir */
  --card: 0 0% 100%;
  --card-foreground: 222.2 84% 4.9%;
  --popover: 0 0% 100%;
  --popover-foreground: 222.2 84% 4.9%;
  --primary: 221.2 83.2% 53.3%;      /* bleu AdForge */
  --primary-foreground: 210 40% 98%;
  --secondary: 210 40% 96%;
  --secondary-foreground: 222.2 47.4% 11.2%;
  --muted: 210 40% 96%;
  --muted-foreground: 215.4 16.3% 46.9%;
  --accent: 210 40% 96%;
  --accent-foreground: 222.2 47.4% 11.2%;
  --destructive: 0 84.2% 60.2%;      /* rouge erreur */
  --destructive-foreground: 210 40% 98%;
  --border: 214.3 31.8% 91.4%;
  --input: 214.3 31.8% 91.4%;
  --ring: 221.2 83.2% 53.3%;
  --radius: 0.5rem;
  --success: 142.1 76.2% 36.3%;      /* vert succès */
  --warning: 38 92% 50%;             /* orange warning */
}

.dark {
  --background: 222.2 84% 4.9%;
  --foreground: 210 40% 98%;
  /* ... dark mode tokens */
}
```

**Règle** : jamais de hex en dur (`bg-[#3B82F6]`) → utiliser les tokens (`bg-primary`).

---

## Typographie

| Rôle | Classes Tailwind | Exemple |
|---|---|---|
| Page title (h1) | `text-2xl font-semibold tracking-tight` | "Catalogue produits" |
| Section title (h2) | `text-xl font-semibold` | "Informations générales" |
| Subsection (h3) | `text-lg font-medium` | "Détails du produit" |
| Body | `text-base` (14-16px) | Paragraphes |
| Meta / label | `text-sm text-muted-foreground` | "Créé le 15 mai 2026" |
| Overline | `text-xs uppercase tracking-wide text-muted-foreground` | "PARAMÈTRES" |
| Code | `font-mono text-sm` | Variables, IDs |

Font stack : `Inter` via `@fontsource/inter` (jamais Google Fonts CDN).

---

## Spacing (multiples de 4px)

| Gap entre | Classe |
|---|---|
| Icône + texte inline | `gap-2` (8px) |
| Items dans une liste | `gap-3` (12px) |
| Form fields | `space-y-4` (16px) |
| Sections dans une page | `space-y-6` (24px) |
| Page padding | `p-6` mobile / `p-8 lg:p-12` desktop |

---

## Composants clés (`packages/ui-kit/src/`)

### Button — 6 variants × 4 sizes

| Variant | Quand |
|---|---|
| `default` | CTA principal (bg-primary) |
| `secondary` | Action secondaire |
| `outline` | Actions tertiaires, formulaires |
| `ghost` | Actions discrètes, menus |
| `destructive` | Suppression |
| `link` | Navigation inline |

Props ajoutées : `loading?: boolean` (spinner + disabled), `icon?: LucideIcon`.

### Input, Textarea, Select

Tous wrappés dans `<FormField>` qui associe label + erreur + description :

```tsx
<FormField label={t('label')} error={errors.field?.message} description={t('hint')}>
  <Input {...register('field')} />
</FormField>
```

### Dialog (modal)

shadcn Radix-based. Auto-gère : focus trap, Esc, click outside, scroll lock, aria.

### DataTable

`@tanstack/react-table` wrappé avec : tri, pagination, recherche, sélection multi-ligne, actions par ligne.

### Sidebar

Dropdown menus **au clic** (pas hover) : `Product`, `WhatsApp`, `Social`, etc. Collapsible sur mobile.

### Toast / Notify

```ts
Notify.success(t('product.toast.created'))
Notify.error(t('errors.network'))
```

sonner (ou react-hot-toast) — positionnée `bottom-right`.

### EmptyState

Icône + titre + description + CTA. Pattern réutilisable pour toute liste vide.

### PageHeader

`title` + `description?` + `action?` (bouton). Barre horizontale avec bordure bottom.

---

## Icônes — Lucide React only

```tsx
import { Plus, Trash2, Edit, Search, ChevronDown, Video, Send } from 'lucide-react'
```

Taille standard : `h-4 w-4` (boutons), `h-5 w-5` (nav), `h-8 w-8` (empty states).

**Jamais** : Heroicons, FontAwesome, Material Icons, ou SVG custom sans accord.

---

## Responsive

Mobile-first : `grid-cols-1` → `sm:grid-cols-2` → `lg:grid-cols-3` → `xl:grid-cols-4`.

| Breakpoint | Usage |
|---|---|
| Base (< 640px) | Mobile portrait. 1 colonne. Sidebar cachée en drawer |
| `sm:` (≥ 640px) | Mobile paysage. 2 colonnes possible |
| `md:` (≥ 768px) | Tablette. Sidebar visible, 2-3 colonnes |
| `lg:` (≥ 1024px) | Laptop. Layout complet |
| `xl:` (≥ 1280px) | Desktop. Colonnes larges |

---

## États interactifs (obligatoires)

Chaque élément cliquable définit : **default**, **hover** (`hover:`), **focus** (`focus-visible:ring-2`), **active** (`active:scale-[0.98]`), **disabled** (`disabled:opacity-50`), **loading** (spinner).

---

## Dark mode

Géré via `class` strategy Tailwind. Toggle user : `localStorage.theme` → `.dark` sur `<html>`.

```tsx
// Composant ThemeToggle
const toggleTheme = () => {
  document.documentElement.classList.toggle('dark')
  localStorage.theme = document.documentElement.classList.contains('dark') ? 'dark' : 'light'
}
```

---

## Animations

- `transition-colors duration-150` : hover couleur
- `transition-transform duration-200` : scale
- Max `duration-300`. Au-delà = trop lent.
- Respecter `prefers-reduced-motion` (cf. `11-accessibility-auditor.md`)

---

## Anti-patterns UI

- `style={{ ... }}` → Tailwind only
- `className="text-[#hex]"` → tokens semantic
- Composant > 300 lignes → split
- Icône d'une autre lib que Lucide
- Modal sans focus trap
- Bouton sans état loading pour une action async
- Texte en dur → i18n `t('...')`
