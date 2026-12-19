# Publicación de packages privados por npm-publisher

> Repos: `services/janis-devops-service` y `packages/npm-publisher` (más `poc-npm-publisher` para beta y QA) · Branch: `ATR-3453-private-packages-publish` · Ticket: [ATR-3453 - Devops - Publicación de packages privados por npm-publisher](https://janiscommerce.atlassian.net/browse/ATR-3453)
> Estado: pendiente de aprobación · Creado: 2026-12-19

## Objetivo

Un package de un repo privado, o privado en npm, se publica con el mismo flujo que uno público: tag, aprobación con TOTP en Devops y publicación de `npm-publisher` por OIDC.

## Contexto

- Hay 5 packages en repos privados: `delivery-helpers`, `picking-helpers`, `app-pda-integration` y `kb-sources` son privados también en npm, y `toolbox` es público en npm. Ya no tienen su action de publicación.
- `npm-publisher` hace el checkout con su `GITHUB_TOKEN`, que no puede leer otros repos privados.
- `NpmRegistry` lee el registry sin credenciales, y para un package privado npm responde 404. Lo usan:
  - el pedido de publicación, para la versión anterior;
  - la verificación;
  - la aprobación, para un package sin reservar;
  - `reserve`;
  - el reconciliador.
- `npm-publisher` publica con `--access public`. En npm 11, `--access` en el publish cambia el acceso de un package existente, igual que `npm access set status`. Un package privado quedaría público.
- Trusted publishing por OIDC funciona con packages privados. Provenance no funciona desde repos privados, pero `npm-publisher` ya publica con `--provenance=false`.
- ATR-3372 agrega a `Credentials/Npm` el token de instalación `npmInstallToken`, de solo lectura sobre `@janiscommerce`.
- `GitHubAppAuth` genera el token de instalación de la App con todos sus permisos y lo cachea 1 hora.
- La sync falla si la visibilidad en GitHub no coincide con la guardada en Devops. El import actualiza la visibilidad guardada.
- En beta y QA, el repo publicador es `poc-npm-publisher`, que tiene el mismo `publish.yml` que `npm-publisher`.

## Alcance

✅ Incluye:
- **Devops, token del checkout:** `GitHubAppAuth` genera un token de instalación limitado a un repo y a `contents: read`, sin cache.
- **Devops, dispatch:** el dispatch pasa a `npm-publisher` dos entradas nuevas:
  - `checkout-token`: el token limitado al repo del package. Va siempre.
  - `npm-token`: el `npmInstallToken` de `Credentials/Npm`. Va vacío si la clave no está cargada.
- **Devops, lecturas de npm:** `NpmRegistry` lee sin credenciales. Si npm responde 404, reintenta con el `npmToken` de `Credentials/Npm`. Aplica a todas sus lecturas.
- **`npm-publisher` y `poc-npm-publisher`, workflow `publish.yml`:**
  - El primer paso del build enmascara las dos entradas.
  - El checkout usa `checkout-token`, y el paso siguiente revoca el token (`DELETE /installation/token`), antes de correr código del package.
  - Si viene `npm-token`, `npm install` usa un `.npmrc` temporal fuera del repo. Se borra antes de `npm test`.
  - Las dos entradas son opcionales.
  - El publish va sin `--access`, así conserva el acceso que el package tiene en npm.
- **Pasos manuales:** los hace un owner de la org.
  - Pasar `npm-publisher` y `poc-npm-publisher` a privados.
  - Correr el import con sync de esos dos repos, para que Devops guarde su visibilidad nueva.
- **Docs:** `docs/internal/github-integration.md` y el README de `npm-publisher`.

❌ NO incluye:
- El alta de un package privado nuevo. `reserve` sigue publicando el placeholder con `--access public`.
- La rotación de los tokens de npm (ATR-3372).
- Reglas de rama y de tags en los repos privados, que el plan de GitHub no permite.
- Detectar si un package tiene dependencias privadas. `npm-token` se pasa siempre que esté cargado.

## Criterios de aceptación

- [ ] El tag de un package privado en npm crea su pedido si la versión anterior está publicada, y lo rechaza si no lo está.
- [ ] Al aprobar el pedido, `npm-publisher` hace el checkout de un repo privado y publica.
- [ ] El build instala una dependencia privada de `@janiscommerce` con `npm-token`.
- [ ] La verificación da por publicada la versión de un package privado, con el trust de `npm-publisher`.
- [ ] Después de publicar, un package privado sigue privado en npm, y uno público sigue público.
- [ ] El token de GitHub que recibe `npm-publisher` solo lee el repo del package y queda revocado antes de `npm install`.
- [ ] Ningún log de `npm-publisher` muestra los tokens.
- [ ] Sin `npmInstallToken` cargado, el dispatch sale con `npm-token` vacío, y un package sin dependencias privadas publica.
- [ ] Los packages públicos publican igual que hoy.

## Plan de archivos

`janis-devops-service`:
- `src/lib/github/app-auth.js` (edit): genera el token limitado a un repo.
- `src/api/publish-request/approve/post.js` (edit): suma las entradas nuevas al dispatch.
- `src/lib/npm-registry.js` (edit): reintenta con autenticación ante un 404.
- `tests/lib/github/app-auth.js`, `tests/api/publish-request/approve/post.js` y `tests/lib/npm-registry.js` (edit o nuevos).
- `docs/internal/github-integration.md` (edit).

`npm-publisher` (y el mismo archivo en `poc-npm-publisher`):
- `.github/workflows/publish.yml` (edit).
- `README.md` (edit).

## Decisiones

- **Los tokens viajan como entradas del dispatch.** Así `npm-publisher` no necesita una App ni secrets propios. Las entradas quedan en el historial del run, pero con el repo privado solo las ven los owners.
- **El token del checkout va siempre, también para repos públicos,** para que haya un solo camino.
- **El token del checkout se revoca apenas termina el checkout.** El código del package nunca lo ve vigente, y en el historial del run queda un token muerto.
- **`npm-token` es `npmInstallToken`, de solo lectura,** nunca el `npmToken` de Devops, que tiene escritura. Durante `npm install` está al alcance de los scripts de instalación del package. Es aceptable porque solo lee, y el pedido de publicación ya marca los cambios en `preinstall`, `install` y `postinstall`.
- **Las lecturas de Devops a npm usan `npmToken`.**
  - No sale de las lambdas de Devops y ya está cargado, así que no hay que esperar a ATR-3372.
  - Primero se lee sin credenciales, así que un token vencido no rompe los packages públicos.
- **El publish va sin `--access`.** Los packages existentes conservan su acceso, y el primer publish de un package nuevo llega con el placeholder ya creado por `reserve`.
- **Orden del pase:**
  1. Pasar a privados `npm-publisher` y `poc-npm-publisher`, y correr el import.
  2. Mergear los workflows. Las entradas nuevas son opcionales, así que la versión actual de Devops sigue funcionando. Al revés, GitHub rechaza el dispatch con entradas que el workflow no declara.
  3. Deployar Devops.

## Abiertas

- Confirmar que la lectura autenticada de una versión privada trae `_npmUser.trustedPublisher.oidcConfigId`. Se valida en beta.
- Prueba en beta: hace falta un repo privado con un package privado en npm. El npm de beta es el real, así que la prueba publica en npm de verdad.
