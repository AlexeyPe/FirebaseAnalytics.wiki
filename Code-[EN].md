To write code, use the Firebase singleton wrapper (this plugin is a wrapper for the Android plugin).

Here is the code you will use:
#### Events example
``` gdscript
  # Will send a custom 'died' event with the 'cause' parameter, the type of this parameter is string
  Firebase.LogEvent("died", {"cause": {"value": cause, "type": "string"}})
  # There is a list of recommended events from firebase, this is one of them
  logEvent_TutorialBegin()
  # Another recommended event for which a quick wrapper was created (value should be float, on the java side it will become double)
  logEvent_EarnVirtualCurrency("gold", 10.0)
```

#### Events
``` gdscript
  logEvent(event, params: Dictionary);
  # Custom Event, without parameters
  logEvent("customName", {})
  # Custom Event, 1 parameters (customParam:123) // You can use the recommended parameters for the names
  logEvent("customName2", {"customParam": {"value": 123, "type": "long"} })
  # Recommended Event(LevelStart) Wrapper
  logEvent_LevelStart("level_name")
  # Recommended Event(LevelStart) Code (In Firebase singleton)
  logEvent(FirebaseEvent.level_start, { FirebaseParams.keys()[FirebaseParams.level_name]: { "value": levelName, "type": "string" } })
  #* recommended events and parameters are taken from the documentation
  # All wrappers of recommended events (These are the ones I wrote, actually there are more of them, see Firebase.FirebaseEvent)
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
  # example
  setUserProperty("FavoriteFood", "Arbuz")
```
#### And other code that you can find in Firebase singleton

#### [Firebase Documentation(to understand what functions and events are for)](https://firebase.google.com/docs/reference/android/com/google/firebase/analytics/FirebaseAnalytics#public-void-setanalyticscollectionenabled-boolean-enabled)