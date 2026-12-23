# vhonta.dev

Website for **vhonta.dev** — an Independent Software Lab — along with Vitalii Honta’s personal portfolio, speaking archive, teaching, and technical writing. Hugo renders the site using templates in `layouts/`, shared structured data in `data/` (`people.yaml`, `projects.yaml`, `knowledge.yaml`), and styles in `assets/css/site.css`. Blog articles live in `content/posts/`.

## Local development

Install the Hugo version in `.hugo-version`, then run `make hugo-dev` and open `http://localhost:1313/`. Run `make hugo-build` to build the production artifact in `dist/`. The mdoc target is only needed to regenerate a Scala tutorial from `mdoc/input/`.

## Updating content

- **People & experience:** `data/people.yaml`
- **Projects (products & open source):** `data/projects.yaml` (plus optional project detail notes in `content/projects/`)
- **Knowledge (articles, talks, teaching):** `data/knowledge.yaml`
- **Blog articles:** `content/posts/`

## Hosting

Cloudflare Workers serves the static assets in `dist/` at `https://vhonta.dev/`. `wrangler.toml` runs `make hugo-build` before uploading the assets. The production branch is `main`.

For Workers Builds, connect the GitHub repository and set `HUGO_VERSION` to the version in `.hugo-version` (`0.170.0`). Leave the build command empty and use `npm run deploy` as the deploy command. The Node version and Wrangler dependency are pinned in the repository.

Pushes to `main` deploy to production through Workers Builds. Other branches use Worker Previews. For non-production previews, set `HUGO_PARAMS_NOINDEX=true` to emit `<meta name="robots" content="noindex">`.

`static/_redirects` supplies HTTP 301 redirects for `/about/` and `/about/about/` to `/vitalii/`. Hugo also emits HTML fallback redirects for both paths.

Before promotion, check `/`, `/projects/`, `/knowledge/`, `/people/`, `/vitalii/`, `/contact/`, article URLs under `/posts/`, `/posts/index.xml`, `/sitemap.xml`, and the 404 response on the preview host.
