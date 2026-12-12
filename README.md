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
