# Capacitor Setup

-------------------------------------------------------------------------------
### :new: :stop_sign: *Capacitor* version now available! See [__`capacitor-background-fetch`__](https://github.com/transistorsoft/capacitor-background-fetch) :stop_sign:
-------------------------------------------------------------------------------

```
npm install cordova-plugin-background-fetch
npx cap sync
```

## iOS Setup

### CocoaPods

Skip this step if your iOS project uses Swift Package Manager, the default for new apps since Capacitor 8. If it uses CocoaPods (it has an `ios/App/Podfile`), add Transistor Software's specs repo and CocoaPods trunk at the top of `ios/App/Podfile`, then run `npx cap sync ios`:

```ruby
source 'https://specs.transistorsoft.com/'
source 'https://cdn.cocoapods.org/'
```

CocoaPods trunk has accepted no new versions since December 2, 2026, so TSBackgroundFetch versions after 4.2.1 are published to Transistor Software's own specs repo. Without the first line, CocoaPods stays on TSBackgroundFetch 4.2.1, with no error or warning. Keep the second line too: once a Podfile names a source, CocoaPods stops adding trunk by itself. Transistor Software's background-geolocation setup adds the same two lines: a Podfile that has them already needs nothing more. In an existing app, run `pod update TSBackgroundFetch` once, in `ios/App`, to take the latest version: `pod install` keeps the one in `Podfile.lock`.

`https://specs.transistorsoft.com/` is a CocoaPods CDN, like trunk's: `pod` downloads only the index files and podspecs it needs instead of cloning a git repo. `pod install` may warn *Found multiple specifications for `TSBackgroundFetch (4.2.1)`*: trunk and the CDN hold identical copies of 4.2.1, so the warning is harmless.

**Already using `source 'https://github.com/transistorsoft/Specs.git'`?** It serves the same podspecs and keeps working. To move to the CDN, replace that line with the one above and run `pod update TSBackgroundFetch` once, in `ios/App`: until then, `pod install` keeps your `Podfile.lock` on the git URL.

### Configure Background Capabilities

With `YourApp.xcworkspace` open in XCode, add the following **Background Modes Capability**:

- [x] Background fetch
- [x] Background processing (Only if you intend to use `BackgroundFetch.scheduleTask`)

![](https://dl.dropboxusercontent.com/s/9vik5kxoklk63ob/ios-setup-background-modes.png?dl=1)


## Configure `Info.plist` &mdash; :new: iOS 13+
1.  Open your __`Info.plist`__ and add the key *"Permitted background task scheduler identifiers"*

![](https://dl.dropboxusercontent.com/s/t5xfgah2gghqtws/ios-setup-permitted-identifiers.png?dl=1)

2.  Add the **required identifier `com.transistorsoft.fetch`**.

![](https://dl.dropboxusercontent.com/s/kwdio2rr256d852/ios-setup-permitted-identifiers-add.png?dl=1)

3.  If you intend to execute your own [custom tasks](#executing-custom-tasks) via **`BackgroundFetch.scheduleTask`**, you must add those custom identifiers as well.  For example, if you intend to execute a custom **`taskId: 'com.transistorsoft.customtask'`**, you must add the identifier **`com.transistorsoft.customtask`** to your *"Permitted background task scheduler identifiers"*, as well.

:warning: A task identifier can be any string you wish, but it's a good idea to prefix them now with `com.transistorsoft.` &mdash;  In the future, the `com.transistorsoft` prefix **may become required**.

```dart
BackgroundFetch.scheduleTask(TaskConfig(
  taskId: 'com.transistorsoft.customtask',
  delay: 60 * 60 * 1000  //  In one hour (milliseconds)
));
```

### `AppDelegate.swift`

For devices running iOS < 13, the Background Geolocation SDK will implement the *deprecated* [iOS Background Fetch API](https://developer.apple.com/documentation/uikit/core_app/managing_your_app_s_life_cycle/preparing_your_app_to_run_in_the_background/updating_your_app_with_background_app_refresh).

In Your **`AppDelegate.swift`**, add the following code (just the **`+green`** lines):

```diff
import UIKit
import Capacitor
+import TSBackgroundFetch

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

+ // Added for cordova-plugin-background-fetch
+ func application(_ application: UIApplication, performFetchWithCompletionHandler completionHandler:@escaping (UIBackgroundFetchResult) -> Void) {
+   NSLog("AppDelegate received fetch event");
+   TSBackgroundFetch.sharedInstance().perform(completionHandler: completionHandler, applicationState: application.applicationState);
+ }
  .
  .
  .
}
```


## Android Setup

*Nothing else to perform*




