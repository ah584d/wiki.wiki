## General android configuration
 - export ANDROID_HOME=$HOME/Library/Android/sdk
 - export PATH=$PATH:$ANDROID_HOME/emulator
 - export PATH=$PATH:$ANDROID_HOME/tools
 - export PATH=$PATH:$ANDROID_HOME/tools/bin
 - export PATH=$PATH:$ANDROID_HOME/platform-tools
 - export ANDROID_SDK=$HOME/Library/Android/sdk
 - export PATH=$ANDROID_SDK/emulator:$ANDROID_SDK/tools:$PATH

or
 - export JAVA_HOME=$(/usr/libexec/java_home)
 - export ANDROID_HOME=/Users/$USER/Library/Android/sdk
 - export PATH=$PATH:/Applications/Android\ Studio.app/Contents/MacOS/:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools

## Emulator Android

avd mac in command line without launching android studio:

* list emulator available: `~/Library/Android/sdk/tools/emulator -list-avds`

* avd command line: `~/Library/Android/sdk/tools/bin/avdmanager`

* launch specific emulator:
  - ~/Library/Android/sdk/emulator/emulator @Pixel_3a_XL_API_28
  - ~/Library/Android/sdk/emulator/emulator @galaxy_4_mini_API_28

### adb (Android Debug Bridge)
* activate reactotron on real device:
  - adb reverse tcp:9090 tcp:9090

* run local js bundle on real device
  - adb reverse tcp:8081 tcp:8081
  - then shake the phone and in field 'change bundle location' type 'localhost:8081' without http

* cancel forward
  - adb reverse --remove tcp:8081

* The application could not be installed: INSTALL_FAILED_INSUFFICIENT_STORAGE
  - adb devices
  - adb shell
  - cd /data/app
  - su
  - ls
  - rm -rf *
  - wipe data in avg

* restart adb : `adb kill-server && adb usb`

* if you can't install the app on simulator:
  - File -> Invalidate cache and restart

### ADB troubleshooting

*  if the device in 'unauthorized' in `adb devices` command:
  - Revoke USB debugging authorization on the device 
```
adb kill-server
adb start-server
```

### Install apk with adb

* in android studio go to `build--> generate APK--> `
* cd android/app/release && adb install app-release.apk
* when there is several devices connected to your computer use the command: ```adb -s device_id install myapp.apk```

## Emulator troubleshooting
* clean up old application
  In Android Studio go to:

  - Tools > Android > AVD Manager
  - Select your emulator device
  - Click "Wipe data"

## Android studio

### Troubleshooting
  - close the running emulator
  - build clean project
  - close the running emulator
  - build clean project
  - index.android.js and npm run start for hot reload
  - see wiki table for vpn config
### launch from cmd [in case you need a specific node version which is not the default of your computer]
  - launch from CMD: ```open -a /Applications/Android\ Studio.app```
## Flipper for android device
* Install Flipper and open it
* Connect physical android device to computer and run adb reverse tcp:8081 tcp:8081
* Run js bundle with metro in command line and open your app on physical device
* Open Flipper and you should see that flipper can’t get connected to your app
* Open flipper settings
* Make sure that 'Android SDK Location' points to the right SDK path (search your exact path in $PATH)
* run `adb reverse tcp:8097 tcp:8097`
* You should see that you are now connected :smiley: 


## Gradle
* ./gradlew clean
* ./gradlew build --scan
* ./gradlew build --warning-mode all
* ./gradlew build --stacktrace
* ./gradlew tasks
* ./gradlew assembleRelease
* ./gradlew cleanBuildCache
* ./gradlew assembleStagingDebug --stacktrace