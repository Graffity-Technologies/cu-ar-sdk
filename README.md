# CU AR SDK

CU Asset Management for CU's app: work requests, assets and AR, opened full screen from the host
app with the signed-in user's CU NEX token. The SDK owns everything from there until the user
closes it.

| | iOS | Android |
|---|---|---|
| Package | Swift Package Manager: this repository | Maven Central: `tech.graffity.android:cu-ar-sdk` |
| Minimum OS | iOS 18.6 | Android 9 (API 28) |
| Toolchain | Xcode 26 or later | Kotlin 2.3 or later, JDK 17 |

These are your app's minimums too: Xcode does not add a package that needs a newer iOS than your
app's deployment target, and Gradle does not merge a library with a higher `minSdk`.

Pin an exact version and update it on purpose: [Releases](#releases) says what each one changed.

## How it works

Your app opens the SDK full screen from one of two entry points, and the user stays in it until
they close it:

- **AR navigation**: find a place on campus and be guided to it in AR.
- **Issue reporting**: report a problem, with photos or video, or from an asset's card in AR, and
  follow up on one's own reports.

The screens are a web app inside the SDK, with native AR. We update the web app without an SDK
release: a new SDK version comes only with a change to the native side or to what your app passes
in.

## iOS

### Install

In Xcode, **File › Add Package Dependencies…**, enter
`https://github.com/Graffity-Technologies/cu-ar-sdk`, choose **Exact Version**, and add the
`CuArSDK` library to your app target. Or, in a `Package.swift`:

```swift
.package(url: "https://github.com/Graffity-Technologies/cu-ar-sdk", exact: "0.2.0")
```

Your app's Info.plist needs these keys. iOS ends an app that uses the camera, location or
microphone without them.

| Key | Used for |
|---|---|
| `NSCameraUsageDescription` | AR, and photos in the report form |
| `NSLocationWhenInUseUsageDescription` | AR, to find the building the user is in |
| `NSMicrophoneUsageDescription` | Videos in the report form |

### Open the SDK

```swift
import CuArSDK

// UIKit: presents full screen, and dismisses itself when the user is done.
CuAr.present(from: viewController, credential: cuNexToken, mode: .navigation)   // AR navigation
CuAr.present(from: viewController, credential: cuNexToken, mode: .reporting)    // issue reporting

// SwiftUI: CuArView dismisses itself too.
.fullScreenCover(isPresented: $showsSDK) {
    CuArView(credential: cuNexToken, mode: .navigation).ignoresSafeArea()
}
```

Every option; the ones after `mode` are optional:

```swift
CuAr.present(from: viewController, credential: cuNexToken, mode: .reporting,
             parameters: ["key": "value"],
             environment: .staging) { result in
    // .closed, or .failed(error)
} refreshCredential: {
    await freshCuNexToken()   // nil when there is none
}
```

`CuArView` takes the same options.

## Android

### Install

From Maven Central, with `google()` and `mavenCentral()` among your repositories:

```kotlin
dependencies {
    implementation("tech.graffity.android:cu-ar-sdk:0.2.0")
}
```

The SDK declares the permissions it needs (internet, camera, location); they merge into your
manifest. Before AR opens, it asks the user for them and, if needed, to install Google Play
Services for AR. No ProGuard / R8 rules are needed.

### Open the SDK

```kotlin
import tech.graffity.cuar.CuAr
import tech.graffity.cuar.CuArMode

class MainActivity : ComponentActivity() {
    // Register before the Activity starts, like registerForActivityResult.
    private val cuAr = CuAr.registerLauncher(this)

    fun openNavigation() = cuAr.launch(credential = cuNexToken, mode = CuArMode.Navigation)
    fun openReporting() = cuAr.launch(credential = cuNexToken, mode = CuArMode.Reporting)
}
```

Every option; the ones after `mode` are optional:

```kotlin
private val cuAr = CuAr.registerLauncher(this, refreshCredential = { freshCuNexToken() }) { result ->
    // CuArResult.Closed, or CuArResult.Failed(error)
}

cuAr.launch(cuNexToken, CuArMode.Reporting, parameters = mapOf("key" to "value"), environment = CuArEnvironment.Staging)
```

`refreshCredential` stays with the launcher for as long as the SDK is open, so give it an
app-wide token source rather than something that holds the Activity.

## What the SDK takes

| Input | | |
|---|---|---|
| `credential` | Required | The signed-in user's CU NEX token. The SDK signs in with it once when it opens, keeps its own session in memory only, and drops everything when it closes. Pass a current token: CU NEX tokens live about 15 minutes. |
| `mode` | Required | The entry point in your app the user came through: AR navigation (`.navigation` / `CuArMode.Navigation`) or issue reporting (`.reporting` / `CuArMode.Reporting`). Each opens on its own screen. |
| `parameters` | Optional | String pairs the SDK passes on to its pages. None are needed today; a release note will say when one means something. Never put secrets here. |
| `environment` | Optional | Production by default. Use `.staging` / `CuArEnvironment.Staging` in your test builds, with CU NEX UAT tokens. Until CU AM's production deployment is up, production is staging too, so every build signs in with UAT tokens; the release that moves it says so. |
| `onFinish` | Optional | Why the SDK closed. |
| `refreshCredential` | Optional | Asked for a fresh CU NEX token when the SDK cannot sign in with the one it has: the token was already stale at launch, or the SDK's own session ended (8 hours). Without it, the SDK shows its sign-in error and the user opens it again from your app. |

## Results

The SDK closes itself when the user leaves, or after showing the user why it cannot carry on.

| iOS | Android | Meaning |
|---|---|---|
| `.closed` | `CuArResult.Closed` | The user closed the SDK. |
| `.failed(.unauthenticated)` | `Failed(Unauthenticated)` | The CU NEX token was rejected, even after `refreshCredential`. |
| `.failed(.network(code))` | `Failed(Network(reason))` | The service could not be reached. |
| `.failed(.server(statusCode:))` | `Failed(Server(statusCode))` | The service answered with an error, e.g. 502 when CU NEX is down. |
| `.failed(.invalidResponse)` | `Failed(InvalidResponse)` | The service answered with something the SDK does not understand. |
| | `Failed(Interrupted)` | Android ended your app while the SDK was open. |

## Test your integration

Build your test app with `environment: .staging` / `CuArEnvironment.Staging` and sign in with a
CU NEX UAT account. Staging holds test data only. Production is the default, so release builds need
no change; for now it is staging too (see `environment` above). AR runs on a real device only; the other screens work in the Simulator and emulators.
AR navigation and asset cards need a place mapped for AR: test them at one set up on staging.

On each platform, check that:

1. Each entry point opens the SDK signed in as the user, with no sign-in screen of its own.
2. AR opens from AR navigation, and closing it returns to the SDK.
3. A report with a photo goes through, and shows in the user's own reports.
4. An asset's card in AR opens the report form for that asset.
5. With camera or location denied, opening AR asks the user to allow it in Settings, and offers to
   open them.
6. Closing the SDK returns `.closed` / `CuArResult.Closed`.
7. A rejected token, such as a production token against staging, shows the SDK's sign-in error,
   and closing it returns `.failed(.unauthenticated)` / `Failed(Unauthenticated)`.
8. If you pass `refreshCredential`: launching with an expired CU NEX token asks it for a fresh one,
   and the SDK opens signed in.

## Troubleshooting

| What you see | Cause |
|---|---|
| The SDK's sign-in error as soon as it opens | The token is stale, or from the wrong CU NEX environment: for now every build takes CU NEX UAT tokens (see `environment`). |
| On iOS, AR does not open, or the app ends when the report form records video | A key from [Install](#install) is missing in Info.plist. Debug builds stop on an assertion. |
| Xcode does not add the package: it "requires minimum platform version" | Your app's deployment target is below iOS 18.6. |
| Gradle's manifest merger: "minSdkVersion … cannot be smaller than version 28" | Your app's `minSdk` is below 28. |
| AR does not start in the Simulator or an emulator | AR needs a real device. |

## Releases

Each version is a tag in this repository and the same version on Maven Central. Newest first.

### 0.2.0

- **Breaking:** `mode` is required. Pass it from each entry point in your app: `.navigation` /
  `CuArMode.Navigation` or `.reporting` / `CuArMode.Reporting`.
- iOS needs 18.6, the version the AR library inside is built for. 0.1.0 said 18.

### 0.1.0

A test of the release pipeline. Use `0.2.0` or later.

## License

Proprietary. See [LICENSE](LICENSE).
