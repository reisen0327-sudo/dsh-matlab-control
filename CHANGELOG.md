# Changelog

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
