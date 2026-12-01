# Install RN2KMP and export a screen

## Gradle and the generated package

- Use the repository’s existing compatible RN2KMP version when the plugin is installed. For a new installation, use the [RN2KMP quickstart](https://rn2kmp.dev/docs/quickstart/) and verify its current requirements and published version.
- Locate the KMP module and its Android and iOS targets. Apply `dev.rn2kmp` to that module and set `rn2kmp.packageDirectory` inside the React Native app. Keep an existing KMP Maven group and version. The generated Android project uses those coordinates.
- Run the module’s `generateReactNativeBindings` task from the KMP project. For a module named `shared`, use `./gradlew :shared:generateReactNativeBindings`.
- Register the generated npm package as a file dependency using the React Native project’s package manager. Generate it before installing dependencies on a clean checkout. Use the existing native build workflow. An Expo app needs a development build with the generated native code.
- Change the Kotlin declarations and Gradle configuration at their source. Regeneration overwrites generated bindings.

## Compose boundary

Export a public composable with `@ReactNativeComponent`. Ordinary parameters become props. Supported callbacks returning `Unit` become events. Give Compose-only `Modifier` and slot parameters Kotlin defaults. Follow the [compiler annotation and type reference](https://github.com/rn2kmp/compiler#annotations) for the shapes supported by the project’s version.

Use the existing JS route to convert router params into the Kotlin prop types. For a list that opens a detail route, a callback such as `onItemClick(id)` can call the router from React Native. Let the route continue to own back behavior and any deep links. When testing a detail route, open it from the list and go back before reopening it so the checks cover the hosted view’s navigation lifecycle.

If the first slice only moves data access, an exported Kotlin `suspend` function can return a `Promise` to the existing React Native screen. Keep the existing source of truth for live state unless the migration explicitly changes state ownership.
