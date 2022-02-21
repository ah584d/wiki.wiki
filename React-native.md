## General
expo cli vs react-native cli (npx)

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

## Emulator command line
avd mac in command line without launching android studio:

1. list emulator availables:
    *  ~/Library/Android/sdk/tools/emulator -list-avds

2. avd commad line
    *  ~/Library/Android/sdk/tools/bin/avdmanager

3. launch specific emulator
    *  ~/Library/Android/sdk/emulator/emulator @Pixel_3a_XL_API_28
    *  ~/Library/Android/sdk/emulator/emulator @galaxy_4_mini_API_28

## Emulator troubleshooting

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
## Create empty new TS project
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


