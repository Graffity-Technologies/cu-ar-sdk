# CU AR SDK

CU Asset Management for CU's app: work requests, assets and AR, opened full screen from the host
app with the signed-in user's CU NEX token. The SDK owns everything from there until the user
closes it.

| | iOS | Android |
|---|---|---|
| Package | Swift Package Manager: this repository | Maven Central: `tech.graffity.android:cu-ar-sdk` |
| Minimum OS | iOS 18 | Android 9 (API 28) |
| Toolchain | Xcode 26 or later | Kotlin 2.3 or later, JDK 17 |

Pin an exact version and update it on purpose: each release says what changed.

## iOS

### Install

In Xcode, **File › Add Package Dependencies…**, enter
`https://github.com/Graffity-Technologies/cu-ar-sdk`, choose **Exact Version**, and add the
`CuArSDK` library to your app target. Or, in a `Package.swift`:

```swift
.package(url: "https://github.com/Graffity-Technologies/cu-ar-sdk", exact: "0.1.0")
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
CuAr.present(from: viewController, credential: cuNexToken)

// SwiftUI: CuArView dismisses itself too.
.fullScreenCover(isPresented: $showsSDK) {
    CuArView(credential: cuNexToken).ignoresSafeArea()
}
```

Every option, all optional:

```swift
CuAr.present(from: viewController, credential: cuNexToken,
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
    implementation("tech.graffity.android:cu-ar-sdk:0.1.0")
}
```

The SDK declares the permissions it needs (internet, camera, location); they merge into your
manifest. Before AR opens, it asks the user for them and, if needed, to install Google Play
Services for AR. No ProGuard / R8 rules are needed.

### Open the SDK

```kotlin
import tech.graffity.cuar.CuAr

class MainActivity : ComponentActivity() {
    // Register before the Activity starts, like registerForActivityResult.
    private val cuAr = CuAr.registerLauncher(this)

    fun openAssetManagement() = cuAr.launch(credential = cuNexToken)
}
```

Every option, all optional:

```kotlin
private val cuAr = CuAr.registerLauncher(this, refreshCredential = { freshCuNexToken() }) { result ->
    // CuArResult.Closed, or CuArResult.Failed(error)
}

cuAr.launch(cuNexToken, parameters = mapOf("key" to "value"), environment = CuArEnvironment.Staging)
```

`refreshCredential` stays with the launcher for as long as the SDK is open, so give it an
app-wide token source rather than something that holds the Activity.

## What the SDK takes

| Input | | |
|---|---|---|
| `credential` | Required | The signed-in user's CU NEX token. The SDK signs in with it once when it opens, keeps its own session in memory only, and drops everything when it closes. Pass a current token: CU NEX tokens live about 15 minutes. |
| `parameters` | Optional | String pairs the SDK passes on to its pages. None are needed today; a release note will say when one means something. Never put secrets here. |
| `environment` | Optional | Production by default. Use `.staging` / `CuArEnvironment.Staging` in your test builds, with CU NEX UAT tokens. |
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

## License

Proprietary. See [LICENSE](LICENSE).
