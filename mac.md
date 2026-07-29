* reset SMC: shut down computer and then press left shift , ctrl, option and power button for 10 sec
* reduce launchpad icons size
   - defaults write com.apple.dock springboard-columns -int 10
   - defaults write com.apple.dock springboard-rows -int 4
   - defaults write com.apple.dock ResetLaunchPad -bool TRUE;killall Dock

* icons original size
   - defaults delete com.apple.dock springboard-rows
   - defaults delete com.apple.dock springboard-columns;killall Dock

* change spaces between up bar icons
  - defaults -currentHost write -globalDomain NSStatusItemSpacing -int 8

* refresh browser: command + shift + R

* hard reset : shut down , tehn shift ctrl option and power together, after logo release and restrart

* hrad reload firefox : command shift R
  https://www.fonepaw.com/hardware/trackpad-not-working-macbook.html


* clear DNS cache
  - sudo killall -HUP mDNSResponder

* List of all packages installed using Homebrew
  - brew list
* update specific brew package:
* brew upgrade deno
* cheatsheet : https://devhints.io/homebrew

* get cpu info:
  - sysctl -n machdep.cpu.brand_string

* java path on mac: /Library/Java/JavaVirtualMachines/jdk-17.jdk/Contents/Home/

* jump head of line / end of line : ctrl + a / ctrl + e

* Source Tree - use tabs instead of multiple windows:
```
defaults delete -app Sourcetree AppleWindowTabbingMode
```
### Keyboard shortcuts

* jump start of line: Ctrl +A
* jump end of line: Ctrl + E 

### ARM 64 (M1)
* check architecture: ```echo $(arch)``` or ```uname -m```

### iterm2
 * clear console: "cmd +k"