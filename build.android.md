I have forked L&ouml;VE Android and merged the module ([[diff|https://github.com/brigid-jp/love-android/compare/11.3...11.3-develop]]).

## Environments

* [[Android Studio|https://developer.android.com/studio/]]
* [[Android NDK|https://developer.android.com/ndk/]]

[[https://developer.android.com/ndk/downloads/]]
> In most cases it will be easier to use the Android SDK manager to install the NDK.

## How to checkout

Checkout the forked repository:

```Shell
git clone https://github.com/brigid-jp/love-android.git
cd love-android
git checkout 11.3-develop
git submodule update --init --recursive
```

## How to build

```Shell
env \
  "JAVA_HOME=/Applications/Android Studio.app/Contents/jre/Contents/Home" \
  "ANDROID_HOME=$HOME/Library/Android/sdk" \
  "ANDROID_NDK_HOME=$HOME/Library/Android/sdk/ndk/21.3.6528147" \
    ./gradlew assemble
```

## Packages

* [[app/build/outputs/apk/debug/app-debug.apk|https://brigid.jp/pub/app-debug.apk]]
* app/build/outputs/apk/release/app-release-unsigned.apk
