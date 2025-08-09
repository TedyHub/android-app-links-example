# Android Deep Link Example

This is a simple Android application that demonstrates how to implement and handle both custom scheme deep links and Android App Links.

## Features

- Handles custom scheme deep links (e.g., `example://link/{id}`).
- Implements Android App Links (e.g., `https://example.deeptap.io/{path}`).
- Displays the data received from the deep link on the screen.

## Prerequisites

- Android Studio
- Android SDK
- An Android emulator or a physical device

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone <your-repository-url>
   ```
2. **Open the project in Android Studio.**

## Building and Running the App

1. **Build and install the app using Gradle:**
   In the project's root directory, run:
   ```bash
   ./gradlew installDebug
   ```
2. **Run the app:**
   - **From Android Studio:** Click the "Run" button.
   - **From the command line:** After installing the app, you can open it from the app drawer on your device or emulator.

## Testing Deep Links

### Custom Scheme Deep Links

This app is configured to handle deep links with the `example://` scheme.

To test this, run the following `adb` command:
```bash
adb shell am start -a android.intent.action.VIEW -d "example://link/123" com.example.deeplinkappexample
```
The app should open and display:
```
Received deep link:
path: /123
id: 123
```

### Android App Links

This app is also configured to handle Android App Links for the domain `https://example.deeptap.io`.

**1. `assetlinks.json` Setup**

To make App Links work, you need to host an `assetlinks.json` file on your domain.

- **Get your SHA-256 fingerprint:**
  ```bash
  ./gradlew signingReport
  ```
  Copy the SHA-256 value for the `debug` variant.

- **Create the `assetlinks.json` file:**
  ```json
  [{
    "relation": ["delegate_permission/common.handle_all_urls"],
    "target": {
      "namespace": "android_app",
      "package_name": "com.example.deeplinkappexample",
      "sha256_cert_fingerprints":
      ["YOUR_SHA256_CERT_FINGERPRINT_GOES_HERE"]
    }
  }]
  ```

- **Host the file:**
  The file must be hosted at:
  `https://example.deeptap.io/.well-known/assetlinks.json`

**2. Test the App Link Verification**

```bash
adb shell pm verify-app-links --re-verify com.example.deeplinkappexample
adb shell pm get-app-link-info com.example.deeplinkappexample
```
The status for `example.deeptap.io` should be `verified`.

**3. Test the App Link**

```bash
adb shell am start -a android.intent.action.VIEW -d "https://example.deeptap.io/some/path"
```
The app should open directly without showing a browser.

## Troubleshooting

- **`adb: command not found`:** Make sure the Android SDK Platform-Tools directory is in your system's `PATH`.
- **`adb: device offline`:** Check your USB connection and make sure USB debugging is enabled and authorized.
- **App Link opens in Chrome:** This means the App Link verification has failed. Make sure your `assetlinks.json` file is publicly accessible at the correct URL and that its content is correct.
