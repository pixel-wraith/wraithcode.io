# wraithcode.io

wraithcode.io is a personal site for sharing my learning and experimenting with different technologies and solutions. It uses [SvelteKit](https://svelte.dev/docs/kit) and runs on [Cloudflare Workers](https://developers.cloudflare.com/workers/).

## Set up

You must have Node.js 22 or later.

1. Install the dependencies:

    ```sh
    npm install
    ```

2. Copy `.env.example` to `.env`. Then set the values in `.env`:

    ```sh
    cp .env.example .env
    ```

    `DEV_TO_API_KEY` is necessary for `/experiments/dev-to-api`. The other pages operate without it.

## Develop

Start the development server:

```sh
npm run dev
```

Then open `http://localhost:5173`.

## Run with Docker

You can also run the development server in a Docker container. Use this procedure if you do not want to install Node.js on your computer.

1. Start the container:

    ```sh
    docker compose up --build
    ```

2. Open `http://localhost:5173`.

3. Change a file on your computer. The page in the browser updates.

4. To stop the container, push `Ctrl+C`, then run:

    ```sh
    docker compose down
    ```

The container reads `.env` if it exists. `DEV_TO_API_KEY` in `.env` is necessary for `/experiments/dev-to-api`.

The container keeps its packages in a different volume. When `package.json` changes, use this command to install the new packages:

```sh
docker compose up --build --renew-anon-volumes
```

Production does not use Docker. Production runs on Cloudflare Workers.

To add a service, for example Postgres, add it to `docker-compose.yml`. Cloudflare D1, KV, R2, and Durable Objects do not need a container, because Wrangler emulates them on your computer.

## Check the code

```sh
npm run lint     # Find lint and format errors.
npm run lint:fix # Repair lint and format errors.
npm run check    # Find type errors.
npm test         # Run the unit tests and the end-to-end tests.
```

## Build and preview

Build the site:

```sh
npm run build
```

Build the site and run it on the local Workers runtime:

```sh
npm run preview
```

## Deploy

GitHub Actions deploys the site to Cloudflare Workers when a change goes into the `main` branch. Refer to `.github/workflows/deploy.yaml`.

The Worker serves the custom domain `wraithcode.io`. The `routes` key in `wrangler.jsonc` sets this domain. The Worker also operates at its `workers.dev` URL.

The workflow uploads source maps to Sentry. The build uploads the client source maps. After the deployment, the workflow uploads the source map of `dist/_worker.js`, because Wrangler bundles the server code into this file. The release name is the commit SHA.

### Locked actions

The lockfile `.github/workflows/actions.lock` locks each action of the workflows to one commit. GitHub runs only the locked commits. Do not edit the lockfile by hand. The [`gh actions-lock`](https://github.com/github/gh-actions-lock) tool writes it.

The locked actions do not update automatically, and this includes security fixes. You must update them yourself.

Install the tool one time. You must have the [GitHub CLI](https://cli.github.com/), and you must sign in with `gh auth login`.

```sh
gh extension install github/gh-actions-lock
```

Run `gh actions-lock` each time you add, remove, or change a `uses:` line in a workflow. This includes the `uses:` lines of a new workflow.

To update an action:

1. Change the version in the `uses:` line of the action, for example to `actions/checkout@v7`.

2. Update the lockfile:

    ```sh
    gh actions-lock
    ```

    The tool can change a short version, for example `v7`, to the full version of a release.

3. Make sure that the new commit belongs to a genuine release of the action. Use the repo and the full version from the `uses:` line:

    ```sh
    gh release view v7.0.1 --repo actions/checkout --json isDraft,isPrerelease
    gh api repos/actions/checkout/commits/v7.0.1 --jq .sha
    ```

    The first command must show `false` for `isDraft` and for `isPrerelease`. The second command must show the same commit as the lockfile. The lockfile adds `sha1-` before the commit.

4. Commit the workflow and the lockfile together.
