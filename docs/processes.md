# Processes

English is the source of truth. Spanish mirror: [processes.es.md](processes.es.md).

Entry point: [README.md](../README.md).

## Purpose and scope

This index is the map of how to set up this repository and which commands the packages actually define. It records the branch history that is in git, and it points at one file per process that the tree can support.

In scope:

- What `stdm-la/pokemon-battle` contains (`server/`, `client/`).
- Install, run, and the environment variables the code reads.
- Test, lint, and format scripts that exist in `package.json`.
- The branch and pull-request picture shown by this repository's history and files.

Out of scope for this set, because the repository has no matching config:

- Continuous integration (no `.github/workflows` and no other CI config in the tree).
- Deployment (no Dockerfile, compose file, or hosting config in the tree).
- Rewrites of `server/README.md` (NestJS starter text) or `client/README.md` (Create React App starter text).

The source does not name an STDM vertical (IT, Digital Marketing, or Technical Support). TBD: to be confirmed by STDM.

## Repository setup

There is no root package. `server/package.json` and `client/package.json` are separate npm projects, each with its own `package-lock.json`.

The server process reads `SERVER_PORT`, `DATABASE_TYPE`, and `DATABASE_NAME`. Those values are not stored in a committed server env file. The client reads `REACT_APP_SERVER_API`. The committed `client/.env` sets that variable to `http://localhost:5000`.

Step-by-step commands: [local-setup.md](processes/local-setup.md).

## Branch and PR workflow

What the repository shows today:

- The default branch is `main` (`origin/HEAD` points at `origin/main`).
- History on `main` is one commit: `87718dd` (`87718ddc2e27697587732858c73524fa505f6720`), 2024-05-06, message `Initial commit with backend and frontend`, author Óscar Alemán. That commit landed on `main` itself.
- The tree has no `CONTRIBUTING` file, no pull request template, no `CODEOWNERS`, and no `.github/` directory.
- GitHub Actions workflows for this repository: none (`repos/stdm-la/pokemon-battle/actions/workflows` is an empty list).
- GitHub reports the repository as not archived.

A required review rule, branch protection rule, or naming scheme is not described by any file in the tree. TBD: to be confirmed by STDM.

This documentation does not add a required workflow. Use the process files below for setup and tests.

## Process map

| Process | English | Spanish mirror |
| --- | --- | --- |
| Local setup (install, env, run, HTTP surface) | [processes/local-setup.md](processes/local-setup.md) | [processes/local-setup.es.md](processes/local-setup.es.md) |
| Testing (Jest, e2e, client test, lint, format) | [processes/testing.md](processes/testing.md) | [processes/testing.es.md](processes/testing.es.md) |

There is no `ci.md`: the repository has no CI config. There is no `deployment.md`: the repository has no deploy config.

## Known follow-ups

- Server values for `SERVER_PORT`, `DATABASE_TYPE`, and `DATABASE_NAME` are not in the repository. TBD: to be confirmed by STDM. A committed SQLite file exists at `server/database.sqlite` (tables `pokemon` with 5 rows, `battle` with 23 rows, and `migrations`). Whether that file is the intended `DATABASE_NAME` is not written down. TBD: to be confirmed by STDM.
- Node.js version is not pinned. TBD: to be confirmed by STDM.
- License is `UNLICENSED` on the server package only. No root `LICENSE` file. TBD: to be confirmed by STDM.
- Which STDM vertical owns this repository is not stated in the tree. TBD: to be confirmed by STDM.
- Branch protection and required pull-request reviews are not described in the tree. TBD: to be confirmed by STDM.
- No CI config, so there is no checked-in signal that `npm test` or `npm run test:e2e` passes. The client test in `client/src/App.test.tsx` expects the text `/learn react/i`. `client/src/App.tsx` renders `BoardPage` and does not contain that string. Several server specs only assert that a class is defined, and two of them are named `ContactsService`. See [testing.md](processes/testing.md). A recorded pass or fail is TBD: to be confirmed by STDM.
- `server/README.md` is the NestJS framework starter (English), including Nest's own MIT-license paragraph. It is not a project document. Left unchanged.
- `client/README.md` is the Create React App starter (English). Left unchanged. It still documents `npm start`, `npm test`, `npm run build`, and `npm run eject` for the client package.
- No document in this repository is Spanish-only, so none was left untranslated for that reason.
- No deployment document, hosting target, or production URL is in the tree. TBD: to be confirmed by STDM.
- `class-validator` decorators are on `server/src/battle/dtos/battle.dto.ts`. `server/src/main.ts` does not register a `ValidationPipe`. Behavior of invalid battle bodies is not specified beyond the controller code. TBD: to be confirmed by STDM.
