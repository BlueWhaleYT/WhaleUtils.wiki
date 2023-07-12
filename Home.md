# Get Started

## Add JitPack repository

In your root `build.gradle`

```groovy
pluginManagement {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```

## Add dependency and module

In your module `build.gradle`

```kotlin
implementation("com.github.BlueWhaleYT:<MODULE_NAME>:<MODULE_VERSION>")
```

# Available modules

## Regular

- `common`
- `file-management`

## Jetpack Compose

- `compose-common`