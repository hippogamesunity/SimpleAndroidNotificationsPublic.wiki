### What are my steps if do if something doesn't work?
* Carefully read [Troubleshooting](https://github.com/hippogamesunity/SimpleAndroidNotificationsPublic/wiki/Troubleshooting) section.

### How to add custom icons and sounds?
* Those features are only available in the paid plugin version. Please refer to plugin manual.

### How to add red notification marks under the app icon?
* This feature depends on your phone. For example, MIUI 10 shows red notification marks but ZUI don't. You can check it in App Settings under System Settings or ask Google.

### Will notifications work after device reboot?
* Basically, Android erases all local notifications on reboot (as they are scheduled alarms). The paid plugin version recreates all scheduled notifications after reboot, that’s why it requires android.permission.RECEIVE_BOOT_COMPLETED permission.

### How to schedule repeated notification every day at 18:00 o'clock?
* At first, you'll need to calculate the delay to the nearest event. Pass this value to _NotificationParams.Delay_ parameter. Then set _NotificationParams.Repeat=true_ and _NotificationParams.RepeatInterval=TimeSpan.FromDays(1)_

> var targetTime = new DateTime(DateTime.Now.Year, DateTime.Now.Month, DateTime.Now.Day, 18, 0, 0);
> if (targetTime < DateTime.Now) targetTime = targetTime.AddDays(1);
> var timeLeft = targetTime - DateTime.Now;

### Could you please add iOS support?
* Actually there is no need in this feature as iOS notifications work out of the box in Unity. You probably need to write a wrapper that manages both Android and iOS notifications.

### Can I use free plugin in my commercial project?
* Sure, you can!

### Can I buy plugin source java-code?
* Please email me, it depends on the project you are working on.