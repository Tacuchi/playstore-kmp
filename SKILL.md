---
name: playstore-kmp
description: >
  Guide and review the step-by-step preparation of a Kotlin Multiplatform (KMP) project for
  Google Play Store release. Covers keystore generation, signing configuration, ProGuard/R8,
  and AAB build. Use when the user wants to publish, release, deploy, or prepare a KMP app
  for Play Store, or when they mention "composeApp bundleRelease", "KMP release", or "play store kmp".
---

# Play Store Release — Kotlin Multiplatform

Prepare a Kotlin Multiplatform (KMP) project to build a signed Android App Bundle (AAB) ready for Google Play Store.

## Workflow Overview

| Step | Action | Key file |
|------|--------|----------|
| 1 | Generate upload keystore | `upload-keystore.jks` |
| 2 | Create credentials file | `keystore.properties` |
| 3 | Detect Android module and configure signing | `<module>/build.gradle.kts` |
| 4 | Configure ProGuard / R8 | `<module>/proguard-rules.pro` |
| 5 | Build release AAB | CLI |
| 6 | Verify output | CLI + checklist |

**Module detection**: KMP projects use either `composeApp/` (Compose Multiplatform template) or `androidApp/` (classic KMP template) as the Android module. Check which exists before proceeding.

---

## Step 1 — Generate Upload Keystore

```bash
keytool -genkeypair \
  -alias upload \
  -keyalg RSA -keysize 2048 \
  -validity 10000 \
  -storetype PKCS12 \
  -keystore upload-keystore.jks
```

Rules:
- `-validity 10000` = ~27 years. Google requires validity beyond Oct 22 2033.
- `-storetype PKCS12` — industry standard, avoids JKS migration warnings.
- With PKCS12, store password and key password **must be identical**.
- Store the `.jks` outside version control. Recommended: `~/.android/keystores/` or a secrets manager.

---

## Step 2 — Create Credentials File

Create `keystore.properties` in the project root (must NOT be committed):

```properties
storePassword=<your-store-password>
keyPassword=<your-key-password>
keyAlias=upload
storeFile=<absolute-or-relative-path-to-upload-keystore.jks>
```

Add to `.gitignore`:

```gitignore
keystore.properties
*.jks
*.keystore
local.properties
```

---

## Step 3 — Configure Signing in Gradle

KMP projects use **Kotlin DSL only** (`.gradle.kts`). Edit the Android module's `build.gradle.kts` (either `composeApp/build.gradle.kts` or `androidApp/build.gradle.kts`):

```kotlin
import java.util.Properties
import java.io.FileInputStream

val keystoreProperties = Properties().apply {
    val file = rootProject.file("keystore.properties")
    if (file.exists()) load(FileInputStream(file))
}

android {
    signingConfigs {
        create("release") {
            keyAlias = keystoreProperties["keyAlias"] as String
            keyPassword = keystoreProperties["keyPassword"] as String
            storeFile = file(keystoreProperties["storeFile"] as String)
            storePassword = keystoreProperties["storePassword"] as String
        }
    }

    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            signingConfig = signingConfigs.getByName("release")
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
}
```

**Version management**: set `versionCode` and `versionName` in the `android.defaultConfig` block of the same file.

---

## Step 4 — ProGuard / R8

### Android module rules (`<module>/proguard-rules.pro`)

```proguard
# Kotlin
-keep class kotlin.Metadata { *; }
-dontwarn kotlin.**

# Coroutines
-keepnames class kotlinx.coroutines.internal.MainDispatcherFactory {}
-keepnames class kotlinx.coroutines.CoroutineExceptionHandler {}
-keepclassmembers class kotlinx.coroutines.** { volatile <fields>; }

# Kotlin Serialization
-keepattributes *Annotation*, InnerClasses
-dontnote kotlinx.serialization.AnnotationsKt
-keepclassmembers class kotlinx.serialization.json.** { *** Companion; }
-keep,includedescriptorclasses class **$$serializer { *; }
-keepclassmembers class * {
    @kotlinx.serialization.Serializable *;
}

# Ktor Client
-keep class io.ktor.** { *; }
-dontwarn io.ktor.**
-keep class io.ktor.client.engine.** { *; }

# kotlinx.datetime
-keep class kotlinx.datetime.** { *; }
-dontwarn kotlinx.datetime.**

# Compose
-keep class androidx.compose.** { *; }
-dontwarn androidx.compose.**
```

### Shared module consumer rules

If the `shared/` (or `composeApp/`) module exposes library-level ProGuard rules, add `consumerProguardFiles` in the shared module's `build.gradle.kts`:

```kotlin
android {
    defaultConfig {
        consumerProguardFiles("consumer-rules.pro")
    }
}
```

This propagates rules to the consuming Android module automatically.

---

## Step 5 — Build Release AAB

```bash
# For composeApp module
./gradlew :composeApp:bundleRelease

# For androidApp module
./gradlew :androidApp:bundleRelease
```

Useful flags:
- `./gradlew :composeApp:bundleRelease --stacktrace` — full stack trace on errors.
- `./gradlew clean :composeApp:bundleRelease` — clean before building.

Output path (name matches the module):
- `composeApp/build/outputs/bundle/release/composeApp-release.aab`
- `androidApp/build/outputs/bundle/release/androidApp-release.aab`

---

## Step 6 — Verification Checklist

Run these checks before uploading (adjust module name):

```bash
# 1. Verify AAB exists
ls -lh composeApp/build/outputs/bundle/release/composeApp-release.aab

# 2. Verify signing
jarsigner -verify -verbose -certs composeApp/build/outputs/bundle/release/composeApp-release.aab

# 3. Check the signing certificate alias
keytool -printcert -jarfile composeApp/build/outputs/bundle/release/composeApp-release.aab

# 4. Verify versionCode (requires bundletool)
bundletool dump manifest --bundle=composeApp/build/outputs/bundle/release/composeApp-release.aab \
  | grep -E "versionCode|versionName"
```

Checklist:
- [ ] AAB signed with **upload** key (not debug)
- [ ] `versionCode` is higher than the previous upload
- [ ] `versionName` matches intended release
- [ ] `keystore.properties` and `*.jks` are in `.gitignore`
- [ ] `isMinifyEnabled = true` in release build type
- [ ] `isShrinkResources = true` in release build type
- [ ] ProGuard rules cover Ktor, Serialization, and Compose
- [ ] Shared module `consumerProguardFiles` set (if applicable)

---

## Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `ClassNotFoundException: io.ktor.*` at runtime | R8 stripped Ktor engine classes | Add Ktor `-keep` rules to `proguard-rules.pro` |
| `kotlinx.serialization` crash at runtime | `@Serializable` classes stripped by R8 | Add kotlinx-serialization ProGuard rules |
| `Could not resolve :shared` variant | Shared module missing release variant | Ensure shared module has `release` build type or use `matchingFallbacks` |
| `kotlinx.datetime` missing at runtime | R8 removed datetime classes | Add `-keep class kotlinx.datetime.** { *; }` |
| `Missing class: ...` during R8 | R8 strips classes used via reflection | Add `-keep` rules from build error output |

---

## Gotchas

1. **KMP is Kotlin DSL only** — All KMP build files use `.gradle.kts`. Never use Groovy DSL (`.gradle`) in a KMP project — it's not supported by the KMP Gradle plugin.

2. **Output filename = module name** — The AAB is named after the module (`composeApp-release.aab`, not `app-release.aab`). Upload scripts and CI pipelines must use the correct filename.

3. **AGP version compatibility** — KMP projects require specific AGP versions. Check `libs.versions.toml` or `build.gradle.kts` for the AGP version and ensure it matches the Kotlin plugin version. AGP 9/10 introduce breaking changes in the library plugin API.

4. **Shared module variant mismatch** — If the shared module doesn't define a `release` build type, the Android module can't resolve it. Add `matchingFallbacks` or explicitly define build types in the shared module.

5. **`consumerProguardFiles` is per-module** — Each module with library code that uses reflection must publish its own consumer rules. The Android module's `proguard-rules.pro` does NOT apply to library modules automatically.

6. **App Signing by Google Play** — Google re-signs your app with their key. The keystore you generate is the **upload key** only. If you lose it, you can request a reset through the Play Console.
