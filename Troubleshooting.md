# Setup of the LCW App
* Run `asdf install` to install the proper versions of the technologies used listed in the `.tool-versions` file
  * If you need to install anything, run `asdf plugin add [plugin-name]` to add it to your local machine
  * Here is a link if you need it to the [asdf installation documentation](https://asdf-vm.com/guide/getting-started.html#getting-started) _(homebrew is the easiest)_
* Run `npm i --legacy-peer-deps`
  * Note: The app will crash if you try to use just `npm i` or `yarn` for example
* Run `cd ios/ && npx pod-install`

# Running the LCW App
1) Run `yarn start` in one terminal
2) In another terminal run `yarn android`
  * When running on android, open Android Studio and make sure the device you want to run on is selected (whether that is an emulator or a real device). 
  * Note: You might need to hit the play button in Android Studio for it to fully register which device to set to be used from the command line.
3) In another terminal yarn `yarn ios [args]`
  * To run on an iOS simulator, you'll need to use the args `--simulator [name-of-device]`. The name of the device you want to use must be an accessible simulator setup in XCode.
    * Example `yarn ios --simulator "iPhone 15 Pro Max"`
  * To run on a real iOS device you'll need to use the args `--device [name-of-plugged-in-device]` (you'll be prompted to install the tools needed if you don't have them in the error output)
    * The name of the device can be found in Settings -> General -> About -> `Name`
    * Example: `yarn ios --device "iPhone 15"` (where `iPhone 15` is the name listed in the settings)

# Errors Encountered
## Try Clearing Your Cache
* `npm cache clean --force`
* `pod cache clean --all`
* `yarn cache clean`

After the cache is cleared, re-setup the LCW app on your command line and try again.

## iOS Related
* If you experience failures running the iOS simulator go into `XCode` and select `Product` in the menu bar at the top. Then select `build`. Once XCode indicates a build failure, click the red circle with an `x` in it to be shown the error. 

#### Current Known Bug as of Dec 2023 for iOS
An error about the `RTC_Folly` Pod. To fix this, you'll need to fix the syntax of a function call (as of writing) on `line 131` from `std::unary_function` to `std::__unary_function` in a file named `hash`. You'll be able to access this and fix it via the XCode GUI and the steps directly above.