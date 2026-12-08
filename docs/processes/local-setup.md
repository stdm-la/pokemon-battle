# Local setup

English is the source of truth. Spanish mirror: [local-setup.es.md](local-setup.es.md).

Index: [../processes.md](../processes.md).

## Purpose

Install dependencies and start the API and the web UI with the commands this repository defines.

## Layout

| Path | Role |
| --- | --- |
| `server/` | NestJS API. Entry: `server/src/main.ts`. npm name `server`, version `0.0.1`, `"private": true`. |
| `client/` | React UI. Entry: `client/src/index.tsx` renders `App`, which renders `BoardPage`. npm name `client`, version `0.1.0`, `"private": true`. |
| `server/database.sqlite` | SQLite 3 file tracked in git. Tables: `pokemon` (5 rows), `battle` (23 rows), `migrations`. |
| `server/src/migrations/1714795502385-initial_database.ts` | Migration `InitialDatabase1714795502385`. Creates `pokemon` and `battle` and inserts five Pokémon. |
| `client/.env` | Tracked. Sets `REACT_APP_SERVER_API`. This documentation leaves that file unchanged. |

UI component files live under `client/src/componenets/` (that spelling is the directory name in the repository).

## Prerequisites

- npm, because both packages ship `package-lock.json` and the scripts are `npm run …`.
- A Node.js version that can install these lockfiles. The repository does not pin one. TBD: to be confirmed by STDM.

`@nestjs/cli` in `server/package-lock.json` declares its own `engines.node` as `>= 16.14`. That is the CLI package's field, not an `engines` field on this project's `package.json`.

## Install

From the repository root, install each package:

```bash
cd server
npm install
```

```bash
cd client
npm install
```

## Server environment

`server/src/main.ts`:

- `app.enableCors()` is called with no arguments.
- `app.listen(process.env.SERVER_PORT)`.

`server/src/ormconfig.ts` calls `dotenv.config()` and sets the TypeORM config from:

- `process.env.DATABASE_TYPE` → `type`
- `process.env.DATABASE_NAME` → `database`

The same file sets `synchronize: false`, `migrationsRun: true`, `logging: true`, and `logger: 'file'`. The entity glob is `__dirname + '/**/*.entity{.ts,.js}'`. The migrations glob is `__dirname + '/migrations/*{.ts,.js}'`.

`server/src/app.module.ts` loads that config through `ConfigModule.forRoot({ isGlobal: true, load: [config] })` and passes `configService.get('typeorm')` to `TypeOrmModule.forRootAsync`.

No `server/.env` and no `server/.env.example` are in the repository. The concrete values of `SERVER_PORT`, `DATABASE_TYPE`, and `DATABASE_NAME` are TBD: to be confirmed by STDM.

What the code is written against, without those values being committed:

- The dependency list includes `sqlite3`.
- The migration SQL uses SQLite forms (`PRIMARY KEY AUTOINCREMENT`, `varchar`, `integer`).
- The tracked database file is `server/database.sqlite`.

The client env points the browser at `http://localhost:5000`. The server port variable is separate. Nothing in `server/` sets `SERVER_PORT` to `5000`. TBD: to be confirmed by STDM.

## Database

On startup, TypeORM is configured to run migrations (`migrationsRun: true`) and not to auto-sync the schema (`synchronize: false`).

The migration inserts these rows into `pokemon` (the `type` column value in the SQL is the literal `Type`; the fourth name is spelled `Bulbasur` in the migration):

| id | name | attack | defense | hp | speed |
| --- | --- | --- | --- | --- | --- |
| `pokemon-1` | Pikachu | 4 | 3 | 3 | 6 |
| `pokemon-2` | Charmander | 4 | 3 | 3 | 4 |
| `pokemon-3` | Squirtle | 3 | 4 | 3 | 3 |
| `pokemon-4` | Bulbasur | 4 | 3 | 3 | 3 |
| `pokemon-5` | Eevee | 4 | 3 | 4 | 5 |

Each row's `imageUrl` is a `pokemon.com` static-asset URL, as written in the migration.

Migration scripts defined in `server/package.json` (they pass `$npm_config_name` through to the TypeORM CLI where shown):

| Script | Command string |
| --- | --- |
| `typeorm` | `ts-node ./node_modules/typeorm/cli` |
| `migration-create` | `npm run typeorm -- migration:create ./src/migrations/$npm_config_name` |
| `migration-generate` | `npm run typeorm -- -d ./src/ormconfig.ts migration:generate ./src/migrations/$npm_config_name` |
| `migration-run` | `npm run typeorm migration:run -- -d ./src/ormconfig.ts` |
| `migration-revert` | `npm run typeorm -- -d ./src/ormconfig.ts migration:revert` |

## Run the server

From `server/`:

```bash
npm run start
```

That script is `nest start`.

Other run scripts that exist:

| Script | Command string |
| --- | --- |
| `start:dev` | `nest start --watch` |
| `start:debug` | `nest start --debug --watch` |
| `start:prod` | `node dist/main` |
| `build` | `nest build` |

`start:prod` runs the compiled file `dist/main`. `build` is the script that produces `dist/` (`server/tsconfig.json` sets `"outDir": "./dist"`). `server/.gitignore` ignores `/dist`.

## Run the client

From `client/`:

```bash
npm start
```

That script is `react-scripts start`.

`client/src/apis/client.tsx` creates axios with `baseURL: process.env.REACT_APP_SERVER_API`. The tracked `client/.env` sets `REACT_APP_SERVER_API="http://localhost:5000"`.

`npm run build` exists (`react-scripts build`). `npm run eject` exists (`react-scripts eject`). The client README describes eject as one-way. This process does not use eject.

`client/public/index.html` has `<title>React App</title>` and the Create React App description meta tag. The visible page heading rendered by React is "Battle of Pokemon" (`client/src/componenets/Header.tsx`).

## HTTP surface

Routes defined in the Nest controllers:

| Method | Path | Handler | Response the code returns |
| --- | --- | --- | --- |
| `GET` | `/` | `AppController.getHello` | The string `Hello World!` (`server/src/app.service.ts`) |
| `GET` | `/pokemons` | `PokemonsController.getPokemons` | `Pokemon[]` from `pokemonRepository.find()` |
| `POST` | `/battles` | `BattlesController.getBattleResult` | `BattleResponseDto` with `winnerId` |

`POST /battles` expects a body of `leftId` and `rightId` (`BattlePlayersDto`). `BattlesService.fight` loads both Pokémon, calls `getWinner` in `server/src/utils/util.ts`, saves a `battle` row (`player1Id`, `player2Id`, `win`), and returns `{ winnerId }`.

The client calls those battle and list routes in `client/src/apis/api.tsx`. On failure, `listAllPokemons` returns `[]` and `getFightingResult` returns `null`.

`Pokemon` columns in `server/src/pokemon/models/pokemon.entity.ts`: `id`, `name`, `attack`, `defense`, `hp`, `speed`, `type`, `imageUrl`.

`Battle` columns in `server/src/battle/models/battle.entity.ts`: `id` (generated), `player1Id`, `player2Id`, `win`.
