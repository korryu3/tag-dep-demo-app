# tag-dep-demo-app: Dependabot reproduction for git dependencies with a `#semver:` range

This branch reproduces a Dependabot issue with git dependencies declared with a `#semver:` range.

Each directory depends on [korryu3/tag-dep-demo-lib](https://github.com/korryu3/tag-dep-demo-lib) with the same range and locks `v1.0.0`:

```json
"tag-dep-demo-lib": "github:korryu3/tag-dep-demo-lib#semver:^1.0.0"
```

| Directory | Package manager |
| --- | --- |
| `npm/` | npm (`package-lock.json` v3) |
| `yarn-classic/` | yarn 1.22.22 |
| `yarn-berry/` | yarn 4.9.2 |
| `pnpm/` | pnpm 12.18.0 |

The library has three tags:

| Tag | Commit |
| --- | --- |
| `v1.0.0` | `53a80c3` (locked here) |
| `v1.0.1` | `e91381b` |
| `v1.0.2` | `91b3891` |

## Reproduce

Ignore `>= 1.0.2`, so the newest allowed version is `1.0.1`. With the Dependabot CLI:

```yaml
job:
  package-manager: npm_and_yarn
  allowed-updates:
    - dependency-name: tag-dep-demo-lib
  ignore-conditions:
    - dependency-name: tag-dep-demo-lib
      version-requirement: ">= 1.0.2"
  requirements-update-strategy: bump_versions
  source:
    provider: github
    repo: korryu3/tag-dep-demo-app
    branch: dependabot-semver-repro
    directory: /npm   # or /yarn-classic, /yarn-berry, /pnpm
```

```sh
dependabot update -f job.yaml
```

**Expected:** the PR bumps `tag-dep-demo-lib` from 1.0.0 to 1.0.1, and the lockfile locks `e91381b` (`v1.0.1`).

**Actual:** the PR title says 1.0.1, but the lockfile locks `91b3891` (`v1.0.2`), which the ignore condition excludes.

With `requirements-update-strategy: lockfile_only`, Dependabot does not update the dependency at all ("No update possible"), even though `v1.0.1` is inside the range.
