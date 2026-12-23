# Change Log

## 3.0.9

### Patch Changes

- 28e4b35: Updated dependencies.
- Updated dependencies [28e4b35]
    - @elgato/utils@0.7.2
    - @streamdeck/core@0.1.3

## 3.0.8

### Patch Changes

- f4e012a: Removed Node.js 20 from the SDK documentation for Stream Deck 7.1 onwards.
- @streamdeck/core@0.1.2
    - @elgato/utils@0.7.1

## 3.0.7

### Patch Changes

- 4b1e25f: Fixed the `uncaughtException` handler terminating the plugin when the exception cannot be logged.
- Updated dependencies [83bf31f]
- Updated dependencies [4b1e25f]
    - @elgato/utils@0.7.1
    - @streamdeck/core@0.1.1

## 3.0.6

### Patch Changes

- 95c0459: Use Node.js 24 in the SDK documentation's example manifests and debugging instructions.

## 3.0.5

### Patch Changes

- 9d9636e: Updated Stream Deck app API types and enums (e.g. `DeviceType`, `Target`, `RegistrationInfo`) to be sourced from the new `@streamdeck/core` package. These types remain exported from `@elgato/streamdeck`, and its public API is unchanged.
- 4ce109a: Ship the SDK documentation with the package, in `docs/`, alongside an `AGENTS.md` that points agents to it.
- Updated dependencies [9d9636e]
- Updated dependencies [4ba022b]
- Updated dependencies [4ba022b]
- Updated dependencies [4ba022b]
- Updated dependencies [4ba022b]
- Updated dependencies [4ba022b]
- Updated dependencies [4ba022b]
    - @streamdeck/core@0.1.0
    - @elgato/utils@0.7.0

## 3.0.4

### Patch Changes

- 67d39eb: Updated TypeScript configuration to use @elgato/tsconfig.
- Updated dependencies [835f07a]
- Updated dependencies [835f07a]
- Updated dependencies [835f07a]
- Updated dependencies [21893cf]
    - @elgato/schemas@0.6.0
    - @elgato/utils@0.6.2

## 3.0.3

### Patch Changes

- Updated dependencies [6a57d80]
    - @elgato/schemas@0.5.3

## 3.0.2

### Patch Changes

- 2bfaf9a: Removed dependency on prettier, in favor of monorepo formatting.
- Updated dependencies [2bfaf9a]
- Updated dependencies [3a801e8]
    - @elgato/schemas@0.5.2
    - @elgato/utils@0.6.1

## 3.0.1

### Patch Changes

- Updated dependencies [9c73dea]
    - @elgato/schemas@0.5.1

## 3.0.0

### Major Changes

- add8bb3: Added support for Stream Deck Neo Infobar.
- add8bb3: Updated `getSettings` and `setSettings` so that the settings type is correctly bound to the type defined on the action.
- add8bb3: Updated `onDidReceiveSettings` and `onDidReceiveGlobalSettings` to only fire when settings are changed in the property inspector (requires Stream Deck 7.1 or higher). This behavior can be temporarily reverted by configuring `streamDeck.settings.useLegacySettingsBehavior` to be `true`.
- add8bb3: Removed `useExperimentalMessageIdentifiers`, now enabled by default.
- add8bb3: Updated `Action` type to represent a union of possible action types, such as key, dial, or Neo Infobar.
- add8bb3: `Action`, `KeyAction`, `DialAction`, and `NeoInfobarAction` types now require their setting type be defined.
- add8bb3: Removed `getSecrets` API.

## 2.1.2

### Patch Changes

- Updated dependencies [483f918]
- Updated dependencies [483f918]
- Updated dependencies [483f918]
    - @elgato/utils@0.6.0

## 2.1.1

### Patch Changes

- Updated dependencies [cf56a87]
- Updated dependencies [cf56a87]
- Updated dependencies [cf56a87]
- Updated dependencies [cf56a87]
    - @elgato/utils@0.5.0

## 2.1.0

### Minor Changes

- 56fa44e: Add cache for action settings.

### Patch Changes

- a884b77: Updated readme to specify Node.js 24 and Stream Deck 7.1 requirements.

## 2.0.4

### Patch Changes

- bd96e2f: Fixed npm access.

## 2.0.3

### Patch Changes

- 548f78e: Added support for continuous deployment.

## 2.0.2

### Patch Changes

- Update schemas and external dependencies.

## 2.0.1

### Patch Changes

- Retain settings type when type-narrowing from `Action<T>` to `KeyAction<T>` or `DialAction<T>`(fhollermayer) [#132](https://github.com/elgatosf/streamdeck/pull/132).

## 2.0.0

### Major Changes

- Added support for DRM protection.
- Added support for embedded resources.
- Added `onDidReceiveResources` to `SingletonAction`.
- Added `setResources(resources)` to action.
- Added `getResources()` to action.
- Added support for experimental message identifiers.
- Streamlined sending messages to the UI:
    - Before: `streamDeck.ui.current?.sendToPropertyInspector(...)`
    - After: `streamDeck.ui.sendToPropertyInspector(...)`
- Streamlined property inspector action information:
    - Before: `streamDeck.ui.current?`
    - After: `streamDeck.ui.action`
- Removed manifest namespace.
- Removed browser import.
- Removed property inspector types and routing.
- Updated module resolution to `NodeNext` for better interoperability.
- Removed rollup bundling to improve dependency resolution.
- Updated manifest parsing to be optional.

## 1.4.1

### Patch Changes

- Add SDK version compatibility check.

## 1.4.0

### Minor Changes

- Add `streamDeck.devices.onDidChange` event; occurs when a device name or size changes.
- Device size now reflects visible canvas size of scalable devices, for example Stream Deck Mobile and Virtual Stream Deck.

## 1.3.1

### Patch Changes

- Update reading of the manifest to be lazy to improve mocking within tests.

## 1.3.0

### Minor Changes

- Add support for serializing enumerable collections.
- Improve documentation for profile switching.
- Update dependencies.

## 1.2.1

### Patch Changes

- Update `@elgato/schemas` dependency.
- Fix Node.js engine requirements.

## 1.2.0

### Minor Changes

- Add support for Chinese (Traditional).
- Fix types of `EventEmitter` event arguments.

## 1.1.0

### Minor Changes

- Add [`.drop()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Iterator/drop), [`.flapMap()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Iterator/flatMap), [`.take()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Iterator/take), and [`.toArray()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Iterator/toArray) iterator helper polyfills to `Enumerable`.
- Update `SingletonAction.actions` to return an `Enumerable`.

## 1.0.1

### Patch Changes

- Update minimum allowed log level in production to be `DEBUG` to assist with debugging (default remains `INFO`).

## 1.0.0

### Minor Changes

- Add action tracking, allowing access to currently visible actions.
    - `streamDeck.actions` — all visible actions.
    - `SingletonAction.actions` — visible actions that match the action's UUID.
- Add `setTitle` to `DialAction`, allowing you to set the title of a layout.
- Add `Enumerable` class for creating readonly collections.
- Add device information to `Action` provided in event arguments.
- Add iterator helpers to `streamDeck.devices` and `streamDeck.actions`.
- Fix missing language support for Korean (ko).
- Fix TypeScript declaration incorrectly exporting types as classes.
- Remove `streamDeck.actions.createController` in favor of `streamDeck.actions.getActionById`.
- Remove `Action.sendToPropertyInspector` in favour of `streamDeck.ui.current.sendToPropertyInspector`.
- Remove `ev.deviceId` in favour of `ev.action.device.id`.
- Rename `onDidConnect` to `onConnected` within the UI.

## 0.4.0-beta

### Minor Changes

- Package can now be imported in both Node.js and the browser (in the scope of a property inspector).
- Add support for property inspector.
    - Add `streamDeck.onDidConnect` event listener.
    - Add `streamDeck.settings` namespace for interacting with settings.
    - Add `streamDeck.system` namespace for system-related operations.
    - Add `streamDeck.plugin` namespace for bi-direction communication with the plugin and the UI.
- Add `isInMultiAction` to the property inspector's action information.
- `Coordinates` type could erroneously have a non-number type for `row`.
- Fix support for allowed types within payloads.
- Fix localization lookup to index from `Localization`.
- Fix race condition when tracking the property inspector.
- Fix `streamDeck.setGlobalSettings` to require settings that extend `JsonObject`.
- Update layout and manifest references to propagate from [`@elgato/schemas`](https://github.com/elgatosf/schemas).
- Localization lookup will now return the key if the resource is not defined.
- Update structure of JSON localizations.
- Update `State` type to allow for more than two states.
- Update routing to prevent exposure of internal messages.
- Update build to export Stream Deck API types.
- Update `ws` dependency.

## 0.3.0

### Minor Changes

- Add cross-compatible event emitter with type support.
- Add pattern validation for manifest's `Version`.
- Add validation of colors defined within the manifest.
- Fix `PayloadObject` not being exported; enables inheritance of actions.
- Fix manifest layout not allowing `$A0` as a pre-defined value.
- Update manifest file path validation to prevent referencing a file outside of the plugin directory.
- Update manifest file path validation to allow periods.
- Update manifest UUID validation to allow more than 3 segments.
- Update manifest UUID validation to prevent underscores.
- Update documentation of `Actions[].Image` to reflect support for .gif files.
- Update default export to be named (improving VSCode intellisense).
- Remove `$A2` incorrectly being listed as a pre-defined layout.

## 0.2.0

### Minor Changes

- Add support for receiving messages via deep-linking.
    - URL format: `streamdeck://plugins/message/<PLUGIN_UUID>/<MESSAGE>`
    - Accessible as part of the `system` namespace, `streamDeck.system.onDidReceiveDeepLink`
- Add support for switching to a specific profile page when calling `switchToProfile`.
- Add `controller` information to `WillAppear` and `WillDisappear` events for multi-actions.
- Add support for Node.js plugins with the `.cjs` or `.mjs` file extensions.
- Add `profiles`, `settings`, `system`, and `ui` namespaces.
- Add `streamDeck.actions.createController(id)` to enable the control of a contextualized action.
- Add `streamDeck.devices.getDeviceBy(deviceId)` to enable the selection of a device by identifier.
- Add `length`, `forEach`, and `[Symbol.iterator]` to `streamDeck.devices` to enable iteration.
- Refactor `streamDeck.devices` to namespace.
- Update manifest JSON schema to support Stream Deck 6.5.
- Improve enum support in manifest and layout JSON schemas.
- Node.js runtime updated to v20.8.1.
- Correctly validate paths without extensions in manifest JSON schema.
- Default `text-overflow` set to `ellipsis` in layout JSON schema.

## 0.1.0

### Minor Changes

- Add Stream Deck communication client (see `streamDeck.client`).
- Add support for receiving all events (Stream Deck 6.4).
- Add support for sending all commands (Stream Deck 6.4).
- Add action routing (see `streamDeck.actions`).
- Add centralized device information tracking (see `streamDeck.devices`).
- Add local file-based logging framework (see `streamDeck.logger`).
- Add localization support (see `streamDeck.i18n`).
- Add manifest information (see `streamDeck.manifest`).
- Add Stream Deck and plugin information (see `streamDeck.info`).
