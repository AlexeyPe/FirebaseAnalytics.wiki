### DebugView Firebase

* Firebase sends data in its own optimized way, it takes time (hours-days). For more convenient debugging, there is a DebugView that sends data within seconds
* I also recommend debugging via cmd > adb logcat. This is in case of errors and crashes (godot will not tell you what the error is, but cmd will say)

1. Connect your phone to godot via USB for debugging (It will look like an android icon, if you don't have one, you need to follow a number of steps to enable)
2. Cmd > adb devices. This will show if you have connected devices
3. 1 - enable debugging, 2 - disable
```
  adb shell setprop debug.firebase.analytics.app PACKAGE_NAME
  adb shell setprop debug.firebase.analytics.app .none.
```
4. That's it. DebugView is faster, but also with a delay, it may take a few minutes to connect (try sending LogEvent in debug mode)