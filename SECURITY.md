# Security

## A malicious or unsafe plugin

Do not open a public issue. Report it privately through GitHub's "Report a vulnerability" (Security tab of this
repository), with the plugin id, version and what it does. The maintainer will revoke the version (`revoked` in
`src/registry.json`) and publish a new signed revocation list.

## A leaked key

- **Registry key**: report privately at once. The maintainer rotates the key (new key in the app, new secrets here); devices
  that have not updated the app keep trusting the old key until they do.
- **Publisher key**: tell the maintainer privately. The key is removed from `registry.json`, its releases are
  re-signed with a new key or revoked.

Never paste a private key into an issue, pull request or log.
