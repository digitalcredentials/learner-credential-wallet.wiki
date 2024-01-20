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