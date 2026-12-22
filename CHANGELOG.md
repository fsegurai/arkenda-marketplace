# Changelog

All notable changes to the Arkenda Marketplace are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.0.0] - 2026-12-22

### Added

- The registry: a catalog (`v2/catalog.json`, with `v1/catalog.json` for older clients) and a revocation list
  (`v1/revocations.json`), both signed with the registry key that Arkenda 1.0 trusts.
- The community site, in English, Spanish and Portuguese: search, filters by kind, family and permissions, a page per
  listing with its permissions and changelog, and a feed. Its header, colours and type match the Arkenda site.
- Submission by link: an author signs a release, hosts the zip over https and submits it with the *Plugin submission*
  issue form; the *Import plugin* pipeline checks the package, its integrity and the publisher signature, and opens a
  pull request that is the human review gate.
- The registry tool for authors, served at `tools/arkenda-registry.js` (check, publisher key, sign a release).
- The first-party plugins from `fsegurai/arkenda-plugins`: a theme pack, a snippet pack, Table extras and On this day.

[1.0.0]: https://github.com/fsegurai/arkenda-marketplace/releases/tag/v1.0.0
