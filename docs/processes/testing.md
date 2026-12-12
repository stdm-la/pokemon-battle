# Testing

English is the source of truth. Spanish mirror: [testing.es.md](testing.es.md).

Index: [../processes.md](../processes.md).

## Purpose

List the test commands that exist and what each checked-in test file asserts. This file does not record a pass or fail. Running the suites in a given environment is TBD: to be confirmed by STDM.

There is no CI workflow in the repository, so nothing on GitHub re-runs these commands on a push or a pull request.

## Server

Working directory: `server/`.

Jest settings live in `server/package.json`: `rootDir` is `src`, `testRegex` is `.*\.spec\.ts$`, `testEnvironment` is `node`, coverage output is `../coverage`.

| Script | Command string | What it targets |
| --- | --- | --- |
| `test` | `jest` | Unit specs under `server/src` |
| `test:watch` | `jest --watch` | Same specs, watch mode |
| `test:cov` | `jest --coverage` | Same specs, with coverage |
| `test:debug` | `node --inspect-brk -r tsconfig-paths/register -r ts-node/register node_modules/.bin/jest --runInBand` | Same specs under a debugger |
| `test:e2e` | `jest --config ./test/jest-e2e.json` | Specs matching `.e2e-spec.ts$` |

`server/test/jest-e2e.json` sets `rootDir` to `.`, `testEnvironment` to `node`, and `testRegex` to `.e2e-spec.ts$`.

Commands:

```bash
cd server
npm test
npm run test:e2e
npm run test:cov
```

`npm run lint` is `eslint "{src,apps,libs,test}/**/*.ts" --fix` (config: `server/.eslintrc.js`). `npm run format` is `prettier --write "src/**/*.ts" "test/**/*.ts"` (config: `server/.prettierrc`, `singleQuote: true`, `trailingComma: "all"`). Those scripts exist; they are not test runners.

### Unit specs

| File | What it asserts |
| --- | --- |
| `server/src/app.controller.spec.ts` | `AppController.getHello()` equals `Hello World!`. The testing module provides `AppController` and `AppService`. |
| `server/src/battle/controllers/battle.controller.spec.ts` | `BattlesController` is defined. The testing module registers the controller and no providers. |
| `server/src/battle/models/battle.entity.spec.ts` | `new Battle()` is defined. |
| `server/src/battle/services/battles.service.spec.ts` | The `describe` name is `ContactsService`. The testing module's providers are `[BattlesService]` only. The example expects the service to be defined. |
| `server/src/pokemon/controllers/pokemon.controller.spec.ts` | `PokemonsController` is defined. The testing module registers the controller and no providers. |
| `server/src/pokemon/models/pokemon.entity.spec.ts` | `new Pokemon()` is defined. |
| `server/src/pokemon/services/pokemons.service.spec.ts` | The `describe` name is `ContactsService`. The testing module's providers are `[PokemonsService]` only. The example expects the service to be defined. |

`BattlesService` and `PokemonsService` constructors inject TypeORM repositories (`server/src/battle/services/battles.service.ts`, `server/src/pokemon/services/pokemons.service.ts`). The two service specs above do not register those repositories. `BattlesController` and `PokemonsController` constructors inject the corresponding services. Those controller specs do not register the services.

No spec file calls `getWinner`, `POST /battles`, or `GET /pokemons`.

### End-to-end spec

`server/test/app.e2e-spec.ts` compiles `AppModule`, calls `app.init()`, and expects `GET /` to respond `200` with body `Hello World!`.

`AppModule` boots TypeORM from `server/src/ormconfig.ts`, which reads `DATABASE_TYPE` and `DATABASE_NAME`. The e2e file does not set those variables. Whether the e2e command can start without them is TBD: to be confirmed by STDM.

## Client

Working directory: `client/`.

| Script | Command string |
| --- | --- |
| `test` | `react-scripts test` |

```bash
cd client
npm test
```

`client/README.md` (Create React App text) says this launches the test runner in interactive watch mode. The `test` script does not pass `--watchAll=false`.

Checked-in test file: `client/src/App.test.tsx`. It renders `<App />` and expects a DOM node whose text matches `/learn react/i` (`getByText`).

`client/src/App.tsx` renders `<BoardPage />` inside `<div className="App">`. The strings rendered by the UI include "Battle of Pokemon", "Select your pokemon", and "Start Battle". The string `learn react` does not appear in `App.tsx` or those components. `client/src/setupTests.ts` imports `@testing-library/jest-dom`.

`client/package.json` `eslintConfig` extends `react-app` and `react-app/jest`. There is no separate client `lint` script.

A pass or fail result for `npm test` in `client/` is TBD: to be confirmed by STDM.

## Continuous integration

No CI is configured in this repository:

- No `.github/` directory.
- No workflow files.
- The GitHub Actions workflow list for `stdm-la/pokemon-battle` is empty.

Adding a pipeline, and recording whether the suites pass, is a follow-up. TBD: to be confirmed by STDM.
