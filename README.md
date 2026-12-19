# vhonta.dev

Vitalii Honta’s personal homepage and technical writing. Hugo renders the site with the templates in `layouts/` and the stylesheet in `assets/css/site.css`. The archive content lives in `content/posts/`.

## Local development

Install the Hugo version in `.hugo-version`, then run `make hugo-dev` and open `http://localhost:1313/`. Run `make hugo-build` to build the production artifact in `dist/`. The mdoc target is only needed to regenerate a Scala tutorial from `mdoc/input/`.

## Hosting

Cloudflare Workers serves the static assets in `dist/` at `https://vhonta.dev/`. `wrangler.toml` runs `make hugo-build` before uploading the assets. The production branch is `main`.

For Workers Builds, connect the GitHub repository and set `HUGO_VERSION` to the version in `.hugo-version` (`0.170.0`). Leave the build command empty and use `npm run deploy` as the deploy command. The Node version and Wrangler dependency are pinned in the repository.

Pushes to `main` deploy to production through Workers Builds. Other branches use Worker Previews. To deploy manually, install the pinned Hugo and Node versions, then run `npm ci` and `npm run deploy`.

`static/_redirects` supplies HTTP 301 redirects on platforms that support that format. On other hosts, configure equivalent rules for `/about/` and `/about/about/`. Hugo also emits HTML fallback redirects for both paths.

Before promotion, check the homepage, article URLs, `/posts/index.xml`, `/sitemap.xml`, and the 404 response on the preview host.
