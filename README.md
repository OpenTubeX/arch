# OpenTubeX Arch repository

Signed OpenTubeX packages for Arch Linux and Arch Linux ARM on `x86_64` and
`aarch64`, served from [arch.opentubex.org](https://arch.opentubex.org).

## Install

[arch.opentubex.org](https://arch.opentubex.org) has the setup commands,
including how to switch to nightly builds.

## Channels

| Repository          | Contents                                                 |
| ------------------- | -------------------------------------------------------- |
| `opentubex`         | The latest release                                       |
| `opentubex-nightly` | The latest nightly, or the latest release if it is newer |

Both repositories ship a package named `opentubex`, so a system should enable
only one of them.

Nightly tag `v0.37.0-nightly-2527` becomes version `0.37.0.nightly.2527`. A
nightly is built after the release it is numbered after, so pacman sorts it
between `0.37.0` and `0.38.0`.

## Publishing

When a release or nightly in
[OpenTubeX/OpenTubeX](https://github.com/OpenTubeX/OpenTubeX) has uploaded its
packages, it sends this repository an `opentubex-release` or `opentubex-nightly`
dispatch with the tag. The **Publish Arch repository** workflow then:

1. downloads the `amd64` and `arm64` `.deb` files of the latest release and
   nightly;
2. repackages them with `packaging/PKGBUILD` as `x86_64` and `aarch64` pacman
   packages;
3. signs the packages and the `opentubex` and `opentubex-nightly` databases;
4. deploys them with the landing page to GitHub Pages.

The workflow always publishes the newest release and nightly, so a replayed
dispatch or a manual run cannot replace a newer package. A given tag only
matters while GitHub's release list does not show it yet.

Packages that are already published at the same version are reused as they
are, so their files and signatures match what users have in their pacman cache.
To ship a packaging change for the current version, increase `pkgrel` in
`packaging/PKGBUILD`.

## Landing page

The landing page is in `static/`. `style.css`, `site.js`, `mark.svg`, and
`fonts/` are the same in every OpenTubeX package repository, so copy changes to
them to the others.

## Maintainer setup

- The `ARCH_GPG_PRIVATE_KEY` and `ARCH_GPG_PASSPHRASE` secrets hold the
  repository signing key (`4A60 0616 2524 0FB5 6569  221B 4672 DA44 5C55 F193`),
  which expires on 2029-10-28. After extending it, users need to repeat the
  `pacman-key --add` step from the landing page. A new key also needs its
  fingerprint updated on the landing page before it signs anything.
- GitHub Pages uses GitHub Actions as its source, with `arch.opentubex.org` as
  the custom domain. Its DNS `CNAME` record points to `opentubex.github.io`.
- The `PUSH_TOKEN` secret in OpenTubeX/OpenTubeX needs write access to this
  repository to send the dispatches.
- The weekly **Token expiry** workflow opens an issue in OpenTubeX/OpenTubeX
  when the signing key expires within 30 days or stops working.
