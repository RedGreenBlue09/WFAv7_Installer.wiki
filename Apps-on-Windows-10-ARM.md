Note: this page is made for [this guide](https://github.com/RedGreenBlue09/WFAv7_Installer/wiki/GUIDE:-Installing-Windows-10-ARM-on-Lumia-(manually)).  
Also checkout this amazing documentation: https://betawiki.net/wiki/Windows_10_build_15035

# Which apps can I use on Windows 10 ARM?

* 32-bit ARM (ARM) `.exe` programs.
* Windows RT `.exe` programs.
* UWP (Modern) apps can be installed if:

  * Platform is 32-bit ARM (ARM).
  * Target is Desktop or Universal (Mobile or HoloLens apps will not install).
  * Minimum supported version 1607 or lower (or build 10.0.15035.0 or lower).

* x86, x64 or ARM64 apps will **not** run on Windows 10 ARM.

# Microsoft Edge

A working old Microsoft Edge is included with Windows 10 ARM.  
However, it will crash if the graphics driver is not installed - [Common issues](https://github.com/RedGreenBlue09/WFAv7_Installer/wiki/Common-issues)

# Installing essential UWP apps

Photos, Groove Music, Movies & TV and other apps are not included with this Windows 10.  
You can get them here: [AppInstaller2.7z](https://github.com/RedGreenBlue09/WFAv7_Installer/releases/tag/1.0) (skip to AppInstaller section)  
You can download using Microsoft Edge or copy from your PC with Mass Storage Mode. Read the manual before using.

### Installing manually

If AppInstaller don't work well for you, you can do this to install them:  
Open Windows PowerShell as Administrator. Then type this:
```powershell
Add-AppxPackage -Path "<PathToFolder>\App.appx"
```
For example:
```powershell
Add-AppxPackage -Path "C:\Users\Lumia\Downloads\AppInstaller2\Apps\Microsoft.NET.Native.Runtime.1.7.appx"
```

You will need to install all `.NET Native & Framework`, `VCLibs` and `Microsoft.Advertising.Xaml` before installing other apps. Overwise, it may errors.

# Using the Microsoft Store

The Microsoft Store works on Windows 10 ARM, but it's very unstable. With my experience, don't:
* Log in to your Microsoft Account.
* Update the store (disable automatic update to prevent this).

If you get sad face and an error, try [resetting it's data](https://www.howtogeek.com/264824/how-to-reset-an-apps-data-on-windows-10/).

If that still not work, try resetting it's data and install this store appx: [OneDrive](https://1drv.ms/u/s!Am6kSQXnG1r6gv5cbEL-SZuxyA8t6g?e=1U9yct)

# Download APPX without Microsoft Store

Visit this page: https://store.rg-adguard.net  
Copy the store link, paste to the above web page to get the appx and dependencies.

# Desktop apps for Windows 10 ARM

There are a few of them here: [Dropbox](https://www.dropbox.com/sh/uwv9y1i2zo0v3ho/AAACJU5iwPVneRH1QGD1dVZea) | [XDA-Developers](https://forum.xda-developers.com/t/desktop-apps-ported-to-windows-rt.2092348/)

# Next: [More tweaks](https://github.com/RedGreenBlue09/WFAv7_Installer/wiki/More-tweaks)