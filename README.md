# aboutfilipe

Hugo source for [aboutfilipe.com](https://aboutfilipe.com/).

## Local development

Install [Hugo](https://github.com/gohugoio/hugo/releases) at the version in
[`netlify.toml`](netlify.toml) and use the Node.js LTS version in [`.nvmrc`](.nvmrc).
From the repository root, run

```sh
git submodule update --init --recursive
npm ci
npm run dev
```

Open [localhost:1313](http://localhost:1313/). The npm scripts put the
project's Dart Sass compiler on Hugo's search path.

## Production build

`npm run build` generates `public/` with the same command Netlify uses.
Only production builds include Google Analytics. For a stricter check after an
upgrade, run `npm run build -- --panicOnWarning --printPathWarnings`.

The [Cactus theme](https://github.com/monkeyWzr/hugo-theme-cactus) is pinned as
a Git submodule. The mounts in [`config.toml`](config.toml) use the theme's layouts,
styles, and navigation scripts, with jQuery and Font Awesome from the npm
lockfile. [The stylesheet partial](layouts/partials/styles.html)
adapts Cactus's older SCSS for Dart Sass. Check that partial when updating Cactus.

[`static/fonts/`](static/fonts/) contains the regular WOFF2 font and license
from [JetBrains Mono 2.304](https://github.com/JetBrains/JetBrainsMono/releases/tag/v2.304).

## SEO and sharing

- A page's optional front matter `description` takes priority. SEO descriptions can be maintained without editing source pages in [`data/seo.yaml`](data/seo.yaml), where `descriptions` maps Hugo paths such as `/posts/example` to text and `archiveTitle` sets the posts archive title.
- The site title is in [`config.toml`](config.toml). The author name and job title are in [`data/me.yaml`](data/me.yaml).
- When neither source provides a description, Hugo uses the page summary.
- Set `params.logo` in `config.toml` to choose the source portrait at [`assets/logo.webp`](assets/logo.webp). Hugo uses it to create 1200 by 630 sharing cards with the page title.
- Production pages allow indexing and preview builds emit `noindex` metadata.
- The live host provides `/sitemap.xml`. Netlify builds Hugo's sitemap as `site-pages.xml`, then its forced rewrite serves that file at the public `/sitemap.xml` path.
