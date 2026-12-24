# warmstash/cache

Fast copy-on-write remote caching for GitHub Actions (`node20`). Keep `runs-on: ubuntu-latest`, skip slow tarball unpacks, and avoid GitHub's 10 GB per-repo cache eviction ceiling.

## Quickstart (2 lines, zero secrets)

```yaml
permissions:
  contents: read
  id-token: write

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: warmstash/cache@v1
```

Or open a safe draft benchmark PR on an isolated branch in one command:

```bash
npx @warmstash/init --benchmark-pr
```

## Auto-Detected Ecosystems

Zero-config mode detects lockfiles and toolchain markers automatically (or accepts explicit `cache:`, `detect:`, `path:`, and `key:` inputs):

- **JavaScript / TypeScript:** `pnpm`, `npm`, `yarn`, `bun`
- **Systems:** `rust` (`Cargo.lock`, `target/`, `~/.cargo`), `go`, `cmake`/`ccache`
- **Python:** `uv`, `poetry`, `pip`
- **JVM & Polyglot:** `gradle`, `maven`, `ruby`/Bundler, and explicit custom paths

## Job Step Summary

On every run, `warmstash/cache@v1` appends a compact Zürich Timetable card to `$GITHUB_STEP_SUMMARY` with real daemon-measured timings and commit sizes (disable anytime with `write-summary: false`):

### WarmStash Cache · Warm hit (`rust`)

| Phase | Status | Time | Details |
| :--- | :--- | ---: | :--- |
| **Restore** | `exact-hit` (composefs) | **0.41s** | `rust-linux-x64-9a1c…` · `target`, `~/.cargo/registry/src` |
| **Save** | `delta-saved` (epoch `14`) | 1.12s | `23` dirty files · `18.4 MB` delta |

<sub>Keyless OIDC (`0` secrets) · Fail-open · [warmstash.com](https://warmstash.com?utm_source=gha_summary)</sub>

## Safety & Trust Guarantees

| Guarantee | Behavior |
| :--- | :--- |
| **Keyless OIDC** | Short-lived GitHub OIDC tokens (`id-token: write`). Zero API keys in repository secrets. |
| **Fail-open default** | `fail-on-cache-miss: false`. Cache misses, fork PRs, or network hiccups never block CI. |
| **Fork-PR isolation** | Pull requests cannot overwrite default-branch caches; external forks skip cleanly without OIDC tokens. |
| **Secret exclusion** | `.env*`, SSH keys, TLS private keys, and cloud credentials are excluded before upload. |
| **1-commit revert** | No lockfile edits or custom runner images. Remove the 2-line step or run `git revert` to roll back. |

## Key Inputs

| Input | Default | Description |
| :--- | :--- | :--- |
| `cache` | `""` | Explicit framework presets (e.g., `rust, pnpm`, `go`) |
| `detect` | `true` | Auto-detect frameworks when `path`, `key`, `cache`, and `layers` are omitted |
| `path` / `key` | auto | Explicit cache directories and primary key |
| `restore-keys` | `""` | Ordered prefix fallback keys |
| `slot` | `""` | Rolling branch slot identifier for continuous cache lines |
| `readonly` | `false` | Restore/mount only without committing deltas |
| `fail-on-cache-miss` | `false` | Fail the step on primary key miss |
| `split-readonly-deps` | `false` | Split immutable dependencies into a read-only layer |
| `encryption-key` | `""` | Optional client-side E2EE key (or `WARMSTASH_ENCRYPTION_KEY`); comma-separated for rotation |
| `write-summary` | `true` | Append compact cache timetable card to `$GITHUB_STEP_SUMMARY` |

## End-to-End Encryption (Opt-In)

Generate a 32-byte key (`openssl rand -hex 32`), store it as a repository secret (`WARMSTASH_ENCRYPTION_KEY`), and pass it via `encryption-key`:

```yaml
- uses: warmstash/cache@v1
  with:
    encryption-key: ${{ secrets.WARMSTASH_ENCRYPTION_KEY }}
```

All cache payloads, manifests, access traces, seek tables, and pack frames are compressed and AES-256-GCM encrypted on the runner before upload. To rotate keys without dropping caches, pass `new_key,old_key` (new writes use `new_key`; both decrypt).

## Key Outputs

| Output | Description |
| :--- | :--- |
| `cache-hit` | `true` when an exact match was mounted for the primary key |
| `exact-match` | `true` when the restored key matches the primary key exactly |
| `restored-key` | Actual key restored (exact or prefix match) |
| `cache-primary-key` | Primary cache key used or computed |
| `detected-modes` | Comma-separated active framework preset names |
| `layers-result` | JSON array of per-layer outcomes when using `layers` |

## Opt-In README Badge

```markdown
[![WarmStash warm CI](https://warmstash.com/badges/warm-ci.svg)](https://warmstash.com)
```

See [https://warmstash.com](https://warmstash.com) for documentation, verified benchmarks, and onboarding details.

## License

Proprietary — provided **as-is** solely for running WarmStash workflows. Copying, modifying, redistributing, or reverse engineering is prohibited. See [LICENSE](LICENSE).
