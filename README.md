# Pixel Circuit for Netlify

This project includes 11 browser games, responsive themes, guest player profiles and a separate online leaderboard for every game.

## Recommended deployment

1. Extract the ZIP.
2. Create a Git repository containing the **contents** of the extracted `pixel-circuit-netlify` folder. The repository root should contain `netlify.toml` and `package.json`.
3. In Netlify, add a new project and import the repository.
4. Netlify reads `netlify.toml`. The build command is `npm run build`, publish directory is `public`, and functions directory is `netlify/functions`.
5. Deploy. Open the generated HTTPS URL.
6. Play a game to completion, then open Game leaderboards and select that game. A second browser can see the same ranking.

Netlify installs the pinned `@netlify/blobs` dependency during the build. The function uses a site-wide Blobs store, so no separate SQLite server or database volume is required.

## Important

Do not upload only `public` or drag the ZIP into a static-only drop zone if you need online rankings. Deploy the complete project through Git-based deployment or Netlify CLI so the function and its dependencies are built too.

This package has not been deployed to your Netlify account. After deployment, confirm that the header says **Online rankings**. If it says **Local mode**, check the Netlify build and function logs.

Guest profiles are tied to browser local storage. Display names are public and may be shared by multiple players. Clearing browser storage loses access to the guest profile. Existing scores from the earlier SQLite version are not automatically migrated.

Scores are submitted by the browser and are not independently verified. This is intended for casual rankings. Blobs rankings scan the records for the selected game, so a database with indexed queries is recommended if traffic grows substantially. Netlify usage limits and charges may apply.

## Local development

Use Node.js 24 and install dependencies:

```sh
npm install
npm test
npx netlify-cli dev
```

Netlify Dev provides a local environment for functions and Blobs. Follow its login/link prompts if required. Open the URL printed by the CLI.

For a CLI production deployment, link the project to the intended Netlify site and run:

```sh
npx netlify-cli deploy --build --prod
```

## Project structure

- `public/index.html` — complete game interface and all games
- `netlify/functions/api.mjs` — Netlify Function entry point
- `lib/arcade-api.mjs` — player and leaderboard API
- `tests/api.test.mjs` — API tests using an in-memory store
- `netlify.toml` — Netlify build configuration
