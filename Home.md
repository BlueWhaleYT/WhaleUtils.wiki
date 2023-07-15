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

Latest snapshot version: [![](https://jitpack.io/v/BlueWhaleYT/WhaleUtils.svg)](https://jitpack.io/#BlueWhaleYT/WhaleUtils)

```kt
implementation("com.github.BlueWhaleYT.WhaleUtils:<module_name>:<version>")

// example
implementation("com.github.BlueWhaleYT.WhaleUtils:common:f4ee70694b")
```

Latest release version: None

Available modules

- `common`
- `file-management`

- `compose-common`