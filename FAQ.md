# Welcome to the Lawnchair FAQ

### What is the difference between the releases on the Google Play Store and the ones on Telegram?
The difference between the releases on the PlayStore and the releases on Telegram/DuckDNS are that the PS version is a release build (this is a slight difference in the format) but the Google Feed integration requires the client app to either be a system app or a debug build. The PlayStore however only allows release builds to be published (for obvious reasons) this requires us to move the feed integration stuff into a second (debug) app which has to be installed from outside the PlayStore.

### How do I enable blur?
Open Lawnchair's settings, go to "Theme" and enable the toggle next to the "Blur" settings. 

### I enabled blur but it isn't working!
Open the settings, tap on the 3 dots beside the search bar and Restart Lawnchair

### How do I hide applications from my app drawer?
Long-press on the application you want to hide, tap on "Preferences" or the small edit icon in the overview popup and select "Hide app"

### Why does Lawnchair ask for root? 
Lawnchair will only, and only ask for root rights for locking your device's screen when any Gesture is set to Sleep and your device is rooted. 

### How do the Action Suggestions work? 
Think of the action suggestions as a ‘legacy’ version of Google’s App Actions, predicting what you’re about to do next. Traditionally, App Actions were limited to Android Pie; Action Suggestions, however, bring the functionality to a broader range of devices. (Such running Android Nougat or newer, to be precise.)

It’s worth noting that Action Suggestions aren’t, and never will be, a port of Google’s App Actions. The latter is powered by server-side algorithms; the former — local usage data.

With that being said, the limitations are clear; while we strive to make App Actions as reliable as possible, there’s only so much that can be achieved with limited data. App Actions can still be enabled on rooted devices.

Being in early development, Action Suggestions are nowhere near perfect: expect bugs and unintended behaviour. We’re working hard on smoothing out the rough edges and your feedback would be greatly appreciated.

To get started with Action Suggestions, visit the app drawer settings. To finalise setup, launch an action or two by tapping and holding a supported app’s icon. Should you run into any issues, don’t hesitate to let us know in either our Telegram chat or in GitHub Issues. 

### I can't uninstall Lawnchair!
Android doesn't allow you to uninstall your default launcher. Head into your settings and set a different launcher as default first, after that you should be able to uninstall Lawnchair.

### Lawnchair keeps crashing, I don't have access to PC and my device is not rooted. How do I grab a logcat?
Firstly, Lawnchair has an in-built crash stacktrace recorder that saves the logcats in _Documents/Lawnchair_ folder. If the crash recorder doesn't work for you, no problem, we've got you covered. Install the **Scoop** app from [this XDA thread](https://forum.xda-developers.com/android/apps-games/adb-root-scoop-catch-stack-trace-app-t3888798), reproduce the crash and the app will automatically capture a logcat. Paste it to dogbin and share the link on our support Telegram chat, and you're good to go!

### You guys should implement my awesome idea!
Nice! Head over to [Github](https://github.com/Deletescape-Media/Lawnchair/issues) and create an 'issue' describing your idea in great detail, we'll make sure to have a look!

### You guys are talking about a newer version of Lawnchair than I currently have, how do I get it?
If you want, you can install test versions of Lawnchair. We recommend you install Telegram, because this essentially allows you to receive push notifications whenever a new test build is released. You can find the latest test builds in the @lawnchairci Telegram channel.

Please keep in mind that these are **test** builds and can be unstable.

### I found a bug!
Dang! We'd love to know about it though, so we can fix it! Please head over to [Github](https://github.com/Deletescape-Media/Lawnchair/issues) and check if someone else has already reported the issue you're facing. If not, please create an issue and tell us as much details about the issue as possible.