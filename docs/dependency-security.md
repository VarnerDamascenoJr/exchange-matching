# Dependency security review

The **2026-11-01** review tracked 95 distinct npm advisories across the
[backend](../backend/package-lock.json) and [frontend](../frontend/package-lock.json).
Updates cleared 93 from the scan. Two development findings remained visible.
For current results, run `npm audit` and `npm audit --omit=dev` in each package.

All 778 automated checks passed at each stage.

| Review stage | Advisories remaining | Manual scenarios |
| --- | ---: | ---: |
| [Handlebars, proxy-addr and Axios](#initial-updates) | 79 | 20 |
| [Request parsing and brace expansion](#request-parsing) | 70 | 29 |
| [Runtime and tooling](#runtime-and-tooling) | 42 | 34 |
| [Final dependency updates](#frontend-and-build-tools) | 2 | 34 |

## Remaining findings

### Minimatch

**[SEC-063](https://github.com/advisories/GHSA-g3hv-75wg-m249)** — Reviewers classified Minimatch 3.1.5 as a false positive.
It lacked the affected `optimizationLevel` and `firstPhasePreProcess` code.
ESLint needed its callable API. Modern consumers moved to
[11.0.3](https://github.com/isaacs/minimatch/commit/77a0f5c4b80bdc641c3c930a1d9edf5ad2db57f8)
through a backend override for `>=9 <11` and a frontend override scoped to
`@typescript-eslint/typescript-estree`.

### Deepmerge patch

**[SEC-088](https://github.com/advisories/GHSA-gcqx-w48m-w2h4) · Deepmerge 4.3.1.** Jest and webpack used this package. The review
found no compatible release fixing the [prototype issue](https://github.com/TehShrike/deepmerge/issues/273).
The local patch leaves the package version visible to scanners.

Run `npm ci` in `backend/` with lifecycle scripts enabled. If installation
skipped scripts, run `npm run postinstall` before using development tools.
Verify with `npm run test:security:patch`.

The [installer](../backend/scripts/patch-deepmerge.cjs) checks the version and
[SHA-256 hashes](../backend/patches/deepmerge-4.3.1.json) of `index.js`,
`dist/cjs.js` and `dist/umd.js` before writing. It rejects unknown contents,
skips patched files and tolerates an omitted development dependency.
The patch blocks `__proto__`, `constructor` and `prototype` on both sides of
the merge and writes own properties. Reassess it on upgrades and remove it
once a compatible upstream fix is verified.

## Initial updates

| Update | Findings | Exposure at review |
| --- | --- | --- |
| [Handlebars 4.7.10](https://github.com/handlebars-lang/handlebars.js/releases/tag/v4.7.10) from 4.7.9 | [SEC-001](https://github.com/handlebars-lang/handlebars.js/security/advisories/GHSA-8r5x-fm3f-whwj) AST type confusion, [SEC-002](https://github.com/handlebars-lang/handlebars.js/security/advisories/GHSA-p8wg-vrv2-v86f) property checks | The ts-jest initializer compiled a fixed template. The API and worker did not accept templates or syntax trees. |
| [proxy-addr 2.0.8](https://github.com/jshttp/proxy-addr/releases/tag/v2.0.8) from 2.0.7 | [SEC-003](https://github.com/jshttp/proxy-addr/security/advisories/GHSA-jqcg-44mw-7w3h) IPv6 subnet validation | Express left `trust proxy` disabled. Authorization did not use forwarded IPs. |
| [Axios 1.20.0](https://github.com/axios/axios/releases/tag/v1.20.0) from 1.18.1 | [SEC-004](https://github.com/axios/axios/security/advisories/GHSA-3pq3-5fj3-cg6v) DNS and proxy policy, [SEC-005](https://github.com/axios/axios/security/advisories/GHSA-542g-h47m-68v8) session errors | Both involved Node HTTP/2. The React client used browser requests. |

The backend updates fit existing parent ranges. The frontend raised its Axios
minimum to `^1.20.0` and kept its request interceptor unchanged.

All five before-and-after probes passed on the updated dependencies, including
valid subnet controls. The audit also dropped ten other Axios findings and
Handlebars [GHSA-xw65-4hp5-5hc7](https://github.com/advisories/GHSA-xw65-4hp5-5hc7).

## Request parsing

### Compressed bodies

[SEC-011](https://github.com/expressjs/body-parser/security/advisories/GHSA-27r3-jxmh-p828) affected compressed request bodies with trailing bytes. Nest registered
Express parsers before route matching, so unauthenticated requests could reach
the decompressor even on unknown routes.

[body-parser 2.4.0](https://github.com/expressjs/body-parser/releases/tag/v2.4.0)
replaced 2.3.0 and retained compression support. Its dependencies included
`content-type@2.1.0` and [qs 6.17.1](https://github.com/ljharb/qs/blob/v6.17.1/CHANGELOG.md).
The qs update also cleared SEC-066–068 without separate application testing for those findings.

### Brace expansion

Lint, Jest and the Nest CLI used brace-expansion through Minimatch and Glob.
Requests and queue messages supplied no patterns.

| Finding | Parser behavior |
| --- | --- |
| [SEC-012](https://github.com/juliangruber/brace-expansion/security/advisories/GHSA-6j4f-fj2g-mc7p) | Stack exhaustion in comma-separated groups |
| [SEC-013](https://github.com/juliangruber/brace-expansion/security/advisories/GHSA-mh99-v99m-4gvg) | Unbounded combined output length |
| [SEC-014](https://github.com/juliangruber/brace-expansion/security/advisories/GHSA-qhr7-859c-m2p7) | Stack exhaustion in nested braces |
| [SEC-015](https://github.com/juliangruber/brace-expansion/security/advisories/GHSA-rgw5-rvv9-x895) | Oversized intermediate arrays |
| [SEC-056](https://github.com/juliangruber/brace-expansion/security/advisories/GHSA-q2hr-2g5m-vwhr) | Quadratic parsing |

The review updated each installed line within its parent range, moving
1.1.16 → 1.1.21, 2.1.2 → 2.1.7 and 5.0.7 → 5.0.12.
The [later Glob and Minimatch updates](#frontend-and-build-tools)
left only the 1.x and 5.x lines in the lockfiles.

Thirteen probes covered compression errors and bounded expansion across all
three parser versions. The API stayed available throughout HTTP regression tests.

## Runtime and tooling

### Socket.IO and uploads

**Engine.IO 6.6.9 → 6.6.11** addressed protocol mismatches during Socket.IO
upgrades before JWT handling ([SEC-019](https://github.com/socketio/socket.io/security/advisories/GHSA-2gc4-cqfq-p2gv)). The API accepted a valid v4 upgrade and
returned HTTP 400 for v3 or missing versions in the tested v4 session.

**Multer 2.2.0 → 2.5.0** covered sparse field indexes ([SEC-032](https://github.com/expressjs/multer/security/advisories/GHSA-535w-7cp7-47q4)), asynchronous
filter cleanup ([SEC-033](https://github.com/expressjs/multer/security/advisories/GHSA-q7qp-rjg7-q26m)), aborted disk uploads ([SEC-034](https://github.com/expressjs/multer/security/advisories/GHSA-qfvm-cv95-jqjf)) and field array overflow
([SEC-035](https://github.com/expressjs/multer/security/advisories/GHSA-wc9g-mqfw-jrwm)). The exchange registered no multipart routes.

**Before adding uploads**, set explicit array-index and nesting limits. The
Multer update alone left array indexes unbounded. The test fixture used
`limits.fieldArrayIndexLimit: 1000` and returned HTTP 400 for excessive indexes.

### Tooling and browser client

| Update | Findings and project use |
| --- | --- |
| Browserslist 4.28.6 → 4.29.5 | [SEC-016](https://github.com/browserslist/browserslist/security/advisories/GHSA-73wf-gq98-2v4g) custom statistics, [SEC-017](https://github.com/browserslist/browserslist/security/advisories/GHSA-c83g-rgw3-j3cx) cache growth. Babel and webpack used local configuration. |
| deepmerge-ts 7.1.5 → 8.0.2 | [SEC-018](https://github.com/RebeccaStevens/deepmerge-ts/security/advisories/GHSA-ggr8-5vv4-36mx) cyclic records. Prisma CLI merged local configuration. |
| fast-uri 3.1.3 → 3.1.9 | AJV tooling handled URI normalization. Findings covered international domains ([SEC-020](https://github.com/fastify/fast-uri/security/advisories/GHSA-5jgf-p345-68v8)), backslashes ([SEC-021](https://github.com/fastify/fast-uri/security/advisories/GHSA-7p8r-x3mc-p8w7), [SEC-026](https://github.com/fastify/fast-uri/security/advisories/GHSA-v2hh-gcrm-f6hx)), IPv6 ([SEC-022](https://github.com/fastify/fast-uri/security/advisories/GHSA-f65p-4m7j-42xc)), repeated decoding ([SEC-023](https://github.com/fastify/fast-uri/security/advisories/GHSA-fph4-wmhf-6fwf)), schemes ([SEC-024](https://github.com/fastify/fast-uri/security/advisories/GHSA-jqff-g426-hqxp)) and ports ([SEC-025](https://github.com/fastify/fast-uri/security/advisories/GHSA-qw65-cvwx-89v3)). |
| follow-redirects 1.16.0 → 1.16.2 | Sensitive header handling for patterns ([SEC-027](https://github.com/follow-redirects/follow-redirects/security/advisories/GHSA-8r9p-f939-6h3c)), cross-realm arrays ([SEC-028](https://github.com/follow-redirects/follow-redirects/security/advisories/GHSA-mrwp-f3q8-3g9p)) and array headers ([SEC-029](https://github.com/follow-redirects/follow-redirects/security/advisories/GHSA-q3jh-wrc6-jgq8)) affected the Axios Node adapter. The frontend used browser requests. |
| js-yaml 3.15.0 → 3.15.2 and 4.3.0 → 4.3.2 | [SEC-030](https://github.com/nodeca/js-yaml/security/advisories/GHSA-2883-xcg3-v3hh) merge budgets and [SEC-031](https://github.com/nodeca/js-yaml/security/advisories/GHSA-5p4m-2wfm-xmqj) ordered maps affected configuration tooling. The API had no YAML input. |

### Backend overrides

Recheck the [scoped overrides](../backend/package.json) when upgrading either parent.
Remove each once its parent accepts a compatible fixed release.

- `@prisma/config@6.19.3` pinned deepmerge-ts 7.1.5. Prisma used the plain
  `deepmerge` function. Six fixtures confirmed compatibility with
  [v8](https://github.com/RebeccaStevens/deepmerge-ts/releases/tag/v8.0.0)
  despite changes to Map merging, types and `deepmergeInto`.
- `@nestjs/platform-express` moved from 11.1.28 to 11.2.8 for
  [error-code mapping](https://github.com/nestjs/nest/releases/tag/v11.2.6).
  Unexpected files then returned HTTP 400 instead of 500. The adapter still
  pinned Multer 2.4.0, so SEC-033 required the 2.5.0 override.

Reviewers ran 22 advisory probes and five Nest upload fixtures. Shared updates
cleared SEC-055, SEC-058–060, SEC-064 and SEC-089–091 by advisory URL without
individual exposure reviews.

## Frontend and build tools

| Package and change | Findings and project use |
| --- | --- |
| nanoid 3.3.16 → 3.3.20 | [SEC-036](https://github.com/advisories/GHSA-2v37-7h3g-55p8) zero-length IDs. PostCSS generated internal IDs using CommonJS. |
| React Router and DOM 7.18.1 → 7.18.5 | [SEC-037](https://github.com/advisories/GHSA-qwww-vcr4-c8h2) server action CSRF. The React 18 app used browser routing. |
| source-map-js 1.2.1 → 1.2.2 | [SEC-038](https://github.com/advisories/GHSA-68fv-2mgg-jv7q) indexed source map offsets in build tooling. |
| Zod 4.4.3 → 4.6.7 | [SEC-047](https://github.com/advisories/GHSA-mrhx-c7xc-m3w5) excessive validation errors on large collections. Local forms used strings and objects. |
| [Vitest and mocker 4.1.12](https://github.com/vitest-dev/vitest/releases/tag/v4.1.12) from 4.1.10 | [SEC-048](https://github.com/advisories/GHSA-82fw-gwwq-j7x9) redirects and [SEC-049](https://github.com/advisories/GHSA-qxg6-89mg-rqv8) mock URLs. Tests used jsdom without the public interceptor plugin. |
| esbuild 0.21.5 → 0.25.12 | [SEC-057](https://github.com/advisories/GHSA-67mh-4wv8-2f99) development server CORS. Vite used esbuild for transforms and builds. |
| [Glob 14.0.3](https://github.com/isaacs/node-glob/commit/4682e8c9babee1b385202ede36389634e12076d7) from 10.5.0 and 13.0.6 | [SEC-061](https://github.com/advisories/GHSA-3g3m-2fjr-6pw4) reads after cancellation. The backend override covered `>=9 <14` for Nest CLI and Jest, preserving Glob 7.2.3. |
| PostCSS 8.5.19 → 8.5.32 | [SEC-065](https://github.com/advisories/GHSA-fxqj-rqcc-2cmp) source map reads without a source path. CSS processing ran locally. |

### Vite

The [Vite 6 migration](https://github.com/vitejs/vite/blob/v6.4.4/docs/guide/migration.md)
replaced 5.4.21 and Vitest's nested 8.1.4 with
[6.4.5](https://github.com/vitejs/vite/blob/v6.4.5/packages/vite/CHANGELOG.md).
The [frontend override](../frontend/package.json) `"vite": "$vite"` kept
Vitest and the React plugin on one version and avoided an npm 10 peer-resolution failure.

- Development server findings covered optimized source maps ([SEC-082](https://github.com/advisories/GHSA-4w7w-66w2-5vf9)), Windows
  file restrictions ([SEC-084](https://github.com/advisories/GHSA-fx2h-pf6j-xcff)), absolute paths ([SEC-086](https://github.com/advisories/GHSA-rq7h-c2jc-7f22)) and custom HTML middleware
  ([SEC-095](https://github.com/advisories/GHSA-9jrq-w75r-8gcw)). The app shipped as a static bundle.
- Editor integration findings covered Windows paths ([SEC-046](https://github.com/advisories/GHSA-587h-7wmj-h5pm)), command expansion
  ([SEC-083](https://github.com/advisories/GHSA-698v-4r3x-3vcv)), WSL editor flags ([SEC-085](https://github.com/advisories/GHSA-r825-w8mm-5pxw)) and UNC paths ([SEC-087](https://github.com/advisories/GHSA-v6wh-96g9-6wx3)). Reviewers checked
  Windows and WSL fixes in source only.

### Undici

Frontend tests used `jsdom@29.1.1`. Its npm dependency moved from Undici
7.28.0 to [7.30.1](https://github.com/nodejs/undici/releases/tag/v7.30.1).
This left Node's bundled copy unchanged.

| Area | Findings |
| --- | --- |
| TLS | Identity callbacks ([SEC-039](https://github.com/advisories/GHSA-2m5v-pch6-74hx)), renegotiation ([SEC-042](https://github.com/advisories/GHSA-qrxm-fqhp-jwvm)), pool connection options ([SEC-044](https://github.com/advisories/GHSA-w293-vg96-wgc3)) |
| Cache | Private directives ([SEC-040](https://github.com/advisories/GHSA-4cwx-7wf7-3272), [SEC-077](https://github.com/advisories/GHSA-jr45-8vmc-qm54)), redirects ([SEC-041](https://github.com/advisories/GHSA-4w7w-5xrc-9h26)), cookies ([SEC-069](https://github.com/advisories/GHSA-2jfj-6hjv-fm6j)), unsafe methods ([SEC-093](https://github.com/advisories/GHSA-8436-99hf-9mmv)) |
| WebSockets | Subprotocols ([SEC-043](https://github.com/advisories/GHSA-rfgv-xxqx-mfg5)), compression errors ([SEC-070](https://github.com/advisories/GHSA-3wwx-pv8p-q78v)), backpressure ([SEC-075](https://github.com/advisories/GHSA-9fm3-97px-rjf6)), stream closure ([SEC-080](https://github.com/advisories/GHSA-rx4f-c7p8-82vq)) |
| Response handling | Content encodings ([SEC-045](https://github.com/advisories/GHSA-xjj6-f33q-929c)), decompression limits ([SEC-071](https://github.com/advisories/GHSA-3xpg-4rpp-hhhm)), handler errors ([SEC-073](https://github.com/advisories/GHSA-55wc-3pg8-jfw6)), truncated bodies ([SEC-092](https://github.com/advisories/GHSA-2gqq-gqf2-x968)) |
| Retries | Partial content lengths ([SEC-074](https://github.com/advisories/GHSA-8xcm-r25x-g524), [SEC-094](https://github.com/advisories/GHSA-r53p-7pc4-xj5r)), pending bodies ([SEC-079](https://github.com/advisories/GHSA-pmjh-fq2x-6v4x)) |
| Other APIs | EventSource buffering ([SEC-072](https://github.com/advisories/GHSA-4qv8-2p9j-2685)), integrity checks ([SEC-076](https://github.com/advisories/GHSA-f72v-6w45-q472)), body headers ([SEC-078](https://github.com/advisories/GHSA-m8rv-5g2x-5cg5)), cookie attributes ([SEC-081](https://github.com/advisories/GHSA-v3r7-h72x-cjcm)) |

## Verification at review time

Clean installs, dependency tree checks, Prisma generation, lint, type checks
and builds passed on Node 22.14.0 and npm 10.9.2. The final stage included
five patch tests, 22 library probes and nine Vite/esbuild checks.
Reviewers kept detailed logs outside the repository.

The final full audits flagged 33 backend and 14 frontend packages across the
two remaining advisories. Neither was high or critical. Production-only
audits reported zero findings.
