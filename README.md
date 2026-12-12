# pokemon-battle

Public repository: [stdm-la/pokemon-battle](https://github.com/stdm-la/pokemon-battle).

This repository is a small Pokémon battle demo with two packages:

- `server/` — HTTP API (NestJS, TypeORM, SQLite) that lists Pokémon and records a battle winner.
- `client/` — web UI (React, Material UI) titled **Battle of Pokemon**. It loads the Pokémon list, assigns two fighters, and posts a battle to the API.

The on-screen heading "Select your pokemon" is rendered in `client/src/componenets/pokemons/index.tsx`. The list is filled from `GET /pokemons`. Two fighters are chosen at random when that list arrives. Each fighter card has a refresh icon button that replaces that side with another random Pokémon (`client/src/componenets/battle/BattlePlayer.tsx`). **Start Battle** posts `{ leftId, rightId }` to `POST /battles` and shows the winner name for three seconds (`client/src/componenets/battle/index.tsx`).

The tree does not say which STDM line of work this project belongs to (IT, Digital Marketing, or Technical Support). TBD: to be confirmed by STDM.

English is the source of truth. Spanish mirror: [README.es.md](README.es.md).

Process index: [docs/processes.md](docs/processes.md).

## Stack

Versions below are the ranges in each `package.json`. There is no root `package.json`.

| Package | What it uses |
| --- | --- |
| `server` | NestJS 10 (`@nestjs/common`, `@nestjs/core`, `@nestjs/platform-express`), `@nestjs/config` 3, `@nestjs/typeorm` 10, TypeORM 0.3, `sqlite3` 5, `class-validator` 0.14, `dotenv` 16, TypeScript 5.1, Jest 29, ESLint 8, Prettier 3 |
| `client` | React 18, `react-scripts` 5.0.1 (Create React App), Material UI 5 (`@mui/material`, `@mui/icons-material`, `@mui/lab`), Emotion 11, axios 1.6, zustand 4.5, TypeScript 4.9 |

Both directories have an npm lockfile (`package-lock.json`, `lockfileVersion` 3). There is no `yarn.lock` and no `pnpm-lock.yaml`.

The repository does not pin a Node.js version: no `engines` field and no `.nvmrc`. TBD: to be confirmed by STDM.

## Status

**Demo.** Judgment from the repository history:

- One commit, `87718dd` (`87718ddc2e27697587732858c73524fa505f6720`), dated 2024-05-06, message `Initial commit with backend and frontend`, author Óscar Alemán.
- Default branch is `main`. That commit is the only commit on `main`.
- GitHub reports the repository as public and not archived. The GitHub description and homepage are empty. `licenseInfo` is null.
- Application code, a TypeORM migration with five seeded Pokémon, a committed SQLite file, and a battle UI are present, so this is not an empty placeholder.

No commits have been added since 2024-05-06. Nothing in the tree marks the project as an archive.

## Install, run, and test

Install and run each package from its own directory. The commands below are scripts that exist in `package.json`. Server environment values are not committed. Full steps: [docs/processes/local-setup.md](docs/processes/local-setup.md). Test layout: [docs/processes/testing.md](docs/processes/testing.md).

### Server

```bash
cd server
npm install
npm run start
```

`npm run start` runs `nest start`. `server/src/main.ts` listens on `process.env.SERVER_PORT`. `server/src/ormconfig.ts` reads `DATABASE_TYPE` and `DATABASE_NAME`. No `server/.env` (and no `.env.example`) is in the repository. TBD: to be confirmed by STDM.

Other scripts defined on the server: `build`, `format`, `start:dev`, `start:debug`, `start:prod` (`node dist/main`), `lint`, `test`, `test:watch`, `test:cov`, `test:debug`, `test:e2e`, `typeorm`, `migration-create`, `migration-generate`, `migration-run`, `migration-revert`.

### Client

```bash
cd client
npm install
npm start
```

`npm start` runs `react-scripts start`. The tracked file `client/.env` contains:

```bash
REACT_APP_SERVER_API="http://localhost:5000"
```

`client/src/apis/client.tsx` uses `process.env.REACT_APP_SERVER_API` as the axios `baseURL`. `client/.env` does not set `PORT`. The checked-in Create React App text in `client/README.md` says the dev server opens `http://localhost:3000`.

Client scripts that exist: `start`, `build`, `test`, `eject`.

### Tests

```bash
cd server && npm test
cd server && npm run test:e2e
cd client && npm test
```

`client` `npm test` runs `react-scripts test`, which the Create React App README describes as interactive watch mode. This documentation does not record a pass or fail for any suite. TBD: to be confirmed by STDM.

## License

`server/package.json` sets `"license": "UNLICENSED"`. `client/package.json` has no `license` field. There is no `LICENSE` file in the tree. TBD: to be confirmed by STDM.
