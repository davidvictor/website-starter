---
status: active
owner: agents
created: 2026-05-15
updated: 2026-05-15
source: PayloadCMS backend architecture evaluation
supersedes:
superseded_by:
---

# Plan: PayloadCMS Backend Integration

## Overview

Evaluate and, if approved, implement PayloadCMS as a first-class selectable
backend for Website Starter without fragmenting the repo or duplicating
frontend logic.

The recommended direction is a **single-repo hybrid model**:

- Static file-backed content remains the default starter mode.
- PayloadCMS becomes an optional, deeply integrated backend profile inside the
  same repo.
- The frontend talks to a provider-neutral content contract, not directly to
  `brand.ts` or Payload schemas.
- Block variants, theme derivation, dev panel, page composition, and internal
  review routes stay shared across all content providers.

This plan is intentionally not an implementation approval. It exists so the
team can evaluate scope, risks, and sequencing later.

## Reference Docs

- Existing forward-compat contract:
  [`../PAYLOAD_CMS_FUTURE.md`](../PAYLOAD_CMS_FUTURE.md)
- Payload installation:
  <https://payloadcms.com/docs/getting-started/installation>
- Payload config:
  <https://payloadcms.com/docs/configuration/overview>
- Payload collections:
  <https://payloadcms.com/docs/configuration/collections>
- Payload globals:
  <https://payloadcms.com/docs/configuration/globals>
- Payload Local API:
  <https://payloadcms.com/docs/local-api/overview>
- Payload REST API:
  <https://payloadcms.com/docs/rest-api/overview>
- Payload GraphQL:
  <https://payloadcms.com/docs/graphql/overview>
- Payload drafts and preview:
  <https://payloadcms.com/docs/versions/drafts>
  and <https://payloadcms.com/docs/admin/preview>

## Current State

- Content currently lives in `src/lib/brand.ts`.
- `src/lib/brand-resolver.ts` maps that content into typed block props.
- Block variants consume shared prop shapes from `src/components/blocks/props.ts`.
- `docs/PAYLOAD_CMS_FUTURE.md` already says future CMS work should preserve the
  frontend by introducing a thin content wrapper.
- `package.json` does not include Payload dependencies yet.
- `next.config.ts` currently keeps `cacheComponents: true`, which must remain
  unless a future implementation proves a safe alternative and documents it.
- `src/config/env.ts` has no CMS/database/storage variables yet.

## What Counts as PayloadCMS-Based

A site should only be called PayloadCMS-based when it has all of the following:

- **Server setup**: Payload packages installed, Next configured with
  `withPayload`, and a Payload App Router route group mounted for admin and API
  routes.
- **Config source of truth**: `payload.config.ts` defines secret, database
  adapter, collections, globals, admin settings, generated TypeScript output,
  access control, hooks, CORS/CSRF, plugins, and route locations.
- **Database**: an explicit adapter and deployment story. Prefer Postgres for
  production client sites; allow SQLite only for local demos or prototypes.
- **Schema structure**: collections/globals map to the starter content model,
  including site settings, navigation, marketing content, blog posts, changelog
  entries, jobs, media, testimonials, pricing, and SEO fields.
- **API layer**: frontend server code uses Payload Local API where Payload runs
  in the same app; REST and GraphQL remain available for external integrations.
- **Frontend integration**: marketing routes load content through a stable
  provider-neutral contract, then render the existing shared block components.
- **Editorial workflow**: admin users, access rules, drafts, preview, media
  handling, migrations/seeding, and cache/revalidation behavior are documented
  and verified.

## Architecture Options

### Option A: Tightly Integrated Payload Starter

Make Payload part of the default starter. Every clone ships the admin, schemas,
database requirements, and Payload runtime from day one.

**Pros**

- Best CMS-first developer experience.
- Editors get `/admin`, drafts, preview, media, and access control immediately.
- No ambiguity about the backend.

**Cons**

- Raises the baseline complexity for simple marketing sites.
- Requires every clone to manage database, secrets, migrations, storage, and
  Payload-specific build behavior.
- Couples all frontend starter evolution to Payload-specific constraints.
- Makes future non-Payload providers feel second-class.

**Evaluation verdict**

Useful for a separate project template only if most new client sites need an
editor CMS on day one. Not recommended as the default upstream starter.

### Option B: Frontend-Only CMS-Agnostic Starter

Keep the starter purely frontend and connect to any CMS through HTTP/API
adapters in client projects.

**Pros**

- Cleanest default starter.
- No database or admin runtime in the base repo.
- Maximum backend choice.

**Cons**

- Payload is not truly first-class.
- Same-app Local API, admin preview, generated types, schema ownership, and
  media workflows become project-by-project work.
- Encourages either a separate backend repo or duplicated CMS setup in every
  client clone.

**Evaluation verdict**

Good as the baseline content contract, but incomplete as the final strategy.

### Option C: Hybrid Selectable Backend

Keep static content as the default provider, and add Payload as an optional
backend profile in the same repo.

**Pros**

- One shared frontend, block system, theme system, route composition, and docs.
- Payload can still be deeply integrated when enabled.
- Avoids maintaining a separate `website-starter-payload` repo.
- Future CMS providers can be added behind the same content contract.
- Simple clones stay simple.

**Cons**

- Requires careful provider boundaries.
- Build/test matrix expands: static mode and Payload mode both need coverage.
- Optional dependencies and env setup need crisp developer tooling.
- Schema changes must stay aligned with frontend content contracts.

**Evaluation verdict**

Recommended. It best matches the starter's forkability goal while avoiding repo
fragmentation and duplicated updates.

## Target Architecture

### Content Contract

Introduce a provider-neutral content layer:

- `src/content/contracts.ts` — frontend-facing TypeScript contracts.
- `src/content/index.ts` — provider selection and public content API.
- `src/content/providers/static.ts` — adapter around current `src/lib/brand.ts`.
- `src/content/providers/payload.ts` — adapter using Payload Local API.
- `src/content/mappers/payload.ts` — maps Payload documents into frontend
  contracts.
- `src/content/__tests__/` — pure mapping and contract tests.

The contract should expose shapes the frontend already understands:

- site settings and nav
- block props by kind
- blog index and blog detail
- changelog entries
- jobs and values
- customers/testimonials
- SEO metadata inputs

### Payload Backend Profile

Add Payload under a contained backend surface:

- `payload.config.ts`
- `src/payload/collections/*`
- `src/payload/globals/*`
- `src/payload/access/*`
- `src/payload/hooks/*`
- `src/payload/seed/*`
- `src/payload/migrations/*`
- `src/app/(payload)/...` for admin/API route group
- generated `src/payload-types.ts` or equivalent documented output

The implementation should prefer Payload Local API for frontend server reads:

- marketing pages call the content layer
- the Payload provider calls `getPayload({ config })`
- REST/GraphQL are exposed for external consumers, not used internally by
  default

### Provider Selection

Keep static mode zero-friction:

- `CONTENT_PROVIDER=static` or omitted means no database required.
- `CONTENT_PROVIDER=payload` enables Payload reads and validates Payload env.
- Static provider remains useful for tests, demos, and rollback.

Avoid importing Payload modules into static-only runtime paths where practical.
If conditional imports are required, keep them server-only and test both modes.

### Page Composition Boundary

Keep these in code by default:

- route definitions
- block variant selection
- theme selection and derivation
- internal review surfaces
- dev panel behavior

Let Payload own editable content:

- text/copy fields
- media references
- blog posts
- changelog posts
- jobs
- pricing tier copy and numeric data
- testimonials/customers
- SEO metadata fields

Do not make Payload choose theme tokens or block variants in the initial
integration. If a future client needs editor-composed pages, add that later via
Payload `blocks` fields mapped to the existing block registry, not a second
renderer.

## Implementation Sprints

## Sprint 0: Evaluation Gate

**Goal**: Decide whether Payload should move from plan to implementation.

**Tasks**

1. Confirm target deployment environment for Payload-enabled sites.
   - **Location**: decision note or future ADR.
   - **Acceptance criteria**: Postgres/storage/auth assumptions are explicit.
   - **Validation**: reviewers can answer where database, media, and admin run.

2. Verify Payload + current Next.js compatibility.
   - **Location**: `package.json`, `next.config.ts`, local spike branch.
   - **Acceptance criteria**: exact Payload version, adapter version, and Next
     version are known before dependencies land.
   - **Validation**: small Payload install spike runs `pnpm build`.

3. Decide whether the starter should ship activation scripts, docs-only
   instructions, or both.
   - **Location**: future `docs/PAYLOAD_CMS.md` and `docs/PROJECT_SETUP.md`.
   - **Acceptance criteria**: a new clone has one obvious path to static mode
     and one obvious path to Payload mode.

**Demo/Validation**

- Architecture review can accept, reject, or narrow this plan.
- No production code changes are required in this sprint.

## Sprint 1: Content Contract Extraction

**Goal**: Create a provider-neutral content API while preserving current static
behavior.

**Tasks**

1. Create content contracts.
   - **Location**: `src/content/contracts.ts`.
   - **Dependencies**: none.
   - **Acceptance criteria**: contracts cover all content currently imported
     from `src/lib/brand.ts`.
   - **Validation**: `pnpm typecheck`.

2. Move current resolver behind a static provider.
   - **Location**: `src/content/providers/static.ts`,
     `src/content/index.ts`, existing `src/lib/brand-resolver.ts`.
   - **Dependencies**: content contracts.
   - **Acceptance criteria**: existing pages render identical content through
     the new provider path.
   - **Validation**: `pnpm check && pnpm typecheck && pnpm test`.

3. Add pure mapper/contract tests.
   - **Location**: `src/content/__tests__/`.
   - **Dependencies**: static provider.
   - **Acceptance criteria**: tests prove representative block props, blog
     entries, jobs, and nav can be resolved without React rendering.
   - **Validation**: `pnpm test`.

4. Update documentation.
   - **Location**: `docs/PAYLOAD_CMS_FUTURE.md`,
     `src/components/blocks/README.md` if the resolver path changes.
   - **Dependencies**: final contract names.
   - **Acceptance criteria**: docs point future agents at the content layer, not
     directly at `brand-resolver.ts`.

**Demo/Validation**

- Static starter still runs without Payload dependencies or database.
- `/`, `/blog`, `/pricing`, `/variants`, and `/accessibility` still render.

## Sprint 2: Payload Profile Scaffold

**Goal**: Add the minimum Payload backend surface behind an explicit provider
mode.

**Tasks**

1. Add justified Payload dependencies.
   - **Location**: `package.json`, `pnpm-lock.yaml`.
   - **Dependencies**: Sprint 0 compatibility check.
   - **Acceptance criteria**: dependency rationale is documented; no unused CMS
     packages are added.
   - **Validation**: `pnpm install && pnpm typecheck`.

2. Wrap Next config with Payload.
   - **Location**: `next.config.ts`.
   - **Dependencies**: dependencies installed.
   - **Acceptance criteria**: `cacheComponents: true` remains unless a separate
     documented decision supersedes it.
   - **Validation**: `pnpm build`.

3. Add Payload route group and config shell.
   - **Location**: `payload.config.ts`, `src/app/(payload)/...`,
     `src/payload/*`.
   - **Dependencies**: Next config.
   - **Acceptance criteria**: `/admin` loads locally in Payload mode.
   - **Validation**: `pnpm dev`, admin smoke test, `pnpm build`.

4. Extend environment schema.
   - **Location**: `src/config/env.ts`, `.env.example`,
     possibly `src/config/README.md`.
   - **Dependencies**: config shell.
   - **Acceptance criteria**: static mode does not require database env;
     Payload mode fails fast with helpful missing-env errors.
   - **Validation**: static and Payload env smoke tests.

**Demo/Validation**

- Static mode still works without DB.
- Payload mode can boot admin and connect to a local database.

## Sprint 3: Payload Schema and Seed Data

**Goal**: Model the starter content in Payload without changing frontend output.

**Tasks**

1. Define globals for site-wide content.
   - **Location**: `src/payload/globals/site.ts`,
     `src/payload/globals/navigation.ts`, related files.
   - **Dependencies**: Payload scaffold.
   - **Acceptance criteria**: site config, nav, footer, social links, and core
     brand data are editable.
   - **Validation**: generated types include globals.

2. Define collections for repeatable content.
   - **Location**: `src/payload/collections/blog.ts`,
     `changelog.ts`, `jobs.ts`, `pricing.ts`, `testimonials.ts`,
     `customers.ts`, `media.ts`.
   - **Dependencies**: content contract inventory.
   - **Acceptance criteria**: collection fields map cleanly to frontend
     contracts without lossy transforms.
   - **Validation**: mapper tests against fixture documents.

3. Add access control and draft strategy.
   - **Location**: `src/payload/access/*`, collection configs.
   - **Dependencies**: collections.
   - **Acceptance criteria**: public frontend reads only published content;
     admin/editor roles can draft and publish.
   - **Validation**: access tests or documented manual checks.

4. Add seed/migration script from current static content.
   - **Location**: `src/payload/seed/*`, package script if needed.
   - **Dependencies**: collections/globals.
   - **Acceptance criteria**: a new Payload database can be seeded from Nimbus
     content.
   - **Validation**: seed local DB, inspect admin, run provider smoke test.

**Demo/Validation**

- Payload admin shows editable starter content.
- Seeded Payload content matches static starter content closely enough for
  visual parity.

## Sprint 4: Payload Frontend Provider

**Goal**: Render the existing frontend from Payload through the shared content
contract.

**Tasks**

1. Implement Payload provider reads.
   - **Location**: `src/content/providers/payload.ts`.
   - **Dependencies**: schema and generated types.
   - **Acceptance criteria**: provider uses Payload Local API in server-only
     code and returns provider-neutral contracts.
   - **Validation**: provider tests with mocked/fixture Payload documents.

2. Implement Payload mappers.
   - **Location**: `src/content/mappers/payload.ts`.
   - **Dependencies**: generated Payload types.
   - **Acceptance criteria**: mapping handles missing optional fields,
     relationships, uploads, drafts, and numeric content.
   - **Validation**: mapper tests for each content surface.

3. Wire marketing routes to content API.
   - **Location**: `src/app/(marketing)/**`,
     `src/lib/metadata.ts` if metadata source changes.
   - **Dependencies**: provider API.
   - **Acceptance criteria**: static and Payload modes both render through the
     same frontend components.
   - **Validation**: `pnpm check && pnpm typecheck && pnpm test`.

4. Add preview/revalidation path.
   - **Location**: `src/app/api/*`, Payload hooks, docs.
   - **Dependencies**: Payload provider reads.
   - **Acceptance criteria**: draft preview works for authenticated editors and
     published updates invalidate the right routes.
   - **Validation**: manual preview and publish flow.

**Demo/Validation**

- Toggle provider mode and compare static vs Payload-rendered home/blog/pricing.
- No duplicated block components or marketing page implementations.

## Sprint 5: Production Hardening and Docs

**Goal**: Make Payload mode operable for real client projects.

**Tasks**

1. Document Payload setup.
   - **Location**: new `docs/PAYLOAD_CMS.md`,
     updates to `README.md`, `docs/PROJECT_SETUP.md`,
     `docs/PAYLOAD_CMS_FUTURE.md`.
   - **Dependencies**: working implementation.
   - **Acceptance criteria**: a developer can enable Payload from a fresh clone.
   - **Validation**: follow docs in a clean clone/worktree.

2. Add deployment guidance.
   - **Location**: `docs/PAYLOAD_CMS.md`.
   - **Dependencies**: chosen database and media storage strategy.
   - **Acceptance criteria**: database, secrets, media storage, migrations, and
     admin route policy are explicit.
   - **Validation**: production preview deployment checklist.

3. Expand verification.
   - **Location**: package scripts, CI docs, optional tests.
   - **Dependencies**: both providers working.
   - **Acceptance criteria**: static and Payload mode verification commands are
     documented and cheap enough to run.
   - **Validation**: static full chain and Payload full chain.

4. Capture durable architecture decision.
   - **Location**: new ADR under `docs/adr/`.
   - **Dependencies**: accepted direction.
   - **Acceptance criteria**: future agents know why the hybrid model exists and
     what not to duplicate.

**Demo/Validation**

- Clean clone can run static mode.
- Payload-enabled clone can seed, edit, preview, publish, and render content.
- Docs point to active source of truth.

## Sprint 6: Future CMS Provider Readiness

**Goal**: Prove the abstraction can support a second CMS without major frontend
refactors.

**Tasks**

1. Define provider implementation checklist.
   - **Location**: `docs/CMS_PROVIDER_CONTRACT.md` or content README.
   - **Dependencies**: Payload implementation lessons.
   - **Acceptance criteria**: a future provider knows required methods, mapping
     rules, validation expectations, and non-goals.

2. Add fake provider fixtures.
   - **Location**: `src/content/__tests__/fixtures/*`.
   - **Dependencies**: stable content contract.
   - **Acceptance criteria**: provider contract tests can run without Payload.

3. Document what is intentionally Payload-specific.
   - **Location**: `docs/PAYLOAD_CMS.md`.
   - **Dependencies**: completed integration.
   - **Acceptance criteria**: Local API, admin, drafts, schema generation, and
     media workflows are clearly separated from provider-neutral frontend code.

**Demo/Validation**

- A future Sanity/Contentful/etc. provider can be scoped as adapter work, not a
  frontend rewrite.

## Evaluation Criteria

Use these checks before approving implementation:

- **Repo fragmentation**: Does this avoid maintaining a separate Payload starter
  repo?
- **Duplication**: Can a block, theme token, or marketing route change be made
  once for all providers?
- **Static DX**: Can a simple client clone still run without DB setup?
- **Payload DX**: Can a CMS client enable Payload without hand-stitching
  schemas, admin routes, and preview?
- **Type safety**: Are CMS documents mapped into typed frontend contracts before
  rendering?
- **Operational clarity**: Are DB, storage, secrets, migrations, access control,
  previews, and deployment documented?
- **Future provider path**: Could another CMS be added as a provider without
  changing block components?
- **Verification cost**: Can static and Payload modes be tested without making
  the normal starter workflow painfully slow?

## Risks and Mitigations

- **Payload and Next compatibility drift**: verify exact versions in Sprint 0
  before adding dependencies.
- **`cacheComponents` interaction**: keep it enabled and prove Payload mode with
  local build/start before accepting the integration.
- **Provider imports leaking Payload into static mode**: keep provider selection
  server-only and use dynamic imports where needed.
- **Schema drift from frontend contract**: put all mapping in one Payload mapper
  module and cover it with pure tests.
- **Draft leakage**: define access rules and provider read modes explicitly.
- **Media storage ambiguity**: choose local-only for dev and a production storage
  provider before launch-bound use.
- **Admin route exposure**: document whether `/admin` is public, protected, or
  removed for each client launch.
- **Over-CMSing the starter**: keep theme, variants, and composition in code
  until a real client need justifies editor-composed pages.

## Rollback Plan

- Static provider remains the default and canonical fallback.
- If Payload mode fails late, disable `CONTENT_PROVIDER=payload` and keep static
  rendering operational.
- If dependency/config changes destabilize the base starter, revert the Payload
  profile commits as a contained slice.
- Do not delete `src/lib/brand.ts` until Payload mode has proven parity and the
  static fallback has an intentional replacement.

## Open Questions

- Should the first Payload profile use Postgres only, or ship SQLite for local
  demo plus Postgres for production?
- Should Payload activation be a script, a documented manual checklist, or both?
- Should blog/changelog become Payload-backed first, before broader marketing
  content?
- What storage provider should be the blessed production path for media?
- Should accepted architecture be recorded as an ADR before implementation
  begins?
