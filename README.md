<a id="top"></a>

<div align="center">

  <h1>🌐 nitzanm23.github.io</h1>

  <h3>The root of my GitHub Pages projects: one robots.txt for search engines and a redirect to my portfolio.</h3>

  <p>
    <a href="https://nm-dev.com/">
      <img src="https://img.shields.io/badge/🌐_Portfolio-Visit-4CAF50?style=for-the-badge" alt="Visit my portfolio" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5" />
    <img src="https://img.shields.io/badge/Hosted_on-GitHub_Pages-222222?logo=github&logoColor=white" alt="Hosted on GitHub Pages" />
  </p>

</div>

---

## 🎯 Overview

Every project I publish with GitHub Pages lives in its own folder of this address, such as
`https://nitzanm23.github.io/beamwright/`. This repository is the address itself, the part before
those folders.

It exists for one reason: search engines read `robots.txt` only from the root of an address
(`https://nitzanm23.github.io/robots.txt`), never from a project folder. A `robots.txt` inside a
project is ignored, so the file has to live here. It allows every page and points search engines
to the `sitemap.xml` that each project publishes.

The page at the root has nothing of its own to show, so it sends visitors to my portfolio.

---

## 🧠 Technical Notes

- **One `robots.txt` for every project.** It lists the sitemap of each project, so search engines
  find all of them from one place.
- **Sitemaps stay with their projects.** Each project publishes its own `sitemap.xml`, which lists
  only its own pages and is updated together with them.
- **A redirect that stays out of search results.** `index.html` sends visitors to nm-dev.com with a
  `meta refresh` and is marked `noindex`.
- **Published as it is.** GitHub Pages runs Jekyll on branch-published sites by default. The
  empty `.nojekyll` file turns that off, so the files are served exactly as committed.
- **Verified in Google Search Console.** The `google…html` file proves to Google that this
  address is mine, so Search Console can show how every project is indexed. It stays exactly as
  Google made it, so Prettier leaves it alone.
- **Project addresses do not change.** Each project is still published from its own repository.

---

## 🗂️ Projects

| Project                                                                   | Sitemap                                                                     |
| ------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| [Fantasy Shop](https://nitzanm23.github.io/fantasy-shop/)                 | [sitemap.xml](https://nitzanm23.github.io/fantasy-shop/sitemap.xml)         |
| [Fantasy Travel](https://nitzanm23.github.io/fantasy-travel/)             | [sitemap.xml](https://nitzanm23.github.io/fantasy-travel/sitemap.xml)       |
| [Fantasy Music Player](https://nitzanm23.github.io/fantasy-music-player/) | [sitemap.xml](https://nitzanm23.github.io/fantasy-music-player/sitemap.xml) |
| [DabLine](https://nitzanm23.github.io/dabline/)                           | [sitemap.xml](https://nitzanm23.github.io/dabline/sitemap.xml)              |
| [FogFleet](https://nitzanm23.github.io/fogfleet/)                         | [sitemap.xml](https://nitzanm23.github.io/fogfleet/sitemap.xml)             |
| [EchoForm](https://nitzanm23.github.io/echoform/)                         | [sitemap.xml](https://nitzanm23.github.io/echoform/sitemap.xml)             |
| [BeamWright](https://nitzanm23.github.io/beamwright/)                     | [sitemap.xml](https://nitzanm23.github.io/beamwright/sitemap.xml)           |
| [Retro Calculator](https://nitzanm23.github.io/retro-calculator/)         | [sitemap.xml](https://nitzanm23.github.io/retro-calculator/sitemap.xml)     |
| [WayFold](https://nitzanm23.github.io/wayfold/)                           | [sitemap.xml](https://nitzanm23.github.io/wayfold/sitemap.xml)              |
| [IsleTale](https://nitzanm23.github.io/isletale/)                         | [sitemap.xml](https://nitzanm23.github.io/isletale/sitemap.xml)             |
| [PinLoft](https://nitzanm23.github.io/pinloft/)                           | [sitemap.xml](https://nitzanm23.github.io/pinloft/sitemap.xml)              |
| [BrassLock](https://nitzanm23.github.io/brasslock/)                       | [sitemap.xml](https://nitzanm23.github.io/brasslock/sitemap.xml)            |
| [HaarLine](https://nitzanm23.github.io/haarline/)                         | [sitemap.xml](https://nitzanm23.github.io/haarline/sitemap.xml)             |

When I publish a new project, I add its sitemap to `robots.txt` and a row to this table.

---

## 📁 Project Structure

```text
nitzanm23.github.io/
├── .nojekyll                    # publish the files as they are, without a Jekyll build
├── .prettierignore              # keeps Prettier from reformatting the Google verification file
├── google9fb5b3cb8a008d3a.html  # proves to Google Search Console that this site is mine
├── index.html                   # redirect to nm-dev.com, marked noindex
├── robots.txt                   # rules and sitemaps for every project under this address
└── docs/                        # README branding
```

---

## 🚀 Publishing

GitHub Pages publishes this repository from a branch, with no build step:
**Settings → Pages → Source: Deploy from a branch**, branch `main`, folder `/ (root)`.

> **Note:** This repository has no custom domain (`CNAME`) on purpose. A custom domain here would
> move every project under this address to that domain too.

---

## 🙏 Credits & License

My own code is released under the [MIT License](LICENSE).

---

## 👤 About Me

<div align="center">

  <h3>NM Dev · Nitzan Mizrachi</h3>

  <p>
    <a href="https://nm-dev.com">
      <img src="https://img.shields.io/badge/Portfolio-Visit-FF5722?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Visit my portfolio" />
    </a>
    <a href="https://www.linkedin.com/in/nitzan-mizrachi/">
      <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn" />
    </a>
    <a href="mailto:nitzanm23@gmail.com">
      <img src="https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Contact by email" />
    </a>
    <a href="https://github.com/nitzanm23">
      <img src="https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github&logoColor=white" alt="View my GitHub profile" />
    </a>
  </p>

  <table align="center">
    <tr>
      <td align="center">
        <img src="./docs/branding/ascii-signature.png" alt="NM Dev ASCII signature" width="250" />
      </td>
      <td align="center">
        <img src="./docs/branding/handwritten-signature.png" alt="Nitzan Mizrachi handwritten signature" width="250" />
      </td>
    </tr>
  </table>

  <p><a href="#top">⬆ Back to top</a></p>

</div>
