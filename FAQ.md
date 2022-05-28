Welcome to the Lawnchair FAQ! 

Note that this FAQ is mostly related to the latest version of Lawnchair, because other versions are not supported. Some parts may have instructions for older versions of Lawnchair.

## General
### How to get Lawnchair?
* [Latest Lawnchair build](https://github.com/LawnchairLauncher/lawnchair/releases)
* [Play Store version](https://play.google.com/store/apps/details?id=ch.deletescape.lawnchair.plah) (no longer updated)

### What's the lastest version of Lawnchair?
The lastest version of Lawnchair, that is actively supported is Lawnchair 12.1 Alpha 3.

### What's the difference between the Play Store,  Telegram/Discord, and GitHub releases?
The Play Store release is basically Lawnchair v2.0, an older implementation of the launcher. On the other hand, the Telegram or Discord releases show the latest version of the launcher, which is Lawnchair 12.1. On GitHub, it also does the same thing but you can also download the development versions too.

### Do you still support the play store version?
Unfortunately not. The devs no longer support the play store version; any issues about it won't be accepted.

This is done presumably to focus development on making Lawnchair 12.1 finished and making it similar to Lawnchair 2. Also, maintaining legacy code is very hard for the devs to do.

### Can you return "X" feature from Lawnchair 2?
Most legacy features that are present in Lawnchair 2 will be eventually added to Lawnchair 12+. You do not need to request a legacy feature as they are already in the dev's todo list.

### When is the next E.T.A.?
Nobody knows, not even the devs. The devs have other hobbies and jobs, or even school, and cannot full-time code to meet a deadline. That's why the Lawnchair developer team does not give ETAs. (Estimated Time of Arrival, which means "when is the next version")

## Development versions
### What are these "debug" or "development" versions?
The debug versions are basically a "experimental" version of the lastest version of Lawnchair. It has the newest features, may fix some bugs, and more. But keep in mind that it is _very unstable_, and it also updates frequently.

### How do I download the development versions?
Go to the [Actions tab](https://github.com/LawnchairLauncher/lawnchair/actions), select the lastest workflow run, and scroll down and click on the the "Debug Apk" file, below "Artifacts". Note that you'll need to have a GitHub account to download the debug apk.

### There's a recents menu page, but it is not working? Why?
By default, the development versions show the recents menu settings. It is intentional, and won't do anything unless if you have QuickSwitch.

## Common issues
### How do I get the Google Feed?
[Download Lawnfeed 3](https://lawnchair.app) in here. Note that it only works for Lawnchair 11+. For Lawnchair 9/10, see [Lawnfeed 2](https://www.apkmirror.com/wp-content/themes/APKMirror/download.php?id=865322). For the dev builds, you don't need Lawnfeed installed because those versions use a debug apk (which can access the Google Feed API).

### How do I hide applications from my app drawer?
Long-press on the app you want to hide, tap on "Customize" or the pencil, then select "Hide from App Drawer"

### How do I enable themed icons?
[Download and install Lawnicons](https://github.com/LawnchairLauncher/lawnicons), then open Lawnchair. Long-press on an empty area, then click "Home Settings". Click "General", then "Icon Pack", then select "Themed Icons". Choose from showing in home screen, app drawer, or both, or don't show at all.

### Adding widgets crashes Lawnchair
This is a common issue, and here's a temporary solution:
1. Change the default launcher to your system launcher
2. Open Lawnchair
3. Add the widget
4. Re-set Lawnchair as the default launcher.

Unfortunately, there isn't a fix for this yet.

### App shortcuts are gone!
Unfortunately, this bug hasn't been fixed yet. You can still view app shortcuts by searching the app until you see only the app and a list of it's shortcuts.

## Recents screen
### Why is the recent screen buggy?
Unfortunately, it is because the system launcher handles the recents screen. 

Therefore, if you change the default launcher, weird things can happen, such as:
* Recents taking too long to open
* Non-fluid animations
* Home screen crashes/reflashing

The only way to fix this is by having a magisk module called QuickSwitch.

### The app open/close animations look buggy.
The system launcher also handles these animations. There is nothing that Lawnchair can do about unless if you have QuickSwitch.

### What is QuickSwitch???
[QuickSwitch](https://github.com/skittles9823/QuickSwitch) is a Magisk module that enables third-party launchers (like Lawnchair) to fully integrate with the system. This basically adds support for the recent screen, and fixes many bugs about it.

### How to install this?
Unfortunately, this is outside of the FAQ's scope. Please search it with your favorite search engine.

## General GitHub stuff
### I have a bug
Please search the issues before reporting anything. Also be sure to **completely fill up** the issue form, too.

Note that the devs only support the lastest version.

### I have a feature request
While it's okay that you'll submit feature requests, it doesn't mean that the devs will immediately start working on it. They may/may not do your request.

### I want to report a crash
Fill out the issue form first. On the "Additional Information" section, please provide a crash log.

#### Lawnchair v12 Alpha 3+
For Lawnchair V12 alpha 3 and up, you will get a notification once Lawnchair crashes, tap the share button and share the file and an explanation of the crash here (#bug-report).

Posting screenshots of crashes does not help.

#### Lawnchair 11 and below
1. Download and install the Scoop app
2. Grant permissions to the app using either root or via ADB using the command 
adb shell pm grant taco.scoop android.permission.READ_LOGS

3. Reproduce the crash
Copy the stace trace, and paste it to the above section.

NOTE:
Please attach a small explanation when sending bug reports, as it will help both devs to better understand your issue and help you.

Reporting for V10 and below:
Please use this method for V10 and below as well, the built in bug report system relies on dogbin, which is not online anymore.

### I want to help translate Lawnchair
You can help translate Lawnchair V11 using [Crowdin](https://lawnchair.crowdin.com/lawnchair).