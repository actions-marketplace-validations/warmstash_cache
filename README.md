# warmstash/cache

Fast remote caching for GitHub Actions (`node20`).

## Usage

```yaml
permissions:
  contents: read
  id-token: write

steps:
  - uses: actions/checkout@v4
  - uses: warmstash/cache@v1
```

Zero-config mode automatically detects supported ecosystems (Rust, Go, Node/pnpm/yarn/npm, Python/uv/pip) or accepts explicit `path` and `key` inputs.

See [https://warmstash.com](https://warmstash.com) for documentation and onboarding details.

## License

Proprietary — provided **as-is** solely for running WarmStash workflows. Copying, modifying, redistributing, or reverse engineering is prohibited. See [LICENSE](LICENSE).
