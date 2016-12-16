> This page is currently under construction

_Create a CatLog (debug log) is not a big thing for you, but a great help to locate and fix issues._

First you need ADB (Android Debug Bridge) on your PC.
If it's not installed yet, you can follow [this description of the K-9 Mail Team](https://github.com/k9mail/k-9/wiki/Installing-adb).

Now follow this steps:
### Phone ###

* Connect your phone to your PC.
* Choose "USB-Debugging" if your phone ask: "Only Charge" or "USB-Debugging"
* Enable "Settings"->"Developer Settings"->"USB-Debugging" (Maybe there are other spelling on your phone).
* Reproduce the steps to force the issue.

You have do the following steps immediately, because it will only a few minutes be recorded.

### PC ###

* Open a Terminal (in Windows Enter CMD in the commandline-"right click on the start button"->"execute")
* Be sure that your phone is unlocked.
* Enter ``adb logcat -d | grep `adb shell ps | grep org.kontalk | cut -c10-15` >kontalk-log.txt`` in the terminal.
* Now you will find a file named `kontalk-log.txt` in your home directory.

E-mail this file to devteam (at) kontalk.org.
**It's possible this file contains sensible data. Never post this content public**.