One of the useful module `file-management` helps you manage and handle files easier. There are two main types in this module.

- `FileUtils`: the basic file management, not recommended for Android 11+
- `SAFUtils`: the file management using Storage Access Framework (SAF)

Remember permissions are required to be set in `AndroidManifest.xml`.

```xml
<!-- optional for SAF -->
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />

<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.MANAGE_EXTERNAL_STORAGE" />
```

Before starting to use the utils, please first declare the instances in your program.

```kt
// Kotlin
val file = FileUtils(this) // optional
val saf = SAFUtils(this)
```

```java
// Java
FileUtils file = new FileUtils(this);
SAFUtils saf = new SAFUtils(this);
```

## Examples

### Basic

Display the real file path of given Uri

```kotlin
// Kotlin
// for file
val path = uri.toRealFilePath()

// for directory (from document tree)
val path = uri.toRealFilePathFromDocumentTree()
```

```java
// Java
// for file
String path = FileExtKt.toRealFilePath(uri);

// for directory (from document tree)
String path = FileExtKt.toRealFilePathFromDocumentTree(uri);
```

### Storage Access Framework (SAF)

Ask to grant All File Access permission

```kotlin
// Kotlin
if (saf.isGrantedExternalStorageAccess()) {
    // actions to do when the permission is granted
} else saf.requestAllFileAccess()
```

```java
// Java
if (saf.isGrantedExternalStorageAccess()) {
    // actions to do when the permission is granted
} else saf.requestAllFileAccess(true)
```

Set permanent access

```kotlin
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent) {
    super.onActivityResult(requestCode, resultCode, data)
    saf.setPermanentAccess(data)
}
```

```java
// Java
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    super.onActivityResult(requestCode, resultCode, data);
    saf.setPermanentAccess(data);
}
```

Select a file and do actions

```kotlin
// Kotlin
val intent = saf.intentOpenDocument
saf.registerActivityResultLauncher(this) { uri ->
    // actions to do after selected file
}.launch(intent)
```

```java
// Java
Intent intent = saf.getIntentOpenDocument();
saf.registerActivityResultLauncher(this, uri -> {
    // actions to do after selected file
    return null;
}).launch(intent);
```