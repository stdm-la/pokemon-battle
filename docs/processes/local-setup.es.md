> Espejo en español de docs/processes/local-setup.md. Fuente de verdad: la versión en inglés; si difieren, prevalece el inglés. Sincronizado en el commit este PR.

# Preparación local

El inglés es la fuente de verdad. Este archivo es el espejo de [local-setup.md](local-setup.md).

Índice: [../processes.es.md](../processes.es.md).

## Propósito

Instalar dependencias y arrancar la API y la interfaz web con los comandos que define este repositorio.

## Estructura

| Ruta | Papel |
| --- | --- |
| `server/` | API NestJS. Entrada: `server/src/main.ts`. Nombre npm `server`, versión `0.0.1`, `"private": true`. |
| `client/` | UI React. Entrada: `client/src/index.tsx` renderiza `App`, que renderiza `BoardPage`. Nombre npm `client`, versión `0.1.0`, `"private": true`. |
| `server/database.sqlite` | Archivo SQLite 3 versionado en git. Tablas: `pokemon` (5 filas), `battle` (23 filas), `migrations`. |
| `server/src/migrations/1714795502385-initial_database.ts` | Migración `InitialDatabase1714795502385`. Crea `pokemon` y `battle` e inserta cinco Pokémon. |
| `client/.env` | Versionado. Define `REACT_APP_SERVER_API`. Esta documentación deja ese archivo sin cambios. |

Los componentes de la UI están en `client/src/componenets/` (esa ortografía es el nombre del directorio en el repositorio).

## Requisitos previos

- npm, porque ambos paquetes incluyen `package-lock.json` y los scripts son `npm run …`.
- Una versión de Node.js capaz de instalar estos lockfiles. El repositorio no fija una. TBD: to be confirmed by STDM.

`@nestjs/cli` en `server/package-lock.json` declara su propio `engines.node` como `>= 16.14`. Ese es el campo del paquete de la CLI, no un campo `engines` en el `package.json` de este proyecto.

## Instalación

Desde la raíz del repositorio, instala cada paquete:

```bash
cd server
npm install
```

```bash
cd client
npm install
```

## Entorno del servidor

`server/src/main.ts`:

- `app.enableCors()` se llama sin argumentos.
- `app.listen(process.env.SERVER_PORT)`.

`server/src/ormconfig.ts` llama a `dotenv.config()` y arma la configuración de TypeORM con:

- `process.env.DATABASE_TYPE` → `type`
- `process.env.DATABASE_NAME` → `database`

El mismo archivo define `synchronize: false`, `migrationsRun: true`, `logging: true` y `logger: 'file'`. El glob de entidades es `__dirname + '/**/*.entity{.ts,.js}'`. El glob de migraciones es `__dirname + '/migrations/*{.ts,.js}'`.

`server/src/app.module.ts` carga esa configuración con `ConfigModule.forRoot({ isGlobal: true, load: [config] })` y pasa `configService.get('typeorm')` a `TypeOrmModule.forRootAsync`.

No hay `server/.env` ni `server/.env.example` en el repositorio. Los valores concretos de `SERVER_PORT`, `DATABASE_TYPE` y `DATABASE_NAME` son TBD: to be confirmed by STDM.

Contra qué está escrito el código, sin que esos valores estén en el repositorio:

- La lista de dependencias incluye `sqlite3`.
- El SQL de la migración usa formas de SQLite (`PRIMARY KEY AUTOINCREMENT`, `varchar`, `integer`).
- El archivo de base de datos versionado es `server/database.sqlite`.

El entorno del cliente apunta el navegador a `http://localhost:5000`. La variable de puerto del servidor es distinta. Nada en `server/` asigna `SERVER_PORT` a `5000`. TBD: to be confirmed by STDM.

## Base de datos

Al arrancar, TypeORM está configurado para ejecutar migraciones (`migrationsRun: true`) y no para autosincronizar el esquema (`synchronize: false`).

La migración inserta estas filas en `pokemon` (el valor de la columna `type` en el SQL es el literal `Type`; el cuarto nombre está escrito `Bulbasur` en la migración):

| id | name | attack | defense | hp | speed |
| --- | --- | --- | --- | --- | --- |
| `pokemon-1` | Pikachu | 4 | 3 | 3 | 6 |
| `pokemon-2` | Charmander | 4 | 3 | 3 | 4 |
| `pokemon-3` | Squirtle | 3 | 4 | 3 | 3 |
| `pokemon-4` | Bulbasur | 4 | 3 | 3 | 3 |
| `pokemon-5` | Eevee | 4 | 3 | 4 | 5 |

El `imageUrl` de cada fila es una URL de recursos estáticos de `pokemon.com`, tal como está escrita en la migración.

Scripts de migración definidos en `server/package.json` (pasan `$npm_config_name` a la CLI de TypeORM donde se indica):

| Script | Cadena del comando |
| --- | --- |
| `typeorm` | `ts-node ./node_modules/typeorm/cli` |
| `migration-create` | `npm run typeorm -- migration:create ./src/migrations/$npm_config_name` |
| `migration-generate` | `npm run typeorm -- -d ./src/ormconfig.ts migration:generate ./src/migrations/$npm_config_name` |
| `migration-run` | `npm run typeorm migration:run -- -d ./src/ormconfig.ts` |
| `migration-revert` | `npm run typeorm -- -d ./src/ormconfig.ts migration:revert` |

## Ejecutar el servidor

Desde `server/`:

```bash
npm run start
```

Ese script es `nest start`.

Otros scripts de ejecución que existen:

| Script | Cadena del comando |
| --- | --- |
| `start:dev` | `nest start --watch` |
| `start:debug` | `nest start --debug --watch` |
| `start:prod` | `node dist/main` |
| `build` | `nest build` |

`start:prod` ejecuta el archivo compilado `dist/main`. `build` es el script que produce `dist/` (`server/tsconfig.json` define `"outDir": "./dist"`). `server/.gitignore` ignora `/dist`.

## Ejecutar el cliente

Desde `client/`:

```bash
npm start
```

Ese script es `react-scripts start`.

`client/src/apis/client.tsx` crea axios con `baseURL: process.env.REACT_APP_SERVER_API`. El `client/.env` versionado define `REACT_APP_SERVER_API="http://localhost:5000"`.

Existe `npm run build` (`react-scripts build`). Existe `npm run eject` (`react-scripts eject`). El README del cliente describe eject como una operación de una sola vía. Este proceso no usa eject.

`client/public/index.html` tiene `<title>React App</title>` y la meta descripción de Create React App. El encabezado visible que renderiza React es "Battle of Pokemon" (`client/src/componenets/Header.tsx`).

## Superficie HTTP

Rutas definidas en los controladores de Nest:

| Método | Ruta | Manejador | Respuesta que devuelve el código |
| --- | --- | --- | --- |
| `GET` | `/` | `AppController.getHello` | La cadena `Hello World!` (`server/src/app.service.ts`) |
| `GET` | `/pokemons` | `PokemonsController.getPokemons` | `Pokemon[]` de `pokemonRepository.find()` |
| `POST` | `/battles` | `BattlesController.getBattleResult` | `BattleResponseDto` con `winnerId` |

`POST /battles` espera un cuerpo con `leftId` y `rightId` (`BattlePlayersDto`). `BattlesService.fight` carga ambos Pokémon, llama a `getWinner` en `server/src/utils/util.ts`, guarda una fila `battle` (`player1Id`, `player2Id`, `win`) y devuelve `{ winnerId }`.

El cliente llama a esas rutas de batalla y de listado en `client/src/apis/api.tsx`. Si fallan, `listAllPokemons` devuelve `[]` y `getFightingResult` devuelve `null`.

Columnas de `Pokemon` en `server/src/pokemon/models/pokemon.entity.ts`: `id`, `name`, `attack`, `defense`, `hp`, `speed`, `type`, `imageUrl`.

Columnas de `Battle` en `server/src/battle/models/battle.entity.ts`: `id` (generado), `player1Id`, `player2Id`, `win`.
