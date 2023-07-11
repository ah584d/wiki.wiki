## ios Simulator
* npx react-native run-ios --verbose --scheme=myAPP --simulator='iPhone 11 Pro'

## cocoapods
* prefer brew if you don't have rvm: 
```
   brew update
   brew list --cask
   brew list
   brew install cocoapods

```
* install specific version:
```
   sudo gem install cocoapods -v 1.11.3
```
* check installed version
```
  pod --version
```
* before running the first pod install check that you have a Xcode correctly pointed with command
```
sudo xcode-select --switch /Users/xxxx/Downloads/Xcode_14.1.app/
xcode-select -p
```
* uninstall
```
  sudo gem uninstall cocoapods
  sudo gem uninstall cocoapods-core
  sudo gem uninstall cocoapods-downloader
``` 
## reset build hardly
```
rm -rf ~/Library/Developer/Xcode/DerivedData
rm Podfile.lock
rm -rf Pods
pod cache clean --all
pod deintegrate //will change project xproj, not to do always
pod install --repo-update
```

## Xcode
* clean build: Product --> clean build folder

* if you have troubleshooting in xcode build delete the following folder:
  - /Users/xxx/Library/Developer/Xcode/DerivedData
  - or go to file--> workspace settings

* Embedded binary is not signed with the same certificate as the parent app. Verify the embedded binary target's code sign settings match the parent app's. Embedded Binary Signing Certificate: Not Code Signed Parent App Signing Certificate: - (Ad Hoc Code Signed)
  - We had this problem as well. Try switching to the legacy build system (under File->Project Settings or File->Workspace Settings).

* show sdk version
  - xcodebuild -showsdks

* run unit test
  - cmd+shift+u

## work with multiples Xcode
* check which version is installed: 
```
xcode-select -p
```
 ( default is /Library/Developer/CommandLineTools
   and if you have many Xcode 
   will point to one of the versions /Users/xxx/Documents/_MY_APP/xCode12.2/Xcode.app/Contents/Developer)

* switch xcode version
 
  - switch to other version:
``` 
     - sudo xcode-select -s /Applications/xCode12.2/Xcode.app (or --switch instead of -s)
```
  - you can also switch from the UI
![image](https://github.com/ah584d/wiki/assets/30211873/1d20ecfb-ac6a-4d3f-b834-0920c679f34f)

  -  after switching version make sure to run the following command to install the correct CLI (must be done once after installing a new version)
```
    -  sudo xcode-select --install
```


* Check the Xcode Command Line Tools version
  -  clang --version
  -  xcode-select --version
  -  https://mac.install.guide/commandlinetools/2.html
  - delete command line tools: sudo rm -rf /Library/Developer/CommandLineTools


* If you work with many version of xCode installed on your computer you can't run them together

* fix deployment version issue
  - This is the error message:  
    
    ![image](https://user-images.githubusercontent.com/30211873/208296438-240096c4-10d8-413b-9da4-1cf22f02aa3b.png)

  - fix it by changing here:
    
    ![image](https://user-images.githubusercontent.com/30211873/208296412-a727b8a3-9323-41b2-9184-107cec01bb77.png)

or add this snippet into your Podfile
```
def handle_targets_config(installer)
    installer.pods_project.targets.each do |target|
      target.build_configurations.each do |config|
          config.build_settings["DEVELOPMENT_TEAM"] = "MY_KEY"
          config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '11.0'
      end
    end
  end
```
## testflight

* open Xcode
  - left up tab with app target icon
  - general tab on right side
  - version and build to increment
  
  <img width="1052" alt="image" src="https://user-images.githubusercontent.com/30211873/223524485-08a1776d-f699-4845-b95d-6bc7902073e2.png">

  - product--> archive 
  
  <img width="358" alt="image" src="https://user-images.githubusercontent.com/30211873/223526257-5e5374ac-39f5-4b9b-8d51-17d9e2256dfd.png">

* edit schema
  
  <img width="528" alt="image" src="https://user-images.githubusercontent.com/30211873/223548042-75c30dc3-2dbf-4108-8647-c4368ecbec4a.png">
 
  <img width="925" alt="image" src="https://user-images.githubusercontent.com/30211873/223556261-7d0f9dfa-7bb8-4ab5-99f2-6001dbf968a4.png">

  The above editing will change the type of application build for dev only (when you click on Build button)
  In order to change the archiving go there

  
 <img width="854" alt="image" src="https://user-images.githubusercontent.com/30211873/223558325-75e85e63-ee03-4d4d-ae4b-4460ad7bf857.png">

* open app store connect  - you should see your version under testflight tab
  
![image](https://user-images.githubusercontent.com/30211873/223532865-83904413-3f5e-4dd7-bb9c-6071408fda66.png)

<img width="823" alt="image" src="https://user-images.githubusercontent.com/30211873/223533737-4baf39fd-716e-4f18-9e2d-9285a94482bc.png">

![image](https://user-images.githubusercontent.com/30211873/223545401-8d9ab480-c7aa-445a-888c-0100b297449b.png)

![image](https://user-images.githubusercontent.com/30211873/223545505-b8e8a16d-0236-4a4f-a1be-aba8efdb8374.png)

 
TODO:
https://betterprogramming.pub/how-to-create-development-staging-and-production-configs-in-xcode-ec58b2cc1df4

