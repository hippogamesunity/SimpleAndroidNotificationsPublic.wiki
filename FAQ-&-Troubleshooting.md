### * Notifications not showing?
### * Merging manifest conflicts?
### * Unexpected behavior?
### * Unable to open/restore your app when tap on the notification?

Resolution: it’s very important to check if the problem is in the plugin or in your project setup. Please refer to clean setup and make sure it works first.

* Your app does not launch on clicking the notification?

Seems that you need to check Unity activity name in your Android manifest. It must be UnityPlayerActivity. If you define another activity name (i.e. UnityPlayerNativeActivity), you must change this constant from NotificationManager:
private const string MainActivityClassName = "com.unity3d.player.UnityPlayerActivity";

* Notifications are still not working?

Resolution: make sure notifications are enabled in your app settings because notifications are disabled by default on some devices.

* Can’t add custom icon, error with archive?

Resolution: use Windows instead of Mac OS, because Mac OS adds hidden files and creates incorrect new archive. I would recommend you to use Total Commander for this job.

* Issues with displaying?

Please note, that custom shells (like MUI, ZUI) may display notifications not as they should be displayed on clean Android.

* Will notifications work after device reboot?

Basically Android erases all local notifications on reboot (as they are scheduled alarms). Paid plugin version recreates all scheduled notifications after reboot, that’s why it requires android.permission.RECEIVE_BOOT_COMPLETED permission.

