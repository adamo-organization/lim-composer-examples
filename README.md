# lim-composer-examples

Composer test fixtures for the LIM SCA (dependency) extractor.

Point the LIM SCA scan at this repo (or clone a specific subfolder into a
scan target) to exercise:

- **`VersionResolution`** classification — [LIM-41035](https://apiiro.atlassian.net/browse/LIM-41035),
  landed in [apiiro/lim#46131](https://github.com/apiiro/lim/pull/46131).
  Values: `LockFile`, `Dynamic`, `Manifest`.
- **`FetchedFrom`** classification — [LIM-40679](https://apiiro.atlassian.net/browse/LIM-40679),
  landed in [apiiro/lim#46060](https://github.com/apiiro/lim/pull/46060).
  Values: `PublicRegistry`, `RemoteUrl`, `Vcs`, `Local`, `Unknown`.

## Layout

Each subfolder is an independent Composer project. They're structured so
LIM's `ComposerManifestClustersProvider` picks each one up as its own
cluster.

| Folder | Files | `VersionResolution` expected | Notes |
|---|---|---|---|
| [`01-committed-lockfile/`](./01-committed-lockfile) | `composer.json` + `composer.lock` | `LockFile` (analyzer) + `Manifest` (collector) | Committed lock; analyzer stamps `LockFile` with a reference to `composer.lock`. Also exercises **every** `FetchedFrom` value (see per-package breakdown below). |
| [`02-manifest-only/`](./02-manifest-only) | `composer.json` only | `Dynamic` (analyzer) + `Manifest` (collector) | No committed lock. LIM runs `composer install --no-scripts --ignore-platform-reqs` on the fly; the generated lock is not a repo artifact, so `VersionResolutionReference` is `null`. |

## `FetchedFrom` coverage in `01-committed-lockfile/composer.lock`

The lock file's packages are constructed so each one triggers a specific
`FetchedFromSource` classification. The classifier uses `dist` when present,
else falls back to `source` (`FetchedFromClassifier.cs` +
`ComposerManifestAnalyzer.BuildFetchedFromSourceUrl`):

| Package | Provenance in lock | Expected `FetchedFromSource` | Expected `FetchedFromSourceUrl` |
|---|---|---|---|
| `apiiro-examples/pub-packagist` | `dist.url` host = `repo.packagist.org` | `PublicRegistry` | `https://repo.packagist.org/dists/apiiro-examples/pub-packagist/aaa.zip` |
| `apiiro-examples/pub-github-zipball` | `dist.url` host = `api.github.com` | `PublicRegistry` | `https://api.github.com/repos/apiiro-examples/pub-github-zipball/zipball/bbb` |
| `apiiro-examples/pub-github-codeload` | `dist.url` host = `codeload.github.com` | `PublicRegistry` | `https://codeload.github.com/apiiro-examples/pub-github-codeload/zip/ccc` |
| `apiiro-examples/remote-nexus` | `dist.url` host = `nexus.example.com` (unrecognized) | `RemoteUrl` | `https://nexus.example.com/repository/composer/remote-nexus.zip` |
| `apiiro-examples/vcs-git` | no `dist`; `source.type=git` | `Vcs` | `git+https://github.com/apiiro-examples/vcs-git.git` |
| `apiiro-examples/local-path` | `dist.type=path` | `Local` | `file:../local/local-path` |
| `apiiro-examples/no-source` | no `dist`, no `source` | `Unknown` | `null` |

## `VersionResolution` coverage summary

Together the two folders exercise the three `VersionResolution` states
Composer actually emits (`Binary` and `Inferred` don't apply to Composer):

| State | Where |
|---|---|
| `LockFile` + reference | Analyzer output on `01-committed-lockfile/composer.lock` |
| `Dynamic` + null reference | Analyzer output on `02-manifest-only/composer.json` |
| `Manifest` + reference to `composer.json` | Static collector output on either folder's `composer.json` |
| `Unknown` | Nodes with `IsUnresolvedDependency=true` or empty `PackageVersion` (skipped by `StampVersionResolution`) — the manifest-only folder produces some when a require is not resolvable via the generated lock |
