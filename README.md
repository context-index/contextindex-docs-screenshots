<!-- Copyright (c) 2026 Husam Ebish. Part of ContextIndex. -->
<!-- Licensed under the ContextIndex Source Available License (CISAL) 1.1. See LICENSE.md. -->
<!-- SPDX-FileCopyrightText: 2026 Husam Ebish -->
<!-- SPDX-License-Identifier: LicenseRef-CISAL-1.1 -->
# ContextIndex documentation screenshots

The screenshots of the [ContextIndex documentation](https://docs.contextindex.ch/). This repository holds only images: no code, no issues,
nothing to build. The product and its documentation are at [context-index/ContextIndex](https://github.com/context-index/ContextIndex).

## Layout

```text
img/docs/<area>/<name>.<language>.<theme>.webp        img/docs/search/page.en.light.webp
```

- `<language>`: `en`, `de`, `fr`, `es`, `it`, `pt`, `tr`, `el` or `ar`. `<theme>`: `light` or `dark`.
- **One commit and one tag per release** of the documentation images, for example `docs-0.9.0-beta.7`. A tag is never moved or deleted: the
  documentation of that release shows its images.

## How the documentation shows them

The documentation site does not contain the images. Its pages link them here, at the tag of the documentation version that is being read,
and the browser loads them into the page:

```text
https://raw.githubusercontent.com/<owner>/<this repository>/<tag>/img/docs/search/page.en.light.webp
```

The address, the repository and the tags are set in `docs-site/docs-images.config.json` of the product's repository.

## Generated, not edited

The images are taken from the real application by the product's screenshot generator (`tools/showcase`) and checked against its registry
(sizes, SHA-256). Changes made here would be lost: to correct a picture, report it in the product's repository.

## License

The images are part of ContextIndex and under its license, the ContextIndex Source Available License (CISAL) 1.1: [LICENSE.md](LICENSE.md).
