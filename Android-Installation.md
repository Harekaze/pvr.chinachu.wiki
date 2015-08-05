# The problem

![Kodi for Android error](https://github.com/mzyy94/pvr.chinachu/wiki/images/kodi_android_error.png)

In some cases, Kodi for android installs add-ons into $EXTERNAL_STORAGE and external storage is mounted with non-executable option.
If the PVR add-on is placed on non-executable device, Kodi can't load the add-on.

So, you should place Chinachu PVR add-on in specific location.

## For rooted devices
First, install Chinachu PVR client to Kodi from zip file. (See README.md)

Enter the adb shell and execute as root:
```sh
# mv $EXTERNAL_STORAGE/Android/data/org.xbmc.kodi/files/.kodi/addons/pvr.chinachu/libpvr.chinachu.so $ANDROID_DATA/app/org.xbmc.kodi-1/lib/arm/
# chmod 755 $ANDROID_DATA/data/app/org.xbmc.kodi-1/lib/arm/libpvr.chinachu.so
# chown system:system $ANDROID_DATA/app/org.xbmc.kodi-1/lib/arm/libpvr.chinachu.so
```
Then, force restart Kodi

## For non-rooted devices.
Coming soon.