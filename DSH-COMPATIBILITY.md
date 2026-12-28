# DSH Compatibility Evidence — Logic Probe

Evidence for the DSH STORE fixed-Commit contract: per-release install / start /
uninstall verification of this plugin's native dsh bundle against the DSH
releases listed in `dsh.compatibility.dshReleases` (author-remediation track
[AI-Scarlett/DSH-Store#252](https://github.com/AI-Scarlett/DSH-Store/issues/252)).

## Environment

| Item | Value |
|---|---|
| Host | Windows 11 (x64), build 19045 |
| Node.js | v24.17.0 (earlier rounds) · v24.22.3 (rounds of 2026-12-02) · v24.23.0 (rounds of 0.4.0-alpha.1 and 0.4.0-rc.1) |
| npm | 11.13.0 (earlier rounds) · 11.19.1 (rounds of 2026-12-02) · 11.21.3 (rounds of 0.4.0-alpha.1 and 0.4.0-rc.1) |
| pnpm | 11.21.0 |
| Test date | 2026-09-25 (headless rounds) · 2026-09-29 (live-field and degradation rounds) · 2026-10-05 (headless round for 0.2.1-alpha.1) · 2026-10-06 (headless round for 0.9.0 on 0.1.7-rc.2) · 2026-10-09 (headless round for 1.0.0 on 0.2.1-alpha.2) · 2026-10-18 (headless round for 1.4.0 on 0.2.1-rc.2 and 0.2.1-rc.1) · 2026-10-24 (headless round for 1.4.2 on 0.2.1-rc.3) · 2026-10-27 (headless round for 1.4.3 on 0.2.1-rc.4) · 2026-10-31 (headless round for 1.4.4 on 0.2.1-rc.5 and 0.2.2-alpha.2) · 2026-11-05 (headless round for 1.4.5 on 0.2.2-rc.1 and 0.2.2-alpha.3) · 2026-11-14 (headless round for 1.4.6 on 0.2.2-rc.3) · 2026-11-19 (headless round for 1.4.6 on 0.2.2-rc.5) · 2026-12-02 (headless + Web round for 1.4.8 on 0.2.3-alpha.2 and 0.2.3-alpha.3) · 2026-12-14 (headless round for 1.4.10 on 0.3.0-rc.1) · 2026-12-20 (headless round for 1.4.11 on 0.3.0-rc.4) · 2026-12-24 (headless round for 1.4.12 on 0.4.0-alpha.1) · 2026-12-28 (headless round for 1.4.13 on 0.4.0-rc.1) |
| Package under test | `dsh-logicprobe` 1.4.13 (bundle patch `cordis.patch.yml`, entry id `logicprobe`) |

## Method (one disposable profile per version)

Each DSH release was run from its own runtime (global CLI for
0.1.0-rc.7 … 0.1.2-alpha.3; temporary npm install under an isolated prefix for
0.1.2-alpha.4 through 0.2.0-rc.2) against a fresh `DSH_HOME`, so no state
leaked between versions. 0.1.3-alpha.1 predates its npm publish, so it ran from
a local pnpm workspace build of git tag `dsh-v0.1.3-alpha.1`; every later row was
installed from its published npm release. The `fs-ext` native dependency
introduced in 0.1.3 (cross-process session write lease) is a POSIX `flock` shim
that the Windows lease path never calls — it takes a kernel semaphore instead —
so the two 0.1.3 rows ran with `fs-ext` substituted by a no-op stub on this
MSVC-less host (`npm install --ignore-scripts`). 0.1.5-alpha.1 replaced `fs-ext`
with the lazily loaded prebuilt `@deepseek-ai/node-addon-system/flock`, so that
row installed exactly as published.

The 2026-10-05 round (`0.2.1-alpha.1`) repeated that procedure from a temporary npm
install prefix:

```bash
npm install --prefix <dir> @deepseek-ai/dsh@0.2.1-alpha.1
```

`registry.npmjs.org` reset the connection twice while that tree was downloading. The
first reset was a stall with no progress for 20 minutes. The second was a hard
`npm error network aborted`. The prefix was therefore installed from
`registry.npmmirror.com`, with `--fetch-retries=8 --fetch-retry-maxtimeout=120000`.
The plugin installs inside it were pointed at the same mirror through
`npm_config_registry`. The packages are the published `0.2.1-alpha.1` tarballs; only
the transport changed.

```bash
# 1) install: fresh profile, plugin added as a file: dependency
dsh plugin --profile headless add "file:<this-repo>"      # pnpm add succeeds

# 2) mount check: composed tree contains the plugin row, enabled
dsh --profile headless --dump-config                       # id: logicprobe / enabled: true

# 3) start: headless boot with a deliberately invalid API key.
#    Expected: tree mounts and the app reaches the model-provider stage,
#    failing only with AUTH for the fake key; no plugin load errors.
DEEPSEEK_API_KEY=fake-key-for-boot-test dsh --profile headless "reply OK"

# 4) uninstall: plugin removed, row gone from the composed tree
dsh plugin --profile headless remove dsh-logicprobe
dsh --profile headless --dump-config                       # no logicprobe row
```

The headless `AUTH` rejection proves the profile booted with the plugin applied
(any bundle apply error would surface before the provider call). End-to-end
model calls were not exercised (no real provider key used).

The 2026-10-09 round (`1.0.0`) reused that procedure against `0.2.1-alpha.2`. Two things
differ: both plugins were added to the **same** disposable `headless` profile in one pass
and both were removed from it afterwards, and the install prefix and the `DSH_HOME` were
fresh directories under one task scratch root, so nothing from an earlier round was in
play. `DSH_HOME` is set explicitly for every command and never inherited: this host's own
`DSH_HOME` points at the real user home, which the round must not touch.

```bash
npm install --prefix <scratch>/dsh-0.2.1-alpha.2 @deepseek-ai/dsh@0.2.1-alpha.2
# -> added 559 packages in 2m
export DSH_HOME=<scratch>/home            # fresh; asserted to sit under the scratch root
<prefix>/node_modules/.bin/dsh plugin --profile headless add "file:<this-repo>"
<prefix>/node_modules/.bin/dsh plugin --profile headless add "file:<embedded-workbench>"
```

The same commands were run for the sibling `dsh-embedded-workbench` 0.9.2 checkout; both
packages were installed into that one profile and both were removed from it. The round was
run against the **frozen** checkouts: the manifests printed `1.0.0` and `0.9.2` respectively,
after the version bump and the compatibility-declaration change, so the log describes the
artifacts this document declares rather than a pre-release intermediate.

The 2026-10-18 round (`1.4.0`) ran two release candidates, each in its own npm prefix
and its own fresh `DSH_HOME` under one task scratch root, against this repository's
checkout. The manifest printed `1.4.0` before the install, and no source file changed
during the round, so the measured artifact is the publishing-state package. Two steps
were added to the four-step procedure: the installed package was inspected on disk for
its `skills/*/SKILL.md` tree and its `locale/*.json` files, and one tool was called
from that installed copy after the boot.

```bash
npm install --prefix <root>/<release>/prefix @deepseek-ai/dsh@<release>
export DSH_HOME=<root>/<release>/home     # fresh; asserted to sit under the scratch root
<prefix>/node_modules/.bin/dsh plugin --profile headless add "file:<this-repo>"
<prefix>/node_modules/.bin/dsh --profile headless --dump-config
<prefix>/node_modules/.bin/dsh --profile headless "reply OK"   # deliberately invalid key
node <root>/<release>/probe/tool-call.mjs
<prefix>/node_modules/.bin/dsh plugin --profile headless remove dsh-logicprobe
```

The tool call is a direct invocation of the `logicprobe_verify` handler that this
package's `apply` registered, in a Cordis context whose `@deepseek-ai/*` imports
resolved from that release's install prefix (`@deepseek-ai/dsh-tools` `0.2.1-rc.2` and
`0.2.1-rc.1` respectively) and never from this checkout, which has its own copy of the
family. It is **not** a model-driven call: the boot stops at provider authentication, so
no session exists to carry one. What it establishes is that the shipped `lib/` code
loads and returns its report contract against that release's declarations. It does not
replace the session-log seam scans of the 0.1.7 rounds, which observed a real session.

The live-field round (2026-09-29) used a different procedure, because the
capability it measures lives in the Web client rather than the headless path:
each release was installed with `npm install --prefix <dir>
@deepseek-ai/dsh@<version>`, given a fresh `DSH_HOME`, and booted as
`dsh --from-default-profile web --profile compat` followed by
`dsh --profile compat --port 0 --no-open` on an OS-assigned port (`--port 0`),
never a fixed one. Both plugins were added with `dsh plugin --profile compat add
"file:<this-repo>"`. Evidence was read from three surfaces rather than a
headless boot: the injected `window.__DSH_BOOT__` client graph (are this
package's client bundles supplied?), `POST /api/pluginManager/listPlugins`
(fiber phase of each plugin row), and `POST /api/settings/describe` (is the
namespace served, and does its schema hold exactly one `enabled` boolean?).
Uninstall was re-run for every release in this round, through the same profile:
row present → `dsh plugin --profile compat remove <package>` → row gone from
`--dump-config` → re-add → row restored.

One measurement caveat belongs here: on the newest releases the namespace schema
must be read through the root node, `refs[schema.uid]` — the root's `.dict` maps
`enabled` to a ref id and `schema.dict` itself is undefined — and those ref ids are
regenerated on every call, so a naive `schema.dict` read reports an empty schema.

The degradation round (same day) ran the same procedure against releases whose
schemastery predates `.volatile()`, to measure what the plugin does on a host that
cannot carry a live field: dsh 0.1.5-rc.3 (ships schemastery 3.18.2) was booted
twice on OS-assigned ports and probed with the built artifact, after confirming
the installed copy was SHA256-identical to this repository's `lib/index.js`. One
probe-plan correction belongs here: on 0.1.5-rc.3 `POST
/api/pluginManager/listPlugins` **does not exist** (HTTP 404) — that release
serves the equivalent inventory as `pluginInventory/list`, so the 404 is a probe
mismatch, not a plugin failure. A row counts as loaded on such a release from
`fiberPhase: "active"` on the inventory surface plus a boot log free of plugin
errors.

The degradation branch is executable evidence rather than a claim:
`tests/dsh-volatile-fallback.test.mjs` deletes `.volatile` from the real
schemastery prototype **before** importing the built artifact, so the module is
evaluated exactly as a 3.18.2 host would evaluate it. It asserts that the module
evaluates at all, that the field degrades to an ordinary boolean, that `apply`
reads it, that the gate still injects, and that an off switch suppresses
injection. `tests/dsh-client-half.test.mjs` additionally asserts that a host whose
settings service lacks `whileServed` registers nothing and does not throw. Both
run in CI and in this package's `test:engine`.

Every row re-run in this round also asserts that the install and the boot were
**not** refused by the plugin-compatibility preflight that DSH 0.1.7-rc.1
introduced (see Notes): `dsh plugin add` must not report the named package as
incompatible, `--dump-config` must not contain a `disabling profile plugin`
line, and the boot must not contain `incompatible` or `skipping profile bundle`.
The preflight only exists on 0.1.7-rc.1 and later, so the 0.1.7-rc.1,
0.1.7-rc.2 and 0.2.0-rc.2 rows are the ones that actually exercise it; on the
older rows the same assertions only confirm the refusal wording is absent. The
pre-install check is evaluated from this package's `peerDependencies`, never
from `dsh.compatibility.dshReleases`.

Since 0.6.9 each row is further inspected at the session-log level with a
format-agnostic scanner (`seam-scan.mjs`) that decompresses every zstd frame and
asserts four seams at once: the injected gate landed as a `user/message` carrying
this producer's message source, the `logicprobe:mode` section assembled into the
runtime-context message, all five `logicprobe_*` tools appear in the logged
`request/header` tool list, and the `logicprobe` skill reached the session skill
catalog. All six runtimes re-verified in this round (0.1.5-rc.3, 0.1.6-alpha.2,
0.1.7-alpha.1, 0.1.7-alpha.2, 0.1.7-rc.1, 0.1.7-rc.2 × both plugins) passed 12/12,
recording session format v3 on 0.1.5-rc.3 and 0.1.6-alpha.2 and v4 on the four
0.1.7 releases.

For the 0.1.3-alpha.2 row the boot was additionally inspected at the session-log
level: the persisted v2 log (`session.v2.jsonl.zstd`) records the injected gate
as a `user/message` event with `data.source = {"kind":"plugin",
"plugin":"logicprobe"}`, and the system-prompt snapshot in the same log carries
the plugin's `logicprobe:mode` context section. That proves the `agent/pre-step`
hook ran, its `Session` snapshot read resolved, and the prompt-context
registration still assembles on the new release. The 0.1.5-alpha.1 row repeated
that inspection against the v3 log (`session.v3.jsonl.zstd`, a multi-frame zstd
stream): the gate is recorded the same way, the rendered prompt now lives in a
`system/message` surface node, and the runtime-context `user/message` still
carries the `logicprobe:mode` section. The 0.1.5-alpha.2, 0.1.5-rc.1, 0.1.5-rc.2, 0.1.6-alpha.1 and 0.1.6-alpha.2 rows repeated the same v3 inspection with the same result. The 0.1.7-alpha.1 row inspected the v4 log (`session.v4.jsonl.zstd`): the gate is recorded as a `user/message` whose source is now the producer-owned `{"kind":"plugin:logicprobe"}` (see Notes), and the rendered prompt still arrives as a `system/message` surface node. The 0.1.5-rc.3, 0.1.6-alpha.2 and 0.1.7-alpha.1 regression rows and the 0.1.7-alpha.2, 0.1.7-rc.1 and 0.1.7-rc.2 new rows repeated that inspection with the four-seam assertions described above; on the v3 rows the runtime-context source is still the retired `{kind:'plugin',plugin:'@deepseek-ai/dsh-system-prompt'}` wrapper, so the scanner matches the section name instead of the producer identity.

## Results

The groups are kept apart on purpose and ordered newest first. Each group names the package
version and the dsh releases that round measured. A carried-over row is still declared
compatible. It was produced by an earlier round's procedure, though, and was not re-run against
this build, so presenting it as newly verified would overstate the evidence.

### Measured on `0.4.0-rc.1` (`1.4.13` on 2026-12-28)

| dsh release | install | host boot | uninstall | rows active | client bundles in `__DSH_BOOT__` | settings namespace served | Web switch |
|---|---|---:|---:|---|---:|---|---:|
| 0.4.0-rc.1 | pass | pass | pass | not probed (headless round) | not probed | not probed | not probed |

0.4.0-rc.1 was installed into its own npm prefix under one task scratch root, with Node.js 24.23.0, npm 11.21.3 and pnpm 11.21.0, and a fresh `DSH_HOME`. This package was packed with `npm pack` and installed as a `file:` tarball into a disposable profile created from the headless template; the sibling tarballs for `dsh-embedded-workbench` and `dsh-model-everything` used the same profile.

The composed tree carried the `logicprobe` row with no refusal. The headless boot with a fake key reached provider authentication and stopped there with no plugin load error.

Offline suites ran against the installed `lib/` with the host dependencies resolved from the rc.1 prefix: `tests/apply-smoke.mjs` passed its tool, inspect and prompt-context registration checks. The repository's `npm run test:engine`, including the Python parity checks, and markdownlint also passed.

The measured checkout prints `1.4.13`; relative to the prior release it changes the compatibility declaration and peer ranges, moves the development toolchain to `0.4.0-rc.1`, and updates the `MessageSourceMap` module augmentation to `@deepseek-ai/dsh-llm/types`. Runtime `lib/` is unchanged; the emitted declaration changed.

**What it does not establish**: the Web page, the client bundle's presence in `__DSH_BOOT__`, the settings namespace and the Plugins-page switch (no browser round on 0.4.0-rc.1), and a live model session (the boot stops at AUTH).

### Measured on `0.4.0-alpha.1` (`1.4.12` on 2026-12-24)

| dsh release | install | host boot | uninstall | rows active | client bundles in `__DSH_BOOT__` | settings namespace served | Web switch |
|---|---|---:|---:|---|---:|---|---:|
| 0.4.0-alpha.1 | pass | pass | pass | not probed (headless round) | not probed | not probed | not probed |

0.4.0-alpha.1 was installed into its own npm prefix under one task scratch root, with Node.js 24.23.0, npm 11.21.3 and pnpm 11.21.0, and a fresh `DSH_HOME`. This package was packed with `npm pack` and installed as a `file:` tarball into a disposable profile created from the headless template; the sibling tarballs for `dsh-embedded-workbench` and `dsh-model-everything` used the same profile.

The composed tree carried the `logicprobe` row with no refusal. The headless boot with a fake key reached provider authentication and stopped there with no plugin load error.

Offline suites ran against the installed `lib/` with the host dependencies resolved from the alpha prefix: `tests/apply-smoke.mjs` passed its tool, inspect and prompt-context registration checks, and `tests/dsh-client-half.test.mjs` passed.

The measured checkout prints `1.4.12`; relative to the prior release it changes the compatibility declaration and peer ranges, moves the development toolchain to `0.4.0-alpha.1`, and records this round. `lib/` is unchanged.

**What it does not establish**: the Web page, the client bundle's presence in `__DSH_BOOT__`, the settings namespace and the Plugins-page switch (no browser round on 0.4.0-alpha.1), and a live model session (the boot stops at AUTH).

### Measured on `0.3.0-rc.4` (`1.4.11` on 2026-12-20)

| dsh release | install | host boot | uninstall | rows active | client bundles in `__DSH_BOOT__` | settings namespace served | Web switch |
|---|---|---:|---:|---|---:|---:|---|
| 0.3.0-rc.4 | pass | pass | pass | pass | not probed (headless round) | not probed | not probed |

0.3.0-rc.4 was installed into its own npm prefix (663 packages) under one task scratch root,
with Node.js 24.23.0, npm 11.21.3 and pnpm 11.21.0, and a fresh `DSH_HOME`. This package was
packed with `npm pack` and installed as a `file:` tarball into a disposable `headless` profile;
the sibling tarballs for `dsh-embedded-workbench` and `dsh-model-everything` used the same profile.

The composed tree carried the `logicprobe` row with no refusal, and the headless boot with a fake
key reached provider authentication and stopped there with no plugin load error. A probe mounted
the installed `lib/`: all eight `logicprobe_*` tools registered, the `logicprobe:mode` prompt
context and the `logicprobe` inspect provider registered, and `logicprobe_verify` on
`tests/engine/fixtures/happy-path.json` returned `logicprobe/verify/v1` with
`verdict: pass_with_findings` and 22 checks. The client-half suite also ran against the installed
`lib/` and passed.

The measured checkout printed `1.4.11`; relative to the prior release it changed only the
version, the compatibility declaration, the 0.3.0-rc.4 development dependency line and this
evidence document. `lib/` is byte-identical.

**What it does not establish**: the Web page, the client bundle's presence in `__DSH_BOOT__`,
the settings namespace and the Plugins-page switch (no browser round on 0.3.0-rc.4), and a live
model session (the boot stops at AUTH).

### Measured on `0.3.0-rc.1` (`1.4.10` on 2026-12-14)

| dsh release | install | host boot | uninstall | rows active | client bundles in `__DSH_BOOT__` | settings namespace served | Web switch |
|---|---|---:|---:|---|---:|---:|---|
| 0.3.0-rc.1 | pass | pass | pass | pass | not probed (headless round) | not probed | not probed |

0.3.0-rc.1 was installed into its own npm prefix (664 packages) under one task scratch root,
with Node.js 24.23.0, npm 11.21.3 and pnpm 11.21.0, and a fresh `DSH_HOME`. This package was
packed with `npm pack` and installed as a `file:` tarball into a disposable `headless` profile;
the sibling tarballs for `dsh-embedded-workbench` and `dsh-model-everything` used the same profile.

The composed tree carried the `logicprobe` row with no refusal, and the headless boot with a fake
key reached provider authentication and stopped there with no plugin load error. A probe mounted
the installed `lib/`: all eight `logicprobe_*` tools registered, the `logicprobe:mode` prompt
context and the `logicprobe` inspect provider registered, and `logicprobe_verify` on
`tests/engine/fixtures/happy-path.json` returned `logicprobe/verify/v1` with
`verdict: pass_with_findings` and 22 checks. The client-half suite also ran against the installed
`lib/` and passed.

The measured checkout printed `1.4.8`; 1.4.10 changes only the version, the compatibility
declaration and this evidence document, and `lib/` is byte-identical.

**What it does not establish**: the Web page, the client bundle's presence in `__DSH_BOOT__`,
the settings namespace and the Plugins-page switch (no browser round on 0.3.0-rc.1), and a live
model session (the boot stops at AUTH).

### Measured on `0.2.3-alpha.2` and `0.2.3-alpha.3` (`1.4.8` on 2026-12-02)

| dsh release | install | host boot | uninstall | rows active | client bundles in `__DSH_BOOT__` | settings namespace served | Web switch |
|---|---|---:|---:|---|---:|---:|---|
| 0.2.3-alpha.2 | pass | pass | pass | pass | pass | pass | pass |
| 0.2.3-alpha.3 | pass | pass | pass | pass | pass | pass | pass |

Each release got its own npm prefix and a fresh `DSH_HOME` under one task scratch root, with
Node.js 24.22.3 and pnpm 11.21.0. This package, `dsh-embedded-workbench` 0.9.11 and
`dsh-model-everything` 0.7.2 were added to one disposable `headless` profile with `file:` from
their checkouts, and later to a `web` profile for the browser checks. The measured checkout
printed `1.4.7`; 1.4.8 changes only the version, the compatibility declaration and this evidence
document, and `lib/` is byte-identical.

The composed tree carried the row enabled, with `interaction: follow-approval`:

```text
# == dsh-logicprobe
- id: logicprobe
  name: dsh-logicprobe
  config:
    enabled: true
    interaction: follow-approval
```

The headless boot with a fake key reached the provider and stopped there with no plugin load
error:

```text
[llm-deepseek-api-key] model listing from https://api.deepseek.com/models failed (LlmError: … 401); using the bundled catalog
dsh: AUTH: Authentication Fails, Your api key: ****test is invalid (request_id: …)
```

A probe mounted the shipped `lib/` against each release's host packages. It registered every
`logicprobe_*` tool, discovered the bundled skills through `FileSystemSkillProvider`, registered
the `logicprobe:mode` prompt context and the `logicprobe` inspect provider, and appended the gate
to a pre-step decision. `logicprobe_verify` returned `logicprobe/verify/v1` with `verdict: pass`.
On 0.2.3-alpha.3 the same call ran through the host's dispatch path: `ctx.tools.execute()` over a
`NativeToolRegistry` returned the report, so the new composable tool registry offers the plugin's
tools without an adapter.

The Web round opened the Plugins page, found the plugin's bundle page, and toggled the
gate-injection switch off and back through its reset control. The browser reported no console
error and no failed request. This is the first round that probed the Web switch on the 0.2.3
line; the earlier headless rows did not.

`0.2.3-alpha.1` is absent from `dsh.compatibility.dshReleases` on purpose. Its published npm
package cannot boot: `dsh-app-boot@0.2.3-alpha.1` imports `EntryValidationError` from
`@deepseek-ai/cordis-plugin-loader`, while `@deepseek-ai/dsh@0.2.3-alpha.1` pins the loader at
`~1.1.0`, which does not export it. The failure happens before any plugin loads, so the release
was not measurable and is not claimed.

### Measured on `0.2.2-rc.5` (`1.4.7` on 2026-11-19)

| dsh release | install | host boot | uninstall | rows active | client bundles in `__DSH_BOOT__` | settings namespace served | Web switch |
|---|---|---:|---:|---|---:|---:|---|
| 0.2.2-rc.5 | pass | pass | pass | not probed (headless round) | not probed | not probed | not probed |

`0.2.2-rc.5` got its own npm prefix and a fresh `DSH_HOME` under one task scratch root. This
package, its sibling `dsh-embedded-workbench` 0.9.10 and `dsh-model-everything` 0.7.1 were
added to one disposable `headless` profile with `file:` from their checkouts. The installed
manifests printed `1.4.7`, `0.9.10` and `0.7.1`, and no `plugin add` was refused by the
preflight.

The composed tree carried the row enabled, with `interaction: follow-approval`:

```text
# == dsh-logicprobe
- id: logicprobe
  name: dsh-logicprobe
  config:
    enabled: true
    interaction: follow-approval
```

The installed package under the profile carried its `skills/` directories and `locale/` with
`en.json` and `zh.json`. The headless boot with a fake key reached the provider and stopped
there with no plugin load error:

```text
[llm-deepseek-api-key] model listing from https://api.deepseek.com/models failed (LlmError: https://api.deepseek.com/models answered HTTP 401); using the bundled catalog
dsh: AUTH: Authentication Fails, Your api key: ****test is invalid (request_id: …)
```

This round is **headless**. `rows active`, `__DSH_BOOT__`, the settings namespace and the live
Web switch were not probed. The direct tool call was **not** re-run this round. All three
packages were removed from the profile afterwards, and the composed tree contained none of
their rows.

The previous `^0.2.2-rc.3` branch already admits this release under `includePrerelease: true`,
so the added `|| ^0.2.2-rc.5` branch records the release this round ran. The release ships
`schemastery` 3.19.0 and `cordis` 4.1.0, the same pair as `0.2.2-rc.3`.

### Measured on `0.2.2-rc.3` (`1.4.6` on 2026-11-14)

| dsh release | install | host boot | uninstall | rows active | client bundles in `__DSH_BOOT__` | settings namespace served | Web switch |
|---|---|---:|---:|---|---:|---:|---|
| 0.2.2-rc.3 | pass | pass | pass | not probed (headless round) | not probed | not probed | not probed |

`0.2.2-rc.3` got its own npm prefix and a fresh `DSH_HOME` under one task scratch root. This
package and its sibling `dsh-embedded-workbench` 0.9.9 were added to one disposable
`headless` profile with `file:` from their checkouts, after the version bump. The installed
manifests printed `1.4.6` and `0.9.9`, and neither `plugin add` was refused.

| assertion | `0.2.2-rc.3` |
|---|---:|
| `plugin add` exits 0 | pass |
| `plugin add` reports no preflight refusal | pass |
| `--dump-config` carries `id: logicprobe` / `name: dsh-logicprobe` | pass |
| the row is `enabled: true` with `interaction: follow-approval` | pass |
| the installed package contains every `skills/*/SKILL.md` and both `locale/*.json` files | pass |
| the boot reaches the model provider (`AUTH` only) | pass |
| the boot log has no plugin load error | pass |
| the installed copy registers the `logicprobe_*` tools and the inspect status is fully `true` | pass |
| `logicprobe_verify` returns `logicprobe/verify/v1` | pass |
| after `plugin remove`, the row is gone | pass |

The composed tree and the boot output:

```text
# == dsh-logicprobe
- id: logicprobe
  name: dsh-logicprobe
  config:
    enabled: true
    interaction: follow-approval
```

```text
[llm-deepseek-api-key] model listing from https://api.deepseek.com/models failed (LlmError: … 401); using the bundled catalog
dsh: AUTH: Authentication Fails, Your api key: ****test is invalid (request_id: …)
```

The tool call ran against the installed copy, with the host packages resolved from that
release's prefix:

```text
package        dsh-logicprobe@1.4.6
tool           logicprobe_verify
report.schema  logicprobe/verify/v1
verdict        pass
verdictReason  no error or warning findings
modelHash      d42440cffc6d75bf9d9255369452401290726a55bdbc6c4d960ce975cbaec9c3
host peer      @deepseek-ai/dsh-tools 0.2.2-rc.3
```

`pnpm` printed its advisory `Issues with peer dependencies found` warning on both adds. Every
`add` and `remove` exited 0, and after removal `--dump-config` contained neither row.

Three caveats belong here. It is a **headless** round: `rows active`, `__DSH_BOOT__`, the
settings namespace and the live Web switch were not probed. The tool call is a direct handler
invocation, not a model-driven call, because the boot stops at provider authentication and no
session exists. And the install consumed the `file:` checkout rather than the published
tarball.

Neither package was refused by the preflight. The previous `^0.2.2-rc.1` branch admits this
release under `includePrerelease: true`, so the added `|| ^0.2.2-rc.3` branch records the
release this round ran. The tree ships `schemastery` 3.19.0 and `cordis` 4.1.0, the same pair as
`0.2.2-rc.1`; the install passed with only pnpm's advisory.

### Measured on `0.2.2-rc.1` and `0.2.2-alpha.3` (`1.4.5` on 2026-11-05)

| dsh release | install | host boot | uninstall | rows active | client bundles in `__DSH_BOOT__` | settings namespace served | Web switch |
|---|---|---:|---:|---|---:|---:|---|
| 0.2.2-rc.1 | pass | pass | pass | not probed (headless round) | not probed | not probed | not probed |
| 0.2.2-alpha.3 | pass | pass | pass | not probed (headless round) | not probed | not probed | not probed |

Each release got its own npm prefix and a fresh `DSH_HOME` under one task scratch root. This
package and its sibling `dsh-embedded-workbench` 0.9.8 were added to one disposable
`headless` profile with `file:` from their checkouts, after the version bump. The installed
manifests printed `1.4.5` and `0.9.8`, and neither `plugin add` was refused.

| assertion | `0.2.2-rc.1` | `0.2.2-alpha.3` |
|---|---:|---:|
| `plugin add` exits 0 | pass | pass |
| `plugin add` reports no preflight refusal | pass | pass |
| `--dump-config` carries `id: logicprobe` / `name: dsh-logicprobe` | pass | pass |
| the row is `enabled: true` with `interaction: follow-approval` | pass | pass |
| the installed package contains every `skills/*/SKILL.md` and both `locale/*.json` files | pass | pass |
| the boot reaches the model provider (`AUTH` only) | pass | pass |
| the boot log has no plugin load error | pass | pass |
| the installed copy registers the `logicprobe_*` tools and the inspect status is fully `true` | pass | pass |
| `logicprobe_verify` returns `logicprobe/verify/v1` | pass | pass |
| after `plugin remove`, the row is gone | pass | pass |

The composed tree and the boot output are the same on both releases:

```text
# == dsh-logicprobe
- id: logicprobe
  name: dsh-logicprobe
  config:
    enabled: true
    interaction: follow-approval
```

```text
[llm-deepseek-api-key] model listing from https://api.deepseek.com/models failed (LlmError: … 401); using the bundled catalog
dsh: AUTH: Authentication Fails, Your api key: ****test is invalid (request_id: …)
```

The tool call ran against each installed copy, with the host packages resolved from that
release's prefix:

```text
package        dsh-logicprobe@1.4.5
tool           logicprobe_verify
report.schema  logicprobe/verify/v1
verdict        pass
verdictReason  no error or warning findings
checks         22 (S1-S8, A1-A14)
modelHash      d42440cffc6d75bf9d9255369452401290726a55bdbc6c4d960ce975cbaec9c3
host peer      @deepseek-ai/dsh-tools 0.2.2-rc.1 / 0.2.2-alpha.3
```

`pnpm` printed its advisory `Issues with peer dependencies found` warning on both adds. Every
`add` and `remove` exited 0, and after removal `--dump-config` contained neither row.

Three caveats belong here. Both are **headless** rounds: `rows active`, `__DSH_BOOT__`, the
settings namespace and the live Web switch were not probed. The tool call is a direct handler
invocation, not a model-driven call, because the boot stops at provider authentication and no
session exists. And the installs consumed the `file:` checkout rather than the published
tarball.

Neither package was refused by the preflight. The previous `^0.2.1-alpha.2` branch admits both
`0.2.2-rc.1` and `0.2.2-alpha.3` under `includePrerelease: true`, so the added
`|| ^0.2.2-rc.1 || ^0.2.2-alpha.3` branches record the releases this round ran. The rc.1 tree
ships `schemastery` 3.19.0 and the alpha.3 tree ships 3.18.6-alpha.2; both installs passed with
only pnpm's advisory.

### Measured on `0.2.1-rc.5` and `0.2.2-alpha.2` (`1.4.4` on 2026-10-31)

| dsh release | install | host boot | uninstall | rows active | client bundles in `__DSH_BOOT__` | settings namespace served | Web switch |
|---|---|---:|---:|---|---:|---:|---|
| 0.2.1-rc.5 | pass | pass | pass | not probed (headless round) | not probed | not probed | not probed |
| 0.2.2-alpha.2 | pass | pass | pass | not probed (headless round) | not probed | not probed | not probed |

Each release got its own npm prefix and a fresh `DSH_HOME` under one task scratch root. This
package and its sibling `dsh-embedded-workbench` 0.9.7 were added to one disposable
`headless` profile with `file:` from their checkouts, after the version bump. The installed
manifests printed `1.4.4` and `0.9.7`, and neither `plugin add` was refused.

| assertion | `0.2.1-rc.5` | `0.2.2-alpha.2` |
|---|---:|---:|
| `plugin add` exits 0 | pass | pass |
| `plugin add` reports no preflight refusal | pass | pass |
| `--dump-config` carries `id: logicprobe` / `name: dsh-logicprobe` | pass | pass |
| the row is `enabled: true` with `interaction: follow-approval` | pass | pass |
| the installed package contains every `skills/*/SKILL.md` and both `locale/*.json` files | pass | pass |
| the boot reaches the model provider (`AUTH` only) | pass | pass |
| the boot log has no plugin load error | pass | pass |
| the installed copy registers the `logicprobe_*` tools and the inspect status is fully `true` | pass | pass |
| `logicprobe_verify` returns `logicprobe/verify/v1` | pass | pass |
| after `plugin remove`, the row is gone | pass | pass |

The composed tree and the boot output are the same on both releases:

```text
# == dsh-logicprobe
- id: logicprobe
  name: dsh-logicprobe
  config:
    enabled: true
    interaction: follow-approval
```

```text
[llm-deepseek-api-key] model listing from https://api.deepseek.com/models failed (LlmError: … 401); using the bundled catalog
dsh: AUTH: Authentication Fails, Your api key: ****test is invalid (request_id: …)
```

The tool call ran against each installed copy, with the host packages resolved from that
release's prefix:

```text
package        dsh-logicprobe@1.4.4
tool           logicprobe_verify
report.schema  logicprobe/verify/v1
verdict        pass
verdictReason  no error or warning findings
checks         22 (S1-S8, A1-A14)
modelHash      d42440cffc6d75bf9d9255369452401290726a55bdbc6c4d960ce975cbaec9c3
host peer      @deepseek-ai/dsh-tools 0.2.1-rc.5 / 0.2.2-alpha.2
```

`pnpm` printed its advisory `Issues with peer dependencies found` warning on both adds. Every
`add` and `remove` exited 0, and after removal `--dump-config` contained neither row.

Three caveats belong here. Both are **headless** rounds: `rows active`, `__DSH_BOOT__`, the
settings namespace and the live Web switch were not probed. The tool call is a direct handler
invocation, not a model-driven call, because the boot stops at provider authentication and no
session exists. And the installs consumed the `file:` checkout rather than the published
tarball.

Neither package was refused by the preflight. Under `includePrerelease: true` the existing
`^0.2.1-alpha.2` branch already admits both `0.2.1-rc.5` and `0.2.2-alpha.2`, so the added
`|| ^0.2.1-rc.5 || ^0.2.2-alpha.2` branches record the releases this round ran; they are not
gates the host imposes.

### Measured on `0.2.1-rc.4` (`1.4.3` on 2026-10-27)

| dsh release | install | host boot | uninstall | rows active | client bundles in `__DSH_BOOT__` | settings namespace served | Web switch |
|---|---|---:|---:|---|---:|---:|---|
| 0.2.1-rc.4 | pass | pass | pass | not probed (headless round) | not probed | not probed | not probed |

`0.2.1-rc.4` got its own npm prefix and a fresh `DSH_HOME` under one task scratch root. This
package and its sibling `dsh-embedded-workbench` 0.9.6 were added to one disposable
`headless` profile with `file:` from their checkouts, after the version bump. The installed
manifests printed `1.4.3` and `0.9.6`, so the measured artifact is the one this document
declares.

| assertion | `0.2.1-rc.4` |
|---|---:|
| `plugin add` exits 0 | pass |
| `plugin add` reports no preflight refusal (`incompatible`, `nothing was installed`, `crashes or data loss`) | pass |
| `--dump-config` carries `id: logicprobe` / `name: dsh-logicprobe` | pass |
| the row is `enabled: true` with `interaction: follow-approval` | pass |
| the installed package contains every `skills/*/SKILL.md` and both `locale/*.json` files | pass |
| the boot reaches the model provider (`AUTH` only) | pass |
| the boot log has no plugin load error (`plugin tree failed to load`, `volatile is not a function`, `ERR_MODULE_NOT_FOUND`, `Cannot find module`, `incompatible`, `skipping profile bundle`) | pass |
| the installed copy registers the `logicprobe_*` tools and the inspect status is fully `true` | pass |
| `logicprobe_verify` returns `logicprobe/verify/v1` | pass |
| after `plugin remove`, the row is gone | pass |

The composed tree and the boot output are:

```text
# == dsh-logicprobe
- id: logicprobe
  name: dsh-logicprobe
  config:
    enabled: true
    interaction: follow-approval
```

```text
[llm-deepseek-api-key] model listing from https://api.deepseek.com/models failed (LlmError: … 401); using the bundled catalog
dsh: AUTH: Authentication Fails, Your api key: ****test is invalid (request_id: …)
```

The tool call ran against the installed copy, with the host packages resolved from that
release's prefix:

```text
package        dsh-logicprobe@1.4.3
tool           logicprobe_verify
report.schema  logicprobe/verify/v1
verdict        pass
verdictReason  no error or warning findings
checks         22 (S1-S8, A1-A14)
modelHash      d42440cffc6d75bf9d9255369452401290726a55bdbc6c4d960ce975cbaec9c3
host peer      @deepseek-ai/dsh-tools 0.2.1-rc.4
```

`pnpm` printed its advisory `Issues with peer dependencies found` warning on both adds. Every
`add` and `remove` exited 0, and after removal `--dump-config` contained neither row.

Three caveats belong here. It is a **headless** round: `rows active`, `__DSH_BOOT__`, the
settings namespace and the live Web switch were not probed. The tool call is a direct handler
invocation, not a model-driven call, because the boot stops at provider authentication and no
session exists. And the installs consumed the `file:` checkout rather than the published
tarball.

Neither package was refused by the preflight. Under `includePrerelease: true` the existing
`^0.2.1-alpha.2` branch already admits `0.2.1-rc.4`, so the added `|| ^0.2.1-rc.4` branch
records the release this round ran; it is not a gate the host imposes. That release ships
`schemastery` 3.18.5, which satisfies the declared peer.

### Measured on `0.2.1-rc.3` (`1.4.2` on 2026-10-24)

| dsh release | install | host boot | uninstall | rows active | client bundles in `__DSH_BOOT__` | settings namespace served | Web switch |
|---|---|---:|---:|---|---:|---:|---|
| 0.2.1-rc.3 | pass | pass | pass | not probed (headless round) | not probed | not probed | not probed |

`0.2.1-rc.3` got its own npm prefix and a fresh `DSH_HOME` under one task scratch root. This
package and its sibling `dsh-embedded-workbench` 0.9.5 were added to one disposable `headless`
profile with `file:` from their checkouts. The round ran after the version bump, and the
installed manifests printed `1.4.2` and `0.9.5`, so the measured artifact is the one this
document declares.

| assertion | `0.2.1-rc.3` |
|---|---:|
| `plugin add` exits 0 | pass |
| `plugin add` reports no preflight refusal (`incompatible`, `nothing was installed`, `crashes or data loss`) | pass |
| `--dump-config` carries `id: logicprobe` / `name: dsh-logicprobe` | pass |
| the row is `enabled: true` with `interaction: follow-approval` | pass |
| the installed package contains every `skills/*/SKILL.md` and both `locale/*.json` files | pass |
| the boot reaches the model provider (`AUTH` only) | pass |
| the boot log has no plugin load error (`plugin tree failed to load`, `volatile is not a function`, `ERR_MODULE_NOT_FOUND`, `Cannot find module`, `incompatible`, `skipping profile bundle`) | pass |
| the installed copy registers the `logicprobe_*` tools and the inspect status is fully `true` | pass |
| `logicprobe_verify` returns `logicprobe/verify/v1` | pass |
| after `plugin remove`, the row is gone | pass |

The composed tree and the boot output are:

```text
# == dsh-logicprobe
- id: logicprobe
  name: dsh-logicprobe
  config:
    enabled: true
    interaction: follow-approval
```

```text
[llm-deepseek-api-key] model listing from https://api.deepseek.com/models failed (LlmError: … 401); using the bundled catalog
dsh: AUTH: Authentication Fails, Your api key: ****test is invalid (request_id: …)
```

The tool call ran against the installed copy, with the host packages resolved from that
release's prefix. It mounts the installed `lib/index.js`, captures the handlers
`ctx.tools.register` receives, and calls the `logicprobe_verify` handler with a two-state
model and one transition:

```text
package        dsh-logicprobe@1.4.2
tool           logicprobe_verify
report.schema  logicprobe/verify/v1
verdict        pass
verdictReason  no error or warning findings
checks         22 (S1-S8, A1-A14)
modelHash      d42440cffc6d75bf9d9255369452401290726a55bdbc6c4d960ce975cbaec9c3
host peer      @deepseek-ai/dsh-tools 0.2.1-rc.3
```

`pnpm` printed its advisory `Issues with peer dependencies found` warning on both adds. Every
`add` and `remove` exited 0, and after removal `--dump-config` contained neither row.

Three caveats belong here. It is a **headless** round: `rows active`, `__DSH_BOOT__`, the
settings namespace and the live Web switch were not probed. The tool call is a direct handler
invocation, not a model-driven call, because the boot stops at provider authentication and no
session exists. And the installs consumed the `file:` checkout rather than the published
tarball.

Neither package was refused by the preflight. Under `includePrerelease: true` the existing
`^0.2.1-alpha.2` branch already admits `0.2.1-rc.3`, so the added `|| ^0.2.1-rc.3` branch
records the release this round ran; it is not a gate the host imposes. That release ships
`schemastery` 3.18.5, which satisfies the declared peer.

The `|| ^0.2.1-rc.4` branch records the 2026-10-27 round. `0.2.1-rc.4` was installed,
mounted, booted, tool-called and uninstalled, and its `plugin add` did not report the
preflight refusal. Under semver the previous `^0.2.1-alpha.2` branch already admits it, so the
branch documents what was run rather than tightening a boundary. That release ships
`schemastery` 3.18.5, which satisfies the declared peer.

### Measured on `0.2.1-rc.2` and `0.2.1-rc.1` (`1.4.0` on 2026-10-18)

| dsh release | install | host boot | uninstall | rows active | client bundles in `__DSH_BOOT__` | settings namespace served | Web switch |
|---|---|---:|---:|---|---:|---:|---|
| 0.2.1-rc.2 | pass | pass | pass | not probed (headless round) | not probed | not probed | not probed |
| 0.2.1-rc.1 | pass | pass | pass | not probed (headless round) | not probed | not probed | not probed |

Each release got its own npm prefix and its own fresh `DSH_HOME`. The prefix installs reported
`added 611 packages in 3m` for `0.2.1-rc.2` and `added 609 packages in 1m` for `0.2.1-rc.1`,
both from `registry.npmjs.org`. The plugin installs exited 0 and printed only pnpm's
`Issues with peer dependencies found` advisory, the same one earlier rows record, plus
`Packages: +1`.

| assertion | `0.2.1-rc.2` | `0.2.1-rc.1` |
|---|---:|---:|
| `plugin add` exits 0 | pass | pass |
| `plugin add` reports no preflight refusal (`incompatible`, `nothing was installed`, `crashes or data loss`) | pass | pass |
| `--dump-config` carries `id: logicprobe` / `name: dsh-logicprobe` | pass | pass |
| the row is `enabled: true` with `interaction: follow-approval` | pass | pass |
| `--dump-config` carries no `disabling profile plugin` line | pass | pass |
| the installed package contains every `skills/*/SKILL.md` and both `locale/*.json` files | pass | pass |
| the boot reaches the model provider (`AUTH` only) | pass | pass |
| the boot log has no plugin load error (`plugin tree failed to load`, `volatile is not a function`, `ERR_MODULE_NOT_FOUND`, `Cannot find module`, `incompatible`, `skipping profile bundle`) | pass | pass |
| the installed copy registers the `logicprobe_*` tools and the inspect status is fully `true` | pass | pass |
| `logicprobe_verify` returns `logicprobe/verify/v1` | pass | pass |
| after `plugin remove`, the row is gone | pass | pass |

The composed tree and the boot output are the same on both releases:

```text
# == dsh-logicprobe
- id: logicprobe
  name: dsh-logicprobe
  config:
    enabled: true
    interaction: follow-approval
```

```text
dsh: AUTH: Authentication Fails, Your api key: ****test is invalid (request_id: …)
```

The tool call returned the same report contract on both releases. The probe mounts the
installed `lib/index.js`, captures the handlers `ctx.tools.register` receives, and calls the
`logicprobe_verify` handler with a two-state model and one transition. The output below is from
`0.2.1-rc.2`; `0.2.1-rc.1` differs only in the host peer version.

```text
package        dsh-logicprobe@1.4.0
tool           logicprobe_verify
report.schema  logicprobe/verify/v1
verdict        pass
verdictReason  no error or warning findings
checks         22 (S1-S8, A1-A14)
modelHash      d42440cffc6d75bf9d9255369452401290726a55bdbc6c4d960ce975cbaec9c3
host peer      @deepseek-ai/dsh-tools 0.2.1-rc.2
```

Two method caveats belong here, and they make these rows weaker than the session-log rows,
not stronger. Both are **headless** rounds: `rows active`, `__DSH_BOOT__`, the settings
namespace and the live Web switch were not probed. And because the boot stops at provider
authentication, no session was opened, so the session-log seam scan was not re-run; the tool
call above is a direct handler invocation, not a model-driven call. The installs consumed the
`file:` checkout rather than the published tarball, so the installed tree is the checkout's
package. The publish whitelist was checked separately with `npm pack --dry-run`: the tarball
carries `skills/` and `locale/`.

Neither release was refused by the plugin-compatibility preflight. The declared peer range
already admitted both under `includePrerelease: true` — `^0.2.1-alpha.2` covers the `0.2.1`
tuple — so the `|| ^0.2.1-rc.1 || ^0.2.1-rc.2` branches added in this round record the
releases that were run; they do not gate these installs.

### Re-measured on `0.2.1-alpha.2` (`1.0.0` on 2026-10-09)

| dsh release | install | host boot | uninstall | rows active | client bundles in `__DSH_BOOT__` | settings namespace served | Web switch |
|---|---|---:|---:|---|---:|---:|---|
| 0.2.1-alpha.2 | pass | pass | pass | not probed (headless round) | not probed | not probed | not probed |

All four steps ran for **both** plugins against one fresh `DSH_HOME` on one disposable
`headless` profile, which was added with `file:<this-repo>` (and the sibling's checkout) and
removed again afterwards. Nine assertions were checked mechanically, not by eye; all nine
passed:

| assertion | result |
|---|---|
| `plugin add` for this package exits 0 | pass |
| `plugin add` for the sibling exits 0 | pass |
| neither add reports the preflight refusal wording (`incompatible`, `nothing was installed`, `crashes or data loss`) | pass |
| `--dump-config` carries `id: logicprobe` / `dsh-logicprobe` | pass |
| `--dump-config` carries `id: embedded-workbench` / `dsh-embedded-workbench` | pass |
| `--dump-config` carries no `disabling profile plugin` line | pass |
| the boot reaches the model provider (`AUTH` only) | pass |
| the boot log has no plugin load error (`plugin tree failed to load`, `volatile is not a function`, `ERR_MODULE_NOT_FOUND`, `Cannot find module`, `incompatible`, `skipping profile bundle`) | pass |
| after `plugin remove`, neither row is in `--dump-config` | pass |

The composed tree shows both rows enabled, patched in at the end of the base tree:

```text
# == dsh-logicprobe
- id: logicprobe
  name: dsh-logicprobe
  config:
    enabled: true
    interaction: follow-approval
# == dsh-embedded-workbench
- id: embedded-workbench
  name: dsh-embedded-workbench
  config:
    enabled: true
```

The boot output is one line and nothing else — no plugin error precedes it:

```text
dsh: AUTH: Authentication Fails, Your api key: ****test is invalid (request_id: …)
```

Two method caveats belong here, and they make this row weaker than the 0.7.1 rows below,
not stronger. It is a **headless** round: `rows active`, `__DSH_BOOT__`, the settings
namespace and the live Web switch were not probed, so those cells read "not probed" rather
than inheriting the 2026-09-29 result. And because the boot stops at provider
authentication, no session was opened, so **the session-log seam scan was not re-run** for
this release.

This release host ships `schemastery` 3.18.5-alpha.1 (the round's install prefix was
inspected directly), so the guarded live field is available and the Web switch is expected
to work exactly as the 2026-09-29 rows measured it; that expectation is not a measurement,
which is why the switch column stays unprobed. pnpm printed its advisory
`[WARN] Issues with peer dependencies found` on both the add and the remove, exited 0 every
time, and the mount, boot and uninstall steps all passed — the same advisory the 0.8.x rows
record.

**What 1.0.0 changed on the host-facing surface, and what that means for the older rows.**
A version bump resets old-version evidence, so this row is the one that speaks for 1.0.0.
The release adds a seventh tool (`logicprobe_report_diff`), a second boolean to the inspect
status (`reportDiffToolRegistered`, alongside `structureToolRegistered`), the multi-level
`diagrams` parameter on the structure tool, and the `logicprobe-structure` skill, so the
`logicprobe_*` tool catalog is now eight entries rather than the five the 2026-09-29
session-log scans asserted. Every one of those is the same `ctx.tools.register`,
`cordisInspect` provider and `ctx.skills` provider call this package has made since
0.1.0-rc.7 — no new seam — but a seam-scan round run against 1.0.0 must assert eight tools
and five skills, not five and two.

### Re-measured on `0.1.7-rc.2` (`0.9.0` on 2026-10-06)

| dsh release | install | host boot | uninstall | rows active | client bundles in `__DSH_BOOT__` | settings namespace served | Web switch |
|---|---|---:|---:|---|---:|---:|---|
| 0.1.7-rc.2 | pass | pass | pass | not probed (headless round) | not probed | not probed | not probed |

All four steps ran against a fresh `DSH_HOME` on this host, on one disposable `headless`
profile that was added with `file:<this-repo>` and removed again afterwards. Install exited
0 and printed no refusal wording; its only warning was pnpm's advisory
`Issues with peer dependencies found`, the same one the 0.8.x rows below record.
`--dump-config` showed the `logicprobe` row with `enabled: true` and no
`disabling profile plugin` line. The boot reached the model-provider stage with a
deliberately invalid key and printed only
`dsh: AUTH: Authentication Fails, Your api key: ****test is invalid`, so the tree mounted
and applied before the provider call. After the uninstall, `--dump-config` carried no
`logicprobe` row.

Two method deviations belong here, and they make this row weaker than the two below, not
stronger. It ran the **globally installed** dsh 0.1.7-rc.2 (`dsh --version` → `0.1.7-rc.2`)
rather than a temporary npm install of that release, and it did **not** run the session-log
seam scan: the boot failed at provider authentication, so no session was opened to scan.

0.9.0 changes model-visible text and the version strings, and nothing on a DSH-facing seam:
it registers the same six tools through the same `ctx.tools.register` calls, injects
through the same `agent/pre-step` listener, and registers the same `logicprobe:mode`
prompt context and the same skills provider. `0.2.1-alpha.1` was therefore not re-measured
for this build; the 0.8.0 and 0.8.1 rows below remain the reference for the seams they
exercised on it.

### Re-measured on `0.2.1-alpha.1` (`0.8.0` on 2026-10-05, `0.8.1` on 2026-10-06)

| dsh release | install | host boot | uninstall | rows active | client bundles in `__DSH_BOOT__` | settings namespace served | Web switch |
|---|---|---:|---:|---|---:|---:|---|
| 0.2.1-alpha.1 | pass | pass | pass | not probed (headless round) | not probed | not probed | not probed |

Both releases cleared the same four steps on this dsh release, each against its own
fresh `DSH_HOME`. The plugins are `dsh-logicprobe` and the sibling
`dsh-embedded-workbench` 0.9.1.

0.8.1 re-ran the identical procedure and passed identically. That release changes only
`lib/engine.js` (an A9 `leads-to` fix) with its tests, so the DSH-facing seams are the
same code the 0.8.0 row measured.

The round ran twice. The first pass was at 22:02. The second pass was at 22:33, after
an internal fix to the bundled UML module. Every step passed identically in both, so
the output below is quoted from the second pass, which measured the frozen build:

```text
dsh plugin --profile headless add "file:<this-repo>"
  -> dsh-logicprobe: Progress: resolved 1, reused 1, downloaded 0, added 1, done | Done in 1.9s using pnpm v11.21.0
  -> dsh-embedded-workbench: Packages: +1 | Done in 1.8s using pnpm v11.21.0
dsh --profile headless --dump-config
  -> - id: logicprobe            name: dsh-logicprobe            enabled: true
  -> - id: embedded-workbench    name: dsh-embedded-workbench    enabled: true
DEEPSEEK_API_KEY=fake-key-for-boot-test dsh --profile headless "reply OK"
  -> dsh: AUTH: Authentication Fails, Your api key: ****test is invalid (request_id: ...)
dsh plugin --profile headless remove <package>  &&  dsh --profile headless --dump-config
  -> row gone (both plugins)
```

The boot output is that one `AUTH` line and nothing else. There is no
`plugin tree failed to load`, no `volatile is not a function`, no
`ERR_MODULE_NOT_FOUND` and no `Cannot find module`. The 0.1.7 and 0.2.0 rows recorded
the same clean-boot signature. It shows both bundles applied before the
model-provider call, rather than merely installing.

pnpm printed its advisory warning
`[WARN] Issues with peer dependencies found. Run "pnpm peers check" to list them.`
intermittently. It appeared for `dsh-embedded-workbench` only in the first pass, for
both packages in the second pass, and for neither package in two ad-hoc repeat
installs into fresh profiles on the same host. The warning is advisory in every case:
the install exited 0, and the mount, boot and uninstall steps all passed. It is
recorded here so a later reader does not mistake it for a compatibility failure.

**On this release the peer-range widening is a declaration, not a gate.** A copy of
this manifest was added to a fresh profile on 0.2.1-alpha.1, with the pre-widening
ranges (peers and `dsh.compatibility.dsh` both ending at `^0.2.0-rc.1`). It installed
cleanly: exit 0, 733 ms, pnpm reached, no preflight refusal. On 0.2.0-rc.2 the same
shape was refused before pnpm ran. The `|| ^0.2.1-alpha.1` branch is therefore added
to the peer ranges and the `dsh` range because that is the release this round
measured, not because the host would otherwise reject the package.

### Re-measured in the 2026-09-29 round against `0.7.1`

| dsh release | install | host boot | uninstall | rows active | client bundles in `__DSH_BOOT__` | settings namespace served | Web switch |
|---|---|---:|---:|---|---:|---:|---|
| 0.1.5-rc.3 | pass | pass ×2 | pass | active ×2 (`pluginInventory/list`; `pluginManager/listPlugins` is 404 here) | not probed | no — expected: nothing sits under a `.volatile()` node | absent, silently (degraded path) |
| 0.1.5-rc.2 | pass (pnpm's advisory peer WARN only, although the bundle declares `schemastery: ^3.18.4` while this release ships 3.18.2) | pass | pass | active ×2 (`pluginInventory/list`; `pluginManager/listPlugins` is 404 here too) | yes ×2 (HTTP 200, ~9030 / ~9158 chars) | no — expected: schemastery 3.18.2 holds 0 occurrences of `volatile`, so `Schema.volatile` and an instance's `.volatile` are both undefined | absent, silently (degraded path) |
| 0.1.6-alpha.2 | pass | pass | pass | active ×2 | yes ×2 (HTTP 200) | no | absent, silently |
| 0.1.7-alpha.1 | pass | pass | pass | active ×2 | yes ×2 | yes ×2 — one `enabled` boolean, `default: true`, `applies: "live"` | **works** |
| 0.1.7-alpha.2 | pass | pass | pass | active ×2 | yes ×2 | yes ×2 | **works** |
| 0.1.7-rc.1 | pass | pass | pass | active ×2 | yes ×2 | yes ×2 | **works** |
| 0.1.7-rc.2 | pass | pass | pass | active ×2 | yes ×2 | yes ×2 | **works** |
| 0.2.0-rc.1 | pass | pass | pass | active ×2 | not probed | yes ×2 — one `enabled` boolean, `default: true`, `value: true`, `applies: "live"` | **works** |
| 0.2.0-rc.2 | pass | pass | pass | active ×2 | yes ×2 (HTTP 200) | yes ×2 — `value: {"enabled": true}`, `applies: "live"` | **works** |

Uninstall was re-run on every re-measured release — 9 releases × 2 plugins = 18/18
pass, each: row present → `plugin remove` → row gone → re-add → row restored.

`0.1.5-rc.3` is the row that justifies the degradation guard. Before it, adding
either plugin made that host **fail to boot** with
`z.boolean(...).default(...).volatile is not a function` at
`dsh-logicprobe/lib/index.js:73`; after it, each boot log is 83 bytes containing
only the `dsh web: http://127.0.0.1:<port>/?token=…` line, with zero occurrences
of `volatile is not a function`, `plugin tree failed to load`, or `Error`, and
both plugin rows report `fiberPhase: "active"`. `settings/describe` returns 14
namespaces with neither plugin namespace present — the correct degraded outcome
for a host with no live field, not a failure.

`0.1.5-rc.2` was measured for the same reason and behaves identically: the
pre-guard boot failure is the same one, and with the guard the host boots with no
error output and both rows `active`. It adds one observation the 0.1.5-rc.3 row
could not make — **both client bundles serve HTTP 200 and both client entries
appear in `window.__DSH_BOOT__`**, so the browser half really is delivered and
executed on these hosts. That is what makes the `whileServed` check in
`src/client.js` load-bearing rather than defensive: without it, this plugin's own
client activation would throw on a host whose settings service has no
`whileServed`.

`0.2.0-rc.2` still serves both namespaces, which is what shows the guard did not
disable the live field on a modern host: a namespace is served only when
`meta.volatile` is set. It installs only after the peer ranges were widened with
`|| ^0.2.0-rc.1`; before that widening this release's install preflight refused
both plugins as incompatible and `dsh plugin add` never reached pnpm. `0.2.0-rc.1`
was measured afterwards and clears the preflight the same way, serving both
namespaces with one `enabled` boolean, so that added range branch now has a row of
its own rather than only its `rc.2` sibling; it ships schemastery 3.18.4, whose
`lib/index.cjs` defines `Schema.prototype.volatile` at line 235. On
`0.1.7-alpha.1` a live write was round-tripped end to end: `enabled` set to
`false` at revision 1, then unset at revision 2, leaving the value back at the
schema default.

### Carried over from earlier rounds

These rows were verified by an earlier round's headless procedure and remain
declared compatible for this release, but were **not** re-measured against the
0.7.1 build. The 0.1.5.x rows previously carried an explicit expectation that the
guard would restore them; the two that were then tested (0.1.5-rc.2 and
0.1.5-rc.3) are now measured and live in the table above, and the rest stay
unverified.

| dsh release | earlier result | note |
|---|---|---|
| 0.1.0-rc.7 | pass (AUTH-only) | not re-measured |
| 0.1.0-rc.8 | pass (AUTH-only) | untestable this round — no `--from-default-profile`, and its web profile already hard-crashes on a stock plugin-free boot: `@deepseek-ai/dsh-web-app/cordis.patch.yml` disables the `hmr` row while `runProfile`/`watchUserPatches` requires the HMR service |
| 0.1.1-rc.1 | pass (AUTH-only) | not re-measured |
| 0.1.1-rc.2 | pass (AUTH-only) | not re-measured |
| 0.1.2-alpha.2 | pass (AUTH-only) | not re-measured |
| 0.1.2-alpha.3 | pass (AUTH-only) | not re-measured |
| 0.1.2-alpha.4 | pass (AUTH-only) | not re-measured |
| 0.1.2-alpha.5 | pass (AUTH-only) | not re-measured |
| 0.1.2-rc.1 | pass (AUTH-only) | not re-measured |
| 0.1.3-alpha.1 | pass (AUTH-only) | not re-measured |
| 0.1.3-alpha.2 | pass (AUTH-only) | not re-measured |
| 0.1.5-alpha.1 | pass (AUTH-only) | not re-measured |
| 0.1.5-alpha.2 | pass (AUTH-only) | not re-measured |
| 0.1.5-rc.1 | pass (AUTH-only) | not re-measured |
| 0.1.6-alpha.1 | pass (AUTH-only) | untestable — the published CLI is itself broken: `@deepseek-ai/dsh-app-boot` does not export `watchUserPatches`, because its caret range `^0.1.6-alpha.1` resolved the whole `@deepseek-ai/*` family to alpha.2, so every dsh subcommand dies at module load |

## Declared compatibility (package.json)

Quoted from the manifest of 1.4.6. The `peerDependencies` block is included because
the install preflight evaluates it, not `dshReleases`
(`@deepseek-ai/dsh-app-boot/lib/index.js:289-293`).

```json
"engines": { "node": ">=20" },
"peerDependencies": {
  "@deepseek-ai/cordis": "^4.0.5",
  "@deepseek-ai/dsh-agent": "^0.1.0-rc.6 || ^0.2.0-rc.1 || ^0.2.1-alpha.1 || ^0.2.1-alpha.2 || ^0.2.1-rc.1 || ^0.2.1-rc.2 || ^0.2.1-rc.3 || ^0.2.1-rc.4 || ^0.2.1-rc.5 || ^0.2.2-alpha.2 || ^0.2.2-rc.1 || ^0.2.2-alpha.3 || ^0.2.2-rc.3 || ^0.2.2-rc.5",
  "@deepseek-ai/dsh-llm": "^0.1.0-rc.6 || ^0.2.0-rc.1 || ^0.2.1-alpha.1 || ^0.2.1-alpha.2 || ^0.2.1-rc.1 || ^0.2.1-rc.2 || ^0.2.1-rc.3 || ^0.2.1-rc.4 || ^0.2.1-rc.5 || ^0.2.2-alpha.2 || ^0.2.2-rc.1 || ^0.2.2-alpha.3 || ^0.2.2-rc.3 || ^0.2.2-rc.5",
  "@deepseek-ai/dsh-session": "^0.1.0-rc.6 || ^0.2.0-rc.1 || ^0.2.1-alpha.1 || ^0.2.1-alpha.2 || ^0.2.1-rc.1 || ^0.2.1-rc.2 || ^0.2.1-rc.3 || ^0.2.1-rc.4 || ^0.2.1-rc.5 || ^0.2.2-alpha.2 || ^0.2.2-rc.1 || ^0.2.2-alpha.3 || ^0.2.2-rc.3 || ^0.2.2-rc.5",
  "@deepseek-ai/dsh-skill-filesystem": "^0.1.0-rc.8 || ^0.2.0-rc.1 || ^0.2.1-alpha.1 || ^0.2.1-alpha.2 || ^0.2.1-rc.1 || ^0.2.1-rc.2 || ^0.2.1-rc.3 || ^0.2.1-rc.4 || ^0.2.1-rc.5 || ^0.2.2-alpha.2 || ^0.2.2-rc.1 || ^0.2.2-alpha.3 || ^0.2.2-rc.3 || ^0.2.2-rc.5",
  "@deepseek-ai/dsh-tools": "^0.1.0-rc.6 || ^0.2.0-rc.1 || ^0.2.1-alpha.1 || ^0.2.1-alpha.2 || ^0.2.1-rc.1 || ^0.2.1-rc.2 || ^0.2.1-rc.3 || ^0.2.1-rc.4 || ^0.2.1-rc.5 || ^0.2.2-alpha.2 || ^0.2.2-rc.1 || ^0.2.2-alpha.3 || ^0.2.2-rc.3 || ^0.2.2-rc.5",
  "@deepseek-ai/schemastery": "^3.18.5"
},
"dsh": {
  "engines": { "dsh": ">=0.1.0-rc.7" },
  "compatibility": {
    "dsh": "^0.1.0-rc.7 || ^0.1.1-rc.1 || ^0.1.2-alpha.2 || ^0.1.2-alpha.3 || ^0.1.2-alpha.4 || ^0.1.2-alpha.5 || ^0.1.2-rc.1 || ^0.1.3-alpha.1 || ^0.1.3-alpha.2 || ^0.1.5-alpha.1 || ^0.1.5-rc.1 || ^0.1.5-alpha.2 || ^0.1.5-rc.2 || ^0.1.5-rc.3 || ^0.1.6-alpha.1 || ^0.1.6-alpha.2 || ^0.1.7-alpha.1 || ^0.1.7-alpha.2 || ^0.1.7-rc.1 || ^0.1.7-rc.2 || ^0.2.0-rc.1 || ^0.2.1-alpha.1 || ^0.2.1-alpha.2 || ^0.2.1-rc.1 || ^0.2.1-rc.2 || ^0.2.1-rc.3 || ^0.2.1-rc.4 || ^0.2.1-rc.5 || ^0.2.2-alpha.2 || ^0.2.2-rc.1 || ^0.2.2-alpha.3 || ^0.2.2-rc.3 || ^0.2.2-rc.5",
    "dshReleases": {
      "0.1.0-rc.7": "compatible",
      "0.1.0-rc.8": "compatible",
      "0.1.1-rc.1": "compatible",
      "0.1.1-rc.2": "compatible",
      "0.1.2-alpha.2": "compatible",
      "0.1.2-alpha.3": "compatible",
      "0.1.2-alpha.4": "compatible",
      "0.1.2-alpha.5": "compatible",
      "0.1.2-rc.1": "compatible",
      "0.1.3-alpha.1": "compatible",
      "0.1.3-alpha.2": "compatible",
      "0.1.5-alpha.1": "compatible",
      "0.1.5-alpha.2": "compatible",
      "0.1.5-rc.1": "compatible",
      "0.1.5-rc.2": "compatible",
      "0.1.5-rc.3": "compatible",
      "0.1.6-alpha.1": "compatible",
      "0.1.6-alpha.2": "compatible",
      "0.1.7-alpha.1": "compatible",
      "0.1.7-alpha.2": "compatible",
      "0.1.7-rc.1": "compatible",
      "0.1.7-rc.2": "compatible",
      "0.2.0-rc.1": "compatible",
      "0.2.0-rc.2": "compatible",
      "0.2.1-alpha.1": "compatible",
      "0.2.1-alpha.2": "compatible",
      "0.2.1-rc.1": "compatible",
      "0.2.1-rc.2": "compatible",
      "0.2.1-rc.3": "compatible",
      "0.2.1-rc.4": "compatible",
      "0.2.1-rc.5": "compatible",
      "0.2.2-alpha.2": "compatible",
      "0.2.2-rc.1": "compatible",
      "0.2.2-alpha.3": "compatible",
      "0.2.2-rc.3": "compatible",
      "0.2.2-rc.5": "compatible"
    },
    "profiles": ["headless", "web"]
  }
}
```

`@deepseek-ai/schemastery` stays at `^3.18.4` rather than being relaxed to the
3.18.3 that first shipped `.volatile()`. The guard is what makes a host without
the method usable, and the hosts it targets (≤ 0.1.6-alpha.2) have no install
preflight to enforce a peer range anyway. From 0.1.7-rc.1 on, the preflight does
enforce it, so an install there is refused unless the host really provides the
schemastery this package was tested against. The guard lowers the failure mode; it
does not licence a support claim that was never measured.

On 0.2.1-alpha.1 the preflight did **not** refuse the pre-widening manifest. That is
a measurement, not an assumption. The extra `|| ^0.2.1-alpha.1` branch therefore
records the release this package was actually run against. It is not a gate the host
imposes.

The `|| ^0.2.1-alpha.2` branch is there for the same reason and from the same kind of
measurement (2026-10-09): that is the release this package was installed, mounted,
booted and uninstalled against, and its `plugin add` did not report the preflight
refusal. The branch records what was run, not a boundary the host enforces. Note also
that `0.2.1-alpha.2` ships `schemastery` 3.18.5-alpha.1, which satisfies the declared
`^3.18.4` peer, so the preflight has no schemastery reason to refuse this bundle there
either.

The `|| ^0.2.1-rc.1 || ^0.2.1-rc.2` branches record the 2026-10-18 round. Both releases
were installed, mounted, booted, tool-called and uninstalled, and neither `plugin add`
reported the preflight refusal. The branches document what was run rather than tighten a
boundary: `^0.2.1-alpha.2` already covers the `0.2.1` tuple under
`includePrerelease: true`, which is why the installs passed before the branches existed.

The `|| ^0.2.1-rc.3` branch records the 2026-10-24 round. `0.2.1-rc.3` was installed,
mounted, booted, tool-called and uninstalled, and its `plugin add` did not report the
preflight refusal. Under semver the previous `^0.2.1-alpha.2` branch already admits it, so the
branch documents what was run rather than tightening a boundary. That release ships
`schemastery` 3.18.5, which satisfies the declared peer.

## Notes

These bullets are grouped by the round that produced them. The first governs 1.4.7, the second
1.4.6, the third 1.4.5. Several later ones describe what an **older**
plugin version was verified against, so where one reads "keeps 0.1.0-rc.7 … X working"
it means that round's plugin version, not this one. The Results tables above are the
authoritative statement for the release each row names.

- **The 0.2.2-rc.5 round was headless and measured install, mount, boot and uninstall.**
  It ran on 2026-11-19, in its own npm tree and a fresh `DSH_HOME` under one task scratch root,
  with this package and both siblings added from their checkouts. The Web half was **not**
  probed, the direct tool call was **not** re-run, and the session-log seam scan was not run
  because the boot stops at provider authentication.
- **The 0.2.2-rc.3 round measured five steps, headless, and one direct tool call.** Install,
  mount, boot, tool call and uninstall ran on 2026-11-14, in their own npm tree and a fresh
  `DSH_HOME` under one task scratch root, with both plugins added from their checkouts after
  the version bump. The Web half was **not** probed, and the session-log seam scan was not
  re-run because the boot stops at provider authentication. The tool call was a direct
  invocation of the registered `logicprobe_verify` handler against the installed copy, with
  the host packages resolved from that release's prefix.
- **The 0.2.2-rc.1 and 0.2.2-alpha.3 round measured five steps, headless, and one direct
  tool call.** Install, mount, boot, tool call and uninstall ran on 2026-11-05 for both releases,
  each in its own npm prefix and a fresh `DSH_HOME`. See the Results section. The Web half was
  **not** probed, and the session-log seam scan was not re-run because the boot stops at
  provider authentication. The tool call was a direct invocation of the registered
  `logicprobe_verify` handler against each installed copy, with the host packages resolved
  from that release's prefix.
- **The 0.2.1-rc.5 and 0.2.2-alpha.2 round measured five steps, headless, and one direct
  tool call.** Install, mount, boot, tool call and uninstall ran on 2026-10-31 for both releases,
  each in its own npm prefix and a fresh `DSH_HOME`. See the Results section. The Web half was
  **not** probed (`rows active`, `__DSH_BOOT__`, the settings namespace, the live switch), and
  the session-log seam scan was not re-run because the boot stops at provider authentication.
  The tool call was a direct invocation of the registered `logicprobe_verify` handler against
  each installed copy, with the host packages resolved from that release's prefix.
- **The 0.2.1-rc.4 round measured five steps, headless, and one direct tool call.**
  Install, mount, boot, tool call and uninstall ran on 2026-10-27 for this release,
  in its own npm prefix and a fresh `DSH_HOME`. See the Results section. The Web half
  was **not** probed (`rows active`, `__DSH_BOOT__`, the settings namespace, the live
  switch), and the session-log seam scan was not re-run because the boot stops at
  provider authentication. The tool call was a direct invocation of the registered
  `logicprobe_verify` handler against the installed copy, with the host packages
  resolved from that release's prefix. The installed package carried the bundled
  `skills/` tree and both `locale/` files.
- **The 0.2.1-rc.3 round measured five steps, headless, and one direct tool call.**
  Install, mount, boot, tool call and uninstall ran on 2026-10-24 for this release,
  in its own npm prefix and a fresh `DSH_HOME`. See the Results section. The Web half
  was **not** probed (`rows active`, `__DSH_BOOT__`, the settings namespace, the live
  switch), and the session-log seam scan was not re-run because the boot stops at
  provider authentication. The tool call was a direct invocation of the registered
  `logicprobe_verify` handler against the installed copy, with the host packages
  resolved from that release's prefix. It establishes that the shipped `lib/` code
  runs on the release's own declarations; it does not prove a model reaches the tool
  through a session. The installed package carried the bundled `skills/` tree and both
  `locale/` files.
- **The 0.2.1-rc.2 and 0.2.1-rc.1 round measured five steps, headless, and one
  direct tool call.** Install, mount, boot, tool call and uninstall were re-run on
  2026-10-18 for this plugin alone, each release in its own npm prefix and its own
  fresh `DSH_HOME`. See the Results section. The Web half was **not** probed
  (`rows active`, `__DSH_BOOT__`, the settings namespace, the live switch), and the
  session-log seam scan was not re-run because the boot stops at provider
  authentication, so no session exists. The tool call was a direct invocation of
  the registered `logicprobe_verify` handler against the installed copy, with the
  host packages resolved from that release's prefix. That establishes that the
  shipped `lib/` code runs on the release's own declarations. It does not prove a
  model reaches the tool through a session, and it does not stand in for the
  seam-scan rows. The round also checked what the earlier rounds did not: the
  installed package carries the bundled `skills/` tree and its `locale/` files, and
  `npm pack --dry-run` reports both in the publish whitelist.
- **The 0.2.1-alpha.2 round measured four steps, not the Web half.** Install,
  mount, headless boot and uninstall were re-run on 2026-10-09 for this plugin and
  its sibling `dsh-embedded-workbench` 0.9.2, both in one disposable `headless`
  profile against a fresh `DSH_HOME`. See the Results section. `rows active`,
  `__DSH_BOOT__`, the settings namespace and the live Web switch were **not**
  probed, so those cells read "not probed" instead of inheriting the 2026-09-29
  result, and the session-log seam scan was not re-run because the boot stops at
  provider authentication. What the row does establish is that the bundle installs,
  composes and applies on the new release: both rows appear enabled in
  `--dump-config`, the boot reaches the model provider with no plugin load error,
  and both rows disappear again after `plugin remove`.
- **1.0.0 adds tools and a skill but no new host seam.** The `logicprobe_*` catalog
  is now eight tools (the six of 0.9.0 plus `logicprobe_structure_verify` and
  `logicprobe_report_diff`) and the skill catalog is five (`logicprobe`,
  `logicprobe-datamodel`, `logicprobe-uml`, `logicprobe-concurrency`,
  `logicprobe-structure`). Registration is unchanged: the same `ctx.tools.register`
  calls, the same `cordisInspect` provider (now with two extra boolean fields in its
  status projection) and the same `ctx.skills` filesystem provider. The older rows
  above stay the reference for the seams they exercised, and the numbers a
  session-log seam-scan round must assert on 1.0.0 are eight tools and five skills,
  not five and two.

- **The 0.2.1-alpha.1 round measured four steps, not the Web half.** Install,
  mount, headless boot and uninstall were re-run for both plugins on 2026-10-05.
  See the Results section. `rows active`, `__DSH_BOOT__`, the settings namespace and
  the live Web switch were **not** probed for that row, so its table cells read
  "not probed" instead of inheriting the 0.2.0-rc.2 result. The row still establishes
  that the bundle applies on the new release: the boot reached the model-provider
  stage with no plugin load error. That cannot happen if a row failed to compose.
- **A version bump resets old-version evidence. This release adds a tool but no new
  host seam.** 0.8.0 adds `logicprobe_uml` to `ctx.tools`, next to the five existing
  tools, and extends the `logicprobe:mode` context text. Tool registration and the
  `cordisInspect` status projection are the same calls this package has made since
  0.1.0-rc.7. The 0.7.1 rows above therefore remain the reference for the seams they
  exercised. The 0.8.0 row speaks for installation and boot on 0.2.1-alpha.1.

- **The Web switch needs a live field; the plugin no longer needs one in order to
  load.** 0.7.1 declares `enabled` live so the dsh Web GUI can edit the
  gate-injection switch in place. Declaring it is guarded: `live<T>(field)` probes
  `typeof field.volatile === 'function'` and calls `.volatile()` only where the
  host's schemastery provides it, returning the field unchanged otherwise, and
  `Config.enabled` is typed `Volatile<boolean> | boolean`. `injectionEnabled(config)`
  reads either shape, and both the `agent/pre-step` hook and the inspect provider
  go through it. A host that cannot carry a live field therefore still loads, still
  injects the gate, and still registers skills and tools — it simply has no switch.
  - **Two independent reasons the switch is absent on an older host, and neither
    one errors.** (a) schemastery older than 3.18.3 leaves `enabled` an ordinary
    boolean, so nothing sits under a `.volatile()` node for the settings service to
    project. (b) A settings service without `whileServed` makes the client half
    return early and register nothing — it is checked rather than called, because
    calling it would throw inside the plugin's own client activation, which the Web
    boot audit reports as a failed client entry. Measured: dsh 0.1.6-alpha.2 boots
    with both rows `active` and both client bundles serving, yet
    `settings/describe` returns 15 namespaces without this package's; dsh
    0.1.5-rc.3 returns 14 without it. Nothing logs an error, which is what makes
    this case quiet rather than broken.
  - **Measured.** On `0.1.5-rc.3` (schemastery 3.18.2), adding either plugin made
    the host fail to boot with `z.boolean(...).default(...).volatile is not a
    function` **before** the guard; after it, the host boots cleanly on two
    OS-assigned ports with both rows `active` and a boot log free of errors. On
    `0.2.0-rc.2`, both namespaces are still served with
    `value: {"enabled": true}` and `applies: "live"`, which is what shows the guard
    did not disable the live field on a modern host. The switch itself works from
    `0.1.7-alpha.1`, also measured on 0.1.7-alpha.2, 0.1.7-rc.1, 0.1.7-rc.2,
    0.2.0-rc.1 and 0.2.0-rc.2.
  - **Executable evidence, not a claim.** `tests/dsh-volatile-fallback.test.mjs`
    removes `.volatile` from the real schemastery prototype before importing the
    built artifact, so the degradation branch is exercised in CI rather than only
    on a user's machine; `tests/dsh-client-half.test.mjs` covers the missing
    `whileServed` path. Without those two, this degradation story would describe
    code that never runs in this repository.
  - **The declared `schemastery` peer stays `^3.18.4`.** The guard is what makes an
    ungated host work, and the hosts it targets (≤ 0.1.6-alpha.2) have no install
    preflight to enforce a peer range anyway. From 0.1.7-rc.1 on the preflight does
    enforce it, so an install there is refused unless the host really provides the
    schemastery this package was tested against: the guard lowers the failure mode,
    it does not licence a support claim that was never measured.
- DSH 0.1.2-alpha.4 removed the `Session.events` getter and replaced it with
  on-demand reads (`seq` / `eventAt()` / `snapshotEvents()`). 0.6.0 reads
  session history through a version-adaptive helper (`readSessionEvents`) that
  prefers `snapshotEvents()` when present and falls back to the `events`
  snapshot on earlier releases, so the gate injection keeps working on every
  declared DSH release. Regression-checked with harnessed `agent/pre-step`
  runs against both session event-source shapes (12/12 pass) in addition to
  the per-release boot matrix above.
- DSH 0.1.2-alpha.5 (session-projection cache v6 read compatibility and
  storage salvage) and 0.1.2-rc.1 (release-candidate stabilization on top of
  alpha.5) do not change the plugin-facing seams this bundle relies on
  (`agent/pre-step`, `Session` event reads, `ctx.tools`/provider
  registration); verified per release with the disposable-profile matrix above
  (0.6.0 keeps 0.1.0-rc.7 … 0.1.2-rc.1 working).
- DSH 0.1.3-alpha.1 (session format v2 with released migration, embedded
  assistant streams, and the new `agent/assistant-stream` live event) does not
  change the plugin-facing seams this bundle relies on (`agent/pre-step`,
  `Session` snapshot event reads, `ctx.skills`/`ctx.tools` registration);
  `assistant/chunk` log events were removed in v2 but this bundle never reads
  them. Verified per release with the disposable-profile matrix above (0.6.1
  keeps 0.1.0-rc.7 … 0.1.3-alpha.1 working). The 0.1.3-alpha.1 row ran a local
  source build of the git tag with the new `fs-ext` native dependency stubbed
  out on this no-MSVC host (see Method); 0.1.3-alpha.2 re-verified the same
  seams from the published npm release.
- DSH 0.1.3-alpha.2 (persona configuration split into prefix/suffix, default
  read/write/edit file tools for SDK/Headless/ACP, and subprocess handles
  dropping `pid`) renames `PERSONA_SECTION` to `PERSONA_PREFIX_SECTION` and
  replaces `Config.persona` with `personaPrefix`/`personaSuffix`, but this
  bundle never reads the persona slot — it registers its own `logicprobe:mode`
  prompt-context section, which still assembles (visible in the recorded session
  log) — and it touches neither subprocess handles nor the `agent/pre-step` /
  `Session` snapshot seams. `Session.fromRestore` gained a fifth `eventState`
  parameter and `dsh-session` dropped its internal `chunk-rows` exports; this
  bundle uses neither. Verified with the disposable-profile matrix above plus
  the session-log gate evidence (0.6.2 keeps 0.1.0-rc.7 … 0.1.3-alpha.2
  working).
- DSH 0.1.5-alpha.1 (session format v3, the `system/message` surface node that
  now carries the rendered system prompt, the released v2-to-v3 migration, the
  `tool/code-dispatch*` → `tool/ptc-dispatch*` rename, and stricter event
  validation) does not change the plugin-facing seams this bundle relies on
  (`agent/pre-step`, `Session` snapshot event reads, `ctx.skills`/`ctx.tools`
  registration, `systemPrompt.context`). The stricter validation constrains
  only `request/header` and `tool/result`, while `user/message` still projects
  verbatim, so the injected gate remains valid; the `logicprobe:mode` context
  still assembles into the runtime-context message. `fs-ext` was replaced by
  the lazily loaded prebuilt `@deepseek-ai/node-addon-system/flock`, so this row
  installed from the published npm release as-is. Verified with the
  disposable-profile matrix plus the v3 session-log gate evidence (0.6.3 keeps
  0.1.0-rc.7 … 0.1.5-alpha.1 working).
- DSH 0.1.5-rc.1 (release-candidate stabilization over alpha.1: 198 commits
  dominated by Web/Client sidebar, file-preview, diagram and workspace-files
  work; additive `deliverables/presented` and `subagent/catalog` event types;
  an optional `LlmConfigurableProvider.error` diagnostic; `chokidar` added to
  app-boot) keeps session format v3 and leaves the `agent/pre-step`, `Session`
  snapshot, `ctx.skills`/`ctx.tools`, `systemPrompt.context` and `createUserMessage`
  seams unchanged. Verified with the disposable-profile matrix plus the v3
  session-log gate evidence (0.6.4 keeps 0.1.0-rc.7 … 0.1.5-rc.1 working).
- DSH 0.1.5-alpha.2 (185 commits on the same Web/Client stabilization line;
  its plugin-facing delta matches the rc.1 row) and 0.1.5-rc.2 (a two-commit
  version-bump-only release over rc.1) keep session format v3 and leave the
  `agent/pre-step`, `Session` snapshot,
  `ctx.skills`/`ctx.tools`, `systemPrompt.context` and `createUserMessage`
  seams unchanged. Verified with the disposable-profile matrix plus the v3
  session-log gate evidence (0.6.5 keeps 0.1.0-rc.7 … 0.1.5-rc.2 working).
- DSH 0.1.6-alpha.1 (550 non-merge commits over rc.2: a large Web/Client
  push, the `llm-deepseek` split into `chat-completions`/`messages` protocol
  adapters, the `code-runtime` → `ptc-runtime` rename, and new `ssh` /
  browser-use / MCP-resources packages) keeps session format v3
  (`SESSION_FORMAT_VERSION` is still `3`) and leaves the plugin-facing seams
  this bundle relies on unchanged: `agent/pre-step` is unchanged from 0.1.5-rc.2
  (same payload and an unchanged `PreStepDecision` contract),
  `ctx.skills.registerProvider`, `ctx.tools` registration,
  `systemPrompt.context` (only an additive optional `interpolate` flag) and
  `createUserMessage` keep their signatures. `Session.snapshotEvents()` /
  `eventAt()` / `ownEvents()` are marked `@deprecated` for new callers but still
  behave identically, so the version-adaptive `readSessionEvents` helper keeps
  working. The new `image/offload` event type requires a
  `SessionMessageProjection` interpreter from its owning plugin; this bundle
  emits no session events, so it registers none. The renamed
  `Session.surface.replaceGeneration` → `contentGeneration` and `dsh-llm`'s
  `AssistantProvenance` → `AssistantProviderMetadata` are not referenced by this
  bundle. Verified with the disposable-profile matrix plus the v3 session-log
  gate evidence (0.6.6 keeps 0.1.0-rc.7 … 0.1.6-alpha.1 working).
- DSH 0.1.6-alpha.2 (548 non-merge commits over alpha.1: the new
  `boot/plugin-manager`, `boot/hmr` and `client/ui-plugin-manager` packages, a
  large session-controller / terminal / attachment pass, and `tool-cordis`
  rewritten from the dynamic define/run/stop tools to read-only inspection)
  keeps session format v3 (`SESSION_FORMAT_VERSION` is still `3`) and leaves the
  plugin-facing seams this bundle relies on unchanged: `agent/pre-step` keeps the
  same payload and an unchanged `PreStepDecision`
  (`core/agent/src/runtime-types.ts`), and `ctx.skills.registerProvider`,
  `ctx.tools` registration, `systemPrompt.context`, `createUserMessage`,
  `Session.snapshotEvents()` and `ctx.get('cordisInspect')` register the same
  way. `known-event-types.ts` gains one additive `workspace/changes` event type,
  and the rewritten `tool-cordis` drops `dynamicCordisRunner` from its own
  injections — this bundle registers only a read-only inspection provider, so
  neither affects it. `dsh plugin add` still forwards to pnpm with the same
  `file:`/name specs and `--dump-config` still prints the composed tree; the only
  launcher change is that `dsh <name>` now abbreviates `dsh --profile <name>` for
  every profile rather than just `web`, so the documented commands keep working.
  Verified with the disposable-profile matrix plus the v3 session-log gate
  evidence (0.6.7 keeps 0.1.0-rc.7 … 0.1.6-alpha.2 working).
- DSH 0.1.7-alpha.1 (910 non-merge commits over alpha.2; session format
  **v4**) is the first release that breaks this bundle, and 0.6.8 carries the
  fix. V4 retires the shared `{ kind: 'plugin', plugin }` message-source
  wrapper: native source admission refuses it in every declared durable message
  slot, so the gate append failed with `format v4 message requires a
  producer-owned source kind` and the headless boot aborted. This bundle now
  declares its own kind through `MessageSourceMap` and writes
  `{ kind: 'plugin:logicprobe' }` — the exact identity the official V3→V4
  migration derives for this producer — while the history guard still accepts
  the pre-v4 wrapper, so sessions written by older builds keep their
  once-per-session gate. `agent/pre-step`, `PreStepDecision`,
  `ctx.skills.registerProvider`, `ctx.tools` registration,
  `systemPrompt.context`, `Session.snapshotEvents()` and
  `ctx.get('cordisInspect')` are otherwise unchanged; `known-event-types.ts`
  only adds `developer/message`, and `ContextFormed` still allows an
  undeclared form. Verified with the disposable-profile matrix against
  0.1.7-alpha.1 plus regression passes on 0.1.6-alpha.2 and 0.1.5-rc.2, and by
  type-checking the sources against the 0.1.7-alpha.1 declarations (0.6.8 keeps
  0.1.0-rc.7 … 0.1.7-alpha.1 working).
- DSH 0.1.5-rc.3 is a three-commit release-pin fix over 0.1.5-rc.2
  (`release(dsh): 0.1.5-rc.3`, `fix(release): pin vendor dependencies for dsh
  0.1.5`) with no source change on any plugin-facing seam. It is the release the
  npm `latest` dist-tag points at, so it is what a plain `npm install -g
  @deepseek-ai/dsh` resolves to; it is now declared and verified rather than left
  implicit in the `^0.1.5-rc.2` branch. Verified with the disposable-profile
  matrix plus the v3 session-log seam evidence (0.6.9 keeps 0.1.0-rc.7 …
  0.1.5-rc.3 working).
- DSH 0.1.7-alpha.2 (162 non-merge commits over alpha.1), 0.1.7-rc.1 (156 over
  alpha.2) and 0.1.7-rc.2 (346 over rc.1; five new packages — `client/shortcuts`,
  `client/ui-shortcuts`, `llm/llm-deepseek-account`, `llm/llm-deepseek-api-key`,
  `util/code-language`) are a client/Web/schedule stabilization line and do not
  break this bundle. The work is dominated by `client/ui-*` (chat, tool,
  conversation, sidebar, workspace, theme, schedule), with
  `boot/plugin-manager`, `boot/app-boot`, `schedule/schedule`,
  `spill/spill-policy`, `subprocess/subprocess-local` and `llm/llm-deepseek`
  behind it. Session format is still **v4** (`SESSION_FORMAT_VERSION` is `4` in
  `packages/core/session/src/types.ts`) and the seams this bundle relies on are
  unchanged or additively widened:
  - `core/agent/src/runtime-types.ts` — which declares both the `agent/pre-step`
    payload (`{ agent, messages, turn, step, signal }`) and `PreStepDecision` —
    is byte-identical between 0.1.7-alpha.1 and 0.1.7-rc.2.
  - `llm/llm/src/message.ts` (`createUserMessage`, `MessageSourceMap`,
    `ContextFormed`) and `session-format-v3-to-v4/src/message-sources.ts` are
    unchanged, so declaring `plugin:logicprobe` through `MessageSourceMap` and
    writing `{ kind: 'plugin:logicprobe' }` still passes native source admission
    (the rule is unchanged: any non-empty producer-owned `kind` other than the
    retired `'plugin'`).
  - `skill/skill-filesystem`, `core/system-prompt` and
    `extensions/cordis-host-runner` contain no source change, and `skill/skill`'s
    `registerProvider(control => provider)` signature is unchanged, so the
    bundled skill still registers through the standard filesystem provider.
  - `core/tools` adds only optional surface: `DefineToolOptions.projectContent?`
    and `PreToolDecision.ask.displayReason?`. The `defineTool` generic signature
    is unchanged, so all five tool definitions compile and register as before.
  - `Session.toolHistory()` is new and additive; `snapshotEvents()` / `eventAt()`
    keep working, so the version-adaptive `readSessionEvents` helper is
    unaffected.
  - `projectToolUpdates` — the rc.1/rc.2 tool-add/remove projection that can
    rewrite request history — filters only `role === 'developer'` messages. The
    injected gate is a `user/message` and is passed through verbatim, which the
    logged `request/header` list confirms (all five `logicprobe_*` tools present
    on every row).
- DSH 0.1.7-rc.1 introduces a **plugin-compatibility preflight** that this bundle
  must pass, and 0.6.9 records the evidence for it. `boot/app-boot` gains
  `plugin-compatibility.ts`, `profile-compatibility.ts` and
  `compatibility-preflight.ts`, and `apps/cli/src/plugin.ts` gains `dsh plugin
  allow-version | revoke-version | version-exemptions` backed by a profile-local
  `compatibility.json`. There are two enforcement points: `dsh plugin add`
  evaluates the named package before installing, and profile composition
  evaluates every selected bundle row before mounting it (an incompatible row is
  disabled with `disabling profile plugin …`; a refused install reports `crashes
  or data loss` / `nothing was installed`). Both call
  `evaluatePluginCompatibility`, which checks each `peerDependencies` entry named
  `@deepseek-ai/dsh` or `@deepseek-ai/dsh-*` with `semver.satisfies(runtime,
  range, { includePrerelease: true })` and otherwise requires an exact
  `package@version` + DSH-version exemption. This bundle declares
  `^0.1.0-rc.6 || ^0.2.0-rc.1` (and `^0.1.0-rc.8 || ^0.2.0-rc.1` for
  `dsh-skill-filesystem`); under `includePrerelease: true` the first branch still
  admits every 0.1.x, so no exemption is needed on that line, while the second
  branch is what pins the 0.2 boundary — this release's preflight refused the
  bundle on 0.2.0-rc.2 until that branch was added. The check reads
  `peerDependencies`, **not** `dsh.compatibility`. Verified
  empirically rather than by inspection alone: every row's install and boot was
  asserted free of the refusal wording, and the published
  `dsh-app-boot@0.1.7-rc.2` bundle was confirmed to ship the same
  `includePrerelease: true` call. The matrix for this round ran 2 plugins × 6
  runtimes (0.1.5-rc.3, 0.1.6-alpha.2 and 0.1.7-alpha.1 as regression controls,
  plus 0.1.7-alpha.2, 0.1.7-rc.1 and 0.1.7-rc.2) and passed 12/12; both bundles
  were also type-checked with `tsc --noEmit` against the 0.1.5-rc.3,
  0.1.7-alpha.2, 0.1.7-rc.1 and 0.1.7-rc.2 declarations (0.6.9 keeps 0.1.0-rc.7 …
  0.1.7-rc.2 working).
- **Known limitation, accepted: the preflight still cannot protect the 0.1.x
  line.** Because the first branch of each peer range (`^0.1.0-rc.6`, and
  `^0.1.0-rc.8` for `@deepseek-ai/dsh-skill-filesystem`) admits every 0.1.x under
  `includePrerelease: true`, `evaluatePluginCompatibility` returns no issue for
  any 0.1.x host — including 0.1.5-rc.2 and 0.1.5-rc.3, whose schemastery
  predates `.volatile()` (the degradation guard is what keeps those hosts loading;
  see the degradation note above), and including a future 0.1.x release that has
  not been verified here. 0.1.5-rc.2's install is the measurement for that: it was
  not refused, even though this bundle declares `schemastery: ^3.18.4` while that
  host ships 3.18.2. The preflight also never reads
  `dsh.compatibility.dshReleases`, so narrowing the declared range is not enough
  on its own; the `|| ^0.2.0-rc.1` branch does gate the 0.2 line. Narrowing the
  0.1.x branch to the verified releases would let a DSH patch release disable the
  plugin on every profile before this repo re-verifies, which is worse for users
  than the status quo. A future round that narrows it should also confirm that
  `dsh plugin allow-version <pkg>@<version> --dsh-version <exact> --accept-risk`
  is documented for the users it would newly block.
- 0.5.5 is deprecated on npm with a warning pointing to 0.5.6 (npmjs blocks
  `npm unpublish` for automation tokens under its 2FA write policy): its
  `dsh.compatibility.dsh` range (`^0.1.2-alpha.3`) admitted 0.1.2-alpha.4
  while that bundle predated the alpha.4 session API fix. 0.6.0 continues the
  same session-adapter lineage and is published as `latest`.
- `dsh.engines.dsh` is `>=0.1.0-rc.7`, the standing functional range that the
  degradation note above keeps true; the **Web switch** is what carries the higher
  floor, `>=0.1.7-alpha.1`, and that floor belongs to the feature rather than to
  `engines`.
- Windows-only evidence; other platforms were not exercised.
