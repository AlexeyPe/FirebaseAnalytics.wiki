You will need to install this plugin wrapper, plugin for android and configure Godot export, Firebase, gradle

*translated by yandex translator

#### 🧾Install plugin
1. Have you installed this plugin from Godot > AssetLib
2. The plugin was added to `res://addons/FirebaseAnalytics`
3. Enable the plugin. Project > Project Settings > Plugins > Firebase Analytics: true
4. Project > Install android build template - this will add the `res://android` folder (May be displayed after reboot) > rmb - open in explorer
5. Move android plugin from `res://addons/FirebaseAnalytics/ForAndroidPluginFolder` to `res://android/plugins` (AFirebase.aar and AFirebase.gdap)
* Have you installed the plugin

#### 📱Configuring Godot android export
* Project > Export > Android 
1. Custom build: true
2. MinSDK: 23
3. Pluguins, AFirebase: true (This is an android plugin Firebase Analytics)
4. Package, unique name: (example) org.godotengine.fbtest (this name will be used in firebase, it must be unique)
5. Permissions: Access Network State, Internet, Wake Lock (all true)
* Have you configured Godot android export

#### 🔥Firebase Console
1. Do you have a firebase project
2. In the firebase project, create an android app
    * android package name is the same as in godot (in the example it was org.godot engine.fbtest)
    * sha-1 is not needed for this plugin
    * You can use an already created android app if its android package name is the same as in godot
3. Download `google-services.json` and move to `res://android/build`
* Are you done with Firebase Console

#### ⚙Configuring cradle

1. Open `android/build` in android studio
2. In android studio, open `build.gradle(Project.build)`
3. Add the following to the code:
    * classpath 'com.google.gms:google-services:4.3.15'
    * apply plugin: 'com.google.gms.google-services'
    * implementation platform('com.google.firebase:firebase-bom:31.2.3')
    * implementation 'com.google.firebase:firebase-analytics'
``` java
buildscript {
    // ...
    dependencies {
        classpath libraries.androidGradlePlugin
        classpath libraries.kotlinGradlePlugin
        classpath 'com.google.gms:google-services:4.3.15'
//CHUNK_BUILDSCRIPT_DEPENDENCIES_BEGIN
//CHUNK_BUILDSCRIPT_DEPENDENCIES_END
    }
}

// ...

apply plugin: 'com.google.gms.google-services'

dependencies {
    implementation libraries.kotlinStdLib
    implementation libraries.androidxFragment
    implementation platform('com.google.firebase:firebase-bom:31.2.3')
    implementation 'com.google.firebase:firebase-analytics'
    // ...

//CHUNK_DEPENDENCIES_BEGIN
//CHUNK_DEPENDENCIES_END
}
```
4. Click Sync Now
* You have configured gradle

#### You have finished installing the plugin 🎉🎉🎉

Recommended for reading:
1. [Code [EN] 📃](https://github.com/Qumico/FirebaseAnalytics/wiki/Code-%5BEN%5D)
2. [Debugging plugin [EN] 🐞](https://github.com/Qumico/FirebaseAnalytics/wiki/Debugging-plugin-%5BEN%5D)




