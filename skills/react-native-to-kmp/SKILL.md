---
name: react-native-to-kmp
description: Migrate a screen or component in an existing React Native app to Kotlin Multiplatform and Compose Multiplatform with RN2KMP. Use for incremental migration, including integrating a Compose screen into an existing React Native route and verifying behavioral parity. For planning requests, identify the first slice and its checks before any implementation.
license: Apache-2.0
---

# Migrate a React Native screen to KMP

Use one route or component as the unit of migration. Work within the scope the user requested and retain the existing navigation and rollout controls during coexistence.

1. **Find the boundary.** Locate the existing route, its params, the screen, data and state sources, effects and callbacks. Record the behaviors that matter for this screen, such as loading, retry, actions, back navigation or deep links. Identify any platform behavior or dependency that should stay on the React Native side for this slice.
2. **Check the setup.** Find the KMP module and existing RN2KMP configuration. Check the React Native architecture, Android and iOS targets and project versions. Read [install and export](references/install-and-export.md) if the plugin needs wiring or you are adding an export. For a planning-only request, return the proposed slice, blockers, rollback and checks here.
3. **Implement the slice.** Keep state and UI ownership explicit. Export the composable from KMP and pass the route data as typed props. Map navigation callbacks back to the existing React Native router. Reuse an existing switch or flag when a rollback path is requested or already part of the rollout. For a staged rollout, keep the old screen selectable through the same route and choose its default with the user’s existing rollout policy.
4. **Regenerate and verify.** Regenerate the bindings when the exported API changes. Check the generated TypeScript, build with the project’s existing commands and compare the selected behaviors on Android and iOS where available. Exercise opening the screen through navigation and returning to it. If there is a switch, exercise both choices through the same route. Report the commands and checks that ran and any platforms or scenarios still unverified.

Use the [navigation guide](https://rn2kmp.dev/migration/navigation/) for router and Fabric behavior. The [Pokédex demo](https://github.com/rn2kmp/demo-pokedex) shows independent list and detail switches with the same Expo Router routes.
