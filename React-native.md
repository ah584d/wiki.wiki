### ********************** General android configuration ********************
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/tools
export PATH=$PATH:$ANDROID_HOME/tools/bin
export PATH=$PATH:$ANDROID_HOME/platform-tools
export ANDROID_SDK=$HOME/Library/Android/sdk
export PATH=$ANDROID_SDK/emulator:$ANDROID_SDK/tools:$PATH

### ********************** emulator command line ********************
avd mac in command line without launching android studio:

1. list emulator availables:
    *  ~/Library/Android/sdk/tools/emulator -list-avds

2. avd commad line
    *  ~/Library/Android/sdk/tools/bin/avdmanager

3. launch specific emulator
    *  ~/Library/Android/sdk/emulator/emulator @Pixel_3a_XL_API_28
    *  ~/Library/Android/sdk/emulator/emulator @galaxy_4_mini_API_28

### ********************** Debug with vs code [prefered] ********************
1. open emulator
2. click on run debug android [from within vscode] ---> the app will be loaded in the emulator
3. Ctrl+ m on emulator and choose 'debug'
4. you can use the breakpoints into vs code

### ********************** Debug in chome ********************
1. open emulator
2. npm run android
3. chrome will be opened at : http://localhost:8081/debugger-ui/
4. in Emulator Ctrl + D will activate debug and in source file in chrome we could debug only JS files

### ********************** Debug with react-devtools ********************
1. Install the react-devtools package globally using this command : npm install -g react-devtools
2. Goto your Project Directory and run project : npm run android
3. Open other command prompt and goto at Project Directory and run following command: npx react-devtools 
4. It will open "React Developer Tools"
5. Now at Emulator press Ctrl+M and select DEBUG and then 'Toggle Inspector' whil the app is connected to debugger tool
6. Now you can inspect in React Developer Tools

click toggle inspector from the developper meuu
