# CHANGELOG

## [7.4.1] &mdash; 2026-12-17
* [Changed] [Android] `status()` answers `STATUS_DENIED` (1), and `configure()` rejects with it, when the user has restricted the app's background activity (Android 9+). It answered `STATUS_AVAILABLE` (2) always, so `configure()` never rejected on Android. This comes with tsbackgroundfetch 4.1.2, which the plugin's `4.1.+` default picks up. The fetch is still scheduled, and your `configure()` callback still receives its events: from about a minute after the app leaves the foreground, Android holds them, and delivers them once the user lifts the restriction. Code that `await`s `configure()` without a `catch` now throws on Android for those users, as it already does on iOS. (WO-015)
* [iOS] TSBackgroundFetch releases after 4.2.1 are not on CocoaPods trunk, which has taken no new versions since 2026-12-02. cordova-ios 8 gets them through Swift Package Manager. On cordova-ios 7 and older, CocoaPods stays on TSBackgroundFetch 4.2.1: move to cordova-ios 8 for later versions. A Capacitor app that hosts this plugin with CocoaPods (it has an `ios/App/Podfile`) adds Transistor Software's specs repo at the top of `ios/App/Podfile`
  ```ruby
  source 'https://github.com/transistorsoft/Specs.git'
  source 'https://cdn.cocoapods.org/'
  ```
  then runs `npx cap sync ios`, and `pod update TSBackgroundFetch` in `ios/App` once. Keep both lines: once a Podfile names a source, CocoaPods stops adding trunk by itself. This corrects 7.4.0, which said CocoaPods apps stay on TSBackgroundFetch 4.2.x: that holds only on cordova-ios 7 and older. (WO-001)
* [iOS] `cordova-background-geolocation-lt` 5.6.0 and later work with this plugin's 7.4.0 and later. They require TSLocationManager 4.9 or later, which accepts TSBackgroundFetch 4.2.1 and any later 4.x, and, like this plugin, build as a Swift package on cordova-ios 8, so the app gets one TSBackgroundFetch. An app that uses both can leave 7.3.1: upgrade both plugins. This corrects 7.4.0, which said to stay on 7.3.1 and, on cordova-ios 8, not to combine the two. Get TSBackgroundFetch from one package manager only. (WO-001)

## [7.4.0] &mdash; 2026-11-17
* [Android] An app that restarts itself (`finish()` then `startActivity()`, or a relaunch within a second of a finish) no longer leaves the plugin in headless mode with the new page on screen. The old Activity's destroy arrives after the new one resumes, and it put the plugin in headless mode, so the page's next fetch was stopped (`stopOnTerminate: true`) or sent to the headless task (`false`). A page load in the same Activity (`navigator.app.loadUrl()`, the `errorUrl` page, a native `loadUrl()`) no longer puts the plugin in headless mode either. The plugin now loads at startup on Android, as it does on iOS. (WO-010)
* [Changed] `start()`, `stop()`, `status()`, `scheduleTask()` and `stopTask()` return a `Promise`, as `@transistorsoft/background-fetch-types` declares: `start()` and `status()` resolve the `BackgroundFetchStatus`, the others `true`, and a failure rejects with what the native side sends. The success and failure callbacks still work and get what they got before. TypeScript code that types one of their results as `void`, or a test double for one of them that returns nothing (for example `() => {}`), no longer compiles. `stop(taskId)` now stops only that task: until now the taskId was taken for the success callback, so on Android every task was stopped and on iOS the call threw. `stopTask(taskId)` is deprecated in favour of `stop(taskId)`. A call with no callbacks that fails now rejects (iOS: `start()` with Background App Refresh off, `scheduleTask()` when iOS refuses the task), where it failed silently. (WO-009)
* [Android] `scheduleTask()` no longer answers twice ("Invalid action", logged and dropped). (WO-009)
* [Android] A configuration change that recreates the Activity (bold text, font size, or any other change your `android:configChanges` doesn't list) no longer leaves the plugin in headless mode. Until the app next went to the background, every fetch with the app on screen missed the app's `configure()` callback, so with `stopOnTerminate: true` the fetch was stopped and its job cancelled, and with `false` it went to the headless task. (WO-003)
* [iOS] Support cordova-ios 8 Swift Package Manager plugins. The plugin now ships `Package.swift`, and cordova-ios 8+ pulls TSBackgroundFetch from Swift Package Manager. cordova-ios 7 and older keep using the `<source-file>` and the CocoaPods `<pod>`. (WO-001)
* [iOS] Require iOS 15 and TSBackgroundFetch 4.2 or any later 4.x: `from: "4.2.0"` with Swift Package Manager, `~> 4.2` with CocoaPods. Add `<preference name="deployment-target" value="15.0" />` to your `config.xml`. cordova-ios defaults to 11.0 on 7.x and 13.0 on 8.x. (WO-001)
* [iOS] The background-fetch handler is now a category on `CDVAppDelegate` instead of the app's `AppDelegate`, because a Swift package cannot see the app's `AppDelegate.h`. If your `AppDelegate` implements `application:performFetchWithCompletionHandler:`, forward it to `[[TSBackgroundFetch sharedInstance] performFetchWithCompletionHandler:applicationState:]`. (WO-001)
* [iOS] Get TSBackgroundFetch from one package manager only.
  - On cordova-ios 8, don't combine this plugin with a plugin that still gets TSBackgroundFetch from CocoaPods (e.g. `cordova-background-geolocation-lt`) until that plugin also supports Swift Package Manager.
  - CocoaPods Trunk becomes read-only on 2026-12-02, so CocoaPods apps stay on TSBackgroundFetch 4.2.x after that date. (WO-001)
* [iOS] If your app also uses `cordova-background-geolocation-lt`, stay on 7.3.1, pinned exactly (`"cordova-plugin-background-fetch": "7.3.1"` in your `package.json`): a `^7.3.1` range installs 7.4.0. (WO-001)
  - cordova-ios 7 and older: TSLocationManager 4.8.3, the latest, requires TSBackgroundFetch 4.1.x, so CocoaPods cannot resolve both. Upgrade once a TSLocationManager that accepts TSBackgroundFetch 4.2 is out and your `cordova-background-geolocation-lt` accepts it (5.5.1 takes TSLocationManager 4.8.x only).
  - cordova-ios 8: this plugin gets TSBackgroundFetch from Swift Package Manager, and `cordova-background-geolocation-lt` brings its own from CocoaPods, so the app would carry two. Upgrade once `cordova-background-geolocation-lt` supports Swift Package Manager.
* Require `@transistorsoft/background-fetch-types` 1.0.1 or later. Its 1.0.0 throws `ReferenceError: BackgroundFetch is not defined` when a build loads the package at run time (esbuild, Vite, or Babel or SWC compiling TypeScript one file at a time).

## [7.3.1] &mdash; 2026-05-05
* Fix Webpack/Angular build error `Module not found: Can't resolve 'cordova/exec'` by adding a `browser`-field shim in `package.json` that redirects the bare `cordova/exec` import to a thin proxy delegating to `window.cordova.exec` at runtime.  Pure-Cordova builds (no Webpack/static module resolution) are unaffected.
* Add `example-ionic/` &mdash; a minimal Ionic + Angular + Cordova testbed that imports the plugin via Webpack, used to reproduce the original failure and verify the fix.

## [7.3.0] &mdash; 2026-04-15
* Updated plugin to import dependencies from Cocoapods / mavencentral instead of from local maven url

## [7.2.4] &mdash; 2024-04-22
* [iOS] Code-sign `TSBackgroundFetch.xcframework` with new Apple Organization (*9224-2932 Quebec Inc*) certificate.

## [7.2.3] &mdash; 2024-04-08
* [iOS] Implement new [iOS Privacy Manifest](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files?language=objc)
* [iOS] codesign `TSBackgroundFetch.xcframework`
* [iOS] Only allow registration of `BGProcessingTasks` (*Permitted background task scheduler identifiers*) in `Info.plist` which are prefixed with `com.transistorsoft`.  Any other task identifier will be ignored.

## [7.2.1] &mdash; 2023-08-20
* [Android] Detect and dispose of duplicate events.  Android `JobService` has a bug for devices running <= Android M where multiple `background-fetch` events could fire within the same second.

## [7.2.0] &mdash; 2023-07-31
* [Android] Android 14 (SDK 34) support.
* [Android] Android 14 (SDK 34) support:  When using `forceAlarmManager: true`, you must now optionally add the permission `android.permission.USE_EXACT_ALARM` to your `AndroidManifest` to schedule **exact** alarms.  Otherwise `AlarmManager` will use **in-exact** alarms.  **NOTE** You must include the permission **exactly as-shown** with __`android:minSdkVersion="34"`__.

:open_file_folder: `AndroidManifest`
```xml
    <platform name="android">
        <config-file parent="/manifest" target="app/src/main/AndroidManifest.xml">
            <uses-permission android:minSdkVersion="34" android:name="android.permission.USE_EXACT_ALARM" />
        </config-file>
        .
        .
        .
    </platform>
```

## [7.1.3] &mdash; 2023-07-07
* [Android] Add Cordova `onDestroy` listener to manually set `LifecycleManager.setHeadless(true)`.

## [7.1.2] &mdash; 2022-10-11
* [Android] Use `LifecycleManager` for modern headless-detection instead of legacy mechanism requiring permission `GET_TASKS`.

## [7.1.1] &mdash; 2022-04-29
* Mixup in version code mismatch between package.json and plugin.xml

## [7.1.0] &mdash; 2022-04-06
* [Android] Update for Android 12.  Add new required permission android.permission.SCHEDULE_EXACT_ALARM

## [7.0.3] &mdash; 2021-06-30
* [Changed][Android] Allow multiple calls to .configure to allow re-configuring the fetch task.  Existing task will be cancelled and a new periodic fetch task re-scheduled according to new config.
* [Changed][Android] Ignore initial fetch task fired immediately.
* [Changed][Android] `android:exported="false"` on `BootReceiver` to resolve reported security analysis.

## [7.0.2] &mdash; 2021-05-25
* [Fixed][Android] Android failed to detect Capacitor v3 apps.  capacitor.config.json vs capacitor.config.[js|ts]
## [7.0.1] &mdash; 2021-02-18
* [Fixed][Android] Fix `java.lang.NullPointerException: Attempt to invoke virtual method 'java.lang.String com.transistorsoft.tsbackgroundfetch.BGTask.getTaskId()' on a null object reference`

## [7.0.0] &mdash; 2021-02-17

* [Added][iOS] Implement two new iOS options for `BackgroundFetch.scheduleTask`:
    - `bool requiresNetworkConnectivity`
    - `bool requiresCharging` (previously Android-only).

* [Changed][iOS] Migrate `TSBackgroundFetch.framework` to new `.xcframework` for *MacCatalyst* support with new Apple silcon.

### :warning: Breaking Change:  Requires `cocoapods >= 1.10+`.

*iOS'* new `.xcframework` requires *cocoapods >= 1.10+*:

```bash
$ pod --version
// if < 1.10.0
$ sudo gem install cocoapods
```

* [Added] task-timeout callback, executed when the operating system has signalled your remaining background-time is about to expire.  You must stop what you're doing and immediately call `BackgroundFetch.finish(taskId)`

### :warning: Breaking Change:  arguments to `BackgroundFetch.configure`

The method-signature for `BackgroundFetch.configure` **has dramatically changed** and now returns `Promise<BackgroundFetchStatus>`.

#### OLD:

When `BackgroundFetch` failed to start (eg: user disabled "Background Fetch" permission in your app settings), the *2nd argument* `failureCallback` would fire with the current `BackgroundFetchStatus`.

```javascript
BackgroundFetch.configure(eventCallback, failureCallback, config);
```

#### NEW:

```javascript
let status = await BackgroundFetch.configure(config, eventCallback, timeoutCallback);
```

The current `BackgroundFetchStatus` is now returned as a `Promise` when calling `.configure()`.  The `BackgroundFetchConfig` has moved from *3rd position* to *1st position*.  The *3rd argument* is now `timeoutCallback`, executed when OS has signalled your allowed background time is about to expire:

- `@param BackgroundFetchConfig` Configuration object.
- `@param Function` Event callback function.
- `@param Function` Event timeout callback function. This callback will be executed when the operating system has signalled your background-time is about to expire.

```javascript
// Usual config object.
let config = {minimumFetchInterval: 15};

// Usual BackgroundFetch event handler.
let eventCallback = async (taskId) => {  // <-- task callback.
  console.log('[BackgroundFetch] task: ', taskId);
  // Do your background work...
  BackgroundFetch.finish(taskId);
}

// NEW:  Timeout callback is executed when your Task has exceeded its allowed running-time.
// You must stop what you're doing immediately BackgroundFetch.finish(taskId)
let timeoutCallback = async (taskId) => {
  console.warn('[BackgroundFetch] TIMEOUT task: ', taskId);
  BackgroundFetch.finish(taskId);
}

// BackgroundFetch now returns a Promise<BackgroundFetchStatus> and the order-of-arguments
// has significantly changed.
let status = await BackgroundFetch.configure(config, eventCallback, timeoutCallback);

console.log('[BackgroundFetch] configure status: ', status);
```

### :warning: [Android] Breaking Change For Android Headless-task

- In order to differentiate *task timeout* events, the *Android Headless Task* now receives a `BGTask task` instance instead of `String taskId`.  When the OS signals your allowed background-time is about to expire, `task.getTimedOut()` will return `true`.  `taskId` is available via `task.getTaskId()`.

```java
package com.transistorsoft.cordova.backgroundfetch;

import android.content.Context;
import android.util.Log;

import com.transistorsoft.tsbackgroundfetch.BackgroundFetch;
import com.transistorsoft.tsbackgroundfetch.BGTask;  // <-- NEW:  import BGTask

public class BackgroundFetchHeadlessTask implements HeadlessTask {
    @Override
    public void onFetch(Context context, BGTask task) {  // <-- NEW:  BGTask instead of String taskId.
        String taskId     = task.getTaskId();
        boolean isTimeout = task.getTimedOut();
        if (isTimeout) {
            // The operating system has signalled your background-time is about to expire.
            // You must stop what you're doing and immediately call .finish(taskId).
            Log.d(BackgroundFetch.TAG, "BackgroundFetchHeadlessTask onFetch TIMEOUT taskId: " + task.getTaskId());
            BackgroundFetch.getInstance(context).finish(taskId);
            return;
        }
        Log.d(BackgroundFetch.TAG, "BackgroundFetchHeadlessTask onFetch: taskId: " + task.getTaskId());
        // Do your background work here...
        BackgroundFetch.getInstance(context).finish(taskId);
    }
}
```

## [6.1.1] &mdash; 2020-07-23
[Fixed] Modify `plugin.xml` to copy android `libs` to `platforms/android/libs` rather than referencing from `/plugins/src/android/libs` -- this was not possible with *PhoneGap Build*.

## [6.1.0] &mdash; 2020-06-12
* [Fixed][Android] * `com.android.tools.build:gradle:4.0.0` no longer allows "*direct local aar dependencies*".  Re-package `tslocationmanager.aar` as a maven repo and add `maven url` in `build.gradle`.

## [6.0.8] &mdash; 2020-05-27
* [Fixed] Android could fail to restart events when configured with forceAlarmManager: true.
* [Fixed] Android check `wakeLock.isHeld()` before executing `wakeLock.release()`.

## [6.0.7] &mdash; 2020-05-13
* [Fixed][Android] Update gradle file for Capacitor-detection relative to `$projectDir` instead of `$userDir`.

## [6.0.6] &mdash; 2020-04-09
* [Fixed] [Android] Fixed bug related to `6.0.5` referencing non existent `BackgroundGeolocationHeadlessTask`.  Define class-name as a hard-coded String instead.

## [6.0.5] &mdash; 2020-04-09
* [Changed] Don't install default `BackgroundGeolocationHeadlessTask.java`

## [6.0.4] &mdash; 2020-03-24
* [Fixed][iOS] Fix bug calling BackgroundFetch.start after BackgroundFetch.stop.

## [6.0.3] &mdash; 2020-02-27
* [Fixed] [Android] Remove unused imports in `CDVBackgroundGeocation.java` causing problems with AndroidX.  Fixes #121.

## [6.0.2] &mdash; 2020-02-21
* [Fixed] [Android] `stopOnTerminate` not cancelling scheduled job / Alarm when fired task fired after terminate.

## [6.0.1] &mdash; 2020-02-20

* [Android] Fix Android NPE on `hasTaskId` when launched first time after upgrading to v6

## [6.0.0] &mdash; 2020-02-19

* [Added] [Android-only] New option `forceAlarmManager` for bypassing `JobScheduler` mechanism in favour of `AlarmManager` for more precise scheduling task execution.
* [Changed] Migrate iOS deprecated "background-fetch" API to new [BGTaskScheduler](https://developer.apple.com/documentation/backgroundtasks/bgtaskscheduler?language=objc).  See new required steps in iOS Setup.
* [Added] Added new `BackgroundFetch.scheduleTask` method (along with corresponding `#stopTask`) for scheduling custom "onehot" and periodic tasks in addition to the default fetch-task.

```javascript
BackgroundFetch.configure({
  minimumFetchInterval: 15,
  stopOnTerminate: false
}, (taskId) => {  // <-- [NEW] taskId provided to Callback
  console.log("[BackgroundFetch] taskId: ", taskId);
  switch(taskId) {
    case 'foo':
      // Handle scheduleTask 'foo'
      break;
    default:
      // Handle default fetch event.
      break;
  }
  BackgroundFetch.finish(taskId);  // <-- [NEW] Provided taskId to #finish method.
});

// This event will end up in Callback provided to #configure above.
BackgroundFetch.scheduleTask({
  taskId: 'foo',  //<-- required
  delay: 60000,
  periodic: false
});
```

## Breaking Changes
* With the introduction of ability to execute custom tasks via `#scheduleTask`, all tasks are executed in the Callback provided to `#configure`.  As a result, this Callback is now provided an argument `String taskId`.  This `taskId` must now be provided to the `#finish` method, so that the SDK knows *which* task is being `#finish`ed.

```javascript
BackgroundFetch.configure({
  minimumFetchInterval: 15,
  stopOnTerminate: false
), (taskId) => {  // <-- [NEW] taskId provided to Callback
  console.log("[BackgroundFetch] taskId: ", taskId);
  BackgroundFetch.finish(taskId);  // <-- [NEW] Provided taskId to #finish method.
});
```

And with the Headless Task, as well:
```java
public class BackgroundFetchHeadlessTask implements HeadlessTask {
    @Override
    public void onFetch(Context context, String taskId) {  // <-- 1.  Added String taskId as 2nd argument
        Log.d(BackgroundFetch.TAG, "BackgroundFetchHeadlessTask onFetch: " + taskId);
        BackgroundFetch.getInstance(context).finish(taskId);  // <-- 2.  Provide taskId to #finish.
    }
}
```


## [5.6.1] &mdash; 2019-10-07
- [Fixed] Resolve Android issues exposed by booting app in StrictMode, typically from loading SharedPreferences on Main Thread.

## [5.6.0] &mdash; 2019-08-22
- [Added] Capacitor support

## [5.5.0] &mdash; 2019-06-04
- [Added] Typescript API
- [Added] Android `JobInfo` criteria `requiredNetworkType`, `requiresCharging`, `requiresBatteryNotLow`, `requiresDeviceIdle`, `requiresStorageNotLow`.
- [Added] `finish` now accepts `BackgroundFetch.FETCH_RESULT_*` (eg: `BackgroundFetch.FETCH_RESULT_NO_DATA`).

## [5.4.1] &mdash; 2018-05-25
- [Changed] Decrease required cordova version from `8.0.0` -> `7.1.0`.

## [5.4.0] &mdash; 2018-05-16
- [Added] `cordova-android @ 7.0.0` support.

## [5.3.0] &mdash; 2018-02-28
- [Changed] The Android library `tsbackgroundfetch.aar` has been composed as a *Maven* repository.  Purely structural change; no implementation has changed with this version.

## [5.2.1] &mdash; 2018-01-23
- [Added] Android implementation using `JobScheduler` / `AlarmManager`

