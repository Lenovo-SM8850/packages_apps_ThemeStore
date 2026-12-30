<img src="./ic_launcher.svg" width="48" alt="Theme Store icon"> Theme Store
=========
Theme Store brings Synkaeon's downloadable system styles together, built with Material 3
Expressive. It is based on [Theme Store by the crDroid team][2].

The styles come from the [Synkaeon Theme Repository][1], so new ones arrive without a system
update. Each can be installed right away, or downloaded first and installed later without a
connection.

Features
---------
- **Icon packs** for quick settings, the status bar and Settings
- **Status bar icons**: signal and Wi-Fi icon styles and battery icon themes
- **Charging animations** shown when the device is plugged in
- **Back gesture arrows** shown while swiping back

Style pickers show what's applied, what's installed and what's available online, and an
installed style can be removed by touching and holding it.

Fonts, emoji, lock screen clocks and in-display fingerprint styles have their own pickers in
[Aeon Lab][3]. Their sources stay here, without being built, so that changes from crDroid keep
applying.

Building
---------
Theme Store is built as part of Synkaeon with `Android.bp`. It is a privileged system app
(`com.crdroid.themestore`, the package name it has in crDroid), signed with the platform key,
and is opened from Aeon Lab and Settings. It installs styles as runtime resource overlays and
needs Synkaeon's framework support to apply them.

To add content, see the [Synkaeon Theme Repository][1].

License
---------
This work is licensed under the Apache 2.0 License.

[1]: https://github.com/Synkaeon/vendor_themes
[2]: https://github.com/crdroidandroid/android_packages_apps_ThemeStore
[3]: https://github.com/Synkaeon/packages_apps_AeonLab
