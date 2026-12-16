# 1017. The site is served at tank-wars.ncode.io once the repository is NCodeGroup's

- **Status:** Accepted
- **Date:** 2026-12-16
- **Deciders:** Marcin Polewski
- **Amends:** 1013

## Context

- [ADR-1013](1013-the-site-is-served-at-the-root-of-its-custom-domain.md) serves the site at the root of a custom
  domain set in the repository's Pages settings, so the site has an origin that no other site shares. It named
  `c64.ncode.io`.
- Read with `gh api repos/polewskm/c64-tank-wars/pages` and `gh api repos/NCodeGroup/c64/pages` on 2026-12-16:
  `c64.ncode.io` is the custom domain of `NCodeGroup/c64`, which serves NCode C64, the emulator. This repository's
  Pages settings name no custom domain, and its site is served at `https://polewskm.github.io/c64-tank-wars/`.
- The repository moves to `NCodeGroup/c64-tank-wars`. Without a custom domain, GitHub Pages then serves it at
  `https://ncodegroup.github.io/c64-tank-wars/`, an origin that every Pages site of the organization shares.
- The page keeps the visitor's ROMs in its origin's `localStorage`, and vc64web's `script` message runs code in that
  origin when another page frames the emulator
  ([D8, D11](../designs/game-design.md#decisions)). Another site of the organization could read the ROMs or frame the
  emulator in the shared origin.
- `ncode.io`'s DNS is at Cloudflare. A subdomain of it needs one record, `tank-wars` as a CNAME of
  `ncodegroup.github.io`, and the custom domain in the repository's Pages settings.

## Decision

1. The site is served at the root of `https://tank-wars.ncode.io/`: each version folder at `/<folder>/`, such as
   `/v1/`, and the newest folder's page at `/`. This replaces the domain of ADR-1013 decision 1; the rest of ADR-1013
   stands.
2. The domain is a setting, as ADR-1013 decision 2 says: a person sets it in the repository's Pages settings and in
   the DNS of `ncode.io`, and no file the build, the tests or the page read names it.
3. Once the repository is `NCodeGroup/c64-tank-wars`, a person:
   1. adds the DNS record `tank-wars.ncode.io` as a CNAME of `ncodegroup.github.io`;
   2. sets `tank-wars.ncode.io` as the custom domain in Settings, Pages, once the record resolves, and turns on
      Enforce HTTPS when GitHub offers it;
   3. runs the Pages workflow on `main` and opens the site at the domain.

   The custom domain is set only after the record resolves, so the site stays served at its project address until
   then.

## Options considered

- **The project address, `ncodegroup.github.io/c64-tank-wars/`:** its origin is shared by every Pages site of the
  organization, which could read the visitor's ROMs from `localStorage` or frame the emulator, as ADR-1013 turned it
  down for the account.
- **`c64.ncode.io`:** it serves NCode C64, the emulator, from `NCodeGroup/c64`, and a domain serves one Pages site.
- **A subdomain of `ncode.io` of its own, `tank-wars.ncode.io` (chosen):** an origin that no other site shares, named
  after the game as `c64.ncode.io` is named after the emulator, with one DNS record and one setting.

## Consequences

- The site's origin is its own, as ADR-1013 intends, and the visitor's ROMs stay in it.
- Links to `https://polewskm.github.io/c64-tank-wars/` keep working while GitHub redirects the old repository's Pages
  address, and a release's notes name each folder's address with the domain the settings name when they are written.
- Until the record resolves, the site stays at its project address, and the move's issue names the record and the
  setting a person adds.

## References

- [ADR-1013](1013-the-site-is-served-at-the-root-of-its-custom-domain.md), which this record amends, and
  [ADR-1009](1009-github-pages-serves-every-version-folder-rebuilt-at-each-release.md).
- [Managing a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).
- Issue [#69](https://github.com/polewskm/c64-tank-wars/issues/69).
