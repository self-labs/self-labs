# Architecture

The Self-Labs institutional site: a static, bilingual landing page (plus a privacy
policy) on the apex of `selflabs.org`, presenting Gustavo Cateim's engineering
portfolio to prospective clients. There is no runtime, no server code and no
database: everything is decided at build time, and the only moving parts are the
build pipeline, two GitHub Actions workflows and the Cloudflare Worker that serves
the files.

## Bird's eye view

```mermaid
flowchart LR
  GH[GitHub API] -->|weekly, stats.yml| FS[fetch-stats.mjs]
  FS -->|commit + push| ST[src/data/stats.json<br/>public/stats.json]
  ST -->|push to master| DP[deploy.yml]
  DP --> B[npm run build]
  B --> D[dist/ + dist/_headers]
  D -->|wrangler deploy| W[Worker selflabs-site<br/>Static Assets]
  W --> V[Visitors on selflabs.org]
```

Content lives in JSON files and TypeScript modules under `src/`. `npm run build`
chains five steps (brand SVGs, stats, Astro, bitmaps, headers) into `dist/`. The
deploy workflow publishes `dist/` to a Worker with no script. A second workflow
refreshes the proof numbers every Monday and, by committing, triggers the deploy.

## Components

### Astro site
- **What:** the pages. Two landing routes, `/` (pt) and `/en/` (en), rendered by
  the same `Pagina.astro` with one component per section; two privacy routes,
  `/privacidade` and `/en/privacy`, rendered by `Privacidade.astro`; a generated
  sitemap.
- **Where:** `src/`, config `astro.config.mjs` (`output: "static"`,
  `inlineStylesheets: "always"`, i18n with `prefixDefaultLocale: false`).
  Entry points `src/pages/index.astro`, `src/pages/en/index.astro`,
  `src/pages/privacidade.astro`, `src/pages/en/privacy.astro`,
  `src/pages/sitemap.xml.ts`.
- **Key names:** `Pagina`, `Base`, `Hero`, `Prova`, `Lab`, `Metodo`, `Destaques`,
  `Portfolio`, `Producao`, `Limites`, `Externo`, `Contato`, `CardProjeto`,
  `Trilha`, `MenuMobile`, `Privacidade`; `ui`, `rota`, `LOCALES` in
  `src/i18n/ui.ts`; `EMAIL`, `WHATSAPP`, `linkWhatsapp` in `src/i18n/contato.ts`.
- **Talks to:** reads the project collection through `getCollection('projects')`,
  imports `src/data/stats.json` (`Prova`, `Externo`), the brand SVGs (`?raw`
  imports in `Base` and `Hero`) and the `version` field of `package.json` (footer).
- **Details:** `CLAUDE.md` > "Design decisions worth knowing before changing CSS"
  and "The ECG, read this before touching `Hero.astro`".

### Project collection
- **What:** one JSON file per showcased project, both languages inside. Adding a
  project is a new file, never a layout edit.
- **Where:** `src/content/projects/*.json`, schema `src/content.config.ts`.
- **Key names:** `projects`, `CATEGORIES`, `STATUSES`; fields `order`, `featured`,
  `category`, `status`, `designator`, `org`, `link`, `repo`, `closed`, `stack`,
  `pt`, `en`.
- **Talks to:** consumed by `Destaques`, `Portfolio` and `Prova` at build time.
  A change to `CATEGORIES` also needs the labels in `src/i18n/ui.ts`.
- **Details:** `CLAUDE.md` > "Authorship, get this right".

### Stats fetcher
- **What:** counts commits, repositories and accepted external pull requests
  through the GitHub API, private repositories included, and writes the result.
  Never fails the build: on an API error or an incoherent drop it keeps the
  committed file and exits 0.
- **Where:** `scripts/fetch-stats.mjs`.
- **Key names:** `USUARIO`, `ORGS`, `PROPRIAS`, `ACEITOS_SEM_MERGE`,
  `contarCommits`, `listarRepos`, `contarPullRequestsExternos`, `pareceValido`,
  `lerAtual`; output fields `commits`, `repositorios`, `prsExternos`,
  `inicioOperacao`, `atualizadoEm`.
- **Talks to:** GitHub REST and search API over HTTPS; writes
  `src/data/stats.json` (read by the build, committed as the fallback) and
  `public/stats.json` (served at `selflabs.org/stats.json` for the GitHub badges).
- **Details:** `CLAUDE.md` > "The four proof numbers are derived, never typed" and
  "Never print a private repository name".

### Brand and bitmap generators
- **What:** `build-brand.mjs` derives the isotipo, wordmark and lockup from the
  CorelDRAW export and copies `favicon-source.svg` to `favicon.svg`; `build-og.mjs`
  renders `og.png`, the app icons, `favicon.ico` and the e-mail lockup from those SVGs.
- **Where:** `scripts/build-brand.mjs`, `scripts/build-og.mjs`. Source
  `src/assets/brand/selflabs-source.svg` and `favicon-source.svg`, the two
  hand-authored brand files.
- **Key names:** `extractGroup`, `renderTraces`, `writeSvg` (brand);
  `encaixar`, `imagemOpenGraph`, `icone`, `lockupEmail`, `empacotarIco` (bitmaps).
- **Talks to:** files only. Brand writes `src/assets/brand/*.svg` and
  `public/favicon.svg`; bitmaps write to both `public/` and `dist/`.
- **Details:** `CLAUDE.md` > "Brand assets".

### Header generator
- **What:** runs last, reads the HTML the build just produced and writes
  `dist/_headers` with a hash-based CSP (no `unsafe-inline`), HSTS on the apex and
  `Cache-Control: no-transform` on the HTML routes. Also copies
  `public/.well-known/` (`security.txt`, RFC 9116) into `dist/`.
- **Where:** `scripts/build-headers.mjs`.
- **Key names:** `blocosEmbutidos`, `rotaDe`, `hashCsp`, `montarCsp`,
  `copiarWellKnown`.
- **Talks to:** files only: `dist/**/*.html` in, `dist/_headers` out, which
  Workers Static Assets applies to every response.
- **Details:** `CLAUDE.md` > "Security headers, and what must never reach a public
  log".

### Tests
- **What:** editorial, structural and header rules, plus the ECG coverage maths.
- **Where:** `tests/conteudo.test.mjs`, `tests/cabecalhos.test.mjs`,
  `tests/animacao.test.mjs`, run by `node --test`.
- **Talks to:** read `src/`, `scripts/` and `dist/` directly; no network.

### Workflows
- **What:** `deploy.yml` (push to `master` or manual) checks the CalVer bump,
  runs `check`, `test`, `build`, publishes with `cloudflare/wrangler-action` and
  confirms through the Cloudflare deployments API that the active deployment is
  less than 600 s old. `stats.yml` (Monday 09:00 UTC or manual) runs the stats
  fetcher and commits only when a value changed. `dependabot.yml` keeps the
  dependencies current.
- **Where:** `.github/workflows/deploy.yml`, `.github/workflows/stats.yml`,
  `.github/dependabot.yml`.
- **Talks to:** GitHub API, Cloudflare API, and each other through the commit
  `stats.yml` pushes.
- **Details:** `CLAUDE.md` > "Deploy".

## Data flows

1. **Page build.** `npm run build` runs `build-brand.mjs`, then
   `fetch-stats.mjs`, then `astro build` into `dist/`, then `build-og.mjs`, then
   `build-headers.mjs`. The order is load-bearing: the headers need the final HTML.
2. **Weekly numbers.** `stats.yml` runs `fetch-stats.mjs` with `STATS_TOKEN`,
   diffs `src/data/stats.json` and `public/stats.json`, commits and pushes when
   they changed. Because the push uses `STATS_TOKEN` and not the default
   `GITHUB_TOKEN`, it triggers `deploy.yml`.
3. **Deploy.** Push to `master`, `deploy.yml` builds, `wrangler deploy` uploads
   `dist/` to the Worker `selflabs-site`, the last step checks the active
   deployment's age.
4. **Request.** A visitor hits `selflabs.org` or `www.selflabs.org`; the Worker
   serves the static file with the headers from `dist/_headers`. Nothing is
   computed per request.

## External integrations

- **GitHub API:** source of the proof numbers, owned by `scripts/fetch-stats.mjs`.
  Token from `GITHUB_TOKEN` (falls back to `GH_TOKEN`); in CI the stats job passes
  the `STATS_TOKEN` secret as `GITHUB_TOKEN`. `SELFLABS_VERBOSE=1` unmasks private
  repository names in the log, local use only.
- **Cloudflare Workers Static Assets:** hosting, configured in `wrangler.jsonc`
  (Worker `selflabs-site`, `assets.directory` `./dist`, custom domains on the apex
  and `www`, no `main`). Deployed by `deploy.yml` with the secrets
  `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`.
- **Cloudflare zone `selflabs.org`:** Bot Fight Mode (the reason for
  `no-transform`) and Email Routing for `contato@selflabs.org`. Configured in the
  Cloudflare dashboard, not in this repo.
- **Fonts:** `@fontsource-variable/*` packages, bundled at build time. No runtime
  CDN.

## Invariants and boundaries

- The site has no runtime: `output: "static"` and no `main` in `wrangler.jsonc`.
  Adding a Worker script with `run_worker_first` silently stops `_headers` from
  applying.
- `dist/_headers` is only ever written by `build-headers.mjs`, and it runs after
  every other build step.
- `src/data/stats.json` and `public/stats.json` are only written by
  `fetch-stats.mjs`; the proof numbers are never typed.
- Generated brand SVGs and bitmaps are only written by their scripts;
  `selflabs-source.svg` is never edited by hand.
- No contact form, cookie, analytics or browser storage. The privacy policy text
  describes exactly this, so any of them changes that copy in the same commit.
- Public logs never carry a private repository name.
- The site owns the apex and `www` of the zone and nothing else.

## Cross-cutting concerns

- **i18n:** Astro native, locales `pt` (root) and `en` (`/en`), no
  `Accept-Language` redirect. All interface copy in `src/i18n/ui.ts`.
- **Config and secrets:** no `.env.example`; the only variables are the ones
  under External integrations, all read by `fetch-stats.mjs` or set as GitHub
  Actions secrets.
- **Security headers:** `scripts/build-headers.mjs`, locked by
  `tests/cabecalhos.test.mjs`.
- **Versioning:** CalVer `version` in `package.json`, shown in the footer;
  `deploy.yml` fails when code changes without a bump.
- **Tests:** `node:test` in `tests/`, run by `npm test` and by `deploy.yml`.

## Deploy topology

One Cloudflare Worker, `selflabs-site`, serving `dist/` through Workers Static
Assets on the custom domains `selflabs.org` and `www.selflabs.org`. It gets there
only through `deploy.yml` on GitHub-hosted `ubuntu-latest` runners with Node 22.
The other subdomains of the zone point at homelab and VPS tunnels and are not
part of this system.

## Code map

```
.github/
  workflows/deploy.yml  Verify, build, publish, confirm the active deployment
  workflows/stats.yml   Weekly GitHub API refresh, commits only on change
  dependabot.yml
scripts/
  build-brand.mjs   Derives isotipo/wordmark/lockup from selflabs-source.svg, copies the favicon
  fetch-stats.mjs   Reads the GitHub API into src/data/stats.json and public/stats.json
  build-og.mjs      Renders og.png, app icons, favicon.ico and email-lockup.png
  build-headers.mjs Writes dist/_headers, including a hash based CSP. Runs last,
                    because it reads the html the build just produced.
public/             Static files copied as is. The icons, og.png and favicon.svg
                    here are GENERATED; stats.json is the badge feed.
  .well-known/      security.txt, RFC 9116. Copied to dist by build-headers.mjs
src/
  assets/brand/     selflabs-source.svg is the CorelDRAW export. Never hand-edit it.
                    The other SVGs here are GENERATED. Edit the script, not the output.
  components/       One component per section, plus Pagina (the landing), Privacidade,
                    Trilha (the PCB rail), MenuMobile and CardProjeto
  content.config.ts Zod schema of the projects collection
  content/projects/ One JSON file per project, both languages inside
  data/stats.json   GENERATED by fetch-stats.mjs. Committed on purpose: it is the
                    fallback when the API is unreachable during a build.
  i18n/ui.ts        Every interface string, both languages, plus LOCALES and rota()
  i18n/contato.ts   Contact channels. If WHATSAPP is emptied, its button disappears.
  layouts/Base.astro  Head, header, rail, footer
  pages/            index.astro, en/index.astro, privacidade.astro, en/privacy.astro,
                    sitemap.xml.ts
  styles/app.css    Tokens and base. The only global stylesheet.
tests/              Editorial, structural, header and animation rules
astro.config.mjs    Static output, i18n, Vite cache outside the tree on Windows
wrangler.jsonc      Worker selflabs-site, assets from ./dist, custom domains
```
