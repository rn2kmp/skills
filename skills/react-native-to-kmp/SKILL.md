---
name: react-native-to-kmp
description: Migrate a screen or component in an existing React Native app to Kotlin Multiplatform and Compose Multiplatform with RN2KMP. Use for incremental migration, including integrating a Compose screen into an existing React Native route and verifying behavioral parity. For planning requests, identify the first slice and its checks before any implementation.
license: Apache-2.0
---

# Migrate a React Native screen to KMP

Use one route or component as the unit of migration. During coexistence, React Native keeps the route, navigation stack and rollout controls.

1. **Inventory the slice and establish a baseline.** Locate the route, params, state and data owners, effects and callbacks. Run the existing screen or inspect its tests to identify the behaviors to preserve. Include loading, error and retry, navigation, and effects such as analytics or writes when the screen has them. For a planning-only request, return the proposed slice, integration blockers, rollback and checks without changing the app.
2. **Wire the bridge.** Read [install and export](references/install-and-export.md) when setting up RN2KMP, adding or changing an export, or diagnosing missing bindings. It contains the Maven Central lookup, Gradle and npm commands, and a complete example of the Kotlin-to-route boundary. Reuse compatible project configuration.
3. **Move the slice.** Make the route pass typed props and turn Kotlin callbacks into calls to its existing router. Keep data and state ownership explicit. For a staged rollout, use the existing switch or flag where possible and keep the React Native implementation selectable through the same route.
4. **Compare and report.** Build with the project’s native commands and exercise the same cases across available platforms. At minimum, enter the screen through navigation, go back and reopen it. When doing a staged rollout, exercise both implementations through the same route. Report behavioral differences, the commands that ran, and any build or runtime checks still unverified.

The [navigation guide](https://rn2kmp.dev/migration/navigation/) and [Pokédex demo](https://github.com/rn2kmp/demo-pokedex) provide additional examples of keeping Expo Router in control while switching screens independently.
