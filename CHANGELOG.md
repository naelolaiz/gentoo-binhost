# Changelog

Notable user-visible changes to the gentoo-binhost CI, configuration, and
packaging surface. Internal refactors and per-package masks are not listed
unless they affect downstream consumers.

The format loosely follows [Keep a Changelog](https://keepachangelog.com/).

## Unreleased

### Tree changes

- Gentoo's official stable binhost (`[gentoobinhost]`) is no longer configured
  in `binrepos.conf` by `scripts/setup-consumer.sh` or recommended alongside
  this `~amd64` binhost in the docs.  Mixing stable binaries into a `~amd64`
  system caused downgrades and slot conflicts (e.g. `openssl:0/3` vs `0/4`,
  older KDE PIM / `libavif` / `libjxl` subslots) even at lower priority when
  the official binhost carried a higher `BUILD_ID`.  The builder now uses
  `OFFICIAL_BINHOST` only transiently while bootstrapping `dev-util/ccache`,
  and passes `--binpkg-changed-deps=y` during resolution.
- Added temporary masks in `package.mask/00-binhost` (with weekly checks in
  `config/workarounds.json`; machines should copy `package.mask/00-binhost`):
  - Hold Qt at `6.11.3` (`dev-qt/*:6/6.12.1`, `>=dev-python/pyqt6-6.12`,
    `>=dev-qt/qt-creator-21`, `>=dev-qt/qtwebengine-6.140`) until
    `dev-python/pyside-6.12.1` lands in `::gentoo`.
  - Hold FFmpeg at `8.x` (`>=media-video/ffmpeg-9`) until `media-libs/opencv`
    supports FFmpeg 9 (Gentoo bug 980612).
  - Hold `llvm-runtimes/libclc` at `22.x` (`>=llvm-runtimes/libclc-23`) until
    `dev-util/mesa_clc` supports LLVM 23.
- `media-video/smplayer` builds against Qt 6.12 again.  Qt 6.12's `uic`
  rejects empty `<connection>` blocks in four `.ui` files (Gentoo bug 983380,
  upstream `smplayer-dev/smplayer#1420`).  The builder applies the upstream
  patch to `smplayer-25.6.0_p20250903-r1` via a `post_src_prepare` hook in
  `/etc/portage/env/` (not `/etc/portage/patches/`, so Portage does not mark
  the binary with `USER_PATCHES`); machines need no change.  The weekly
  workaround check reports when a newer ebuild revision or version is in the
  tree.
- `app-containers/podman` is now preferred over `app-containers/docker` in
  the builder (`app-containers/podman` is listed in `21-desktop-more` and
  `app-containers/docker` is masked in the builder so `|| ( docker podman )`
  dependencies like `app-containers/distrobox` always resolve to `podman`
  even when resolved alone; machines need no change).  `run_planned` in
  `scripts/container-build.sh` also checks that building `PLAN_ATOMS` on its
  own does not flip any `|| ( A B )` dependency onto an unplanned source
  build.
- `sci-libs/vtk` builds again.  libfmt 12.2 made `<fmt/core.h>` stop including
  `<fmt/format.h>`, and vtk-9.6.2's bundled IOSS calls `fmt::format` after
  including only core.h (Gentoo bug 985716).  The builder compiles vtk with
  `-DFMT_DEPRECATED_HEAVY_CORE`, fmt's opt-in to the old header; machines
  need no change.  The weekly workaround check reports when a newer vtk is
  in the tree.
- `x11-misc/sddm` moved to `gui-apps/sddm`; the tier follows.
- `x11-themes/gentoo-artwork` is masked for removal on 2026-12-14 (Gentoo bug
  986570) and is no longer built.  Its line in
  `package.use/00-profile-defaults` is gone; machines can drop it and the
  package.

### Stale binary packages

- The builder rebuilds a package from source when one of its recorded
  dependencies pins a provider subslot that no longer exists
  (`dev-libs/openssl:0/3=` while `0/4` is installed).  Portage does not catch
  it while the package comes from a binary, because its
  `--binpkg-changed-deps` check strips the subslot.  The index kept offering
  the old build, and a machine that installed it next to the new provider
  could not resolve the two.  See `scripts/stale_subslots.py`.

### Long runs

- A chain of follow-up runs keeps its tree snapshot for at most two days,
  then builds from a current tree.  Before, a chain built from the tree of
  the day it started for as long as it lasted (four days and thirteen runs
  in early October), and machines that synced in the meantime compiled
  every update themselves.
- Packages that finished building next to one that is still compiling are
  installed and published before a run stops at its time limit.
- A chain of runs ends after four runs in a row that published nothing; a
  chain that keeps publishing goes on.  `budget_minutes` is at least 30.
- A category with more than 950 files continues in `pkgs-<category>.2`, and
  so on.  Release tags are created on the index branch.
- A tier that builds one package at a time lets `make` use every CPU; the
  build container no longer syncs to disk after each install.

### Rework: incremental builds, packages served from releases

The builder was replaced.  Earlier versions completed builds but never
served an installable binhost; this one publishes each package as soon as it
is built and checks on a clean machine that it installs.

- **New binhost location.** The index is on the `binhost` branch
  (`https://raw.githubusercontent.com/naelolaiz/gentoo-binhost/binhost`) and
  the package files are release assets.  The GitHub Pages site is no longer
  used.  Machines configure it in `binrepos.conf`; see the README.
- **Signed packages.** Packages carry a signature Portage verifies
  (`FEATURES=binpkg-signing`).  Machines have to trust the key in `keys/`
  once (`scripts/trust-binhost-key.sh`).  The detached `.asc` files are gone.
- **Incremental.** A run builds only what no binhost offers yet and
  publishes while it builds.  Nothing is rebuilt from scratch every week, and
  a failed package no longer stops the others.
- **Real index.** Index entries are the ones Portage wrote for the package,
  with slot, USE flags and dependencies, and Portage parses every index
  before it is published.
- **Install check.** Every run that publishes ends with a clean container
  installing the result with signature verification.
- **Configuration.** The profile now holds only what decides whether a
  machine accepts a binary.  The USE flags the old builder had added to break
  build-time dependency loops (on openal, pillow, python, pipewire) are gone;
  the builder handles such loops itself and publishes packages with the
  configured flags.  `PYTHON_TARGETS` follows the profile default.
  `CPU_FLAGS_X86` gained `bmi1 bmi2`.
- **Steam.** `package.use/20-steam-multilib` enables 32-bit builds of exactly
  the libraries `games-util/steam-launcher` needs; see `docs/STEAM.md`.
- **Package lists** moved from `packages/packages.txt` to tier files in
  `packages/tiers/`, heavy packages first.
- **Removed:** the continuation chain with container snapshots, the GitHub
  Pages publisher, the stage3 pinning tools, contributed pre-built packages,
  and the workarounds that only existed for the old builder.
- **CI:** unit tests and an end-to-end test of the whole pipeline on every
  pull request (`docs/TESTING.md`).

### Reliability (before the rework)

- **Workflow — drop the zero-progress gate.** Previously the gate killed any chain that hit `--max-build-time` with zero new binpkgs. But `emerge --resume` does not resume a package mid-compile — Portage wipes WORKDIR and re-extracts source on every emerge invocation. Long packages (qtwebengine, llvm, chromium) WILL be SIGTERM'd mid-compile because they take longer than `--max-build-time` on a cold ccache; the mechanism that lets them fit is **ccache** (preserved at `/var/cache/ccache` across attempts via `actions/cache`) returning cached object files for unchanged source hashes — so attempt N+1 compiles much faster than attempt N. But that only works if the chain reaches attempt N+1, and the zero-progress gate prevented that on any attempt where qtwebengine alone was being compiled. Now the only continuation conditions are: timeout (rc=42) AND attempts left AND no repeated failure. The `MAX=8` attempt cap is the only ceiling.
- **`scripts/build.sh` — robust progress accounting under any-phase timeout.** Previously, when a pre-build phase (`rebuild_stale_from_source` or `rebuild_broken_libs`) hit `--max-build-time`, build.sh `exit 42`'d immediately, skipping ALL cleanup: `collect_packages`, `sign_packages`, `report_failed_atoms`, and `emit_progress_summary`. Now: a single `BUILD_RC` accumulator captures rc from every phase; `BINPKGS_BEFORE` is snapshotted BEFORE any building work so all phases' output counts; cleanup (collect/sign/prune/report/emit_progress) ALWAYS runs regardless of which phase timed out. Partial binpkgs are always published.
- **`scripts/build.sh` — two-phase stale-package restore; no unconditional source rebuild.** `rebuild_stale_from_source` previously forced `--usepkg=n --getbinpkg=n` for every package removed by verify-vdb. On a fresh chain with 598 stale entries this scheduled 598 from-source builds (glibc alone took 38 min). Root cause: most stale entries are absent simply because stage3 does not include previously-built CI packages — their binpkgs are valid. Now: **Phase 1** installs from binpkg (`--usepkg --getbinpkg`, fast — local cache first, then remote binhost, falls back to source only if neither has the package); **Phase 2** re-runs verify-vdb and forces `--usepkg=n` only for packages that are still stale after the binpkg install (binpkg itself is corrupt). The corrupt-binpkg detection is preserved for the ruby case (observed run 25347952798) while avoiding catastrophic source-rebuild storms.
- **Workflow + `verify-vdb.sh` — share the removed-atoms list across both invocations.** The "Repair stale VDB entries" workflow step ran verify-vdb without `--removed-atoms-file`, so its removals were never recorded. By the time `build.sh` ran verify-vdb a second time (the only one passing the flag), the stale entries were already gone — empty list, empty `rebuild_stale_from_source`, and the main emerge re-pulled the corrupt binpkg from the binhost regardless. PR #20's intent (rebuild from source after a stale-VDB removal) didn't fire. Observed in run 25360091149: `dev-lang/ruby-3.3.11`'s `rubygems/compatibility.rb` still missing after PR #20 merged. Fix: workflow step now passes `--removed-atoms-file` to a path build.sh also reads; verify-vdb.sh APPENDs (no longer truncates on entry); `rebuild_stale_from_source` dedupes via `sort -u` and truncates after consuming.
- **`scripts/build.sh` — rebuild stale VDB entries from source, not from binpkg.** When `verify-vdb` removes a package because its files are missing on disk (system-state cache restored, but `/usr/*` came from fresh stage3 without those files), the next emerge would re-install from the published binhost binpkg. But the binhost is fed by these CI runs — if a previous run published a binpkg generated from a partially-broken installation, the binpkg itself is incomplete, and reinstalling perpetuates the same missing files. Observed in run 25347952798: `dev-lang/ruby-3.3.11`'s published binpkg lacked `rubygems/compatibility.rb`, every emerge that touched ruby crashed in configure phase the same way after each "reinstall". `verify-vdb.sh` now writes its removed atoms to a file; `build.sh` reads that file and rebuilds those atoms with `--usepkg=n --getbinpkg=n`, generating a fresh complete binpkg locally that replaces the corrupt one in the binhost on the next publish. Self-heals across chains.
- **`scripts/verify-vdb.sh` — exhaustive CONTENTS scan.** The previous "5 spread samples" probe was probabilistic and missed real breakage: in run 25343885245, `dev-lang/ruby-3.3.11-1` had thousands of `obj` entries with one missing file (`/usr/lib64/ruby/3.3.0/rubygems/compatibility.rb`). None of the 5 samples landed on it, the VDB entry was kept, and the next emerge that invoked ruby (`dev-ruby/json-2.19.4`) died with `cannot load such file` in the configure phase. Now we walk every `obj` entry and short-circuit on the first missing file — deterministic, and cheap because healthy packages still complete in milliseconds.
- **`scripts/build.sh` — fix `rebuild_broken_libs` revdep-rebuild call.** The previous `--no-progress --ignore-temp-files` flags don't exist on the python rewrite of `revdep-rebuild`; the call exited with rc=2 and the ELF scan was a no-op. Removed the `revdep-rebuild` block entirely; the exhaustive `verify-vdb.sh` plus the unchanged `emerge @preserved-rebuild` cover the same failure classes (mesa_clc-style SONAME-skew and ruby-style missing-files-vs-VDB) without depending on revdep-rebuild's flag idiosyncrasies.
- **`config/profiles/.../package.mask/00-binhost` — drop `=dev-build/cmake-4.3.1` mask.** Comment said "fails to build in two consecutive CI attempts (phase unknown)", which is exactly the SIGTERM-victim misclassification pattern fixed in PR #18 (F2). The mask was a bandaid for a CI bug that no longer exists.
- **`config/profiles/.../package.use/00-profile-defaults` — drop `media-video/pipewire -extra` and `media-sound/audacity -vamp -twolame`.** Both were added with "repeatedly failed in CI" / "reduce compile breakage surface" comments — the same SIGTERM-victim signature fixed in PR #18. The legitimate `-ffmpeg` cycle-break on pipewire (tracked in `config/workarounds.json`) is preserved; only the bandaid disables are removed. Restores the user's "max USE flags" preference for both packages.
- **`scripts/build.sh` — don't classify SIGTERM victims as failures.** When `--max-build-time` fires mid-package, Portage's signal handler writes `.die_hooks` for the in-flight ebuild, which `report_failed_atoms` then recorded as a real failure. Two consecutive resume attempts each unlucky-enough to catch a different package this way could falsely trip the "repeated failures" gate and abort a chain that had nothing actually wrong with it. The deadline wrapper now records the SIGTERM timestamp; markers with mtime in the timeout window are skipped.
- **`scripts/build.sh` — phase-extractor fallback.** When `temp/environment` doesn't yield `EBUILD_PHASE` (typical for interrupted ebuilds), parse `temp/build.log` for the canonical Portage line `failed (compile phase)`. Replaces the previous always-`unknown` fallback that obscured every interrupted-build report.
- **`scripts/build.sh` — resume-chain fix.** Sourcing `/etc/profile` after `etc-update` runs under `set -u`, so an unset variable in any `/etc/profile.d/*.sh` (observed: `DEBUGINFOD_URLS` in `debuginfod.sh`) aborted `build.sh` mid-cleanup and swallowed `return 42` from a timed-out emerge, turning it into exit 1 and disabling auto-resume. Now wrap the source in `set +u`/`set -u`.

### CI (tier 4)

- **`scripts/sync-stage3-tag.sh`** — one command to bump the pinned stage3 tag across every workflow (`--write <tag>`) and to verify no drift (`--check`). Replaces the "please edit three places by hand" ritual.
- **`lint.yml` `stage3-tag-drift` job** — runs on every PR touching workflows or scripts; catches partial stage3 tag edits before they reach main.
- **`build-packages.yml` tag-consistency step** — now calls `sync-stage3-tag.sh --check` instead of hand-rolled grep.
- **`check-stage3.yml`** — auto-filed update issue body now recommends the exact `sync-stage3-tag.sh --write <new-tag>` invocation.

### Documentation

- Added `docs/ARCHITECTURE.md` (CI internals: stage3 pinning, resume chain, coupled-cache invariant, VDB repair, workarounds subsystem).
- Added `docs/TROUBLESHOOTING.md` (mapping every `::error title=…` annotation to its cause and fix).
- Updated the README's repository structure section to list every current workflow and script.

## 2026-04 — CI quality pass (tier 1+2)

See [PR #11](https://github.com/naelolaiz/gentoo-binhost/pull/11).

### Reliability

- **Stage3 tag consistency check.** The build workflow now fails RED if `STAGE3_TAG` drifts from any `container.image` tag in the workflows. Previously the sync between three locations was maintained by comment.
- **`validate-config-changes.yml` pinned to the same stage3 tag as production.** PR validation now tests against the exact image downstream will use, instead of `:latest`.
- **Strict path regex in `accept-local-packages.yml`.** The previous depth-only check silently accepted too-deep submission paths.
- **`continue` job hardened.** 5-minute timeout (was inheriting the 360-minute default), replaced hand-rolled `curl + jq` with `gh workflow run`.

### New CI

- **`lint.yml`** — actionlint + shellcheck + `py_compile` on every PR touching workflows or scripts.

### Simplification

- Extracted shared logic from `build-packages.yml` and `build.sh` into dedicated scripts: `scripts/merge-pending-configs.sh`, `scripts/setup-binpkg-trust.sh`, `scripts/install-build-tools.sh`, `scripts/wipe-caches.py`. Net: `build-packages.yml` shrank ~155 lines, `build.sh` ~50. The extracted scripts are now shellcheck/pylint-verifiable and locally testable.
- Gentoo profile path (`default/linux/amd64/23.0/desktop/plasma`) is now a single workflow env var (`GENTOO_PROFILE`) instead of hardcoded in two places.
- `build.sh` gains `--gentoo-profile` as a required flag.
- Dropped the keyserver fallback in `build.sh`'s binpkg-trust setup. The CI path (getuto-based) is now the only supported path — it is strictly safer.

## 2026-04 — Earlier CI quality pass (#7)

- Data-driven workaround subsystem: `config/workarounds.json` + `scripts/check-workaround.sh` + weekly `check-workarounds.yml`.
- `BINHOST_PATH` consolidated as a single job-level env var in `publish-to-pages.yml`.
- Repository URLs in `index.html` switched to `${{ github.server_url }}/${{ github.repository }}` (no more hardcoded owner name).
- Added `--max-time 30` to every curl call in `check-stage3.yml`.
- Removed dead `publish-on-merge` placeholder and unused `helpers` step output.
- Normalized `actions/checkout` to `@v6` across all workflows.

## 2026-04 — Stage3 pinning (#6)

- Stage3 container is now pinned to a dated tag (was `:latest`). The tag is baked into every cache key; upgrading invalidates caches and forces a clean rebuild.
- New `check-stage3.yml` files an issue weekly when a newer stage3 tag is available (unless a build chain is active).
- Generalized the GLIBC ABI check in `verify-vdb.sh` to catch any library whose max `GLIBC_x.y` symbol version exceeds the running stage3's.

## 2026-04 — PipeWire restoration (#5)

- Restored latest PipeWire + zita-resampler tools while tightening the CI surface to reduce failure blast radius.

## Earlier

See git history for detail. Notable prior changes:

- Multi-phase resumable builds for tier-1 monster packages (qtwebengine, chromium, llvm) — **PR #28**
- Configure `PORTAGE_BINHOST` so CI reuses its own published binpkgs and the official Gentoo x86-64-v3 binhost — **PR #31**
- `libclc-22` slot conflict fix — **PR #23**
