# Local modifications — DSH Desktop 0.3.0-rc.2 compatibility snapshot

**Upstream official release:** `dsh-purge-community` **1.7.33** from
[`kingcharleslzy-ai/dsh-purge` release v1.7.33](https://github.com/kingcharleslzy-ai/dsh-purge/releases/tag/v1.7.33).

**This repository:** the same `1.7.33` package version plus **local compatibility hotfixes for DSH Desktop
0.3.0-rc.2**. It is a public, independently patched snapshot, not an official upstream release and not a
new upstream version number. It is derived from the MIT-licensed community fork
[`kingcharleslzy-ai/dsh-purge`](https://github.com/kingcharleslzy-ai/dsh-purge), which itself derives
from the original `dsh-purge` by 小杨 / YuJunZhiXue. The original `LICENSE`, `NOTICE.md`,
`CONTRIBUTORS.md` and attribution files are preserved. This snapshot is not an official upstream release.

Upstream issue context: <https://github.com/kingcharleslzy-ai/dsh-purge/issues/428>
(DSH 0.3.0-rc.2 × dsh-purge-community 1.7.33 compatibility report).

Upstream pull request with the same reviewed logic and regression tests:
<https://github.com/kingcharleslzy-ai/dsh-purge/pull/434>. It was **closed without merging** as
overlapping/superseded by upstream <https://github.com/kingcharleslzy-ai/dsh-purge/pull/440>, which
was merged into `master`. Maintainers noted that comparing only the adjacent `.unpacked` copy cannot
prove provenance for signed files changed after signing; upstream #440 instead uses the full digest
from the verified release package. The latest upstream release at the time of this note remains
v1.7.33 and does not include #440, so this repository is kept as a local compatibility snapshot.

## Changed files (vs. upstream 1.7.33 release archive)

The unified diff is also stored in [`rc2-hotfix.patch`](rc2-hotfix.patch). Only these two upstream
files differ from the 1.7.33 release archive:

1. `lib/core.js`
   - `sessionOwner()` previously redirected split `0.3` packages only when the manifest version was
     exactly `0.3.0-rc.1`.
   - Now it redirects any `0.3.0-rc.N` version (for example `0.3.0-rc.2`) to the sibling package,
     after checking that the owner package exists and has the expected `@deepseek-ai/<name>`.

2. `lib/extract-asar.js`
   - DSH 0.3.0-rc.2's `app.asar` header metadata for some `unpacked` native files is stale relative
     to the actual `app.asar.unpacked` files shipped by the official installer.
   - `verifyStagedAsar()` still verifies signed files and packed files under their original rules.
     Normal unpacked entries still require the header size + SHA-256; unpacked entries without
     declared integrity keep the original size-only rule.
   - Only when an unpacked entry's size or integrity hash does not match its header, it falls back to
     accepting the entry only when both the staged file and the official `${appAsar}.unpacked/<rel>`
     source are regular files with identical size and SHA-256. Otherwise the original error is kept:
     `SHA256 mismatch` for a same-size digest mismatch, or `unexpected entry type, size or link target`
     for a size mismatch. Missing, mismatched or modified files still fail.

## Verification notes

- Target host: DSH Desktop `0.3.0-rc.2`.
- `extractAsarToSide()` + `overlayAsarUnpacked()` + `verifyStagedAsar()` passed on the official archive.
- The staged tree was verified, then patched; an isolated test reported 48 `applied` + 10 `already`,
  0 failed. Optional/hooks/NA targets that are not installed or intentionally disabled are skipped.
- Only remaining drift was optional `#71 LIANGSHEN_IDENTITY_LINE` (user preset not installed).
- `selfcheck` may still report `qualified: false` because `0.3.0-rc.2` is not in upstream's
  `QUALIFIED_HOST_VERSIONS` list. This is a diagnostic label and does not block patch application.

## Not included in this hotfix

- The Windows handoff helper issue from upstream #428 is **not** patched here. The archive may still
  need to be moved aside while DSH is fully closed so that `resources/app` is loaded.
- The update TLS/system-CA workaround from upstream #428 is not included.
- Other fixes should continue to come from `kingcharleslzy-ai/dsh-purge` releases.

## Upstream attribution

- Community fork: `kingcharleslzy-ai/dsh-purge` — MIT License, copyright notices retained in `LICENSE`
  and `NOTICE.md`.
- Original project: YuJunZhiXue / 小杨 `dsh-purge` — original attribution retained.
- Modifications listed above are released under the same MIT License.
