# strutvane

## 0.2.1

### Patch Changes

- `npx strutvane` now finds the project inside a Strutvane Docker container on Windows and macOS. Docker Desktop shows a bind-mounted project as owned by root, while the container runs as the `node` user; inside the dev container (`STRUTVANE_IN_CONTAINER=1`) a root-owned project folder is now accepted, the same rule as `@strutvane/framework` 0.5.2. Everywhere else the folder must still belong to the user running the command.

## 0.2.0

### Minor Changes

- 1e58faf: `npx strutvane`, the v2 npx guard. Inside a Strutvane project (the nearest folder whose
  package.json lists `@strutvane/framework`) it runs exactly what `node strut <args>` runs: the
  project's own `strut.js`, or without one the `strutvane` program of the project's installed
  `@strutvane/framework`, with the same Node, no shell, and the exit code or signal passed back.
  Outside a project it only prints: help and `--version` exit 0, `new`/`create`/`init` point to
  `npm create strutvane`, anything else exits 2. It never installs or downloads anything, refuses a
  `strut.js` without the framework in package.json, a project root that is a link, and a framework,
  `strut.js` or bin whose real location is outside the project, and never looks above your home
  folder. Zero dependencies; Node 24.3 or newer.

### Patch Changes

- faea0ff: `npx strutvane` now always suggests `npm create strutvane@latest` (#7). The pre-release `0.2.0-next.0` suggested `npm create strutvane@next`, but create-strutvane has had no `next` tag since every pre-1.0 release moved to `latest`, so the suggested command failed. This release is also the launcher's first plain 0.x version.

## 0.2.0-next.0

### Minor Changes

- `npx strutvane`, the v2 npx guard. Inside a Strutvane project (the nearest folder whose
  package.json lists `@strutvane/framework`) it runs exactly what `node strut <args>` runs: the
  project's own `strut.js`, or without one the `strutvane` program of the project's installed
  `@strutvane/framework`, with the same Node, no shell, and the exit code or signal passed back.
  Outside a project it only prints: help and `--version` exit 0, `new`/`create`/`init` point to
  `npm create strutvane`, anything else exits 2. It never installs or downloads anything, refuses a
  `strut.js` without the framework in package.json, a project root that is a link, and a framework,
  `strut.js` or bin whose real location is outside the project, and never looks above your home
  folder. Zero dependencies; Node 24.3 or newer.
