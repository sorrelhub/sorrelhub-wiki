---
title: Versioning
---

# Versioning

```txt
Generation.Major.Minor.Patch-Release
```

Short form: `G.M.m.p-release`.

## What Each Part Means

- `Generation`: major project generation (for example: `1` initial base, `2` full reboot, `3` new architecture). Does not change for UI tweaks.
- `Major`: breaking changes or core rewrites.
- `Minor`: new features without breaking compatibility.
- `Patch`: bugfixes, security patches, and small tweaks.

`Release` labels: `dev`, `pre-alpha`, `alpha`, `beta`, `rc.1`, `stable`, `hotfix`.

Format example: `3.1.2.1-hotfix`.

## Resets & Closure (16.06.2026 / 21.10.2026)

The `NextGen` era barely used this versioning scheme (it only appeared toward the end). After `16.06.2026 16:00 Yekaterinburg (GMT+5)`, the main `Sorrel Hub` line (site, infrastructure, new branch) started numbering from zero.

As of `21.10.2026`, all `Sorrel Hub` versions themselves are also reset to zero due to the project's closure.

Existing products, open-source scripts, and standalone repositories did not disappear or reset either after the `16.06.2026` reset or after the public closure of `Sorrel Hub` (`21.10.2026`): they kept their own history and independent version numbers under this same scheme.
