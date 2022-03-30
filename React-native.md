# General
## expo cli vs react-native cli (npx)

- A React Native app created with the react-native init command is said to be a pure React Native app
- expo better than npx it has ExpoKit , many tools and a smaller boilerplate to create a project
- I encourage you start by using Expo for your React Native development workflow, unless you’re sure you’ll need access to the native code.
- Expo is usually the best starting place. It significantly improves the quality of life during development, streamlines push notifications and publishing to the store, and provides a wealth of features via the Expo SDK.

I used expo to create where are my stuff, and i installed both cli, npm install -g expo-cli , and react-native-cli

* run with expo
 - npm run web

* run with npx (npx for searching into node_modules)
 - npx react-native run-android

* In-App Developer Menu
 - command + m

## react-native cli 
* run: `react-native start` to start metro bundler
* run: `react-native run-android/run-ios` to install app on emulator/simulator and get connected to running bundler in another command line

## General android configuration
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/tools
export PATH=$PATH:$ANDROID_HOME/tools/bin
export PATH=$PATH:$ANDROID_HOME/platform-tools
export ANDROID_SDK=$HOME/Library/Android/sdk
export PATH=$ANDROID_SDK/emulator:$ANDROID_SDK/tools:$PATH

## Emulator Android
avd mac in command line without launching android studio:

1. list emulator available:
    *  ~/Library/Android/sdk/tools/emulator -list-avds

2. avd command line
    *  ~/Library/Android/sdk/tools/bin/avdmanager

3. launch specific emulator
    *  ~/Library/Android/sdk/emulator/emulator @Pixel_3a_XL_API_28
    *  ~/Library/Android/sdk/emulator/emulator @galaxy_4_mini_API_28

4. Divers

 * activate reactotron on real device:
  - adb reverse tcp:9090 tcp:9090

 * run local js bundle on real device
  - adb reverse tcp:8081 tcp:8081
  - then shake the phone and in field 'change bundle location' type 'localhost:8081' without http
 * cancel forward
  -adb reverse --remove tcp:8081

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
    File -> Invalidate cache and restart

********************* ios Simulator ******************

 * npx react-native run-ios --verbose --scheme=myATT --simulator='iPhone 11 Pro'

### Emulator troubleshooting

 * clean up old application
   In Android Studio go to:

    Tools > Android > AVD Manager
    Select your emulator device
    Click "Wipe data"

## Debug with vs code [preferred]

1. make sure any debug session is opened in chrome (from running `react-native run-android` it opens a debug session in chrome)
1. open emulator
2. click on run debug android [from within vscode] ---> the app will be loaded in the emulator
3. Ctrl+ m on emulator and choose 'debug' [make sure you have clicked also on enable fast refresh and have tsc -w in package.json]
4. you can use the breakpoints into vs code
<img src="https://github.com/ah584d/wiki/blob/master/pictures/react-native/vscode_1.jpg" width="50%" height="50%">
<img src="https://github.com/ah584d/wiki/blob/master/pictures/react-native/vscode2.jpg" width="50%" height="50%">
<img src="https://github.com/ah584d/wiki/blob/master/pictures/react-native/vscode_3.jpg" width="50%" height="50%">

## Debug in chrome
1. open emulator
2. npm run android
3. chrome will be opened at : http://localhost:8081/debugger-ui/
4. in Emulator Ctrl + D will activate debug and in source file in chrome we could debug only JS files

## Debug with react-devtools
1. Install the react-devtools package globally using this command : npm install -g react-devtools
2. Go to your Project Directory and run project : npm run android
3. Open other command prompt and goto at Project Directory and run following command: npx react-devtools 
4. It will open "React Developer Tools"
5. Now at Emulator press Ctrl+M and select DEBUG and then 'Toggle Inspector' while the app is connected to debugger tool
6. Now you can inspect in React Developer Tools

click toggle inspector from the developer menu

## Troubleshooting
 * if you don't see your modification into the emulator, wide the emulator and make sure you don't have another debug session running in chrome

 * Invariant Violation: Module AppRegistry is not a registered callable module (calling runApplication)
  - run npm server again [react-native start], it occurs after adding new lib in package.json

# ********************* android studio ******************

 - close the running emulator
 - build clean project

 - close the running emulator
 - build clean project
 - index.android.js and npm run start for hot reload
 - see wiki table for vpn config
# iOS
* clean build: Product --> clean build folder

* if you have troubleshooting in xcode build delete the following folder:
  - /Users/xxx/Library/Developer/Xcode/DerivedData
   - or go to file--> workspace settings

* Embedded binary is not signed with the same certificate as the parent app. Verify the embedded binary target's code sign settings match the parent app's. Embedded Binary Signing Certificate: Not Code Signed Parent App Signing Certificate: - (Ad Hoc Code Signed)
  - We had this problem as well. Try switching to the legacy build system (under File->Project Settings or File->Workspace Settings).

* switch xcode version
 - check which version is installed: xcode-select -p
 ( should get output : /Users/xxx/Documents/_MY_APP/xCode12.2/Xcode.app/Contents/Developer)
 - switch to other version: sudo xcode-select -s /Users/xxx/Documents/_MY_APP/xCode12.2/Xcode.app

* show sdk version
 - xcodebuild -showsdks

* run unit test
 - cmd+shift+u

# Create empty new TS project
 - npx react-native init MyApp --template react-native-template-typescript

# Hooks
### Summary
* useMemo is to memoize a calculation result between a function's calls and between renders
* useCallback is to memoize a callback itself (referential equality) between renders
* useRef is to keep data between renders (updating does not fire re-rendering)
* useState is to keep data between renders (updating will fire re-rendering)

### useEffect
* Giving it an empty array acts like componentDidMount as in, it only runs once.

* Giving it no second argument acts as both componentDidMount and componentDidUpdate, as in it runs first on mount and then on every re-render.

* Giving it an array as second argument with any value inside, eg , [variable1] will only execute the code inside your useEffect hook ONCE on mount, as well as whenever that particular variable (variable1) changes.

*  add following function into useEffect:
```
useEffect(() =>
    ...make my stuff
    return () => {
      // componentWillUnmount in functional component. (like a destructor)
      dispatch(clearAccessoriesReducer());
    };
);
```

* nices hooks
 https://usehooks-typescript.com/react-hook/use-interval 
 https://github.com/streamich/react-use

# Performance
### useCallback

https://dmitripavlutin.com/dont-overuse-react-usecallback/

Don't forget that useCallback() hook is called every time MyComponent renders. Even useCallback() returning the same function object, still, the inline function is re-created on every re-rendering (useCallback() just skips it).

# Accessibility/CATO

 * accessible "only to read many elements consecutively"
 * accessibilityLabel='closes maps modal'  ---> no need on text
 * accessibilityRole='button'
 * --> super important
  https://reactnative.dev/docs/accessibility#accessibilityrole-android-ios


  accessible
  accessibilityRole={'button'}
  accessibilityLabel={catoLabel || text}
  accessibilityState={{ disabled }}

* use minHeight instead of height in View
* check that lineHeight does nor limit the extention of the letter in 200% for <Text>
* <Text> maxFontSizeMultiplier={MAX_FONT_SIZE_MULTIPLIER} ellipsizeMode={'tail'} numberOfLines={3}
// mean that if will spread text over 3 lines if it gets bigger and after 3 lines it will add ellipsis
additionalAttributes={{ accessibilityLabel: mainLabel }}
* <TextWithStyle text={mainLabel} styleName={'bodyRegular'} customStyle={styles.mainLabel} additionalAttributes={{ accessibilityLabel: mainLabel }} />
* by default break line for long text do not show ellipsis if it does not appears in UX guide
for touchable opacity use also
* not two lines in button text, use ellipsis instead
- accessibilityHint

********************* performance guides ******************

* usecallback
 - https://dmitripavlutin.com/dont-overuse-react-usecallback/
* React.memo().
 - Use React.memo() wisely


to read:

https://reactnative.dev/docs/performance   perf monitor
https://blog.codemagic.io/improve-react-native-app-performance/
https://github.com/microsoft/TypeScript/wiki/Performance#using-type-annotations
https://blog.logrocket.com/improve-react-native-performance-with-immutability/
https://blog.logrocket.com/optimize-your-react-native-app-performance/
https://reactnative.dev/docs/performance
https://github.com/oblador/react-native-performance


youtube:
--> js only optimzation Anna Doubková
https://www.youtube.com/watch?v=jTdi9oTM22c

--> turbo react package and split bundle //hodi ===> implement RAM bundling from this video min 24:00
https://www.youtube.com/watch?v=Pa2uN2KRbj0&ab_channel=CodingTech

   --> turbo react package
   http://blog.nparashuram.com/2019/04/lazy-native-modules-react-native-android.html
   https://blog.bam.tech/developer-news/how-to-speed-up-the-opening-of-your-application-react-native-on-android-using-turbo-modules

--> how to use profiler and React.memo and useMemo
https://www.youtube.com/watch?v=00RoZflFE34

--> tradeoff memoization
https://www.youtube.com/watch?v=3cYtqrNUiVw&ab_channel=JustinKim

    --> why not using memo and useCallback all the time as shown in the previous movie
    https://dmitripavlutin.com/dont-overuse-react-usecallback/
    https://kentcdodds.com/blog/usememo-and-usecallback


--> Ram bundling
https://kirillzyusko.github.io/react-native-bundle-splitter/docs/metro

--> split bundle [ to implements ]
https://varunon9.medium.com/loading-multiple-bundles-in-react-native-code-splitting-using-metro-44d45530e958


TS optimization:
https://github.com/microsoft/TypeScript/wiki/Performance#using-type-annotations

******************** circular dependencies ************

madge --circular --extensions ts,tsx --exclude '*.test.*' --image circularGraph.svg src
madge --circular --extensions ts,tsx --exclude 'test.*' src

madge --circular --extensions ts,tsx src



perf demo

<Text
https://dev.to/hereisnaman/logical-or-vs-nullish-coalescing-operator-in-javascript-3851


1. counter text without memo - show that child is re-render  on incrementing counter

2. add memo, show that child re-render is stopped

3. add counter value props down and even with memo, child is re-render which is correct [it is re-render because the props changed]

4. now remove memo, and let props value counter

5. remove comment around date button and click it will update something else in the father, and even if the props does not change the child is updated
because it is still a child element...

6. add back memo to child aleck, and show that it get updated only for props change and not for date update which is ideal situation

7. so far so good because it was a primitive props, but what happens on object or function passed down?
memo does a shallow comparison

8. does someone remember how shallow equal works?
add now a props callback to update the counter , pass down an inline function [() => setCounter(counter + 1)] and add button in child to invoke the call back

<Button
       customStyle={{ width: 275, margin: 20, alignSelf: 'center' }}
       buttonId={'ManageSubscriptionButton'}
       buttonType={ButtonType.BIG_BLUE}
       text={'increment counter from child'}
       onPress={callback}
     />

9. now updating the date in the parent show that child is re-render because of the new function creation on each parent re-render
we redefine a new function on each parent re-render

10. extract inline function to a regular function and show that the child comp is rendered again on clicking on date because on each parent render we create again myFun which get a new ref

11. then use callback which create a new function ref only when the content of the array will change (so incrementing the counter will make a new child re-render)

12. test here usecallback without memo, and you will see that on date update we get a new child re-render because useCAllback and memo works together, and it is even
 worse because garbage colelctor will never clean up this useCallback

13. add back memo and  - now show that the counter does not get updated if you pass to usecallback an empty array

14. add back counter into useCallback and remove child button and shoes that it sucks

  add this in child comp. and {childNumber} in <Text>

  let childNumber = 0;
  for (let index = 0; index < 5000_000_000; index++) {
     childNumber++;
   }

15. replace the function by usememo

const childNumber = useMemo(() => {
    let output = 0;
    for (let index = 0; index < 5000_000_000; index++) {
      output++;
    }
    return output;
  }, []);

16. remove hard calculation add an const myArray = [1,2,3] in the parent and pass it down to the child, and show that the child will be rerender because of the new array creation each time that we click on the date

17. add isEqual in memo argument - show that child is no more rerender
18. finally remove useCAllback and whos that it is no more re-rendered
