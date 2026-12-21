# Changelog

Note that the `next` and `next-brotli` tags are mutable and are rebuilt regularly with any updates
to this project and on a weekly schedule (to pick up ongoing updates to the upstream `nginx` and
`fholzer/nginx-brotli` source images).

Versioned builds are immutable and have locked in a given set of defaults from this project as well
as the latest nginx version at the time of the build (recorded in the log entries below).

The `*-brotli` tags publish a variant built on `fholzer/nginx-brotli` to enable Brotli compression
alongside gzip. Prior to the unification on `develop`, this variant lived on its own `brotli` branch
with a separate `1.x-brotli` version line — see entries below.

## next - under development

* nginx `1.31` tags (`next`, `next-brotli`)

## 3.5.5 - 2026-12-21

* nginx `1.31.11` tags (`3.5.5`, `latest`, `3.5.5-brotli`, `latest-brotli`).
* Rebuilt on the latest upstream base images, with OS package updates in both images.

## 3.5.4 - 2026-12-14

* nginx `1.31.11` tags (`3.5.4`, `latest`, `3.5.4-brotli`, `latest-brotli`), up from `1.31.10`,
  with 6 nginx security fixes.
* Rebuilt on the latest upstream base images.

## 3.5.3 - 2026-12-09

* nginx `1.31.10` tags (`3.5.3`, `latest`, `3.5.3-brotli`, `latest-brotli`).
* Rebuilt on the latest upstream base images, with OS package updates in the brotli image,
  including OpenSSL `3.5.10`.

## 3.5.2 - 2026-11-30

* nginx `1.31.10` tags (`3.5.2`, `latest`, `3.5.2-brotli`, `latest-brotli`).
* Rebuilt on the latest upstream base images, with OS package updates in the brotli image.

## 3.5.1 - 2026-11-24

* nginx `1.31.10` tags (`3.5.1`, `latest`, `3.5.1-brotli`, `latest-brotli`), with 1 nginx security
  fix (CVE-2026-132779).
* Rebuilt on the latest upstream base images. The standard image picks up the Debian zlib security
  update (DSA-6613).

## 3.5.0 - 2026-11-18

* nginx `1.31.9` tags (`3.5.0`, `latest`, `3.5.0-brotli`, `latest-brotli`).
* Published images now carry SBOM and build provenance attestations. Each tag on Docker Hub lists
  an extra `unknown/unknown` entry, which holds the attestations. See the README to view them.
* The brotli variant now installs the shared `xh.conf` with a small brotli-only `xh-brotli.conf`
  appended, replacing a full copy of `xh.conf` that had to be kept in sync by hand. The installed
  file is still `xh.conf`, and the effective nginx config is unchanged.
* Merged `Dockerfile-brotli` into `Dockerfile` as a second build target. The pinned nginx version
  now lives in one place, the `NGINX_VERSION` default at the top of the `Dockerfile`. No change to
  the published images. Local builds of the brotli variant now use `--target brotli`.

## 3.4.0 - 2026-11-18

* nginx `1.31.9` tags (`3.4.0`, `latest`, `3.4.0-brotli`, `latest-brotli`).
* No config changes. This release picks up 16 nginx security fixes from `1.31.6`, `1.31.7`, and
  `1.31.9`, including use-after-free and buffer overflow fixes in HTTP/2, HTTP/3, and SSL request
  body handling. See the [nginx CHANGES](https://nginx.org/en/CHANGES) for details.
* Also picks up current Debian and Alpine package updates from the upstream base images, which
  clear most fixable OS-level CVEs reported by Docker Scout against `3.3.0`.
* Added a support policy to the README. Only the latest release gets updates, so apps pinned to an
  older tag should move to each new release as it ships.

## 3.3.0 - 2026-08-27

* nginx `1.31.3` tags (`3.3.0`, `latest`, `3.3.0-brotli`, `latest-brotli`).
* Set `gzip_vary on` in both variants, so that compressed responses carry a `Vary: Accept-Encoding`
  header. Without it, a shared cache in front of nginx could store a compressed response and later
  serve it to a client that had not advertised support for that encoding. Note this one directive
  covers gzip and brotli alike - `ngx_brotli` provides no `brotli_vary` equivalent.
* Dropped the redundant `text/html` entry from `charset_types` in both variants. nginx always
  includes that type itself, so listing it logged a `duplicate MIME type` warning on every
  container start. No change in behavior - `text/html` responses are still charset-tagged.
* Added JS source map (`.map`) support to both variants. nginx's stock `mime.types` has no entry
  for the extension, so maps were served as `application/octet-stream` - which is both the wrong
  type and, because it is not in the gzip/brotli type lists, entirely uncompressed. They are now
  mapped to `application/json` via an additive `types` block, so they compress like any other
  JSON payload.
* Source maps are now cached indefinitely. Maps are content-hashed alongside the bundle they
  describe, but previously fell through the `$expires` content-type map and were served with no
  `Cache-Control` at all. `$expires` now also keys off the request URI to give `.map` requests a
  `max` bucket. Note this is deliberately *not* done by giving `application/json` a bucket, which
  would also pin the unhashed PWA manifests Hoist apps emit; and the rule is scoped to responses
  served from disk, so a proxied API path ending in `.map` is unaffected.

  Apps carrying a local `location ~ \.map$` block in their own `app.conf` to work around the above
  can drop it once on this release.

## 3.2.0 - 2026-07-27

* nginx `1.31.2` tags (`3.2.0`, `latest`, `3.2.0-brotli`, `latest-brotli`).
* Added `text/plain` and `application/x-ndjson` to the compressible MIME types for both gzip and brotli. Notably this
  ensures that NDJSON responses streamed by Hoist (e.g. via `renderNdjson`) are compressed.
* Fixed gzip in the `-brotli` variant, where it had been enabled but left on nginx defaults - i.e. `gzip_proxied off`
  and `gzip_types text/html` - and so was in practice compressing nothing proxied back from the app server. Clients
  that do not advertise `br` (and pre-compression negotiation in general) now get the same gzip behavior as the
  standard variant. The gzip tuning + type list and the matching `brotli_types` list are now set together in the
  brotli variant's `xh.conf` to keep the two compressors in sync.

## 3.1.0 - 2026-07-06
* nginx `1.31.0` tags (`3.1.0`, `latest`, `3.1.0-brotli`, `latest-brotli`).

## 3.0.0 - 2026-05-11

* nginx `1.30.0` tags (`3.0.0`, `latest`, `3.0.0-brotli`, `latest-brotli`).
* Updated cache control header value for `$expires` var to `no-cache, no-store, must-revalidate` when serving HTML
  content (notably `index.html` app entry-points). Behavior should be same as prior use of `epoch`, although potentially
  more reliable with this syntax.
* Raised `gzip_comp_level` from 2 to 4, for enhanced compression of larger JSON payloads.

### 💥 Breaking Changes
* The brotli variant is no longer published from a separate `brotli` branch with its own `1.x-brotli` version line. The
  brotli image is now built from `develop` alongside the default image and shares the unified xh-nginx version and xh 
  tag release version. Apps pulling `1.1.0-brotli` should switch to `3.0.0-brotli` (or stay on `latest-brotli`, which 
  now floats to the unified release line). Legacy `1.x-brotli` tags remain on Docker Hub but will no longer be updated.

## 1.1.0-brotli / latest-brotli - 2026-05-07

* nginx `1.30.0`

## 2.4.0 / latest - 2024-10-14

* nginx `1.27.2`
* Set `client_max_body_size 100m` - match increased cap on client POST sizes from `xh-tomcat`.

## 1.0.0-brotli - 2024-10-14

* Initial versioned release of the Brotli-enabled image.
* nginx `1.26.2`

## 2.3.0 - 2023-06-16

* nginx `1.24.0`
* Remove install of dnsutils, procps, and vim. These packages increased the size of the image and can introduce security
  vulnerabilities, and it is unclear if they were ever useful in an interactive shell session. Please let XH know if you
  were relying on these for any purpose.

## 2.2.0 - 2023-05-23

* nginx `1.23.4`

## v2.1.0 - 2022-01-14

* Ensure UTF8 charset spec'd in header, including for CSS files.
  See [xh-nginx/9](https://github.com/xh/xh-nginx/issues/9) - intermittent rendering issue with
  icons.
* nginx `1.21.5`

## v2.0.0

* Generate and pass through to proxied calls a `Jespa-Connection-Id` header, based on the source IP
  address. This is required for apps using the Jespa library for NTLMv2 SSO to properly track
  per-client state across a multistep auth handshake.
* Increase proxy timeouts to five minutes to support longer-running calls to back-end APIs.
* Increase `client_max_body_size` to `20m` to support larger POSTs, notably big grid exports.
* Add basic useragent parsing to set `$is_mobile` and `$is_desktop` variables for use within
  app-level directives (e.g. redirecting from / to the correct platform-specific entry URI).
* Set `proxy_cookie_path` directive to `Secure` but also allow cross-site access.
* nginx `1.21.0`

## v1.0.0

* Initial versioned release of the base image.
* nginx `1.19.5`
