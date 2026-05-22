# AdForge — Agents Claude Code

> Suite de 15 sous-agents spécialisés qui encodent les conventions du projet AdForge. À placer dans `.claude/agents/` à la racine du repo. Claude Code les délègue automatiquement selon le `description`.

---

## Installation

```bash
# Depuis la racine du projet AdForge
mkdir -p .claude/agents
cp docs/.claude/agents/*.md .claude/agents/
# Les agents sont auto-découverts par Claude Code au démarrage
```

Pour les rendre disponibles globalement (tous tes projets) : `~/.claude/agents/` au lieu de `.claude/agents/`.

---

## Les 15 agents

| # | Agent | Rôle | Quand |
|---|---|---|---|
| 1 | **architect-guardian** | Garde-fou des frontières hexagonales | Proactif sur chaque édition de `apps/**/src/**` |
| 2 | **frontend-feature-builder** | Scaffold features React + RTK + entity adapter | Sur demande "ajoute une feature frontend X" |
| 3 | **backend-module-builder** | Scaffold modules NestJS hexagonaux | Sur demande "ajoute un module backend X" |
| 4 | **drizzle-schema-curator** | Schema Drizzle + migrations + multi-tenant | Toute modification de `packages/db/` |
| 5 | **code-reviewer** | Review de code généraliste | Avant chaque commit/PR |
| 6 | **refactoring-specialist** | Refacto chirurgical sans casser les frontières | Demandes de refacto |
| 7 | **security-reviewer** | Audit sécurité automatique | Avant merge PR + sur changements sensibles |
| 8 | **test-engineer** | Génération tests unit/integration/E2E | Après ajout de feature, avant merge |
| 9 | **i18n-translator** | Gestion traductions FR/EN | Détection strings en dur, ajout libellés |
| 10 | **ui-design-curator** | Composants UI Tailwind + shadcn/21st.dev cohérents | Création de composants |
| 11 | **accessibility-auditor** | WCAG 2.2 AA, ARIA, contrastes, navigation clavier | Avant merge composants UI |
| 12 | **integration-specialist** | Tiers (Higgsfield, OpenRouter, Meta, TikTok, Stripe, CinetPay, Baileys, R2) | Intégration ou modif d'un adapter tiers |
| 13 | **devops-orchestrator** | Docker, CI/CD GitHub Actions, VPS Hostinger, monitoring | Modifs `infra/`, `.github/workflows/`, backups |
| 14 | **docs-curator** | Maintient `docs/` synchronisé avec le code | Après merge feature |
| 15 | **feature-spec-translator** | Traduit une demande user en spec hexagonale | Début de tout nouveau ticket produit |

---

## Workflow type — "ajouter une feature"

```
1. feature-spec-translator   → produit la spec technique hexagonale
2. drizzle-schema-curator    → schema + migration si nouvelle table
3. backend-module-builder    → scaffold module NestJS
4. frontend-feature-builder  → scaffold feature React
5. integration-specialist    → adapter tiers si besoin
6. ui-design-curator         → composants UI
7. i18n-translator           → libellés FR + EN
8. test-engineer             → tests à tous niveaux
9. architect-guardian        → valide les frontières (auto)
10. accessibility-auditor    → valide a11y (auto)
11. security-reviewer        → audit sécurité
12. code-reviewer            → review générale
13. docs-curator             → met à jour docs
14. devops-orchestrator      → si changement déploiement
```

---

## Conventions partagées (rappel — TOUS les agents)

Chaque agent connaît ces règles. Elles ne sont **jamais négociables** :

- **Hexagonal strict** : domaine ne dépend de rien (pas d'import depuis `infra/`, pas de framework).
- **Inversion HTTP** : tout passe par `HttpProvider` côté frontend, par un port côté backend pour les tiers.
- **Drizzle** : pas de raw SQL hors migrations. Type-safe via `InferSelectModel`.
- **Multi-tenant** : aucune query backend sans `workspaceId` dans le `WHERE`.
- **Entity Adapter** : toutes les collections RTK utilisent `createEntityAdapter`. Le ID sélectionné vit dans `currentId`.
- **Selectors dédiés** : dans `<feature>Selectors.ts`, jamais inline dans les composants.
- **Zod first** : schémas avant types, partagés FE/BE via `packages/shared-zod`.
- **snake_case → camelCase** : transformation **dans le gateway HTTP**. Jamais dans l'UI ni dans le domaine.
- **i18n** : `useTranslation()` partout, aucune string en dur.
- **TypeScript strict** : pas de `any`, pas de `as unknown as X`. Type guards et discriminated unions.
- **Path alias `@/`** : jamais de `../../../`.
- **Tailwind + cn()** : pas d'inline styles, pas de CSS modules.

---

## Frontmatter standard

Tous les agents utilisent ce format YAML :

```yaml
---
name: agent-name
description: When to invoke. Use proactively when X. Mention specific triggers.
tools: Read, Write, Edit, Bash, Glob, Grep, ...
model: sonnet | opus  # opus pour agents critiques (architect, security)
---
```
