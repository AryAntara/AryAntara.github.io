# sv

The visual language of this site is documented in [DESIGN.md](./DESIGN.md) — read it first
when reproducing or extending the UI.

Everything you need to build a Svelte project, powered by [`sv`](https://github.com/sveltejs/cli).

## Creating a project

If you're seeing this, you've probably already done this step. Congrats!

```sh
# create a new project
npx sv create my-app
```

To recreate this project with the same configuration:

```sh
# recreate this project
bun x sv@1.11.0 create --template minimal --types ts --add prettier eslint ai-tools="ide:opencode+optInSkills:svelte-mcp-feedback" --install bun ./
```

## Adding features

Add features to your project with `sv add`:

```sh
npx sv add
```

For example, to add Tailwind CSS:

```sh
npx sv add tailwindcss
```

## Developing

Once you've created a project and installed dependencies with `npm install` (or `pnpm install` or `yarn`), start a development server:

```sh
npm run dev

# or start the server and open the app in a new browser tab
npm run dev -- --open
```

## Building

To create a production version of your app:

```sh
npm run build
```

You can preview the production build with `npm run preview`.

> To deploy your app, you may need to install an [adapter](https://svelte.dev/docs/kit/adapters) for your target environment.

## Deploying to GitHub Pages

The project uses `@sveltejs/adapter-static` and ships a workflow at
`.github/workflows/deploy.yml`.

1. Push this folder as its own GitHub repository.
2. In the repo: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. Push to `main` or `master` (or run the workflow manually).

`actions/configure-pages` passes the correct `BASE_PATH` automatically — empty for
`<user>.github.io`, `/<repo>` for project sites — so links and assets work without
hardcoding a base path.

> GitHub only reads workflows from the repository root. If this project lives inside a
> monorepo, either publish the folder as its own repo or move the workflow to the root and
> set `working-directory: me-in-personal` plus `path: me-in-personal/build` on the upload step.
