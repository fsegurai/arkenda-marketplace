# Arkenda marketplace

The plugin registry of [Arkenda](https://github.com/fsegurai/arkenda). It holds the publishers' keys, the plugin
entries, every release package and the revocation list, and publishes them as a **signed catalog** on GitHub Pages:

`https://fsegurai.github.io/arkenda-marketplace/`

The app reads `v2/catalog.json` (falling back to `v1/catalog.json`) and `v1/revocations.json` from there, and only
trusts a document signed by a registry key it ships with.

## Layout

```
src/registry.json                  publishers (id, name, url?, keys) and revoked plugin versions
src/plugins/<id>/plugin.json       the catalog entry of one plugin and the publisher signature of each release
src/plugins/<id>/<version>/        the release package: arkenda-plugin.json, its entry file and the rest
tools/arkenda-registry.js          the registry tool, a minified bundle vendored from the Arkenda build (its header names the version)
.github/workflows/                 publish (main, on the GitHub mirror)
.github/ISSUE_TEMPLATE/            the Plugin submission form
pipelines/.ado/                    Azure Pipelines (kept in Azure Repos only): PR validation, the build that mirrors main to GitHub, and Import plugin
package.json                       ci:check, the unsigned build the Azure pipelines run
```

`site/` is the build output and is never committed.

### Example (documentation only, not shipped)

`src/registry.json`:

```json
{
  "publishers": [
    {
      "id": "acme",
      "name": "Acme Tools",
      "url": "https://acme.example",
      "keys": [{ "kid": "acme-2026-a", "publicKey": "<base64 Ed25519 public key>" }]
    }
  ],
  "revoked": [{ "id": "acme.word-count", "versions": "<1.0.2", "reason": "Leaks note titles", "severity": "high" }]
}
```

`src/plugins/acme.word-count/plugin.json`:

```json
{
  "id": "acme.word-count",
  "name": "Word count",
  "description": "Counts words in the open note.",
  "publisher": "acme",
  "categories": ["writing"],
  "repository": "https://github.com/acme/word-count",
  "releases": {
    "1.0.2": { "publisherSignature": { "kid": "acme-2026-a", "sig": "<base64, 64 bytes>" }, "changelog": "Fixes the leak." }
  }
}
```

with the package in `src/plugins/acme.word-count/1.0.2/` (`arkenda-plugin.json`, the bundle, ...). The folder name must
equal the plugin `id`. The exact fields are checked by the tool; see [CONTRIBUTING.md](CONTRIBUTING.md).

Authors make their key with `bun tools/arkenda-registry.js publisher-key --publisher <id>` and get the `publisherSignature`
of a release with `bun tools/arkenda-registry.js sign-release <package-folder> --plugin <id>`; neither is done by hand.

## How a release reaches the catalog

1. An author signs a release with the registry tool, hosts the package zip over https and submits the link through the
   [Plugin submission](https://github.com/fsegurai/arkenda-marketplace/issues/new?template=plugin-submission.yml) issue form
   (see [CONTRIBUTING.md](CONTRIBUTING.md)).
2. The maintainer reviews it and runs the Azure Pipelines **Import plugin** pipeline with the form's values. It runs the tool's
   `import` (https only, size cap and timeout, safe unpack, the app's package checks, the bundle's integrity and the publisher
   signature against `registry.json`), then `ci:check`, and opens an **Azure Repos pull request** with a copy of the package.
3. Approving that pull request is the gate. Merging it to `main` starts the build, which mirrors `main` here.
4. `publish` runs on `main`: `build` (dated by the CI clock, so `generatedAt` only grows), `sign` with the registry key
   from the secrets, then deploys `site/` to GitHub Pages. The site also serves the registry tool at
   `https://fsegurai.github.io/arkenda-marketplace/tools/arkenda-registry.js` (not signed, not part of the catalog).

`build` also writes the **community website** into `site/` (`index.html`, `es/`, one page per listing under `p/<id>/`,
`community.json`, `feed.json`), so it is deployed with the catalog at `https://fsegurai.github.io/arkenda-marketplace/`.
A release in `plugin.json` may add `"date": "YYYY-MM-DD"` beside its `publisherSignature`; only the site reads it (sorting and the
feed). Nothing else to configure: the site is never signed and is not part of the catalog.

## Where the source lives

The source of truth is Azure Repos (`ARK/Arkenda-Marketplace`). Its build pipeline
(`pipelines/.ado/build-pipeline.yml`) runs `ci:check` on `main` and mirrors the repository to this public GitHub
repository with its history filtered (`full-secure-history`: `pipelines/`, `odd/` and `coverage/` are purged from every
commit), whose `publish` workflow signs and deploys the catalog. The registry key never reaches Azure DevOps: it lives only in
the GitHub repository's secrets.

This repository is a **read-only mirror**: the history is rewritten on every mirror, so pull requests opened here are not merged.
Read the guides and get the tool here, and submit plugins through the Plugin submission issue form.

## One-time setup (maintainer)

1. Push this folder to `main` of the Azure Repos repository `ARK/Arkenda-Marketplace`, create the three pipelines from
   `pipelines/.ado/` (`pr-pipeline.yml` as the branch policy on `main`, `build-pipeline.yml` on `main`, and `import-pipeline.yml`, run by hand, whose permissions its header lists) and run the
   build once: its mirror creates the public GitHub repository `fsegurai/arkenda-marketplace`.
2. Generate the registry key in the Arkenda repository (`bun scripts/registry-keygen.ts`) and add two repository
   secrets (Settings > Secrets and variables > Actions): `ARKENDA_REGISTRY_SIGNING_KEY` (the private key) and
   `ARKENDA_REGISTRY_KID`.
3. Settings > Pages > Source: **GitHub Actions**.
4. Paste the public key line into `BUILT_IN_REGISTRY_KEYS` in the app (`projects/kit/angular/src/plugin-tokens.ts`) and
   ship an app release.
5. Refresh the vendored tool when the app's plugin rules change: in Arkenda run
   `bun scripts/registry-bundle.ts --out <this repo>/tools/arkenda-registry.js` and commit the result.

Note: an empty registry builds. The first publish serves an empty signed catalog and the revocation list, so the kill switch is reachable before any plugin is listed.

## License

The Marketplace (registry data, tool, website, catalog) is proprietary: see [LICENSE](LICENSE). Each listed plugin
keeps its author's own license.
