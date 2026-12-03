# Security policy

## Reporting a vulnerability

Report privately, not in a public issue. Use
[GitHub private vulnerability reporting](https://github.com/LotusWebAgency/php/security/advisories/new)
on this repository.

Useful in a report: the tag or digest, the CVE or a reproduction, and what an attacker gets. If you
have a fix, a pull request is welcome, but send the report first.

## Response targets

Business days, Asia/Bangkok.

| Stage | Target |
|---|---|
| Acknowledgement | 2 business days |
| Triage and severity call | 5 business days |
| Published fix: fixable CRITICAL or HIGH | 7 days from triage |
| Published fix: everything else | the next weekly rebuild |

Fixes ship as a rebuild of the current tags, so `docker pull` is the upgrade path. Tag lifecycle and
rebuild cadence: [SUPPORT.md](SUPPORT.md).

## What is automated

Every build (pull request, push to `develop`, merge to `main`, weekly rebuild) runs a Trivy scan and
fails on any fixable CRITICAL or HIGH finding before an image can be published.

The gate scans every flavor for fixable CRITICAL and HIGH findings and reports none. The accepted
findings are node-tar 7.5.22 in `cli-builder`, which both its npm and the npm inside semantic-release
bundle: nineteen HIGH CVEs, CVE-2026-140230, CVE-2026-140231 and CVE-2026-140234 to
CVE-2026-140252 except CVE-2026-140237 and CVE-2026-140243. They are fixed in tar 8.0.0 and later (CVE-2026-140242 also in 7.5.24), but no npm
release bundles tar 8 yet; see [Accepted findings](#accepted-findings). They are suppressed through
the `.trivyignore` generated from `vex/php.openvex.json`, so a scan without that file shows them.

Trivy cannot see what is outside the apk database. Libraries built from source and linked statically
or kept under `/opt` are tracked by hand through the pins in `deps/versions.lock`:

- ImageMagick (with the libheif, libde265 and dav1d it links statically) in every
  image.
- OpenSSL 1.1.1w (static, with a private openssldir `/etc/ssl/openssl-1.1`), ICU 67.1 or 70.1,
  libxml2 2.9.14 and libxslt 1.1.35 in the 7.0-8.0 images, and curl on 7.0-7.2. libxml2 and libxslt
  are Debian trixie's source packages with Debian's security patches applied.
- `mariadb-dump`, `mariadb-admin` and `mariadb-check`, copied from the MariaDB server package in a
  build stage and so not in the image's apk database.

PHP 8.1 to 8.5 use Wolfi's system OpenSSL 4, which `apk upgrade` updates with the rest of the base.

`fpm-slim` and `cli-slim` have no `apk`, curl, procps, zip, zstd, PostgreSQL client or MariaDB client
tools, no native executable outside a short keep list (bash, tini, unzip, bzip2, xz) and only a short
allowlist of busybox applets (see
[Slim flavors](README.md#slim-flavors)). That reduces the native tooling reachable through
`proc_open`; it is not a sandbox, because PHP still has curl, sockets, ftp, pcntl and posix compiled
in, and `busybox <applet>` still runs a pruned applet. Their apk database and `/etc/os-release`
stay, so the Trivy gate scans them like any other flavor. A library copied into a slim image from
another stage is outside that database and Trivy does not see it.

The base image, `cgr.dev/chainguard/wolfi-base`, is pinned by digest. CI verifies that digest's
Chainguard cosign signature before any job builds on it. Packages come from `packages.wolfi.dev/os`
only, and every image carries `org.opencontainers.image.base.name` and
`org.opencontainers.image.base.digest` labels.

Only `main` publishes. A release is built, tested, signed and attested in a GHCR staging repository,
then each multi-arch list is copied to Docker Hub with its signatures and attestations and tagged
there. A release copies a `develop` run's images into the staging repository by digest instead of
rebuilding them only when all of this holds, and rebuilds on any doubt: the merge commit's tree is
identical to the tested `develop` commit's tree; the `ci` run of that commit, in its latest attempt,
succeeded as a whole and built every image itself (a run that reused older images does not qualify);
the `extended` run that the completion of exactly that `ci` run and attempt started (event
`workflow_run`, run from `main`'s copy of the workflow, titled with the commit and the attempt)
succeeded on the commit's own tree, so a dispatch of the suites from any branch or a status posted by
another workflow counts for nothing; that run pulled every image it tested by the digest recorded in
that `ci` run's release candidate, and failed a leg whose platform digest differed, so what the suites
tested is what is copied (a dispatch or a push of the suites pulls by mutable tag and never qualifies);
no develop `ci` run of the commit, of any event, was created after the run that qualified (a rebuild of
the commit re-points its dev tags and invalidates the earlier run, and the dev tags of a commit are
otherwise never moved to another digest); if GitHub's API cannot be read after three attempts, the
release rebuilds; the images' inputs hash and the sha256 of `ci.yml` equal the
release's; every image is at most seven days old when the decision is made and again in each leg that
copies; and the repository variable `RELEASE_HOLD` is empty. Every copied image is scanned again with
the day's vulnerability database before it is signed. The signatures and the signing identity are the
release's own, the provenance and test results name the `develop` commit. `develop` builds push every image by digest, unsigned, to a GHCR package (`php/dev`), test it from there, and tag only the ones that pass; untagged leftovers are pruned. Two jobs use the
Docker Hub credentials, the promotion and the description sync. Both run on `main` only, in the
`release` deployment environment, which holds the Docker Hub secrets and only `main` may deploy to.

Published digests carry an SBOM, max-mode SLSA provenance, a keyless Cosign signature, signed test
results, and OpenVEX statements where an accepted finding applies. Verify what you pulled:

```sh
cosign verify \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity 'https://github.com/LotusWebAgency/php/.github/workflows/ci.yml@refs/heads/main' \
  lotuswebagency/php:8.5-fpm
```

Use cosign 3. The commands for the test-result and OpenVEX attestations, and notes on where the
signatures are created, are in [README.md](README.md#verifying-images).

## Accepted findings

Findings that are accepted rather than fixed (no upstream fix, or not reachable in the image) are
recorded in [`vex/php.openvex.json`](vex/php.openvex.json), the single source of truth. Each has a
reason, the affected package as a purl, and a `review-by: YYYY-MM-DD` date in its `status_notes`.
`.trivyignore` is generated from that file (`python3 ci/vex.py trivyignore --write`), and each line
expires on the review date. From that date the Trivy gate fails the build on the finding again and
nothing is published until it is fixed or the statement is renewed. CI annotates a warning in the 14
days before the date (`python3 ci/vex.py check --warn-within 14`).

Trivy ignores `affected` statements, and ours are all `affected` (accepted, not claimed unreachable),
so scanners still show these findings.

## Scope

In scope: anything shipped from this repository and anything in a published `lotuswebagency/php`
image.

Out of scope:

- Vulnerabilities in upstream projects we only compile and package (PHP, a PECL extension,
  Snuffleupagus). Report those upstream, and tell us so we can pin or patch around them.
- Findings that need an already-compromised host or Docker daemon.
- The absence of upstream PHP security fixes on an end-of-life tag. That is a documented property of
  the tag (see [SUPPORT.md](SUPPORT.md)), not a defect here.
- Unfixable CVEs already recorded in `vex/php.openvex.json` with a reason.

Not a defect: Snuffleupagus's XXE feature (`sp.xxe_protection`) is not enabled in the shipped
rulesets, because it does not hold across requests and on PHP 7 it disables the application's own
`libxml_disable_entity_loader()`. libxml2 2.9 and later loads external entities only if the
application opts in (`LIBXML_NOENT`, `LIBXML_DTDLOAD`). On PHP 7, call
`libxml_disable_entity_loader(true)` yourself.
