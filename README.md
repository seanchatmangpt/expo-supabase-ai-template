# expo-supabase-ai-template

`expo-supabase-ai-template` is an Expo / React Native application (package.json name
`expo-supabase-ai-template`, `"main": "expo-router/entry"`) that started as a Supabase-auth plus
OpenAI Edge Function template and now carries a large in-tree TypeScript framework under
`src/framework/` and a receipt-gated client layer under `src/lib/`. The package.json description
is "A modern React Native template with Expo Router, Supabase authentication, and OpenAI
integration". The root layout (`src/app/_layout.tsx`) wraps the app in `SessionProvider` and
`PcpFrameworkProvider` (`src/framework/core/PcpFrameworkProvider.tsx`), and `src/app/index.tsx`
redirects to `/(auth)` or `/(tabs)` based on the session.

The repository is a single npm package (`package.json`, `"private": true`), not a monorepo, although
several documents at HEAD refer to a sibling `pcp` workspace (see External dependencies).

## What is in the tree

- `src/app/` - Expo Router routes. `(auth)/index.tsx` is the sign-in / sign-up screen; `(tabs)/`
  holds `index.tsx`, `openai.tsx`, `process.tsx`, `audit.tsx`, `account.tsx`, `admin.tsx` and
  `hooks.tsx`; `admin/` is a 17-file stack (`actor-lab`, `church`, `events`, `groups`,
  `intelligence`, `outbox`, `people`, `receipts`, `sermons`, `settings`, `volunteers`, and others);
  plus `modal.tsx`, `validation.tsx`, `verify.tsx` and `+not-found.tsx`.
- `src/route-law/` - `ProtectedRoute.tsx`, `ReceiptTheaterGuard.tsx`, `guards.ts`, `types.ts`:
  admission checks used by the tab layout (`src/app/(tabs)/_layout.tsx` wraps `Tabs` in
  `ProtectedRoute`).
- `src/lib/` - client data and actor code: `db/` (drizzle-orm over `expo-sqlite`, see
  `src/lib/db/db.ts`), `actor/`, `membrane/`, `truex/`, `v2030/`, `vkg/`, `sync/`, `store/`,
  `crypto/receipts.ts`.
- `src/framework/` - the in-tree framework (621 files at HEAD), aliased as `@pcp/*` in
  `tsconfig.json` and `jest.config.js`. Top-level directories by file count: `2030` (86), `ui`
  (84), `v30` (63), `sync` (46), `compositions` (41), `data` (37), `auth` (35), `admin` (29),
  `docs` (29), `vkg` (25), `core` (25), `auto` (25), `membrane` (23), `fusion` (19),
  `supervision` (13), `state` (11), `ai` (11), `xr` (7), `dx` (7), `validation` (3). Entry doc:
  `src/framework/README.md`.
- `supabase/` - `config.toml`, four migrations in `supabase/migrations/`, `seed.sql`, and two
  Deno Edge Functions: `functions/openai/index.ts` (calls OpenAI `gpt-3.5-turbo`) and
  `functions/simulate-swarm/index.ts`.
- `docs/` - Diataxis-style documentation (`docs/README.md`) for the "Post-Cyberpunk (PCP)
  Framework v30", plus `combinatorial_matrices/`, `how-to/`, `reference/`, `theses/`,
  `tutorials/`, `jira/`.
- Root reports: `DATABASE.md`, `PROJECT.md` and `handoff.md` (UI/UX and routing remediation,
  milestones M1-M6 marked DONE), `progress.md`, `ORIGINAL_REQUEST.md`, `RESEARCH_REPORT.md`,
  `INTEGRATION_REPORT.md`, `OCEL_INTEGRATION_MAP.md`.
- `scripts/` - shell and Node harnesses for simulator route capture, OCR validation and test
  transforms (`capture_all_routes.sh`, `validate_ocr.sh`, `detect_lies.sh`, `consolidate_tests.mjs`).
  Several hard-code absolute paths under `/Users/sac/`.
- `android/` and `ios/` - pregenerated native projects (`expo run:android` / `expo run:ios`).

## Stack at HEAD (package.json)

| Concern    | Package and range                                         |
| ---------- | --------------------------------------------------------- |
| App        | `expo ~56.0.8`, `react-native 0.85.3`, `react 19.2.3`     |
| Routing    | `expo-router ~56.2.8` (typed routes enabled in app.json)   |
| Styling    | `nativewind ^5.0.0-preview.4`, `tailwindcss ^4.3.0`        |
| Backend    | `@supabase/supabase-js ^2.107.0`, Supabase CLI `^2.104.0`  |
| Local DB   | `expo-sqlite ~56.0.4`, `drizzle-orm ^0.45.2`, `react-native-mmkv ^4.3.1` |
| State      | `zustand ^5.0.14`, React Context (`context/SessionProvider.tsx`) |
| Animation  | `react-native-reanimated 4.3.1`, `react-native-worklets 0.8.3` |
| Tests      | `jest ^29.7.0`, `jest-expo ~56.0.4`, `@testing-library/react-native ^13.3.3` |
| Types      | `typescript ^6.0.3`, `strict: true` in `tsconfig.json`     |

The framework code uses several packages that are not in `package.json` (`effect`, `expo-haptics`,
`@powersync/react-native`, `expo-background-fetch`, `expo-task-manager`, `expo-battery`,
`expo-network`). They are satisfied by path aliases in `tsconfig.json` and `moduleNameMapper`
entries in `jest.config.js` that point to compat shims under `src/framework/`.

## Getting started

Prerequisites from the manifests: Node.js, npm, the Supabase CLI (`DATABASE.md` uses
`supabase start`, `supabase db reset`), and an OpenAI API key for the Edge Function.

```bash
git clone https://github.com/seanchatmangpt/expo-supabase-ai-template.git
cd expo-supabase-ai-template
```

Install dependencies with the npm package manager, then bring up local Supabase. `supabase/config.toml`
sets `project_id = "gemini-expo-supabase"`, API on port 54321, database on 54322, Studio on 54323.

```bash
supabase start
supabase db reset

# Environment files (both examples are committed; .env and .env*.local are git-ignored)
cp .env.example .env
cp supabase/.env.local.example supabase/.env.local
```

Then set `EXPO_PUBLIC_SUPABASE_URL` and `EXPO_PUBLIC_SUPABASE_ANON_KEY` in `.env`, and
`OPENAI_API_KEY` in `supabase/.env.local`. Serve the OpenAI Edge Function locally with
`supabase functions serve openai --env-file supabase/.env.local`.

`lib/supabase.ts` reads `EXPO_PUBLIC_SUPABASE_URL` and `EXPO_PUBLIC_SUPABASE_ANON_KEY` and
persists the auth session in AsyncStorage on native and web (a no-op storage only when `window`
is undefined, i.e. SSR).

## npm scripts (from package.json at HEAD)

| Script              | Command                              | Notes                                      |
| ------------------- | ------------------------------------ | ------------------------------------------ |
| `start`             | `expo start`                         | Dev server; the `web` script adds `--web`  |
| `android`           | `expo run:android`                   | Builds the native Android project          |
| `ios`               | `expo run:ios`                       | Builds the native iOS project              |
| `web`               | `expo start --web`                   | Metro web build (`app.json` output static) |
| `test`              | `jest --watchAll`                    | Watch mode; uses `jest.config.js`          |
| `lint` / `lint:fix` | `eslint .` / `eslint . --fix`        |                                            |
| `format`            | `prettier --write "src/**/*.{ts,tsx}"` |                                          |
| `typecheck`         | `tsc --noEmit`                       | `tsconfig.json` excludes `supabase/`       |

Run any of them with `npm run <script>`. Jest is configured with the `jest-expo` preset,
`src/test/jest-setup.ts` as the setup file, and module-name mappings for `@pcp/*` (to
`src/framework/*`), `@/*` and `@/src/lib/*`. There are 177 `*.test.*` / `*.spec.*` files at HEAD,
173 of them under `src/framework/` (command in the status table). `handoff.md` reports all suites
passing; this README does not re-assert that because the tests were not run while drafting.

## Database

`DATABASE.md` documents the `profiles` table and RLS. At HEAD there are four migrations:

- `supabase/migrations/20241011000001_initial_schema.sql` - profiles table and RLS policies.
- `supabase/migrations/20260603000000_pcp_architecture.sql` - actor / event-sourcing tables
  (`actor_commands`, `actor_events`, `actor_receipts`, `actor_outbox`, `actor_quarantine`, ...).
- `supabase/migrations/20260603000001_autonomic_avatars.sql` - a trigger that gives every new
  user a preset avatar.
- `supabase/migrations/20260603000002_pcp_rls.sql` - enables RLS on the PCP tables.

On the device, `src/lib/db/db.ts` opens `@truex/membrane-client.db` with `expo-sqlite` and creates
`sync_queue` and `sync_admission_receipts` (drizzle schema in `src/lib/db/schema.ts`).

## Deployment notes

`app.json` sets `scheme: "myapp"`, bundle id `com.anonymous.exposupabaseaitemplate` for iOS and
Android, and `web.bundler: "metro"`. The previous README suggested `eas build` and `eas submit`;
no `eas.json` is present at HEAD, so EAS build configuration would have to be added first.
The previous README also linked a `LICENSE` file; no LICENSE file exists at HEAD, so no license
is stated here.

## Dependencies outside this tree

- `tsconfig.json` maps `@wasm4pm/types` to `../pcp/src/types/bindings.d.ts` and
  `@wasm4pm-compat/*` to `../wasm4pm-compat/src/ts/*`: sibling checkouts that are not vendored here.
  `OCEL_INTEGRATION_MAP.md` describes which OCEL types come from `wasm4pm-compat`.
- `src/framework/README.md` links to `docs/vision2030/...`, which does not exist at HEAD; the
  documentation that exists is under `docs/` as listed above.

## Repository status

| Item | Value | How it was derived |
| ---- | ----- | ------------------ |
| As-of commit | `e157b97b01` | `git -C /Users/sac/expo-supabase-ai-template rev-parse HEAD` |
| Branch | `main` | `git -C /Users/sac/expo-supabase-ai-template branch --show-current` |
| Primary language | TypeScript (`.ts` 49138 lines; `.tsx` adds 33053) | `git ls-tree -r --name-only HEAD \| grep -E '\.ts$' \| while read -r f; do git show "HEAD:$f"; done \| wc -l` |
| Active source lines | 82191 (`.ts` + `.tsx`) | same command with `grep -E '\.(ts\|tsx)$'` |
| of which under `src/framework/` | 54308 | same command with `grep -E '^src/framework/.*\.(ts\|tsx)$'` |
| Test files | 177 (173 under `src/framework/`) | `git ls-tree -r --name-only HEAD \| grep -E '\.(test\|spec)\.(ts\|tsx\|js)$' \| wc -l` |
| Files in tree | 982 | `git ls-tree -r --name-only HEAD \| wc -l` |
| Last commit | 2026-12-05, `chore: preserve in-flight work (sweep 2026-12-05)` | `git -C /Users/sac/expo-supabase-ai-template log -1 --format='%h %cI %s'` |
| README last changed | 2025-10-11 | `git -C /Users/sac/expo-supabase-ai-template log -1 --format=%cI -- README.md` |
| Status | active | Last commit is three days before 2026-12-08; the history has 19 commits |

The README had not been updated since the 2025-10-11 modernisation commit, while the tree gained
the `src/framework/`, `src/lib/`, `src/route-law/`, `src/app/admin/` and `docs/` layers in 2026.
