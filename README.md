# Setup bunko

Install Bun and a checksum- and provenance-verified [bunko](https://github.com/sakajunquality/bunko) CLI on Linux and macOS GitHub Actions runners.

```yaml
permissions:
  contents: read

steps:
  - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7
  - uses: sakajunquality/setup-bunko@v0.3.0
    with:
      version: v0.13.0
  - run: bunko version
```

For immutable workflow dependencies, replace `v0.3.0` with its full commit SHA from the release page. Full version tags are protected against updates and deletion. There are no floating major-version tags.

## Following the latest stable CLI

```yaml
- uses: sakajunquality/setup-bunko@v0.3.0
  with:
    version: latest
```

`latest` is opt-in. The default stays pinned to v0.13.0 for reproducibility. GitHub's latest published stable release in `repository` is resolved once per installation; checksums and signed provenance are verified against that concrete tag before execution. The `version` output reports the concrete installed version. This follows GitHub's latest-release designation, not npm dist-tags or the numerically highest tag.

There is no persistent CLI cache. A missing/invalid latest release fails without falling back. `distribution-directory` requires an explicit version and cannot be combined with `latest`. If you set `source-commit`, it must match the resolved release. An automatically selected future CLI may require a newer `bun-version`; runtime compatibility is not bypassed. Pin the CLI version and Action commit for reproducible builds.

## Requirements

GitHub-hosted Ubuntu and macOS runners are tested with Bun 1.4.5 and 1.5.0. Windows is unsupported. Self-hosted runners need Bash, the prerequisites of [setup-bun](https://github.com/oven-sh/setup-bun), and a recent GitHub CLI (`gh`) supporting `gh attestation verify`. Network access to GitHub.com release assets, attestations, and Bun downloads is required. Release repositories hosted on GitHub Enterprise Server are not supported.

The default CLI supports Bun >=1.4.2 <1.6 and rejects Bun 1.3. To stay on Bun 1.3.13 or a later 1.3 patch, select `version: v0.12.13` together with `bun-version`; that combination is no longer covered by this repository's tests. CLI releases before v0.12.11 reject Bun 1.5. Older explicitly selected CLI versions have their own runtime requirements. Docker is not needed to install bunko; individual build features may have additional requirements.

## Inputs

| Input | Default | Purpose |
| --- | --- | --- |
| `version` | `v0.13.0` | Full CLI release version or `latest`, independent of this Action's version. |
| `bun-version` | `1.4.5` | Bun version installed by setup-bun. |
| `repository` | `sakajunquality/bunko` | Trusted GitHub.com repository hosting compatible release assets. |
| `token` | `${{ github.token }}` | Token with read access to release assets and attestations. |
| `verify-attestation` | `true` | Verify release provenance and version-tag identity before execution; requires `gh`. |
| `source-commit` | Empty | Optional full source commit digest to constrain provenance verification. Requires `verify-attestation: 'true'`. |
| `distribution-directory` | Empty | Local directory with `bunko.js`, `LICENSE`, `THIRD_PARTY_NOTICES.md`, and `SHA256SUMS`; also requires `PROVENANCE.jsonl` when attestation verification is enabled. |

Normal public-release installation uses `contents: read`. A custom private release repository may require a separate token scoped to that repository. Never put credentials directly in workflow files.

## Outputs

| Output | Meaning |
| --- | --- |
| `version` | Installed CLI version without the `v` prefix. |
| `bunko-path` | Absolute path to the executable wrapper. |

The Action adds `bunko` to `PATH` for subsequent steps. It installs into a temporary directory and does not configure a persistent CLI cache. A local distribution avoids release payload downloads; provenance verification may still need network access.

## Build an image

After setup, use the CLI or the [companion build Action](https://github.com/sakajunquality/bunko/tree/main/build):

```yaml
- uses: sakajunquality/setup-bunko@v0.3.0
  with:
    version: v0.13.0
- uses: sakajunquality/bunko/build@41942bf07fb0bca669a6f9a60adfaa6bf0b9954e # v0.13.0
  with:
    path: .
    push: 'false'
```

Registry authentication and publishing are separate steps. See the [bunko documentation](https://github.com/sakajunquality/bunko#readme) for image builds, caching, and registry configuration.

## Maintenance and releases

This composite Action forwards all inputs and outputs to the existing bunko installer, pinned to `41942bf07fb0bca669a6f9a60adfaa6bf0b9954e` (the v0.13.0 installer). It contains no duplicate installer implementation. Its release number is independent of the CLI. Action v0.3.0 defaults to CLI v0.13.0 and Bun 1.4.5. From this installer on, the `bunko` executable starts the CLI with `--no-env-file --config=/dev/null`, so a `bunfig.toml` or `.env` file in the working directory is not applied to the CLI process. Earlier immutable Action v0.2.1 still defaults to CLI v0.12.11, v0.2.0 to CLI v0.12.0 and Bun 1.4.2, and v0.1.1 to v0.8.0. Overriding `version` does not inherit a fixed source digest.

Updates must check input/output parity against the pinned upstream metadata and pass Linux/macOS consumer tests, including version overrides, PATH/outputs, local distributions, checksum rejection, and incorrect source identity rejection. Review the implementation pin, CLI default, README, and tests together. Publish a new full Action version after CI succeeds; do not move an existing release tag. This repository does not publish CLI, npm, or container artifacts.

Bug reports and feature requests are welcome in [Issues](https://github.com/sakajunquality/setup-bunko/issues). See [SECURITY.md](SECURITY.md) for private vulnerability reporting. Licensed under [MIT](LICENSE).
