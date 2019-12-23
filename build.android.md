```Shell
git clone https://github.com/brigid-jp/love-android.git
cd love-android
git checkout 11.3-develop
git submodule update --init --recursive
export ANDROID_HOME="..."
export ANDROID_NDK_HOME="..."
./gradlew assemble
```
