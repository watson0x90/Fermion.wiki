# Contributing &amp; Development

If Fermion is useful in your work, pull requests, bug reports and feature requests are welcome.

## Architecture

Fermion is an Electron app with a strict split between its two halves:

- **Main process** (`Fermion/core.js`, `Fermion/src/frida-service.js`): owns Frida and every privileged operation.
- **Renderer** (`Fermion/src/ui`, React + TypeScript + Redux Toolkit): the interface. It runs with `contextIsolation` on and `nodeIntegration` off, and reaches the main process only through the `window.fermion` bridge defined in `Fermion/src/preload-api.js`. Frida operations go through one allow-list in `Fermion/src/frida-ipc.js`.

The renderer shows text produced by the process being instrumented, so it is treated as untrusted: arguments are validated in the main process, and target-supplied strings are never inserted as HTML.

Fermion's own helper scripts, which run inside the target, live in `Fermion/src/tools`: `repl-agent.js` (REPL), `hooks-agent.js` (Hooks), `inspector-agent.js` (Inspector) and `trace.js` (Graph).

## Build &amp; test commands

From the `Fermion` folder:

| Command | What it does |
|---|---|
| `npm run build` | Bundles the interface and generates the REPL help index |
| `npm run watch` | Rebuilds the interface on change |
| `npm start` | Builds, then launches the app |
| `npm run typecheck` | TypeScript check |
| `npm run lint` | ESLint |
| `npm run test:unit` | Component tests (Vitest) |
| `node --test src/*.test.js` | Main-process and agent unit tests |
| `node scripts/ui-smoke.js` | Launches the real app and checks that it renders |
| `node scripts/ui-test-*.js` | End-to-end tests that drive the real app (terminal, toolbar, dialogs, editor files, packages, TypeScript, coverage, memory watch, heap tracking, names for addresses, strings and references, hook presets, settings, detach, process tree, REPL, hooks, inspector, graph, launch, child processes, saved hooks and bookmarks, attach), plus `ui-test-workflow.js`, one session that uses them together |
| `node scripts/docs-screenshots.js` | Regenerates the screenshots in the README (Windows) |

The end-to-end tests that attach to a process report `SKIP` where the operating system forbids attaching, which includes GitHub's Linux runners. They run in full on a machine that can attach.

## Cutting a release (maintainers)

Releases are intentional and maintainer-driven. Pushing a version tag runs [`.github/workflows/release.yml`](https://github.com/watson0x90/Fermion/blob/master/.github/workflows/release.yml), which builds Windows, Linux and macOS (arm64) packages, launches each one to check that it starts and renders, and publishes a GitHub release with the zipped artifacts:

```
# bump "version" in Fermion/package.json, commit, then:
git tag v2.1.7
git push origin v2.1.7
```

## Notes

- Version-by-version changes are in the [changelog](https://github.com/watson0x90/Fermion/blob/master/CHANGELOG.txt).
- Ideas that may come next are in the [roadmap](https://github.com/watson0x90/Fermion/blob/master/ROADMAP.md).

## Special thanks

- [Ruben Boonen (@FuzzySec)](https://twitter.com/FuzzySec), who created Fermion.
- [Ole André V. Ravnås](https://twitter.com/oleavr) for Frida, and for his patience answering questions about Frida, NodeJS and Monaco.
- [mattahan](https://www.deviantart.com/mattahan), whose Buuf icon is used for the Windows package.
- @MiscMisty, @lez0sec and @berkayyildi for contributing time and code to Fermion.
