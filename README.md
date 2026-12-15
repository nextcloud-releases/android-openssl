### 1. Configure the Repository

Add the JitPack repository to your root `settings.gradle` or `settings.gradle.kts` file under the `dependencyResolutionManagement` block.

#### `settings.gradle.kts`

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://jitpack.io")
    }
}

```

#### `settings.gradle`

```groovy
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url 'https://jitpack.io' }
    }
}

```

### 2. Add the Dependency

Choose the method that matches your project setup.

#### Version Catalog

Add the following configuration to your `gradle/libs.versions.toml` file:

```toml
[versions]
androidOpenssl = "3.5.6"

[libraries]
android-openssl = { module = "com.github.nextcloud-releases:android-openssl", version.ref = "androidOpenssl" }

```

Then, reference it in your app-level `build.gradle.kts`:

```kotlin
dependencies {
    implementation(libs.android.openssl)
}

```

#### `app/build.gradle.kts`

```kotlin
dependencies {
    implementation("com.github.nextcloud-releases:android-openssl:3.5.6")
}

```

| | |
|---|---|
| `jni/{abi}/libcrypto.so` | OpenSSL libcrypto |
| `jni/{abi}/libssl.so` | OpenSSL libssl |
| `prefab/modules/crypto/libs/android.{abi}/` | Prefab metadata + headers for NDK linking |
| `prefab/modules/ssl/libs/android.{abi}/` | Prefab metadata + headers for NDK linking |

Headers are shipped per ABI because OpenSSL's generated `configuration.h` differs
between 32- and 64-bit targets.

ABIs: **armeabi-v7a**, **arm64-v8a**, **x86**, **x86_64** · Min API: **28** · NDK: **29**

Set `ABIS` to build a subset, e.g. `ABIS="arm64-v8a" ./build-android.sh 3.5.6`.

```

---

## Technical Specifications

### Minimum Requirements

* **Minimum API Level:** 28
* **Target NDK Version:** 29
* **Supported ABIs:** `arm64-v8a`, `x86_64`

### AAR Architecture & Contents

The package includes precompiled binaries alongside Prefab metadata to allow direct C/C++ linking in your CMake or ndk-build workflows.

| Artifact Path | Description |
| --- | --- |
| `jni/{abi}/libcrypto.so` | Compiled OpenSSL libcrypto binary |
| `jni/{abi}/libssl.so` | Compiled OpenSSL libssl binary |
| `prefab/modules/crypto/` | Prefab metadata and headers for native `crypto` linking |
| `prefab/modules/ssl/` | Prefab metadata and headers for native `ssl` linking |

---

## Compilation & Build Instructions

### On GitHub CI

1. Navigate to the **Actions** tab of the repository.
2. Select the **Build Android OpenSSL AAR** workflow.
3. Click the **Run workflow** dropdown menu.
4. Input your target OpenSSL version (e.g., `3.5.6`) and trigger the execution.

The AAR is attached to the workflow run as an artifact.

### Creating a GitHub Release

Push a tag named `openssl-<version>`. The workflow builds that OpenSSL version and creates a GitHub release with the AAR attached:

```bash
git tag openssl-3.5.6
git push origin openssl-3.5.6
```

### JitPack

Apps consume the AAR from JitPack as `com.github.nextcloud-releases:android-openssl:<tag>`. JitPack builds it from the tag, named `<openssl version>` or `<openssl version>.<build>` (e.g. `3.5.10` or `3.5.10.1`); the first three parts select the OpenSSL release. JitPack caches the build of a tag, so a corrected build needs a new build number.

### Local Environment

Ensure your local machine has `curl`, `make`, and `python3` installed, and that your Android SDK/NDK path is exported.

```bash
# Execute the build script with the target version string
./build-android.sh 3.5.6

```
