# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.20.3](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.20.2...v0.20.3) (2026-12-06)


### Bug Fixes

* **deps:** update cross-spawn, hono, @hono/node-server and qs in the lockfile ([#173](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/173)) ([9400fd4](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/9400fd4df4f980df798929bc8241eb86af143bbd))

## [0.20.2](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.20.1...v0.20.2) (2026-11-17)


### Bug Fixes

* **local:** pin the CLI fallback to @rotifer/playground 0.38.0 ([#170](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/170)) ([d0784ce](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/d0784cee87d08fd2f7c8af215cf9f1f96f3cf270))

## [0.20.1](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.20.0...v0.20.1) (2026-11-16)


### Bug Fixes

* **local:** pin the CLI fallback to @rotifer/playground 0.37.0 ([#168](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/168)) ([f2381ee](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/f2381ee0e9a74a9f56c0f6f68b0164da264cd865)), closes [#155](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/155)

## [0.20.0](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.19.8...v0.20.0) (2026-11-11)


### ⚠ BREAKING CHANGES

* `serve --host <non-loopback>` now exits with status 2 unless an access token is configured. Add --token-file <path> or set ROTIFER_MCP_HTTP_TOKEN, and send the token from every client. OPTIONS requests and paths other than /health now answer 403 when the Host or Origin is not allowed.
* `serve` with a non-loopback `--host` now exits with status 2 unless `--allowed-hosts` is given. `/mcp` answers 403 to any other Host or Origin. The `login` and `logout` tools are not listed over HTTP and return an error when called there.

### Features

* **login:** restyle the browser callback pages ([#165](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/165)) ([8d67d5c](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/8d67d5ccac1ecc7d798c72a90843536f4b8a66a4))
* require an access token to serve HTTP beyond loopback ([#164](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/164)) ([8c2f4dd](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/8c2f4dd8b8e019d1827edd5cd72705fa77d5d292))
* serve HTTP only to known hosts and accept only a PKCE code at login ([#160](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/160)) ([d42e1de](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/d42e1def64f6932a1999133adbefd7290186029a))


### Bug Fixes

* **ci:** wait for npm to serve the version before registering it ([#161](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/161)) ([2a876b1](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/2a876b12320aa0d2ae08205be474bd2cf1b3fc2c))
* **local:** run CLI 0.36.1 when no rotifer is installed ([#166](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/166)) ([24b3e22](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/24b3e22eafe5a4077894bba362bf693bd869f649))
* **login:** clear the time limit once the code arrives ([#163](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/163)) ([83c5679](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/83c567956dc823c65d943ec6640d9ce9dd1e23c4))

## [0.19.8](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.19.7...v0.19.8) (2026-11-09)


### Bug Fixes

* **deps:** bump vite 8.0.16 → 8.3.5 in the lockfile to clear the high audit finding ([#156](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/156)) ([bcde5f4](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/bcde5f4bea74de513dc3996ff8f3644d49ed50a0))
* **deps:** bump vitest 4.1.8 → 4.1.12 to clear the @vitest/mocker advisory ([#158](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/158)) ([de5578a](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/de5578a6c46cdcc1e5d2fc0191db748bb03326de))
* **login:** open URLs without cmd.exe and remove the MCP endpoint argument ([#159](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/159)) ([cb76d9c](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/cb76d9cc5fdf61ff92751cdfe7a4e24365c4875e))

## [0.19.7](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.19.6...v0.19.7) (2026-11-01)


### Bug Fixes

* **local:** run Agent Memory-capable CLI 0.33.0 when no rotifer is installed ([#153](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/153)) ([211360f](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/211360f3e4cc887b30fe63184cad155b49b9f132)), closes [#151](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/151)

## [0.19.6](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.19.5...v0.19.6) (2026-10-26)


### Bug Fixes

* **tools:** refuse to start when --tools names no tool, instead of serving zero ([#150](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/150)) ([38d2968](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/38d296886b922654361769be429f489f0d2c255c))

## [0.19.5](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.19.4...v0.19.5) (2026-10-26)


### Bug Fixes

* **telemetry:** honour `rotifer telemetry off` for MCP usage reports ([#148](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/148)) ([09c663e](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/09c663ed9e792e9e35bfa074e0b75b8a33d95f12))

## [0.19.4](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.19.3...v0.19.4) (2026-10-24)


### Bug Fixes

* **cloud:** report MCP calls with the signed-in user's token ([#144](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/144)) ([1d0cca2](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/1d0cca2bd24d8acffe310b37a5f9a1e113b00ddb))
* **deps:** clear the brace-expansion and source-map-js advisories ([#142](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/142)) ([2554016](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/255401659b548143831307bc1d0c0afdde40d09a))
* **deps:** upgrade @modelcontextprotocol/sdk to 1.32.1 ([#145](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/145)) ([15c728c](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/15c728c7d07bb753a67d5abff63664f3180f794f))
* **deps:** upgrade body-parser, zod and fast-uri in the lockfile ([#147](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/147)) ([554a277](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/554a277c4a190486f3e02fffc899c74110bb9e2b))
* **serve:** cap request bodies at 256 KiB and listen on loopback by default ([#146](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/146)) ([ffd75cd](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/ffd75cd7fdea434f0cf92b466b89f24035652a97))

## [0.19.3](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.19.2...v0.19.3) (2026-10-19)


### Bug Fixes

* **local:** pin the npx fallback to an exact @rotifer/playground version ([#137](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/137)) ([151b84e](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/151b84ecbdbd162e68ac3e0a8afa2e89ce784a64))

## [0.19.2](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.19.1...v0.19.2) (2026-10-15)


### Bug Fixes

* **ci:** stop uploading to Quality Observatory with the service_role key ([#135](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/135)) ([409ca64](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/409ca64134f065d59ef2a65b2fd1d6820d23bf41))
* **deps:** clear the MCP SDK, proxy-addr and other new advisories ([#139](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/139)) ([28c68c3](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/28c68c3e6daa470f2310b1ecc04bcc6b4e9f4f68))
* **local:** pass --verbose, not --isVerbose, to `rotifer agent run` ([#138](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/138)) ([590943c](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/590943c2e35c7ee92f8f2bfd0b054b0126700f8b))
* **mcp:** answer resources/list instead of erroring Method not found ([#132](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/132)) ([d28dfcd](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/d28dfcdffa1eb3f5416169799e49fbdee957f3a6)), closes [#120](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/120)

## [0.19.1](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.19.0...v0.19.1) (2026-09-08)


### Bug Fixes

* **cloud:** stop sending the disabled legacy anon key, which silenced the invocation pipeline ([#133](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/133)) ([f121e4b](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/f121e4b3d2bcd5f3a14a3294c5ed72ed866490bd))

## [0.19.0](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.18.0...v0.19.0) (2026-09-06)


### Features

* **self-update:** add a `self-update` subcommand ([#130](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/130)) ([4b31717](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/4b31717ae1067b7576b803545ce31222561484bd))


### Bug Fixes

* **cloud:** give logGeneInvocation a chance to land before the process dies ([#128](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/128)) ([c17b3f3](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/c17b3f3fd11d75d69415b1e293ad36d2cd2d0c0a))
* **deps:** pin fast-uri &gt;= 3.1.7 to clear the high-severity SSRF advisories ([#131](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/131)) ([70847a0](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/70847a0b3934f1b502e8ed4c6e862db9e94225c7))

## [0.18.0](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.17.0...v0.18.0) (2026-08-30)


### Features

* **invocation:** 上报调用时带上宿主渠道 ([#123](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/123)) ([9de7f77](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/9de7f77232ff0ac8d051fde2549ffcd28489d7dd))
* **telemetry:** 心跳客户端——共享存储、渠道折叠复用、提示进工具响应 ([#125](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/125)) ([9bf987a](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/9bf987a981958a25472a42bb4e70bffbc4f324f7))

## [0.17.0](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.16.1...v0.17.0) (2026-08-21)


### Features

* **arena:** label arena_submit's numbers as declared ([#116](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/116)) ([596c0b7](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/596c0b7429a0bcffbd062f74d9e97fda3a6e60a9))
* **arena:** make arena_submit measure a Gene instead of accepting its score ([#118](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/118)) ([6639836](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/663983697ac98311bdd5be1239a77c85111d3a5d))


### Bug Fixes

* **arena:** rankings went on serving the entries the board disqualified ([#122](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/122)) ([9504dd9](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/9504dd914aa8dfb875c8edc339e515b21cec8f8a))
* **telemetry:** log whether the call worked, not whether it threw ([#119](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/119)) ([0d6d960](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/0d6d960d00bc1a108986403b4522be639835dc86))

## [0.16.1](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.16.0...v0.16.1) (2026-08-17)


### Bug Fixes

* report a Gene's Cloud id on run_gene, not its directory name ([#114](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/114)) ([8fa714d](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/8fa714df80d6db59ec034569ae52f167c284658b))

## [0.16.0](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.15.1...v0.16.0) (2026-08-17)


### Features

* a declared tool set covers resources too ([#112](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/112)) ([3a5509d](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/3a5509ddc904e517f57b8a84a7847cc45b3a7b99))

## [0.15.1](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.15.0...v0.15.1) (2026-08-17)


### Bug Fixes

* the telemetry opt-out has to cover the install counter too ([#110](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/110)) ([5c75fd9](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/5c75fd9c4a5ecfdca249e45c4d6b97c8b1477753))

## [0.15.0](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.14.0...v0.15.0) (2026-08-16)


### Features

* sandbox escapes have to be declared at launch too ([#108](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/108)) ([f8781f5](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/f8781f5adb35c419623604808dbb9f6356d0e75e))

## [0.14.0](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.13.0...v0.14.0) (2026-08-15)


### Features

* accept --tools, because a manifest cannot set an environment variable ([#106](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/106)) ([5abff9a](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/5abff9a4e7072baebf08b1b4f2c098533e8784da))

## [0.13.0](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.12.0...v0.13.0) (2026-08-15)


### Features

* declarable tool sets, and an undo for install_gene ([#104](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/104)) ([24ae04e](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/24ae04e33aa5573c0b64a96b2513dd61f8fa10a5))

## [0.12.0](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.11.0...v0.12.0) (2026-08-15)


### Features

* **telemetry:** report usage only for signed-in users, and let them opt out ([#102](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/102)) ([ee97e21](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/ee97e2114a6fe3e852b74ec4ce0dd4596ed8796d))

## [0.11.0](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.10.0...v0.11.0) (2026-08-14)


### Features

* **cloud:** download and verify WASM artifact in install_gene ([#99](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/99)) ([831db1f](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/831db1fb72ceeb0c5c1d668c7cfa14a286075a69))


### Bug Fixes

* **cloud:** delegate search_genes pagination to the server ([#100](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/100)) ([112fb40](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/112fb400d9a614521e99cea4b8ad9817cea5f6ab))
* **local:** pin npx fallback to @rotifer/playground ([#98](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/98)) ([ae68c8d](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/ae68c8d0d21535a60fedbd9c19431e5c6f85554c))

## [0.10.0](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.9.1...v0.10.0) (2026-08-11)


### Features

* **ci:** upload npm audit advisory detail to findings column ([#74](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/74)) ([2ea08e6](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/2ea08e6e3db3904396be5df9f42ff11cba5aa64f))
* **tools:** expose `doctor` so agents can diagnose a failed compile ([#96](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/96)) ([a32043c](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/a32043c34e010588b5479e136a0420e131af31d5))


### Bug Fixes

* **ci:** correct dependency_audit_logs payload + surface audit upload failures ([#72](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/72)) ([638040b](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/638040b822b9736e82290949082ac5d3a5f7f5f4))
* **ci:** real npm audit counts + release_line_version in audit reports ([#73](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/73)) ([90303e6](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/90303e6506313d5250728721bda6caa2d27bd8cb))
* **ci:** round duration_ms and surface upload failures in quality report ([#70](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/70)) ([c4e04f5](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/c4e04f574b8cdc45cf9fe569a2d984fd52636733))

## [0.9.1](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.9.0...v0.9.1) (2026-06-22)


### Bug Fixes

* **deps:** override hono to ^4.12.26 to clear high-severity advisory ([#61](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/61)) ([5df24ed](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/5df24ed3ae9243faec2795228c97167f6243363a))
* **release:** bump server.json to 0.9.0 + auto-bump it on future releases ([#59](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/59)) ([31003ed](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/31003ed9f146ac0fc840f959e72631134306ebb1))

## [0.9.0](https://github.com/rotifer-protocol/rotifer-mcp-server/compare/v0.8.6...v0.9.0) (2026-06-16)


### Features

* **logging:** record caller identity in mcp_call_log + gene_invocation_log ([2f271bf](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/2f271bf31f3d3997f8656c77b196298727c337db))
* **v0.8.8 §3.5:** align publish_gene tool with Cloud Registry default ([e53b4ee](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/e53b4ee3343bc097db2105db65b678b5faf4303b))
* **worker:** scaffold Cloudflare Worker for MCP remote transport ([c3e2a12](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/c3e2a1221fb4289ab4e107051f2b974d1587bcb1))


### Bug Fixes

* **auth:** bind the OAuth login callback to the allow-listed port 9876 ([#51](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/51)) ([0db061c](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/0db061cdd0f5d901707271e30ab0cf945c0193a7))
* **deps:** npm audit fix for fast-uri and hono CVEs ([fc2193d](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/fc2193df82b424e84120b852715fbc0b0ed37e0e))
* **deps:** override qs to ^6.15.2 to resolve DoS advisory GHSA-q8mj-m7cp-5q26 ([#45](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/45)) ([c11ce1e](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/c11ce1e35d9f73752fcfce3d8000aa2527a0fe09)), closes [#37](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/37)
* publish MCP registry metadata from releases ([4184393](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/4184393089b289ce0261ca2bc02a4368e3c6f022))
* **server:** throw JSON-RPC error for unknown tool names instead of isError ([#46](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/46)) ([c5f6679](https://github.com/rotifer-protocol/rotifer-mcp-server/commit/c5f66799812e7aeb393b786d951b359cf4c8b9f5)), closes [#36](https://github.com/rotifer-protocol/rotifer-mcp-server/issues/36)

## [0.8.6] - 2026-04-21

### Changed

- **Release-line catch-up** — bumped MCP Server public package version to `v0.8.6` to match the current CLI release line and eliminate cross-surface version drift in docs/install snippets.
- **Installation pointer alignment** — this release is intended to be consumed by `rotifer-playground/mcp.json` and rotifer.dev's MCP setup surface as the current public MCP package.

## [0.8.5] - 2026-04-08

### Changed

- **Public release-line consolidation** — aligned the MCP package with the current public `v0.8.5` release line used by rotifer.dev, installation snippets, and registry-facing metadata
- **Distribution metadata cleanup** — server/package versions now present one coherent public version instead of splitting `v0.8.1` and `v0.8.2` across user-facing surfaces
- **Reserved version gap documented** — `v0.8.2` to `v0.8.4` are treated as reserved internal iteration numbers rather than retroactively published public releases

## [0.8.2] - 2026-03-29

### Fixed

- **ESM compatibility** — replaced all `require()` calls with top-level ESM `import` statements; fixes `ReferenceError: require is not defined` in `create_agent`, `agent_run`, `compile_gene`, `run_gene`, `init_gene`, `scan_genes`, `wrap_gene`, `test_gene`, `publish_gene`, `install_gene`, and `logout`
- **`agent_run` parameter mismatch** — changed from `agent_id` (UUID) to `agent_name` to match CLI's name-based agent lookup
- **`install_gene` duplicate overwrite** — now checks if gene directory exists before install; use `force: true` to overwrite

### Added

- **CLI parameter parity** — 12 tools updated with missing CLI flags:
  - `wrap_gene`: `domain`, `fidelity`, `from_skill`, `from_clawhub`
  - `compile_gene`: `check`, `wasm_path`, `lang`
  - `publish_gene`: `description`, `changelog`, `skip_security`
  - `run_gene`: `verbose`, `no_sandbox`, `trust_unsigned`
  - `install_gene`: `force`
  - `init_gene`: `domain`, `no_genesis`
  - `scan_genes`: `skills`, `skills_path`
  - `test_gene`: `verbose`, `compliance` (name now required)
  - `login`: `endpoint`
  - `create_agent`: `domain`, `top`, `strategy`, `par_merge`; composition expanded to `Cond`, `TryPool`
  - `search_genes`: sort values aligned with CLI (`popular`, `fitness`)
  - `agent_run`: parameter corrected from UUID to name

- **`vg_scan` tool** — V(g) security scanner exposed via MCP; static analysis returns grade (A/B/C/D/?), findings with severity/file/line/snippet, and scan stats; enables AI Agents to perform automated security audits on Gene/Skill code

### Changed

- README rewritten with full 29-tool catalog, grouped by function
- `rotifer://local/agents` resource now documented

## [0.8.1] - 2026-03-28

### Changed

- Version bump aligned with CLI v0.8.1 (Ecosystem Reach release)

## [0.8.0] - 2026-02-17

### Changed

- Version bump aligned with CLI v0.8.0 (Iron Shell release)
- MCP server identity version corrected to match package version

## [0.7.9] - 2026-03-20

### Changed

- Version bump aligned with CLI v0.7.9 (Trust Shield release)

## [0.7.8] - 2026-02-17

### Changed

- Version bump aligned with CLI v0.7.8 (Test Fortification release)

## [0.7.7] - 2026-02-17

### Added

- **`get_gene_reputation` tool** — detailed reputation breakdown for a gene (code quality, test coverage, documentation, community)
- **`get_my_reputation` tool** — current user's creator reputation and contribution summary
- **`suggest_domain` tool** — AI-powered domain suggestions based on natural language description

### Fixed

- **Server version string** — corrected hardcoded version from `0.7.5` to `0.7.7`

## [0.7.6] - 2026-03-19

### Fixed

- **Gene list deduplication** — `search_genes` now returns only the latest version per (owner, name) pair, fixing inflated gene counts and duplicate entries

## [0.7.5] - 2026-02-17

### Added

- **`list_gene_versions` tool** — list full version history chain for a Gene by owner and name, with changelog entries and `previous_version_id` links
- **`get_mcp_stats` tool** — call analytics dashboard: total calls, success rate, avg latency, top tools and genes (requires authentication)
- **MCP call instrumentation** — every tool invocation logs `tool_name`, `success`, `latency_ms`, `gene_id` to `mcp_call_log` table (fire-and-forget, zero impact on response latency)

### Changed

- `Gene` interface now includes `previous_version_id` and `changelog` fields
- `search_genes` and `get_gene_detail` return version chain fields
- Server version bumped to 0.7.5

## [0.7.1] - 2026-02-17

### Added

- **Authentication tools**: `auth_status`, `login` (OAuth Device Flow), `logout` — MCP users can authenticate entirely within the IDE
- **Creation lifecycle tools** (Phase 5): `init_gene`, `scan_genes`, `wrap_gene`, `test_gene`, `publish_gene` via CLI shell-out

## [0.7.0] - 2026-02-17

### Added

- **Phase 4 tools**: `agent_run`, `compile_gene`, `run_gene` via CLI shell-out
- **Phase 3 write tools**: `arena_submit`, `install_gene`, `create_agent`

## [0.4.0] - 2026-03-19

### Changed

- `search_genes` tool now uses server-side `search_genes` RPC (full-text search with tsvector + trigram fallback) instead of client-side `ILIKE` queries — significantly better search relevance and performance
- New `sort` parameter for `search_genes`: `relevance`, `newest`, `reputation`, `downloads`
- Aligned with `@rotifer/playground` v0.7 search infrastructure (Migration 011)

## [0.3.0] - 2026-03-18

### Added

- `login` CLI subcommand: `rotifer-mcp-server login` opens browser for OAuth (GitHub/GitLab) and stores credentials in `~/.rotifer/credentials.json`
- `logout` CLI subcommand: `rotifer-mcp-server logout` clears stored credentials
- Cross-platform browser opening with Windows compatibility fix (`start "" "url"` pattern)
- PKCE and implicit OAuth flow support, shared token storage with `@rotifer/playground` CLI

### Fixed

- Windows: `start` command no longer treats URL as window title (the `start ""` empty-title workaround)

## [0.2.0] - 2026-03-14

### Added

- 3 new tools: `get_gene_stats` (download statistics by time period), `get_leaderboard` (creator reputation rankings), `get_developer_profile` (creator profile + reputation data)
- 1 new tool: `list_local_genes` (scan local workspace for installed Genes with metadata, compile status, and cloud origin)
- MCP Resources support with 5 resource templates: `rotifer://genes/{id}/stats`, `rotifer://genes/{id}`, `rotifer://developers/{username}`, `rotifer://leaderboard`, `rotifer://local/genes`
- Comprehensive test suite (139 tests): unit, integration, protocol, security, and resilience layers using Vitest

### Changed

- `get_arena_rankings` upgraded from PostgREST table query to `get_arena_rankings` RPC (returns proper domain-partitioned ranks and owner usernames)
- Pagination parameters now clamped to safe ranges (`perPage` min 1 / max 50, `page` min 1)
- Server architecture refactored: handler registration extracted to `createServer()` factory for testability

### Fixed

- Negative or zero `perPage` values no longer cause PostgREST 416 errors

## [0.1.2] - 2026-03-13

### Added

- README with Quick Start guide for Cursor, Claude Desktop, and other MCP clients
- Tool reference table and usage examples
- Custom endpoint configuration documentation

## [0.1.1] - 2026-03-12

### Fixed

- `npx @rotifer/mcp-server` binary resolution — added `mcp-server` entry to `bin` field (npx resolves scoped packages by suffix)
- Enhanced error messages for network connectivity issues (e.g., Supabase project paused)
- Query parameter sanitization in `listGenes` to prevent PostgREST injection

### Changed

- Default anon key embedded for zero-config usage (Supabase anon key is public by design)
- Cloud config loading with caching to reduce redundant reads

## [0.1.0] - 2026-03-11

### Added

- Initial release of Rotifer MCP Server
- 4 MCP tools: `list_genes`, `get_gene`, `run_gene`, `compare_genes`
- Cloud API integration via Supabase PostgREST
- Configurable endpoint via `~/.rotifer/cloud.json` or environment variables
- Zero-config mode with built-in defaults for public Cloud API
- Support for `npx @rotifer/mcp-server` execution

[0.8.6]: https://www.npmjs.com/package/@rotifer/mcp-server/v/0.8.6
[0.8.5]: https://www.npmjs.com/package/@rotifer/mcp-server/v/0.8.5
[0.8.2]: https://www.npmjs.com/package/@rotifer/mcp-server/v/0.8.2
[0.8.1]: https://www.npmjs.com/package/@rotifer/mcp-server/v/0.8.1
[0.8.0]: https://www.npmjs.com/package/@rotifer/mcp-server/v/0.8.0
[0.7.9]: https://www.npmjs.com/package/@rotifer/mcp-server/v/0.7.9
[0.7.8]: https://www.npmjs.com/package/@rotifer/mcp-server/v/0.7.8
[0.7.7]: https://www.npmjs.com/package/@rotifer/mcp-server/v/0.7.7
[0.7.6]: https://www.npmjs.com/package/@rotifer/mcp-server/v/0.7.6
[0.7.5]: https://www.npmjs.com/package/@rotifer/mcp-server/v/0.7.5
[0.7.1]: https://www.npmjs.com/package/@rotifer/mcp-server/v/0.7.1
[0.7.0]: https://www.npmjs.com/package/@rotifer/mcp-server/v/0.7.0
[0.4.0]: https://www.npmjs.com/package/@rotifer/mcp-server/v/0.4.0
[0.3.0]: https://www.npmjs.com/package/@rotifer/mcp-server/v/0.3.0
[0.2.0]: https://www.npmjs.com/package/@rotifer/mcp-server/v/0.2.0
[0.1.2]: https://www.npmjs.com/package/@rotifer/mcp-server/v/0.1.2
[0.1.1]: https://www.npmjs.com/package/@rotifer/mcp-server/v/0.1.1
[0.1.0]: https://www.npmjs.com/package/@rotifer/mcp-server/v/0.1.0
