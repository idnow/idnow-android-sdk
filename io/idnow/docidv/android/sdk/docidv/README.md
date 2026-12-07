# DOCIDV SDK - Android Documentation

[![Platform](https://img.shields.io/badge/Platform-Android-brightgreen.svg)](https://www.android.com/) [![Kotlin](https://img.shields.io/badge/Kotlin-2.3-blue.svg)](https://kotlinlang.org) [![API](https://img.shields.io/badge/API-24%2B-blueviolet.svg)](https://developer.android.com/tools/releases/platforms)

# Table of Contents

* [Overview](#overview)
  * [Requirements](#requirements)
  * [Compatibility, End of Support, End of Life](#compatibility-matrix)
* [Modules Overview](#modules-overview)
  * [Dependency Graph](#dependency-graph)
  * [Core Module](#core-module)
  * [AI Module](#ai-module)
  * [eID Governikus Module](#eid-governikus-module)
* [Integration](#integration)
  * [Repository Setup](#repository-setup)
  * [Dependencies Configuration](#dependencies-configuration)
* [Usage Example](#usage-example)
* [Integrate the NFC Dependency](#integrate-the-nfc-dependency)
* [SDK Error Codes](#sdk-error-codes)
  * [How to Deal with Errors](#how-to-deal-with-errors)

---

## Overview

DOCIDV SDK is a modular Android SDK for identity verification. Starting with version **1.6.0**, the SDK has been restructured into independent modules, giving you the flexibility to include only the features you need.

### Requirements

* **minSdkVersion:** 24 (Android 7 Nougat)
* **compileSdkVersion:** 36 (Android 16)
* **targetSdkVersion:** 36 (Android 16)
* **Not supported:** devices and emulators based on the x86 architecture

### Compatibility Matrix

Please refer to the following link to find information about current versions, compatibility, end-of-support (EOS) and end-of-life (EOL) dates pertaining to our products: [IDnow Compatibility Matrix: Browser & OS Compatibility guide](https://www.idnow.io/developers/compatibility-overview/)

---

## Modules Overview

The SDK is composed of the following modules:

* **Core** — `io.idnow.docidv:core` — Required — Min SDK 24 — Base module, required by all other modules.

* **AI** — `io.idnow.docidv:ai` — Required\* — Min SDK 24 — Document capture, biometric liveness and identity verification. Corresponds to the existing SDK functionality.

* **eID Governikus** — `io.idnow.docidv:eid-governikus` — Optional — Min SDK 28 — German eID chip reading via Governikus.

> \*In this version, **Core + AI** are both required as a minimum setup. In a future release, AI will become optional as well.

> **Note:** The eID Governikus module raises the minimum SDK level to **28** (Android 9 Pie) due to a restriction from the Governikus SDK.

### Dependency Graph

```
┌──────────────────────────┐
│          Core            │  ← Required by all modules
└──────┬──────────┬────────┘
       │          │
       ▼          ▼
┌──────────┐  ┌───────────────────┐
│    AI    │  │  eID Governikus   │
│(required)│  │    (optional)     │
└──────────┘  │ depends on Core   │
              │      + AI         │
              └───────────────────┘
```

### Core Module

**Artifact:** `io.idnow.docidv:core`

The Core module is the foundation of the DOCIDV SDK. It provides the base infrastructure, public API interfaces and shared utilities used by all other modules. Every integration must include this module.

* Minimum SDK: **24**
* Always required

### AI Module

**Artifact:** `io.idnow.docidv:ai`

The AI module provides the main identity verification capabilities including document capture, biometric liveness detection and the overall identification flow. This module corresponds to the existing SDK functionality.

* Minimum SDK: **24**
* Required in this version (will become optional in a future release)

### eID Governikus Module

**Artifact:** `io.idnow.docidv:eid-governikus`

The eID Governikus module enables reading the chip of German electronic identity documents (eID) using the Governikus SDK. This module is entirely optional and can be added when German eID verification is needed.

* Minimum SDK: **28** (due to a Governikus SDK restriction)
* Optional
* Currently depends on both **Core** and **AI**. In a future release, it will depend only on Core.

---

## Integration

### Repository Setup

In your project's `settings.gradle` (KTS), besides any other repositories you already have, include this maven repository:

```
repositories {
    google()
    mavenCentral()

    // Add this repo containing the DOCIDV library.
    maven {
        url = uri("https://raw.githubusercontent.com/idnow/idnow-android-sdk/main")
    }
}
```

### Dependencies Configuration

The DOCIDV SDK provides a BOM to simplify dependency management. By importing the BOM, you no longer need to specify individual module versions — they are all aligned automatically.

In `libs.versions.toml`:

```
[versions]
docidv = "1.14.0"

[libraries]
idnow-docidv-bom = { group = "io.idnow.docidv", name = "bom", version.ref = "docidv" }
idnow-docidv-core = { group = "io.idnow.docidv", name = "core" }
idnow-docidv-ai = { group = "io.idnow.docidv", name = "ai" }
idnow-docidv-eid-governikus = { group = "io.idnow.docidv", name = "eid-governikus" }
```

In your app's `build.gradle`:

```
dependencies {
    // Import the BOM
    implementation(platform(libs.idnow.docidv.bom))

    // No need to specify versions — managed by the BOM
    implementation(libs.idnow.docidv.core)
    implementation(libs.idnow.docidv.ai)

    // Optional - German eID (raises minSdk to 28)
    implementation(libs.idnow.docidv.eid.governikus)
}
```

Alternatively, without version catalog:

```
dependencies {
    // Import the BOM
    implementation platform('io.idnow.docidv:bom:1.14.0')

    // No need to specify versions
    implementation 'io.idnow.docidv:core'
    implementation 'io.idnow.docidv:ai'

    // Optional - German eID (raises minSdk to 28)
    implementation 'io.idnow.docidv:eid-governikus'
}
```

> **Note:** The old docidv-sdk repository will still contains a package version with both ai and core plugin. It will be removed in a future release but can still be used for now.

---

## Usage Example

The public API remains unchanged. Initialize the SDK and start an identification as follows:

```
/**
 * Initialize the IDnow SDK
 */
private fun initSDK() {
    val idnowConfig = IDnowDocIDVConfig.Builder()
        .withLanguage("en") // set specific ISO language code
        .withHttpLogging(true)
        .build()
    IDnowDocIDV.getInstance().initialize(this, idnowConfig)
}

/**
 * Call this method after your backend generates the identToken
 */
private fun startIdentification(identToken: String) {
    IDnowDocIDV.getInstance().start(identToken) { iDnowDocIDVResult ->
        when (iDnowDocIDVResult.resultType) {
            IDnowDocIDVResult.ResultType.FINISHED -> {
                // Ident completed successfully
                handleIdentificationSuccess()
            }

            IDnowDocIDVResult.ResultType.CANCELLED -> {
                // Ident was canceled
                handleIdentificationCanceled(cancelReason = iDnowDocIDVResult.statusCode)
            }

            IDnowDocIDVResult.ResultType.ERROR -> {
                // Ident has an error
                handleIdentificationError(errorCode = iDnowDocIDVResult.statusCode)
            }
        }
    }
}
```

### Language Configuration

Using `withLanguage("lang_code")` you can configure the IDnow library to use a specific language. These ISO 639-1 language codes are currently supported: bg (Bulgarian), cs (Czech), da (Danish), de (German), el (Greek), en (English), es (Spanish), et (Estonian), fi (Finnish), fr (French), hr (Croatian), hu (Hungarian), it (Italian), ja (Japanese), ka (Georgian), ko (Korean), lt (Lithuanian), lv (Latvian), nb (Norwegian), nl (Dutch), pl (Polish), pt (Portuguese), ro (Romanian), ru (Russian), sk (Slovak), sl (Slovenian), sr (Serbian), sv (Swedish), tr (Turkish), zh (Chinese).

> **Best Practice:** Our recommended best practice for optimal user experience is to allow the SDK to use the device language instead of setting a specific lang_code.

> **Language Limitations:** Some components that rely on 3rd party technologies such as Biometric Liveness or NFC scanning do not support dynamic localization and use the device language.

---

## Integrate the NFC Dependency

The SDK also supports NFC scanning to read data from the chip on e-documents. The sdk is available in 2 variant, with NFC feature and without NFC, providing the best flexibility for different use cases of our customers. We recommend using the NFC feature for the best security, fraud prevention and user experience.

* To use the NFC feature, please reach out to your IDnow contact or IDnow Support ([support@idnow.io](mailto:support@idnow.io)) and obtain the required NFC dependencies. For information about the integration and usage, please refer to the section: [Integrate the NFC Dependency](#integrate-the-nfc-dependency)

After contacting Customer Support with a request for the NFC package, you will receive an archive to integrate into your application. This archive is compatible with the corresponding SDK version and onwards, until a new or updated version of the NFC library is released. (For example, if the name of the archive contains the keywords `for AI SDK v5.13.0`, it means that this NFC library is compatible with AI SDK v5.13.0+ onwards, until an updated version of the NFC library is released).

The contents of the received archive will contain:

* Detailed instructions file on how to set up the NFC dependency + fixes on potential build issues which you might encounter based on your local setup

* AAR files for NFC dependency to include in your app

**Overview of the NFC integration:**
***Current NFC dependency supported version: M131***

1. Copy all the `.aar` files from the given archive's `libs` folder into your own app's `libs` folder.

2. Make sure to declare the `libs` folder in your `settings.gradle.kts` file as a repository:
3. 
```kts
dependencyResolutionManagement {
    repositories {
        flatDir {
            dirs("libs")
        }
    }
}
```

3. In your project `libs.versions.toml` file add the following libraries:

```toml
[versions]
# ReadId dependencies
annotation = "1.9.1"
bcpkix = "1.85"
scuba = "0.0.26"
lifecycle = "2.8.7"
tflite = "16.4.0"
jj2000 = "5.2"
cert-cvc = "1.4.13"
coroutine = "1.9.0"
scubaSmartcards = "0.0.20"
jmrtd = "0.8.7"
fragment = "1.8.6"
preference = "1.2.1"
composeViewbinding = "1.11.4"
composeMaterial3 = "1.4.0"
composeThemeAdapter = "1.2.1"
barcode = "17.3.0"
camera = "1.4.2"
kotlinStdlib = "2.2.21"
window = "1.5.0"
startupRuntime = "1.2.0"
animationGraphics = "1.11.4"
adaptive = "1.2.0"
#end
[libraries]
#ReadID dependencies
androidx-navigation-fragment = { group = "androidx.navigation", name = "navigation-fragment-ktx", version.ref = "navigation" }
androidx-navigation-ui = { group = "androidx.navigation", name = "navigation-ui-ktx", version.ref = "navigation" }
androidx-fragment-ktx = { group = "androidx.fragment", name = "fragment-ktx", version.ref = "fragmentKtx" }
gson = { group = "com.google.code.gson", name = "gson", version.ref = "gson" }
material = { group = "com.google.android.material", name = "material", version.ref = "material" }
constraintlayout = { group = "androidx.constraintlayout", name = "constraintlayout", version.ref = "constraintlayout" }
viewbinding = { group = "androidx.databinding", name = "viewbinding", version.ref = "viewbinding" }
activityKtx = { group = "androidx.activity", name = "activity-ktx", version.ref = "activityKtx" }
annotation = { group = "androidx.annotation", name = "annotation", version.ref = "annotation" }
bounty = { group = "org.bouncycastle", name = "bcpkix-jdk18on", version.ref = "bcpkix" }
cameraCamera2 = { group = "androidx.camera", name = "camera-camera2", version.ref = "camera" }
cameraCore = { group = "androidx.camera", name = "camera-core", version.ref = "camera" }
cameraLifecycle = { group = "androidx.camera", name = "camera-lifecycle", version.ref = "camera" }
cameraView = { group = "androidx.camera", name = "camera-view", version.ref = "camera" }
lifecycle = { group = "androidx.lifecycle", name = "lifecycle-runtime-ktx", version.ref = "lifecycle" }
tflite = { group = "com.google.android.gms", name = "play-services-tflite-java", version.ref = "tflite" }
coroutine = { group = "org.jetbrains.kotlinx", name = "kotlinx-coroutines-android", version.ref = "coroutine" }
stdLib = { group = "org.jetbrains.kotlin", name = "kotlin-stdlib", version.ref = "kotlinStdlib" }
window = { group = "androidx.window", name = "window", version.ref = "window" }
startupRuntime = { group = "androidx.startup", name = "startup-runtime", version.ref = "startupRuntime" }
activityCompose = { group = "androidx.activity", name = "activity-compose", version.ref = "activityKtx" }
viewModelCompose = { group = "androidx.lifecycle", name = "lifecycle-viewmodel-compose", version.ref = "lifecycle" }
composeViewBinding = { group = "androidx.compose.ui", name = "ui-viewbinding", version.ref = "composeViewbinding" }
animationGraphics = { group = "androidx.compose.animation", name = "animation-graphics", version.ref = "animationGraphics" }
lifeCycleRuntimeCompose = { group = "androidx.lifecycle", name = "lifecycle-runtime-compose", version.ref = "lifecycle" }
composeMaterial3 = { group = "androidx.compose.material3", name = "material3", version.ref = "composeMaterial3" }
adaptive = { group = "androidx.compose.material3.adaptive", name = "adaptive", version.ref = "adaptive" }
composeThemeAdapter = { group = "com.google.android.material", name = "compose-theme-adapter", version.ref = "composeThemeAdapter" }
scuba = { group = "net.sf.scuba", name = "scuba-sc-android", version.ref = "scuba" }
scubaSmartcards = { group = "net.sf.scuba", name = "scuba-smartcards", version.ref = "scubaSmartcards" }
jj2000 = { group = "edu.ucar", name = "jj2000", version.ref = "jj2000" }
cert-cvc = { group = "org.ejbca.cvc", name = "cert-cvc", version.ref = "cert-cvc" }
jmrtd = { group = "org.jmrtd", name = "jmrtd", version.ref = "jmrtd" }
fragment = { group = "androidx.fragment", name = "fragment", version.ref = "fragment" }
preference = { group = "androidx.preference", name = "preference-ktx", version.ref = "preference" }
barcodeScanner = { group = "com.google.mlkit", name = "barcode-scanning", version.ref = "barcode" }
androidx-core-ktx = { group = "androidx.core", name = "core-ktx", version.ref = "coreKtx" }
androidx-appcompat = { group = "androidx.appcompat", name = "appcompat", version.ref = "appcompat" }
#end
```

4. Compile the above declared dependencies and the `.aar` libraries in `app/build.gradle.kts` file:

```kts
implementation(fileTree(mapOf("dir" to "libs", "include" to listOf("*.jar", "*.aar"))))
    //ReadID Dependencies
    //iddoc connector
    implementation(libs.gson)
    implementation(libs.annotation)
    implementation(libs.bounty)
    //readid mrz
    implementation(libs.cameraCamera2)
    implementation(libs.cameraCore)
    implementation(libs.cameraLifecycle)
    implementation(libs.cameraView)
    implementation(libs.lifecycle)
    implementation(libs.tflite) {
        exclude(group = "org.tensorflow")
    }
    //readid core
    implementation(libs.stdLib)
    implementation(libs.coroutine)
    implementation(libs.androidx.core.ktx)
    implementation(libs.window)
    implementation(libs.startupRuntime)
    implementation(libs.scuba)
    implementation(libs.scubaSmartcards)
    implementation(libs.jj2000)
    implementation(libs.jmrtd)
    implementation(libs.cert.cvc) {
        exclude(group = "org.bouncycastle", module = "bcprov-jdk15on")
    }
    //readid ui core
    implementation(libs.activityCompose)
    implementation(libs.viewModelCompose)
    implementation(libs.composeViewBinding)
    implementation(libs.animationGraphics)
    implementation(libs.composeMaterial3)
    implementation(libs.adaptive)
    implementation(libs.composeThemeAdapter)
    implementation(libs.fragment)
    implementation(libs.preference)
    implementation(libs.material)
    implementation(libs.constraintlayout)
    implementation(libs.viewbinding)
    implementation(libs.activityKtx)
    implementation(libs.lifeCycleRuntimeCompose)
    //viz capture
    implementation(libs.barcodeScanner)
```

1. Add the following ProGuard rules in your application's `proguard-rules.pro` file:

```
# ReadID
-keep,includedescriptorclasses class com.readid.** { *; }
-keep enum nl.innovalor.logging.data.** { *; }
-keep enum nl.innovalor.logging.data.**$** { *; }
-keepclassmembers class nl.innovalor.logging.data.** { <fields>; }
-keep,includedescriptorclasses class net.sf.scuba.smartcards.IsoDepCardService { public <init>(***); }
-keep,includedescriptorclasses class nl.innovalor.cert.** { public <init>(***); }
-keep,includedescriptorclasses class org.bouncycastle.** { *; }
-keepclassmembers class * extends net.sf.scuba.data.Country { *; }
-keep,includedescriptorclasses class nl.innovalor.mrtd.model.** { private <fields>; <methods>; }
-dontwarn com.google.gson.**
-dontwarn javax.naming.**
-dontwarn javax.naming.directory.*
-dontwarn jj2000.disp.*
-dontwarn jj2000.j2k.decoder.*
-dontwarn org.jmrtd.imageio.*
-dontwarn org.jmrtd.jj2000.**
-dontwarn org.jnbis.imageio.*
```

---

## SDK Error Codes

In case of `IDnowDocIDVResult.ResultType.ERROR`, the `IDnowDocIDVResult.getStatusCode()` method returns one of the error codes below:

* **E100** — Ident code syntax incorrect

* **E101** — Ident code not found

* **E102** — Ident code expired

* **E103** — Ident code already completed

* **E130** — Get ident resources failed; invalid response

* **E131** — Get ident resources failed; server reachability

* **E150** — Start ident failed; invalid response

* **E151** — Start ident failed; server reachability

* **E152** — Start ident failed; missing session key

* **E154** — Start ident failed, Documents are missing and upload is disabled

* **E156** — Start ident failed, Root device or emulator not supported

* **E160** — Process force closed

* **E170** — Socket connection force closed

* **E171** — Process force closed

* **E180** — Missing application context

### How to Deal with Errors

* **E102** — It is recommended to create another ident, and restart the process with the new ident code.

* **E103** — It is recommended to show a screen to the user with the message that they have submitted all info needed and that they should wait for the final result.

* **E170** — It is recommended to notify the user that the ident process timed out or was started on a different device and ask them to try again.

* **E180** — This is to alert the host app if the context has been lost (OS restarted/killed SDK process).

* **All other error codes** — It is recommended to show a generic error for the user and ask them to try again by restarting the process.