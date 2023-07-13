# Reminder

If you're facing error or unexpected issues when using APIs, feel free to start an [Issue](https://github.com/BlueWhaleYT/WhaleUtils/issues).

If you're facing technical problems while programming with APIs, feel free to start a [Discussion](https://github.com/BlueWhaleYT/WhaleUtils/discussions).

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
implementation("com.github.BlueWhaleYT.WhaleUtils:<MODULE_NAME>:<MODULE_VERSION>")
```

# Available modules

## Regular

- `common`
- `file-management`

## Jetpack Compose

- `compose-common`