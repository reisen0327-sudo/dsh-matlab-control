# Changelog

## 0.1.6 — 2026-12-24

Kernel compatibility re-verification for DeepSeek Harness `0.3.0-rc.5`.

- Re-checked the two Loader rows against the installed rc.5 packages. `@deepseek-ai/dsh-mcp-client`
  still accepts every key the published patch sets — `transport: stdio`, `serverName`, `command`,
  `args`, `toolCallTimeoutMs`, `failOnStartupError` (`src/config.ts`, `StdioSchema`) — and
  `@deepseek-ai/dsh-skill-filesystem` still accepts `providerName`, `includeDefaultRoots`,
  `customSkillDirs` (`src/index.ts`, `Config`). The real rc.5 `Config` schemas resolved the patch
  rows as before. The rc.5 `dsh-app-boot` `src/plugin-compatibility.ts` still evaluates
  `engines.dsh` alone with `semver.satisfies(..., { includePrerelease: true })`. With the bundled
  `semver 7.8.6`, both the old `^0.3.0-rc.4` and the new `^0.3.0-rc.5` ranges accept the installed
  rc.5 runtime; `^0.3.0-rc.5` now refuses rc.4 and older prereleases while still accepting rc.5,
  `0.3.0` and `0.3.x` patch releases. `evaluatePluginCompatibility` on rc.5 reports compatible,
  and on rc.4 reports `engines.dsh: ^0.3.0-rc.5`. No runtime row, skill, or manifest key change
  was needed.
- Official rc.5 changes: GitHub release `dsh-v0.3.0-rc.5` (2026-12-23) lists only the PowerShell
  tool accepting an omitted `description` at execution and the improved status display when a
  foreground command times out into a background job. The GitHub compare
  `dsh-v0.3.0-rc.4...dsh-v0.3.0-rc.5` contains 7 commits; apart from the release version bump in
  package manifests, the changes are `dsh-tool-pwsh` (`src/index.ts`), the `dsh-client-ui-tool`
  terminal card, tests, docs and snapshots. The MCP client, skill filesystem, package manifest
  reader and app-boot compatibility `src/` consumed by this configuration-only bundle did not
  change in that window. The installed rc.5 `docs/upgrade-guide` still ends at `v0.3.0-rc.2`;
  its rc.1/rc.2 entries (CUA defaults/skill, Chat preset tool list, native build cleanup) do not
  touch this bundle, and there are no rc.3/rc.4/rc.5 guide sections.
- `engines.dsh` is now `^0.3.0-rc.5`, following `dsh-version.md` (the lower bound copies the
  running version with its prerelease suffix). The package's own version is `0.1.6`. Neither the
  Loader patch nor the four skill bodies changed.
- Live-verified on the installed rc.5 Web host in an isolated `DSH_HOME` on an ephemeral
  localhost port (the live desktop profile was not used). The bundle was installed by `link:` and
  auto-added to `dsh.profile.bundles`; the Loader entries `include:mcp-matlab` and
  `include:matlab-control-skills` were both `active` (`enabled: true`, fiber state 2), with no
  failed or pending Loader entries. The `matlab-control` provider listed all four skills and
  `skills.get()` loaded each body. The rc.5 MCP client completed a stdio handshake with a local
  JSON-RPC MCP test double advertising the same 14 tool names; all `mcp__matlab__*` tools were
  registered, and a host-level `tools.execute` call to `mcp__matlab__model_check` returned
  `isError: false` with the stub response. Manifest, locale and icon were read through the
  installed rc.5 runtime (`readPluginMeta`, no error); the static contract suite passed 11/11 and
  `npm pack --dry-run --json` listed `dsh-matlab-control@0.1.6` with 14 files.
- Verification limit: the MCP endpoint was a local test double, not the MathWorks MATLAB MCP
  Server; MATLAB was not started. No real MATLAB/Simulink tool result is claimed for
  `0.3.0-rc.5`; the live MATLAB tool surface was last confirmed on `0.2.2-rc.3`.
- Version bumped to `0.1.6`; both READMEs gained `0.3.0-rc.5`, the new engine range and a note on
  the rc.5 isolated mount. The installed copy was synchronized for the four changed tracked files.

## 0.1.5 — 2026-12-18

Kernel compatibility re-verification for DeepSeek Harness `0.3.0-rc.4`.

- Re-checked the two Loader rows against the rc.4 package sources. `@deepseek-ai/dsh-mcp-client`
  still accepts every key the published patch sets — `transport: stdio`, `serverName`, `command`,
  `args`, `toolCallTimeoutMs`, `failOnStartupError` (`src/config.ts`, `StdioSchema`) — and
  `@deepseek-ai/dsh-skill-filesystem` still accepts `providerName`, `includeDefaultRoots`,
  `customSkillDirs` (`src/index.ts`, `Config`). The rc.4 `dsh-app-boot`
  `src/plugin-compatibility.ts` evaluates `engines.dsh` with `semver.satisfies(..., {
  includePrerelease: true })`; both the old `^0.3.0-rc.1` and the new `^0.3.0-rc.4` range accept the
  installed rc.4 runtime. No runtime row, skill, or manifest key change was needed.
- Checked the rc.4 installed `docs/upgrade-guide/README.md`: its newest section is `v0.3.0-rc.2`
  with four entries (`chat-tools`, `computer-use-skill`, `cua-default-enabled`,
  `cua-native-cleanup`), plus the one `v0.3.0-rc.1` entry (`cua-bundle-retired`). None applies: this
  configuration-only bundle does not patch the Chat preset or Computer Use settings/providers, does
  not define a `computer-use` skill, and does not touch the contributor source tree. The installed
  guide index has no sections for rc.3 or rc.4.
- `engines.dsh` is now `^0.3.0-rc.4`, following `dsh-version.md`: the running version is the lower
  bound copied with its prerelease suffix, and `engines.dsh` alone decides compatibility. The old
  range already accepted rc.4, so this is a declaration update rather than a runtime fix.
- Live-verified on the installed rc.4 Web host in an isolated `DSH_HOME` on an ephemeral localhost
  port (the live desktop profile was not used). The bundle was installed by `link:` and auto-added
  to `dsh.profile.bundles`; the Loader entries `include:mcp-matlab` and
  `include:matlab-control-skills` were both `active`. The four skills were listed by the
  `matlab-control` provider and their bodies loaded. The rc.4 MCP client completed a stdio
  handshake with a local JSON-RPC MCP test double that advertised the same 14 tool names; all
  `mcp__matlab__*` tools were registered, and a host-level `tools.execute` call to
  `mcp__matlab__model_check` returned the stub response. Manifest, locale, and icon were read
  through the installed rc.4 runtime (`readPluginMeta`); package contents were checked with
  `npm pack --dry-run --json`.
- Verification limit: the MCP endpoint was a local test double, not the MathWorks MATLAB MCP Server;
  MATLAB was not started. No real MATLAB/Simulink tool result is claimed for `0.3.0-rc.4`. The
  installed rc.4 upgrade guide has no sections after `v0.3.0-rc.2`, so rc.3/rc.4 changes were judged
  from the installed rc.4 package sources and the live mount rather than a later guide.
- Version bumped to `0.1.5`; both READMEs extended with `0.3.0-rc.4` and updated to describe the new
  engine range.

## 0.1.4 — 2026-12-13

Kernel compatibility re-verification for DeepSeek Harness `0.3.0-rc.1`.

- Re-verified the two Loader rows against the rc.1 package sources. `@deepseek-ai/dsh-mcp-client`
  still accepts every key the patch sets — `transport: stdio`, `serverName`, `command`, `args`,
  `toolCallTimeoutMs`, `maxInstructionBytes`, `failOnStartupError` (`src/config.ts`,
  `StdioSchema`) — and `@deepseek-ai/dsh-skill-filesystem` still accepts `providerName`,
  `includeDefaultRoots`, `customSkillDirs` (`src/index.ts`, `Config`). No used key was removed or
  renamed; the new `startupTimeoutMs`, `reconnect`, `toolLoading`, `catalogDescriptionMaxLength`,
  `env`, `cwd`, `expandTemplates` and `watch*` keys are optional and stay unset.
- Re-verified the bundle metadata against the rc.1 readers: `plugin-manager` still installs and lists
  a bundle through `dsh.bundle.patch` (`dsh-package-manifest/src/types.ts`, `DshBundleManifest`),
  locale text is read from the exported `./locale/en.json` plus `meta.title`/`meta.description`
  (`dsh-app-boot/src/package-meta.ts`), and the icon comes from the exported `./icon` (SVG, 661 bytes,
  under the 256 KiB cap). No display or manifest field is newly required; `meta.detail` remains
  optional and is still omitted in favour of the README fallback, and `./package.json` need not be
  exported.
- Checked the `v0.2.2-rc.5` → `v0.3.0-alpha.1` upgrade guides. None applies:
  `bundle-row-package-selection` only changes rows whose bundle declares the package under
  `dependencies`/`optionalDependencies` (this bundle declares neither, so its rows keep resolving
  the kernel packages), and the `general-settings-group-slots`, `exec-host-rename`,
  `working-directory-context-plugin`, `office-single-skill` and `client-ui-rewind-removed` guides
  touch client UI or unrelated bundles.
- `engines.dsh` is now `^0.3.0-rc.1`, following `dsh-version.md`: the running version is the lower
  bound copied with its prerelease suffix, and `engines.dsh` alone decides compatibility. A kernel
  outside the range is refused with `incompatible-version` instead of mounting rows whose keys may
  have changed; widen the range only after re-checking the two rows against that kernel.
- Version bumped to `0.1.4`; both READMEs extended with `0.3.0-rc.1` and updated to describe the new
  version gate.
- Verification limit: compatibility was re-verified from the rc.1 package sources and manifest
  readers, not by a live mount; no MATLAB session or MCP server was started, so the 14
  `mcp__matlab__*` tools and their results are not claimed for `0.3.0-rc.1`.

## 0.1.3 — 2026-11-20

Kernel compatibility re-verification for DeepSeek Harness `0.2.2-rc.5`.

- Re-verified the two Loader rows against the rc.5 package sources. `@deepseek-ai/dsh-mcp-client`
  still accepts every key the patch sets — `transport: stdio`, `serverName`, `command`, `args`,
  `toolCallTimeoutMs`, `maxInstructionBytes`, `failOnStartupError` (`src/index.ts`, Config stdio
  branch) — and `@deepseek-ai/dsh-skill-filesystem` still accepts `providerName`,
  `includeDefaultRoots`, `customSkillDirs` (`src/index.ts`, `Config`). No used key was removed or
  renamed.
- Re-verified the four `skills/*/SKILL.md` blocks against the rc.5 parser: each frontmatter block
  parses, `name` is kebab-case and matches its directory, and `description` is present and
  non-empty. The optional `whenToUse` field is still accepted.
- Re-verified the manifest and display surface: `exports` still provides `./locale/*.json` and
  `./icon`, `dsh.bundle.patch` still points at `cordis.patch.yml`, and `files` covers every runtime
  file. Locale metadata still uses `meta.title`/`meta.description`; no `meta.detail` is declared and
  the README fallback remains the documented option, so no detail document was added.
- Checked the `v0.2.2-rc.3` and `v0.2.2-rc.4` upgrade guides: they change the DeepSeek refusal error
  code and the default web-search provider, neither of which touches a configuration-only MATLAB
  bundle. No upgrade guide applies, and no patch, skill, or tool-surface change was needed.
- Confirmed the upgrade behaviour is still present on `0.2.2-rc.5`: the desktop profile keeps the
  `link:` dependency but its `dsh.profile.bundles` no longer lists `dsh-matlab-control`. Recovery is
  unchanged: `plugin_manager { action: "set_bundle", target: "dsh-matlab-control", enabled: true }`.
- Re-verified by configuration/manifest recomposition on the rc.5 kernel: installing this checkout
  into a throwaway profile (`dsh plugin --profile <name> add link:<checkout>`) auto-selected the
  bundle, and `dsh --profile <name> --dump-config` composed both rows and every config key without
  error.
  Live mounting on a desktop profile after re-enabling was not re-run (no headless app activation in
  this environment), so `application: applied`, the 14 `mcp__matlab__*` tools, and
  `model_check`/`pidtune` results are not claimed for `0.2.2-rc.5`; they remain for the user to
  confirm after re-enabling.
- Version bumped to `0.1.3`; both READMEs extended with `0.2.2-rc.5`.

## 0.1.2 — 2026-11-14

Kernel compatibility re-verification for DeepSeek Harness `0.2.2-rc.3`.

- Verified on `0.2.2-rc.3`: the bundle mounts after re-enabling (`application: applied`), all 14
  `mcp__matlab__*` tools and the four skills appear, `model_check` returns `healthy`, and
  `pidtune`/`stepinfo` reproduce the earlier metrics (Kp=1.4316, Ki=2.5948, overshoot 6.08 %,
  settling 3.165 s).
- Confirmed the upgrade behaviour is repeatable: `0.2.2-rc.3` again rewrote `dsh.profile.bundles`
  and dropped this bundle (and several other third-party bundles) to `enabled: false`; no code or
  configuration change was needed to restore it.
- Locale metadata follows the newer bundle-details guidance: `meta.description` now states how the
  plugin is triggered and its prerequisites/limits, so the plugin list explains itself without the
  README fallback. No `meta.detail` or preview image is declared (optional for configuration-only
  bundles).
- READMEs: compatibility matrix extended with `0.2.2-rc.3`; the upgrade note now records that the
  bundle drop was reproduced on both `0.2.2-rc.1` and `0.2.2-rc.3`.
- No change to `cordis.patch.yml`, the skills, or the tool surface.

## 0.1.1 — 2026-11-06

Kernel compatibility re-verification for DeepSeek Harness `0.2.2-rc.1`.

- Verified on DSH `0.2.1-rc.5` and `0.2.2-rc.1`: the bundle mounts (`application: applied`),
  all 14 `mcp__matlab__*` tools and the four skills appear, `model_check` returns `healthy`,
  and `pidtune`/`stepinfo` produce unchanged closed-loop metrics
  (Kp=1.4316, Ki=2.5948, overshoot 6.08 %, settling 3.165 s).
- Documented in both READMEs: the plugin is configuration-only, declares no `engines.dsh` or
  peer-dependency gate on purpose, and is verified per kernel release instead of version-pinned.
- Documented the upgrade behaviour discovered on 0.2.2-rc.1: a DSH upgrade rewrites
  `dsh.profile.bundles`, and a third-party bundle that is not re-listed mounts as `enabled: false`
  (tools and skills silently disappear while the package stays installed). Recovery is
  `plugin_manager { action: "set_bundle", target: "dsh-matlab-control", enabled: true }`,
  which applies immediately and needs no reinstall.
- Added a troubleshooting row for that symptom in both READMEs.
- No change to `cordis.patch.yml`, the skills, or the tool surface.

## 0.1.0 — 2026-11-04

Initial release.

- Configuration-only bundle: `mcp-matlab` (`@deepseek-ai/dsh-mcp-client`, stdio) plus
  `matlab-control-skills` (`@deepseek-ai/dsh-skill-filesystem`).
- Simulink tool registry passed via the official Simulink Agentic Toolkit `--extension-file`;
  14 `mcp__matlab__*` tools (5 MATLAB + 9 Simulink).
- Four skills: `simulink-model-check`, `simulink-simulation-run`, `app-designer-ui`, `control-design`.
- English README with a linked Chinese translation, MIT license, original icon.
