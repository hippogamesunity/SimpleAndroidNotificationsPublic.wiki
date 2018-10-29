Starting from Android 8 (API 26) adaptive icons were introduced: https://developer.android.com/guide/practices/ui_guidelines/icon_design_adaptive

This means that there is no app icon inside APK with Unity 2018 anymore, so you can't use it from notification. It is combined from Foreground and Background parts now. Moreover, as Google says, using app icon as large app icon is a bad design.

However, you can still place app icon to APK by setting Legacy icons from Player Settings. This may be used as a workaround if you still want to use app icon as large notification icon.

Note, that this issue doesn't affect Unity 5 and Unity 2017.