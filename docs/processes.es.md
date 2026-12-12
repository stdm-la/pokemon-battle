> Espejo en español de docs/processes.md. Fuente de verdad: la versión en inglés; si difieren, prevalece el inglés. Sincronizado en el commit este PR.

# Procesos

El inglés es la fuente de verdad. Este archivo es el espejo de [processes.md](processes.md).

Punto de entrada: [README.md](../README.md) (espejo: [README.es.md](../README.es.md)).

## Propósito y alcance

Este índice describe cómo preparar este repositorio y qué comandos definen realmente los paquetes. Registra el historial de ramas que está en git y apunta a un archivo por cada proceso que el árbol puede sostener.

Dentro del alcance:

- Qué contiene `stdm-la/pokemon-battle` (`server/`, `client/`).
- Instalación, ejecución y las variables de entorno que lee el código.
- Scripts de prueba, lint y formato que existen en `package.json`.
- La imagen de ramas y pull requests que muestran el historial y los archivos de este repositorio.

Fuera del alcance de este conjunto, porque el repositorio no tiene la configuración correspondiente:

- Integración continua (no hay `.github/workflows` ni otra configuración de CI en el árbol).
- Despliegue (no hay Dockerfile, archivo compose ni configuración de hosting en el árbol).
- Reescritura de `server/README.md` (texto de inicio de NestJS) ni de `client/README.md` (texto de inicio de Create React App).

El código no nombra una vertical de STDM (IT, Digital Marketing o Technical Support). TBD: to be confirmed by STDM.

## Preparación del repositorio

No hay un paquete en la raíz. `server/package.json` y `client/package.json` son proyectos npm separados, cada uno con su `package-lock.json`.

El proceso del servidor lee `SERVER_PORT`, `DATABASE_TYPE` y `DATABASE_NAME`. Esos valores no están en un archivo de entorno del servidor incluido en el repositorio. El cliente lee `REACT_APP_SERVER_API`. El archivo versionado `client/.env` asigna esa variable a `http://localhost:5000`.

Comandos paso a paso: [local-setup.es.md](processes/local-setup.es.md).

## Flujo de ramas y pull requests

Lo que el repositorio muestra hoy:

- La rama por defecto es `main` (`origin/HEAD` apunta a `origin/main`).
- El historial en `main` es un commit: `87718dd` (`87718ddc2e27697587732858c73524fa505f6720`), 2024-05-06, mensaje `Initial commit with backend and frontend`, autor Óscar Alemán. Ese commit quedó directamente en `main`.
- El árbol no tiene archivo `CONTRIBUTING`, ni plantilla de pull request, ni `CODEOWNERS`, ni directorio `.github/`.
- Workflows de GitHub Actions de este repositorio: ninguno (la lista `repos/stdm-la/pokemon-battle/actions/workflows` está vacía).
- GitHub informa que el repositorio no está archivado.

Ningún archivo del árbol describe una regla de revisión obligatoria, una regla de protección de rama o un esquema de nombres. TBD: to be confirmed by STDM.

Esta documentación no añade un flujo obligatorio. Usa los archivos de proceso de abajo para la preparación y las pruebas.

## Mapa de procesos

| Proceso | Inglés | Espejo en español |
| --- | --- | --- |
| Preparación local (instalar, entorno, ejecutar, superficie HTTP) | [processes/local-setup.md](processes/local-setup.md) | [processes/local-setup.es.md](processes/local-setup.es.md) |
| Pruebas (Jest, e2e, prueba del cliente, lint, formato) | [processes/testing.md](processes/testing.md) | [processes/testing.es.md](processes/testing.es.md) |

No hay `ci.md`: el repositorio no tiene configuración de CI. No hay `deployment.md`: el repositorio no tiene configuración de despliegue.

## Seguimientos conocidos

- Los valores del servidor para `SERVER_PORT`, `DATABASE_TYPE` y `DATABASE_NAME` no están en el repositorio. TBD: to be confirmed by STDM. Hay un archivo SQLite versionado en `server/database.sqlite` (tablas `pokemon` con 5 filas, `battle` con 23 filas y `migrations`). Si ese archivo es el `DATABASE_NAME` previsto no está escrito. TBD: to be confirmed by STDM.
- La versión de Node.js no está fijada. TBD: to be confirmed by STDM.
- La licencia es `UNLICENSED` solo en el paquete del servidor. No hay un archivo `LICENSE` en la raíz. TBD: to be confirmed by STDM.
- Qué vertical de STDM es dueña de este repositorio no está dicha en el árbol. TBD: to be confirmed by STDM.
- La protección de ramas y las revisiones obligatorias de pull requests no están descritas en el árbol. TBD: to be confirmed by STDM.
- No hay configuración de CI, así que no hay una señal en el repositorio de que `npm test` o `npm run test:e2e` pasen. La prueba del cliente en `client/src/App.test.tsx` espera el texto `/learn react/i`. `client/src/App.tsx` renderiza `BoardPage` y no contiene esa cadena. Varias specs del servidor solo afirman que una clase está definida, y dos se llaman `ContactsService`. Ver [testing.es.md](processes/testing.es.md). Un resultado registrado de pasa o falla es TBD: to be confirmed by STDM.
- `server/README.md` es el texto de inicio del framework NestJS (inglés), incluido el párrafo de licencia MIT del propio Nest. No es un documento del proyecto. Se dejó sin cambios.
- `client/README.md` es el texto de inicio de Create React App (inglés). Se dejó sin cambios. Sigue documentando `npm start`, `npm test`, `npm run build` y `npm run eject` para el paquete del cliente.
- Ningún documento de este repositorio está solo en español, así que ninguno se dejó sin traducir por ese motivo.
- No hay documento de despliegue, destino de hosting ni URL de producción en el árbol. TBD: to be confirmed by STDM.
- Hay decoradores de `class-validator` en `server/src/battle/dtos/battle.dto.ts`. `server/src/main.ts` no registra un `ValidationPipe`. El comportamiento ante cuerpos de batalla inválidos no está especificado más allá del código del controlador. TBD: to be confirmed by STDM.
