# Submitting a plugin

Read the [plugin guide](https://github.com/fsegurai/arkenda) (Publishing, Signing and the review checklist) first.

You do not open a pull request. You sign a release, host the package over https and submit the **link** through the
repository's [Plugin submission](https://github.com/fsegurai/arkenda-marketplace/issues/new?template=plugin-submission.yml)
issue form. A maintainer reviews it and runs an import that copies the package into the registry through a pull request
they approve; the catalog then lists it. Pull requests opened on GitHub are not merged: this repository is a read-only
mirror of the maintainers' own.

Submitting a plugin accepts section 5 of the [LICENSE](LICENSE): your plugin keeps its own license, and you let the
Marketplace host, sign, list and, when needed, revoke it.

## 0. Get the tool

```sh
curl -fsSLO https://fsegurai.github.io/arkenda-marketplace/tools/arkenda-registry.js
bun arkenda-registry.js --help
```

The same file is in this repository as `tools/arkenda-registry.js`. It runs with [Bun](https://bun.sh).

## 1. Check your package

Build your package, then:

```sh
bun arkenda-registry.js check path/to/package-folder
```

It must pass with no error. The package is a folder with `arkenda-plugin.json`, its entry file and its assets.

## 2. Publisher key (first submission only)

Generate an Ed25519 key pair you keep private:

```sh
bun arkenda-registry.js publisher-key --publisher your-id --name "Your Name" --out ~/.arkenda-keys
```

It prints the publisher entry, which you paste into the form (public data only), and the private key, which you keep in a
password manager or a CI secret. **Never put the private key in an issue, a pull request, a chat or a log.** To rotate, make
a new key and ask in a new submission for the old one to get a `notAfter`.

## 3. Sign the release

```sh
ARKENDA_PUBLISHER_SIGNING_KEY=… ARKENDA_PUBLISHER_KID=… \
  bun arkenda-registry.js sign-release path/to/package-folder --plugin <id>
```

The tool checks the package as in step 1, builds the release statement the app verifies, signs it, verifies the result and
prints `{ "kid": "…", "sig": "…" }`. That is the `publisherSignature` of the form. See Signing in the plugin guide for what is
signed.

## 4. Host the package

Zip the package folder (`arkenda-plugin.json` at the root, at most 5 MiB and 64 files) and serve the zip over **https** from a
public host name (a release asset, your site, a bucket). Redirects are followed only to https. Keep it online until the
maintainer has imported it: the import takes a copy, and the marketplace serves its own copy afterwards.

## 5. Submit the link

Fill in the [Plugin submission](https://github.com/fsegurai/arkenda-marketplace/issues/new?template=plugin-submission.yml)
form: the package URL, the plugin id and version, the `publisherSignature`, for a new publisher its entry, for a new plugin its
entry (`id`, `name`, `description`, `publisher`, `categories`, `repository`, optionally `author` and `homepage`), a changelog if
you like, and the box accepting section 5 of the LICENSE.

## What happens next

The maintainer runs the import: it downloads the zip (https only, 5 MiB cap, 30 s limit), unpacks it safely, runs the same
checks as `check`, verifies the bundle's integrity and your signature against the keys of your publisher, and refuses an id or
version that already exists or an id of another publisher. If it passes, a pull request in the maintainers' repository
shows what was imported; approving it lists the plugin.

## What reviewers look at

The review checklist of the plugin guide: the package passes the install checks; `publisher`, `version`, `apiVersion`,
`permissions` and `integrity` match; the source at `repository` builds to the same bundle bytes; no `eval`, remote
code or obfuscation; every host in `network.hosts` is the plugin's own service or a well-known API it names; each
permission has a stated reason.

## Revocation

To pull a version, open an issue in this repository or, for something urgent, a private report as in
[SECURITY.md](SECURITY.md). Name the plugin, the versions (`*` or a range), the reason and a severity (`low`, `medium`, `high`,
`critical`). Authors may request revocation of their own releases; the registry maintainer may revoke any release. Devices
disable a revoked version after their next verified refresh.
