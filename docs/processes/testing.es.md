> Espejo en español de docs/processes/testing.md. Fuente de verdad: la versión en inglés; si difieren, prevalece el inglés. Sincronizado en el commit este PR.

# Pruebas

El inglés es la fuente de verdad. Este archivo es el espejo de [testing.md](testing.md).

Índice: [../processes.es.md](../processes.es.md).

## Propósito

Listar los comandos de prueba que existen y qué afirma cada archivo de prueba incluido en el repositorio. Este archivo no registra un pasa o un falla. Ejecutar las suites en un entorno dado es TBD: to be confirmed by STDM.

No hay un workflow de CI en el repositorio, así que nada en GitHub vuelve a ejecutar estos comandos en un push o en un pull request.

## Servidor

Directorio de trabajo: `server/`.

La configuración de Jest está en `server/package.json`: `rootDir` es `src`, `testRegex` es `.*\.spec\.ts$`, `testEnvironment` es `node` y la cobertura sale en `../coverage`.

| Script | Cadena del comando | A qué apunta |
| --- | --- | --- |
| `test` | `jest` | Specs unitarias bajo `server/src` |
| `test:watch` | `jest --watch` | Las mismas specs, modo watch |
| `test:cov` | `jest --coverage` | Las mismas specs, con cobertura |
| `test:debug` | `node --inspect-brk -r tsconfig-paths/register -r ts-node/register node_modules/.bin/jest --runInBand` | Las mismas specs bajo un depurador |
| `test:e2e` | `jest --config ./test/jest-e2e.json` | Specs que coinciden con `.e2e-spec.ts$` |

`server/test/jest-e2e.json` define `rootDir` como `.`, `testEnvironment` como `node` y `testRegex` como `.e2e-spec.ts$`.

Comandos:

```bash
cd server
npm test
npm run test:e2e
npm run test:cov
```

`npm run lint` es `eslint "{src,apps,libs,test}/**/*.ts" --fix` (configuración: `server/.eslintrc.js`). `npm run format` es `prettier --write "src/**/*.ts" "test/**/*.ts"` (configuración: `server/.prettierrc`, `singleQuote: true`, `trailingComma: "all"`). Esos scripts existen; no son ejecutores de pruebas.

### Specs unitarias

| Archivo | Qué afirma |
| --- | --- |
| `server/src/app.controller.spec.ts` | `AppController.getHello()` es igual a `Hello World!`. El módulo de prueba provee `AppController` y `AppService`. |
| `server/src/battle/controllers/battle.controller.spec.ts` | `BattlesController` está definido. El módulo de prueba registra el controlador y ningún provider. |
| `server/src/battle/models/battle.entity.spec.ts` | `new Battle()` está definido. |
| `server/src/battle/services/battles.service.spec.ts` | El nombre del `describe` es `ContactsService`. Los providers del módulo de prueba son solo `[BattlesService]`. El ejemplo espera que el servicio esté definido. |
| `server/src/pokemon/controllers/pokemon.controller.spec.ts` | `PokemonsController` está definido. El módulo de prueba registra el controlador y ningún provider. |
| `server/src/pokemon/models/pokemon.entity.spec.ts` | `new Pokemon()` está definido. |
| `server/src/pokemon/services/pokemons.service.spec.ts` | El nombre del `describe` es `ContactsService`. Los providers del módulo de prueba son solo `[PokemonsService]`. El ejemplo espera que el servicio esté definido. |

Los constructores de `BattlesService` y `PokemonsService` inyectan repositorios de TypeORM (`server/src/battle/services/battles.service.ts`, `server/src/pokemon/services/pokemons.service.ts`). Las dos specs de servicio de arriba no registran esos repositorios. Los constructores de `BattlesController` y `PokemonsController` inyectan los servicios correspondientes. Esas specs de controlador no registran los servicios.

Ningún archivo spec llama a `getWinner`, `POST /battles` ni `GET /pokemons`.

### Spec de extremo a extremo

`server/test/app.e2e-spec.ts` compila `AppModule`, llama a `app.init()` y espera que `GET /` responda `200` con cuerpo `Hello World!`.

`AppModule` arranca TypeORM desde `server/src/ormconfig.ts`, que lee `DATABASE_TYPE` y `DATABASE_NAME`. El archivo e2e no asigna esas variables. Si el comando e2e puede arrancar sin ellas es TBD: to be confirmed by STDM.

## Cliente

Directorio de trabajo: `client/`.

| Script | Cadena del comando |
| --- | --- |
| `test` | `react-scripts test` |

```bash
cd client
npm test
```

`client/README.md` (texto de Create React App) dice que esto lanza el ejecutor de pruebas en modo watch interactivo. El script `test` no pasa `--watchAll=false`.

Archivo de prueba incluido: `client/src/App.test.tsx`. Renderiza `<App />` y espera un nodo del DOM cuyo texto coincida con `/learn react/i` (`getByText`).

`client/src/App.tsx` renderiza `<BoardPage />` dentro de `<div className="App">`. Las cadenas que renderiza la UI incluyen "Battle of Pokemon", "Select your pokemon" y "Start Battle". La cadena `learn react` no aparece en `App.tsx` ni en esos componentes. `client/src/setupTests.ts` importa `@testing-library/jest-dom`.

El `eslintConfig` de `client/package.json` extiende `react-app` y `react-app/jest`. No hay un script `lint` separado en el cliente.

Un resultado de pasa o falla de `npm test` en `client/` es TBD: to be confirmed by STDM.

## Integración continua

No hay CI configurada en este repositorio:

- No hay directorio `.github/`.
- No hay archivos de workflow.
- La lista de workflows de GitHub Actions de `stdm-la/pokemon-battle` está vacía.

Añadir un pipeline y registrar si las suites pasan es un seguimiento. TBD: to be confirmed by STDM.
