Нужно будет установить этот плагин обёртку, плагин для андроида и настроить Godot export, Firebase, gradle

#### 🧾Установка плагина
1. Вы установили этот плагин из Godot > AssetLib
2. Плагин добавился в `res://addons/FirebaseAnalytics`
3. Включите плагин. Проект > Настройки проекта > Плагины > Firebase Analytics: true
4. Проект > Установить шаблон сборки андроид - это добавит папку `res://android` (Может отобразиться после перезагрузки) > пкм - открыть в проводнике
5. Перенести андроид плагин из `res://addons/FirebaseAnalytics/ForAndroidPluginFolder` в `res://android/plugins` (AFirebase.aar и AFirebase.gdap)
* Вы установили плагин

#### 📱Настройка Godot android export
* Проект > Экспортировать > Android 
1. Настраиваемая сборка: true
2. MinSDK: 23
3. Плагины, AFirebase: true (Это андроид плагин Firebase Analytics)
4. Пакет, Уникальное имя: (Для примера) org.godotengine.fbtest (это имя будет использовано в firebase, оно должно быть уникальным)
5. Разрешения: Access Network State, Internet, Wake Lock (всё true)
* Вы настроили Godot android export

#### 🔥Firebase Console
1. У вас есть проект firebase
2. В проекте firebase создайте android app
    * android package name такой же как в godot (в примере это было org.godotengine.fbtest)
    * sha-1 для этого плагина не нужен
    * Вы можете использовать уже созданный android app, если его android package name такой же как в godot
3. Скачайте `google-services.json` и перенесите в `res://android/build`
* Вы закончили с Firebase Console

#### ⚙Настройка gradle

1. Откройте в android studio `android/build`
2. В android studio откройте `build.gradle(Project.build)`
3. Добавьте в код следующее:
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
4. Нажмите Sync Now
* Вы настроили gradle

#### Вы закончили установку плагина 🎉🎉🎉

Рекомендуется для чтения:
1. [Код [RU] 📃](https://github.com/Qumico/FirebaseAnalytics/wiki/Код-%5BRU%5D)
2. [Отладка плагина [RU] 🐞](https://github.com/Qumico/FirebaseAnalytics/wiki/Отладка-плагина-%5BRU%5D)




