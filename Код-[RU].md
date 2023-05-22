

Для написания кода используйте Firebase синглтон обёртку (этот плагин является обёрткой для плагина Android).

#### Events пример
``` gdscript
  # Отправит кастомное событие 'died' с параметром 'cause', тип этого параметра - string
  Firebase.logEvent("died", {"cause": {"value": cause, "type": "string"}})
  # Есть список рекомедумых событий от firebase, это одно из них
  logEvent_TutorialBegin()
  # Ещё одно рекомендуемое событие, для которого была создана быстрая обёртка (value должно быть float, на стороне java оно станет double)
  logEvent_EarnVirtualCurrency("gold", 10.0)
```

Вот код, который вы будете использовать:

#### Events
``` gdscript
  logEvent(event, params: Dictionary);
  # Кастомный Event, без параметров
  logEvent("customName", {})
  # Кастомный Event, 1 параметр (customParam:123) // Вы можете использовать рекомендуемые параметры для названий параметров
  logEvent("customName2", {"customParam": {"value": 123, "type": "long"} })
  # Рекомендованный Event(LevelStart) Это обёртка
  logEvent_LevelStart("level_name")
  # Рекомендованный Event(LevelStart) код функции (Он написан в Firebase синглтоне)
  logEvent(FirebaseEvent.level_start, { FirebaseParams.keys()[FirebaseParams.level_name]: { "value": levelName, "type": "string" } })
  #* рекомендуемые события и параметры взяты из документации
  # Все обёртки рекомендуемых событий (это те которые я написал, на самом деле их больше, см. Firebase.FirebaseEvent)
  logEvent_LevelStart(levelName: String)
  logEvent_LevelEnd(levelName: String, success: bool)
  logEvent_LevelUp(level: int, character: String)
  logEvent_EarnVirtualCurrency(virtualCurrencyName: String, value: float)
  logEvent_SpendVirtualCurrency(item_name: String, virtualCurrencyName: String, value: float)
  logEvent_TutorialBegin()
  logEvent_TutorialComplete()
  logEvent_UnlockAchievement(achievement_id: String)
  logEvent_ScreenView(screen_name: String, screen_class: String)
```
#### UserProperty
``` gdscript
  setUserProperty(name:String, value:String)
  # Пример
  setUserProperty("FavoriteFood", "Arbuz")
```
#### И другой код, который вы можете найти в Firebase синглтоне

#### [Firebase документация(чтобы понять, для чего предназначены функции и события)](https://firebase.google.com/docs/reference/android/com/google/firebase/analytics/FirebaseAnalytics#public-void-setanalyticscollectionenabled-boolean-enabled)