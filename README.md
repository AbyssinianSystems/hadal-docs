<!--
SPDX-FileCopyrightText: 2026 Abyssinian Systems
SPDX-License-Identifier: CC-BY-SA-4.0
-->

# Hadal guides, as published

The site at <https://abyssiniansystems.github.io/hadal-docs/>: user guides, command reference and component gallery for [Hadal](https://github.com/AbyssinianSystems/hadal), a suite of native creative apps. Pre-alpha.

Do not edit `site/` here. The next publish replaces the whole folder. The guides are in [`docs/guide`](https://github.com/AbyssinianSystems/hadal/tree/main/docs/guide) in the Hadal repository: change them, and open issues, there.

## How it is published

1. A push to `main` in `hadal` runs every guide in Hadal, takes the screenshots and builds the site.
2. A GitHub App with write access to this repository only commits the result to `site/`.
3. The `pages` workflow here deploys `site/` to GitHub Pages. To deploy again without a new build, run it by hand.

Why it works this way: [ADR-039](https://github.com/AbyssinianSystems/hadal/blob/main/adr/ADR-039-docs-site-repo.md) in `hadal`.

## Licence

The guides and images are CC-BY-SA-4.0. The colours and the code samples are GPL-3.0-or-later. The page scripts, styles and fonts come from [mdBook](https://github.com/rust-lang/mdBook) (MPL-2.0) and the projects it bundles.
