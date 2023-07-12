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
val file = FileUtils(this) // optional
val saf = SAFUtils(this)
```

## Examples

### Basic

coming soon...

### Storage Access Framework (SAF)

Ask to grant All File Access permission

```kotlin
if (saf.isGrantedExternalStorageAccess()) {
    // Do stuff here if permission is granted
} else saf.requestAllFileAccess()
```

Set permanent access

```kotlin
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent) {
    super.onActivityResult(requestCode, resultCode, data)
    saf.setPermanentAccess(data)
}
```

Select a file and display the real path of the uri.

```kotlin
// Kotlin
val intent = saf.intentOpenDocument
saf.registerActivityResultLauncher(this) { uri ->
    textview.text = uri.toRealFilePath().toString()
}.launch(intent)
```

```java
// Java
Intent intent = saf.getIntentOpenDocument();
saf.registerActivityResultLauncher(this, uri -> {
    textview.setText(FileExtKt.toRealFilePath(uri).toString());
    return null;
}).launch(intent);
```

> Note: if you want to select a folder/directory instead of a file, change them as follows:
>
> `intentOpenDocument` -> `intentOpenDocumentTree`
>
> `toRealFilePath()` -> `toRealFilePathFromDocumentTree()`