# nitzanm23.github.io

The root of my GitHub Pages projects. It holds one file that matters to search engines and a page that sends visitors to my portfolio.

- **`robots.txt`:** Search engines read `robots.txt` only from the root of a host (`https://nitzanm23.github.io/robots.txt`), never from a project folder such as `/tripquest/`. This file allows every page and lists the `sitemap.xml` that each project publishes.
- **`index.html`:** Redirects `https://nitzanm23.github.io/` to [nm-dev.com](https://nm-dev.com/) and is marked `noindex`.

Each project is still published from its own repository at `https://nitzanm23.github.io/<repository>/`. This repository does not change those addresses.

## Publishing

1. Create a public repository named exactly `nitzanm23.github.io`.
2. Push these files to `main`.
3. In **Settings → Pages**, set **Source** to **Deploy from a branch**, branch `main`, folder `/ (root)`.

Do not add a custom domain (a `CNAME` file) here: GitHub would then move every project site to that domain as well.

## License

[MIT](LICENSE). Copyright (c) 2026 NM Dev (Nitzan Mizrachi).
