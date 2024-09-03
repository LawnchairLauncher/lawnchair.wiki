This page lists details on how to get started with developing Lawnchair. This page assumes familiarity with Kotlin, Jetpack Compose, and the basics of Android development. We also assume that you've read the Lawnchair contributing guide.

## Common terms
* Workspace - represents the homescreen
* Hotseat - represents the dock
* Allapps - represents the app drawer
* Smartspace - represents At a Glance. The smartspace view actually is one of the QSB views (it acts as the first item spanning the whole grid)
* Quickstep - represents the recents view
* QSB - quick _search bar_. There are three of them: one in the workspace, one in the hotseat, and one in the allapps view.

## Simple tasks
### Adding a new hotseat QSB provider
1. Create a new class in `lawnchair/app/lawnchair/qsb/providers/`. Name it `SearchEngineName`.
2. Make the class inherit from QsbSearchProvider. Visit the other providers for additional examples. For a website, a general template is as follows:
```kotlin
data object Engine : QsbSearchProvider(
    id = "engine",
    name = R.string.search_provider_engine,
    icon = R.drawable.ic_engine,
    packageName = "",
    website = "https://engine-url.com/",
    type = QsbProviderType.WEBSITE,
)
```
3. Add the vector drawables and the missing strings in the `lawnchair/res/` folder.
4. Add the engine name in `QsbSearchProvider`, sorted alphabetically:
```kotlin
sealed class QsbSearchProvider(...) {
     // ...
    companion object {
        // ...
        fun values() = listOf(
            AppSearch,
            EngineName,
            // other engines go here
       )
// ...
```
5. Done! You're ready to open a PR.