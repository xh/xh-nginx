# xh-nginx

Base nginx Docker image for Hoist apps. The README covers the variants, tags, CI and support policy.
Read it before you change a workflow or the Dockerfile.

## Releases

Releases are routine. We take upstream nginx and OS package updates as they ship, so each release
should be small and look like the one before it.

- A "Release due" issue from the Check nginx workflow is the cue to release. Follow its steps as
  written. It includes the CHANGELOG section to add.
- Use the next patch version when a release only picks up upstream updates: a newer nginx patch or
  OS packages. Use the next minor version when it moves to a new nginx major.minor line, or when
  `## next` in the CHANGELOG lists changes of our own.
- Merge `develop` to `master` as a fast-forward.

## CHANGELOG

- Keep entries short. Use one bullet per change, wrapped at 100 columns.
- Start each release section with the nginx tags line, as in the issue's suggested section.
- Don't list OS packages. Upstream images often update many packages, and most don't matter to
  nginx. Listing them would swamp the CHANGELOG. The issue and the image SBOMs hold the details.
- Rarely, name a package whose update matters to nginx itself, such as OpenSSL, PCRE2 or zlib.
  Keep it to one short clause.
- `## next` holds unreleased changes on `develop`. Its `next` tags line stays at the top across
  releases.
