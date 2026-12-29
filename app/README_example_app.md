LiveChat Android SDK example app
===============

Example app for **ChatSDK** demonstrating integration and usage

## Setup

You need JDK 17 and the Android SDK.

1. In `settings.gradle`, add the example app module:

   ```gradle
   include ':chat-sdk', ':app'
   ```

2. Create a `local.properties` file in the project root with your license:

   ```properties
   license="<YOUR_LICENSE>"
   ```

3. Run the `devDebug` variant, or build it from the command line:

   ```bash
   ./gradlew :app:assembleDevDebug
   ```

> **Note:** The quotes in `local.properties` are required. Without them the build fails with `cannot find symbol`.

If you do not set a license, the app uses the one in `BaseApplication.java`.

The `dev` and `prod` flavors differ only in the application ID and version name.

### Using the local SDK code

By default, the example app uses a published version of the SDK. To test your changes to the SDK, replace the dependency in `app/build.gradle`:

```gradle
implementation project(':chat-sdk')
```

> **Note:** Do not commit the changes to `settings.gradle` and `app/build.gradle`.

### Using a different chat URL

By default, the SDK fetches the chat URL from the LiveChat servers. To load the chat from another environment, [use the local SDK code](#using-the-local-sdk-code) and add `chatUrl` to `local.properties`:

```properties
chatUrl="https://<host>/<path>?license_id={%license%}&group={%group%}&webview_widget=1"
```

> **Note:** `chatUrl` must contain the `{%license%}` and `{%group%}` placeholders and at least one query parameter. It is compiled into the SDK, so do not publish an SDK build with it set.

### Local development environment

To load a chat widget that runs on your computer:

* [Use the local SDK code](#using-the-local-sdk-code)
* Add `android:usesCleartextTraffic="true"` to the application tag in `app/src/main/AndroidManifest.xml`
* Set the address of your computer, as seen from the emulator, in `local.properties`:

  ```properties
  chatUrl="http://10.0.2.2:3000/iframe.html?license_id={%license%}&group={%group%}&webview_widget=1"
  ```

* If authorization fails, add `http://10.0.2.2:3000` to the Redirect URI whitelist in the Developers Console, under App Authorization

Read more about emulator networking [here](https://developer.android.com/studio/run/emulator-networking).

## Debugging

### Inspecting WebView in Chrome DevTools

Run a debug build and open `chrome://inspect` in Chrome on your computer.

To inspect the WebView before the chat is loaded:

* Use the `LiveChatViewLifecycleScope.APP` scope
* [Use the local SDK code](#using-the-local-sdk-code), and load an empty document at the end of `LiveChatView.configureWebView()`

  ```kotlin
  private fun configureWebView() {
      ...

      webView.loadUrl("data:text/html,<html></html>")
  }
  ```

* Create the `LiveChatView` at the end of `HomeFragment.onViewCreated()`

  ```kotlin
  override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
      ...

      LiveChat.getInstance().getLiveChatView()
  }
  ```

* Navigate to `chrome://inspect`. Your WebView is listed there once you reach the example app's home screen

## Build issues

If the initial sync or build fails, check that Gradle uses JDK 17. The version bundled with Android Studio can be too new:

* In Android Studio: `cmd + ,` → search Gradle → select a JDK 17 as the Gradle JDK
* On the command line: set `JAVA_HOME` to a JDK 17

## Testing on physical devices

* Enable [developer options](https://developer.android.com/studio/debug/dev-options) on the Android device
* Connect it via USB
* Select your device in the same place where you select the Android Emulator

> **Note:** `10.0.2.2` works only on the emulator, so a widget running on your computer is harder to reach from a physical device. Other environments work normally.
