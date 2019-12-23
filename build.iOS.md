```Shell
git clone https://github.com/brigid-jp/love.git
cd love
git checkout 11.3-develop
git submodule update --init --recursive
cd platform/xcode/ios
curl -LO https://bitbucket.org/rude/love/downloads/love-11.3-ios-libraries.zip
unzip love-11.3-ios-libraries.zip "love-11.3-ios-libraries/include/*" "love-11.3-ios-libraries/libraries/*"
mv love-11.3-ios-libraries/* .
rmdir love-11.3-ios-libraries
rm love-11.3-ios-libraries.zip
cd ..
open love.xcodeproj
```
