# Change Log

## 1.10.8

### Patch Changes

- 28e4b35: Updated dependencies.
- Updated dependencies [28e4b35]
    - @elgato/schemas@0.7.1

## 1.10.7

### Patch Changes

- f4e012a: Updated the plugin template to use `@tsconfig/node24`.
- Updated dependencies [f4e012a]
    - @elgato/schemas@0.7.0

## 1.10.6

### Patch Changes

- e6f27ce: Added an `AGENTS.md` to the template created with `streamdeck create` to assist with accessing documentation included in the `@elgato/streamdeck` and `@elgato/cli` packages.

## 1.10.5

### Patch Changes

- fc61fbb: Ship the CLI documentation with the package, in `docs/`, alongside an `AGENTS.md` that points agents to it.

## 1.10.4

### Patch Changes

- b3807ab: Updated TypeScript configuration to use @elgato/tsconfig.
- Updated dependencies [835f07a]
- Updated dependencies [835f07a]
- Updated dependencies [835f07a]
    - @elgato/schemas@0.6.0

## 1.10.3

### Patch Changes

- Updated dependencies [6a57d80]
    - @elgato/schemas@0.5.3

## 1.10.2

### Patch Changes

- 2bfaf9a: Removed dependency on prettier, in favor of monorepo formatting.
- Updated dependencies [2bfaf9a]
- Updated dependencies [3a801e8]
    - @elgato/schemas@0.5.2

## 1.10.1

### Patch Changes

- Updated dependencies [9c73dea]
    - @elgato/schemas@0.5.1

## 1.10.0

### Minor Changes

- add8bb3: Updated plugin template to support Neo Infobar actions.

## 1.9.0

### Minor Changes

- c6ee022: Migrated repository to new Stream Deck SDK monorepo.

### Patch Changes

- c6ee022: Fixed dry-run from removing existing .sdPlugin files if used with force flag.
- c6ee022: Fixed MemberNode identifiers as a result of updating @humanwhocodes/momoa.
- c6ee022: Fixed an issue whereby tasks running in quiet mode could output text.
- c6ee022: Improved the validation of action identifiers defined within the manifest.
- c6ee022: Fixed a race condition when creating new projects that could result in invalid files.
- c6ee022: Fixed the `outFiles` within the template project.

## 1.8.1

### Patch Changes

- Updated validation to update schemas from https://schemas.elgato.com.

## 1.8.0

### Minor Changes

- Add `--no-file-list` to disable showing the list of files after packaging.

## 1.7.4

### Patch Changes

- Update template to default to Stream Deck 7.1 and Node.js 24.

## 1.7.3

### Patch Changes

- Migrate to `rolldown` for improved CLI build times.
- Update `@elgato/schemas` dependency.

## 1.7.1

### Patch Changes

- Add support for validating JSON files in UTF-8 with BOM.

## 1.7.0

### Minor Changes

- Add smart-formatting of the manifest.json to retain preferred indentation and new-lines.

### Patch Changes

- Update `tar` and `tsup` dependencies.

## 1.6.0

### Minor Changes

- Updated template to use `@elgato/streamdeck` version 2.

## 1.5.1

### Patch Changes

- Reduce strictness of Stream Deck app location checking.

## 1.5.0

### Minor Changes

- Add `list` command to display list of installed plugins.
- Add `unlink` command to unlink installed plugins.

### Patch Changes

- Resolve DEP0190 warning when using Node.js 24 or higher.

## 1.4.0

### Minor Changes

- Update `create` command to show newly created plugins within Stream Deck.

## 1.3.0

### Minor Changes

- Update default minimum version of Stream Deck to 6.5.
- Update sdpi-components to version 4.

## 1.2.0

### Minor Changes

- Update `restart` & `stop` commands utilize deep links.

## 1.1.1

### Patch Changes

- Update default macOS minimum version to 12.
- Update dependencies.

## 1.1.0

### Minor Changes

- Add support for non-standard installation paths on Windows.

## 1.0.1

### Patch Changes

- Update `@elgato/schemas` dependency.
- Fix Node.js engine requirements.

## 1.0.0

### Major Changes

- Update new plugins to use `@elgato/streamdeck` version 1.
- Update CDN of property inspectors.
- Bump dependencies of Stream Deck CLI.
- Bump dependencies of plugins scaffolded with `streamdeck create`.

## 0.3.2

### Patch Changes

- Update template to include a property inspector.
- Update template to auto-resolve JSON schemas for the manifest and layouts.
- Remove subjective VS Code settings.

## 0.3.1

### Patch Changes

- Enable validation of Stream Deck plugins programmatically.

## 0.3.0

### Minor Changes

- Add `streamdeck validate` command for validating Stream Deck plugins.
- Add `streamdeck pack` command for creating `.streamDeckPlugin` files.
- Add `-v` option to display current version of CLI.
- Add "Open in VSCode" prompt, as part of creation wizard, for macOS.
- Update template to `{major}.{minor}.{patch}.{build}` version format.
- Update `streamdeck pack` to automatically adjust version format.

### Patch Changes

- Fix support for Visual Studio integrated terminal.

## 0.2.0

### Minor Changes

- Add [`packageManager`](README.md/#packagemanager) configuration option ([@fcannizzaro](https://github.com/fcannizzaro)).
- Manifest changes now automatically reload the plugin whilst being watched.
- Updated template dependency `@types/node` to add support for `fetch` types.

### Patch Changes

- Fix support for Node v18.

## 0.1.0

### Minor Changes

- Add `create` wizard for quickly scaffolding Stream Deck plugins.
- Add `link` command for linking plugins in-development to Stream Deck.
- Add `restart` plugin; unloads the plugins and re-starts the plugin within Stream Deck.
- Add `stop` plugin; unloads the plugin from Stream Deck.
- Add `dev` mode toggle for managing developer mode.
- Add `config` for managing local configuration.
