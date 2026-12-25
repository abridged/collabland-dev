# collabland-dev

Source of the Collab.Land help docs at https://docs.collab.land, built with
[Docusaurus 2](https://docusaurus.io/).

## What is published

Only `help-docs/` (served under `/help-docs/`), with its sidebar in
`sidebars-help-docs.js`. The home page and custom components are in `src/`,
images and other static files in `static/` (served from `/`).

## Local development

Use Node 22 (`.nvmrc`) and yarn 1, pinned by `packageManager` in `package.json`
(`yarn.lock` is a yarn 1 lockfile; yarn 4 fails on it).

```sh
yarn install --frozen-lockfile
yarn start   # dev server on http://localhost:3000
yarn build   # static site in build/; fails on broken links
yarn serve   # serve the build locally
```

## Deploys

Cloudflare Pages (project `collabland-dev`) builds every push. A push to `main`
goes live on docs.collab.land; other branches get preview URLs. The GitHub
Actions `Build` workflow runs the same build on every pull request.
