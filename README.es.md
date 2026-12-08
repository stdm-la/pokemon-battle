> Espejo en español de README.md. Fuente de verdad: la versión en inglés; si difieren, prevalece el inglés. Sincronizado en el commit este PR.

# pokemon-battle

Repositorio público: [stdm-la/pokemon-battle](https://github.com/stdm-la/pokemon-battle).

Este repositorio es una demo pequeña de batallas Pokémon con dos paquetes:

- `server/` — API HTTP (NestJS, TypeORM, SQLite) que lista Pokémon y guarda al ganador de una batalla.
- `client/` — interfaz web (React, Material UI) titulada **Battle of Pokemon**. Carga la lista de Pokémon, asigna dos combatientes y envía la batalla a la API.

El encabezado en pantalla "Select your pokemon" está en `client/src/componenets/pokemons/index.tsx`. La lista se llena con `GET /pokemons`. Dos combatientes se eligen al azar cuando llega esa lista. Cada tarjeta de combatiente tiene un botón de icono de refresco que sustituye ese lado por otro Pokémon al azar (`client/src/componenets/battle/BattlePlayer.tsx`). **Start Battle** envía `{ leftId, rightId }` a `POST /battles` y muestra el nombre del ganador durante tres segundos (`client/src/componenets/battle/index.tsx`).

El árbol no indica a qué línea de trabajo de STDM pertenece este proyecto (IT, Digital Marketing o Technical Support). TBD: to be confirmed by STDM.

El inglés es la fuente de verdad. Este archivo es el espejo en español de [README.md](README.md).

Índice de procesos: [docs/processes.md](docs/processes.md) (espejo: [docs/processes.es.md](docs/processes.es.md)).

## Stack

Las versiones de abajo son los rangos de cada `package.json`. No hay un `package.json` en la raíz.

| Paquete | Qué usa |
| --- | --- |
| `server` | NestJS 10 (`@nestjs/common`, `@nestjs/core`, `@nestjs/platform-express`), `@nestjs/config` 3, `@nestjs/typeorm` 10, TypeORM 0.3, `sqlite3` 5, `class-validator` 0.14, `dotenv` 16, TypeScript 5.1, Jest 29, ESLint 8, Prettier 3 |
| `client` | React 18, `react-scripts` 5.0.1 (Create React App), Material UI 5 (`@mui/material`, `@mui/icons-material`, `@mui/lab`), Emotion 11, axios 1.6, zustand 4.5, TypeScript 4.9 |

Ambos directorios tienen un lockfile de npm (`package-lock.json`, `lockfileVersion` 3). No hay `yarn.lock` ni `pnpm-lock.yaml`.

El repositorio no fija una versión de Node.js: no hay campo `engines` ni archivo `.nvmrc`. TBD: to be confirmed by STDM.

## Estado

**Demo.** Criterio a partir del historial del repositorio:

- Un commit, `87718dd` (`87718ddc2e27697587732858c73524fa505f6720`), con fecha 2024-05-06, mensaje `Initial commit with backend and frontend`, autor Óscar Alemán.
- La rama por defecto es `main`. Ese commit es el único commit en `main`.
- GitHub informa el repositorio como público y no archivado. La descripción y la página de inicio en GitHub están vacías. `licenseInfo` es null.
- Hay código de la aplicación, una migración de TypeORM con cinco Pokémon de semilla, un archivo SQLite incluido en el repositorio y una interfaz de batalla, así que no es un placeholder vacío.

No se han añadido commits desde 2024-05-06. Nada en el árbol marca el proyecto como archivo.

## Instalar, ejecutar y probar

Instala y ejecuta cada paquete desde su propio directorio. Los comandos de abajo son scripts que existen en `package.json`. Los valores de entorno del servidor no están en el repositorio. Pasos completos: [docs/processes/local-setup.es.md](docs/processes/local-setup.es.md). Organización de las pruebas: [docs/processes/testing.es.md](docs/processes/testing.es.md).

### Servidor

```bash
cd server
npm install
npm run start
```

`npm run start` ejecuta `nest start`. `server/src/main.ts` escucha en `process.env.SERVER_PORT`. `server/src/ormconfig.ts` lee `DATABASE_TYPE` y `DATABASE_NAME`. No hay `server/.env` (ni `.env.example`) en el repositorio. TBD: to be confirmed by STDM.

Otros scripts definidos en el servidor: `build`, `format`, `start:dev`, `start:debug`, `start:prod` (`node dist/main`), `lint`, `test`, `test:watch`, `test:cov`, `test:debug`, `test:e2e`, `typeorm`, `migration-create`, `migration-generate`, `migration-run`, `migration-revert`.

### Cliente

```bash
cd client
npm install
npm start
```

`npm start` ejecuta `react-scripts start`. El archivo versionado `client/.env` contiene:

```bash
REACT_APP_SERVER_API="http://localhost:5000"
```

`client/src/apis/client.tsx` usa `process.env.REACT_APP_SERVER_API` como `baseURL` de axios. `client/.env` no define `PORT`. El texto de Create React App incluido en `client/README.md` dice que el servidor de desarrollo abre `http://localhost:3000`.

Scripts del cliente que existen: `start`, `build`, `test`, `eject`.

### Pruebas

```bash
cd server && npm test
cd server && npm run test:e2e
cd client && npm test
```

En `client`, `npm test` ejecuta `react-scripts test`, que el README de Create React App describe como modo watch interactivo. Esta documentación no registra si alguna suite pasa o falla. TBD: to be confirmed by STDM.

## Licencia

`server/package.json` define `"license": "UNLICENSED"`. `client/package.json` no tiene campo `license`. No hay un archivo `LICENSE` en el árbol. TBD: to be confirmed by STDM.
