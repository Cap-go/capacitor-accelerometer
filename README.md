# @capgo/capacitor-accelerometer

Read raw accelerometer data on iOS, Android and the web with one API, as the latest sample or as a live stream. Build motion features, games and gesture detection without paid plugins.

<a href="https://capgo.app/?ref=plugin_accelerometer"><img src="https://capgo.app/readme-banner.svg?repo=Cap-go/capacitor-accelerometer" alt="Capgo - Build Capacitor apps with AI, ship updates instantly" /></a>

<div align="center">
  <p><b>Capgo</b>: push fixes to your Capacitor users in minutes, build signed iOS and Android apps without a Mac, and roll back in one click.</p>
  <h2><a href="https://capgo.app/register/?ref=plugin_accelerometer">➡️ Get started for free</a></h2>
  <p>14-day unlimited free trial. No credit card required</p>
</div>

> 🤖 **Building with an AI coding agent?** Install [Capgo skills](https://capgo.app/skills/?ref=plugin_accelerometer) so Claude Code, Codex, Cursor, Copilot, or Gemini CLI know how to install and use `@capgo/capacitor-accelerometer` in your Capacitor app: `npx skills add Cap-go/capgo-skills`. Then ask your agent: *"Add @capgo/capacitor-accelerometer to my Capacitor app and wire it up."* [Agent setup guides](https://capgo.app/agents/?ref=plugin_accelerometer) · [Hosted MCP](https://capgo.app/docs/ai/mcp/?ref=plugin_accelerometer)

<p align="center">
  <img src="https://raw.githubusercontent.com/Cap-go/capacitor-accelerometer/main/assets/github-social-preview.png" alt="@capgo/capacitor-accelerometer for Capacitor apps" width="300" />
</p>

## Built and maintained with AI

We build, improve and fix our plugins with heavy use of AI, so issues usually get fixed in under a day and pull requests get feedback the same day. A human still reviews, tests and merges 50+ pull requests daily.

- Most plugin issues get a fix pull request the same day, often within a couple of hours, and are usually resolved in one to two days.
- Every pull request goes through our AI review system, usually within minutes.
- Our AI pre-checks tests, code review, conventions and security, then a human reviews, tests and merges.
- A human, Martin, reviews, tests and merges 50+ pull requests every day.
- In the last 90 days, 95% of plugin issues were resolved.

[Learn more about how we build with AI](https://capgo.app/docs/plugins/ai-engineering/)

## Key features

- **Latest sample**: `getMeasurement()` returns the latest cached x, y and z acceleration from Core Motion on iOS, `SensorManager` on Android and browser motion events on web. Before the first web motion event it returns zeros.
- **Live updates**: `startMeasurementUpdates()` streams readings to the `measurement` listener until `stopMeasurementUpdates()`.
- **Availability check**: `isAvailable()` reports accelerometer availability on iOS and Android, and browser motion API support on web.
- **Permissions**: `checkPermissions()` and `requestPermissions()` handle motion access where the platform requires it.
- **Platforms**: iOS, Android and Web. iOS uses Core Motion, Android uses `SensorManager`, and web listens to browser motion events.

## Why Capacitor Accelerometer?

The only **free** and **maintained** Capacitor plugin for accelerometer access. Other plugins are either paid or no longer updated. This plugin provides:

- **Up-to-date implementation** - Uses the latest APIs across all platforms
- **Consistent JavaScript API** - Same interface as popular paid alternatives
- **Cross-platform** - Works on iOS, Android, and Web
- **Permission handling** - Built-in permission management
- **Real-time streaming** - Listen to continuous accelerometer updates

Perfect for fitness apps, games, gesture detection, and motion-based interfaces.

## Documentation

The most complete doc is available here: https://capgo.app/docs/plugins/accelerometer/

## Compatibility

| Plugin version | Capacitor compatibility | Maintained |
| -------------- | ----------------------- | ---------- |
| v9.\*.\* | v9.\*.\* | ✅ |
| v8.\*.\* | v8.\*.\* | On demand |
| v7.\*.\*       | v7.\*.\*                | On demand   |
| v6.\*.\*       | v6.\*.\*                | ❌          |
| v5.\*.\*       | v5.\*.\*                | ❌          |

> **Note:** The major version of this plugin follows the major version of Capacitor. Use the version that matches your Capacitor installation (e.g., plugin v9 for Capacitor 9). Only the latest major version is actively maintained.

## Migrating from v8 to v9

v9 of `@capgo/capacitor-accelerometer` targets Capacitor 9. Update Capacitor and this plugin together, then sync the native projects:

```bash
npm install @capacitor/core@^9.0.0 @capacitor/cli@^9.0.0 @capacitor/ios@^9.0.0 @capacitor/android@^9.0.0 @capgo/capacitor-accelerometer@^9.0.0
npx cap sync
```

Capacitor 9 needs Node.js 24+, iOS 16+ (Xcode 27) and Android minSdk 26 / compileSdk 37. Follow the official [Capacitor 9 update guide](https://capacitorjs.com/docs/updating/9-0) for the app side changes.

No plugin API was removed: the JavaScript API of v9 is the same as v8.

## Install

You can use our AI-Assisted Setup to install the plugin. Add the Capgo skills to your AI tool using the following command:

```bash
npx skills add https://github.com/cap-go/capacitor-skills --skill capacitor-plugins
```

Then use the following prompt:

```text
Use the `capacitor-plugins` skill from `cap-go/capacitor-skills` to install the `@capgo/capacitor-accelerometer` plugin in my project.
```

If you prefer Manual Setup, install the plugin by running the following commands and follow the platform-specific instructions below:

```bash
npm install @capgo/capacitor-accelerometer
npx cap sync
```

## Configuration

### iOS

Add the following to your app's `Info.plist`. iOS requires this key before the Motion & Fitness permission dialog can appear:

```xml
<key>NSMotionUsageDescription</key>
<string>We need access to motion data to read accelerometer measurements</string>
```

Then call `requestPermissions()` (or start measurement updates) to trigger the system prompt.

### Android

No additional configuration is required. Android does not expose a dedicated runtime permission for raw accelerometer access on supported devices.

## API

<!-- capgo-related-plugins:start -->
## Related Capgo Plugins

### Looking for a smaller, single-purpose plugin?

If you only need one isolated capability from this plugin without the full feature set:

- [`@capgo/capacitor-shake`](https://github.com/Cap-go/capacitor-shake) ([docs](https://capgo.app/docs/plugins/shake/)) — Focused alternative if you only need Detecting physical device shake gestures derived from the accelerometer. Zero-math, event-only shake gesture detector (`shake` listener) when you don't need raw 3-axis accelerometer streams.

### Complementary Capgo plugins

- [`@capgo/capacitor-compass`](https://github.com/Cap-go/capacitor-compass) ([docs](https://capgo.app/docs/plugins/compass/)) — Magnetic and true compass heading plus calibration accuracy monitoring. Orientation sensor sibling to `capacitor-accelerometer`.

<!-- capgo-related-plugins:end -->

<docgen-index>

* [`getMeasurement()`](#getmeasurement)
* [`isAvailable()`](#isavailable)
* [`startMeasurementUpdates()`](#startmeasurementupdates)
* [`stopMeasurementUpdates()`](#stopmeasurementupdates)
* [`checkPermissions()`](#checkpermissions)
* [`requestPermissions()`](#requestpermissions)
* [`addListener('measurement', ...)`](#addlistenermeasurement-)
* [`removeAllListeners()`](#removealllisteners)
* [`getPluginVersion()`](#getpluginversion)
* [Interfaces](#interfaces)
* [Type Aliases](#type-aliases)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

Capacitor plugin contract for working with the device accelerometer.

### getMeasurement()

```typescript
getMeasurement() => Promise<GetMeasurementResult>
```

Get the most recent accelerometer sample that was recorded by the native layer.

**Returns:** <code>Promise&lt;<a href="#measurement">Measurement</a>&gt;</code>

**Since:** 1.0.0

--------------------


### isAvailable()

```typescript
isAvailable() => Promise<IsAvailableResult>
```

Check if the current device includes an accelerometer sensor.

**Returns:** <code>Promise&lt;<a href="#isavailableresult">IsAvailableResult</a>&gt;</code>

**Since:** 1.0.0

--------------------


### startMeasurementUpdates()

```typescript
startMeasurementUpdates() => Promise<void>
```

Begin streaming accelerometer updates to the JavaScript layer.

Call {@link addListener} with the `measurement` event to receive the updates.

**Since:** 1.0.0

--------------------


### stopMeasurementUpdates()

```typescript
stopMeasurementUpdates() => Promise<void>
```

Stop streaming accelerometer updates started via {@link startMeasurementUpdates}.

**Since:** 1.0.0

--------------------


### checkPermissions()

```typescript
checkPermissions() => Promise<PermissionStatus>
```

Return the current permission state for accessing motion data.

On platforms without explicit permissions this resolves to `granted`.

**Returns:** <code>Promise&lt;<a href="#permissionstatus">PermissionStatus</a>&gt;</code>

**Since:** 1.0.0

--------------------


### requestPermissions()

```typescript
requestPermissions() => Promise<PermissionStatus>
```

Request permission to access motion data if supported by the platform.

**Returns:** <code>Promise&lt;<a href="#permissionstatus">PermissionStatus</a>&gt;</code>

**Since:** 1.0.0

--------------------


### addListener('measurement', ...)

```typescript
addListener(eventName: 'measurement', listenerFunc: (event: MeasurementEvent) => void) => Promise<PluginListenerHandle>
```

Listen for measurement updates.

| Param              | Type                                                                    | Description                                |
| ------------------ | ----------------------------------------------------------------------- | ------------------------------------------ |
| **`eventName`**    | <code>'measurement'</code>                                              | Only the `measurement` event is supported. |
| **`listenerFunc`** | <code>(event: <a href="#measurement">Measurement</a>) =&gt; void</code> | Callback invoked with each measurement.    |

**Returns:** <code>Promise&lt;<a href="#pluginlistenerhandle">PluginListenerHandle</a>&gt;</code>

**Since:** 1.0.0

--------------------


### removeAllListeners()

```typescript
removeAllListeners() => Promise<void>
```

Remove all listeners that have been registered on the plugin.

**Since:** 1.0.0

--------------------


### getPluginVersion()

```typescript
getPluginVersion() => Promise<{ version: string; }>
```

Get the native Capacitor plugin version.

**Returns:** <code>Promise&lt;{ version: string; }&gt;</code>

**Since:** 1.0.0

--------------------


### Interfaces


#### Measurement

The x, y and z axis acceleration values reported by the device motion sensors.

| Prop    | Type                | Description                            | Since |
| ------- | ------------------- | -------------------------------------- | ----- |
| **`x`** | <code>number</code> | The acceleration on the x-axis in G's. | 1.0.0 |
| **`y`** | <code>number</code> | The acceleration on the y-axis in G's. | 1.0.0 |
| **`z`** | <code>number</code> | The acceleration on the z-axis in G's. | 1.0.0 |


#### IsAvailableResult

Result returned by {@link CapacitorAccelerometerPlugin.isAvailable}.

| Prop              | Type                 | Description                                                 | Since |
| ----------------- | -------------------- | ----------------------------------------------------------- | ----- |
| **`isAvailable`** | <code>boolean</code> | Whether an accelerometer sensor is available on the device. | 1.0.0 |


#### PermissionStatus

Permission information returned by {@link CapacitorAccelerometerPlugin.checkPermissions}
and {@link CapacitorAccelerometerPlugin.requestPermissions}.

| Prop                | Type                                                                                  | Description                                                             | Since |
| ------------------- | ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----- |
| **`accelerometer`** | <code><a href="#accelerometerpermissionstate">AccelerometerPermissionState</a></code> | The permission state for accessing motion data on the current platform. | 1.0.0 |


#### PluginListenerHandle

| Prop         | Type                                      |
| ------------ | ----------------------------------------- |
| **`remove`** | <code>() =&gt; Promise&lt;void&gt;</code> |


### Type Aliases


#### GetMeasurementResult

Alias for the most recent measurement.

<code><a href="#measurement">Measurement</a></code>


#### AccelerometerPermissionState

Permission state union including `limited` for platforms that can throttle motion access.

<code><a href="#permissionstate">PermissionState</a> | 'limited'</code>


#### PermissionState

<code>'prompt' | 'prompt-with-rationale' | 'granted' | 'denied'</code>


#### MeasurementEvent

Event payload emitted when {@link CapacitorAccelerometerPlugin.startMeasurementUpdates}
is active.

<code><a href="#measurement">Measurement</a></code>

</docgen-api>

### Credit

This plugin was inspired from: https://github.com/kesha-antonov/react-native-background-downloader
