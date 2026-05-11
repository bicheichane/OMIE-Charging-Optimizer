# Domain Docs

How the engineering skills should consume this repo's domain documentation when exploring the codebase.

This is a single-context repo. The future backend and frontend are different implementation facets of the same OMIE Charging Optimizer product, so they share one domain vocabulary and one decision record.

## Before exploring, read these

- **`CONTEXT.md`** at the repo root for canonical product language, domain relationships, and terms to avoid.
- **`docs/product.md`** for product scope, top-level pages, app behavior, and user-facing expectations.
- **`docs/architecture.md`** for system components, local-first constraints, pricing ownership, charging control rules, cache behavior, and integration decisions.
- **`docs/adr/`** for durable architectural decisions. Read ADRs that touch the area you're about to work in.

If any of these files don't exist, proceed silently. Don't flag their absence; don't suggest creating them upfront. The producer skill (`/grill-with-docs`) creates or updates domain docs lazily when terms or decisions actually get resolved.

## File structure

This repo uses a single-context layout:

```text
/
├── AGENTS.md
├── CLAUDE.md -> AGENTS.md
├── CONTEXT.md
├── docs/
│   ├── product.md
│   ├── architecture.md
│   ├── agents/
│   └── adr/
└── src/
```

Do not infer multiple bounded contexts from the presence of frontend and backend folders. Treat them as delivery surfaces for the same product unless a future `CONTEXT-MAP.md` explicitly changes that.

## Use the glossary's vocabulary

When your output names a domain concept, such as in an issue title, refactor proposal, hypothesis, or test name, use the term as defined in `CONTEXT.md`. Don't drift to synonyms the glossary explicitly avoids.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language the project doesn't use, or there's a real gap to note for `/grill-with-docs`.

## Respect product and architecture notes

Use `docs/product.md` to keep scope and UX work aligned with the household tool this product is meant to be. Use `docs/architecture.md` to keep implementation choices aligned with local-first control, shared UI packaging, pricing ownership, and charging authority.

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR-0001 (Local Controller With Optional Read-Only Push), but worth reopening because..._
