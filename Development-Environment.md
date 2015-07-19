Setting up a Xamarin Development Environment is straight-forward. You can choose to do your mobile development on Mac OS X or Windows. 

The available device platforms will change depending on your IDE and development Operating System (OS) preference.

#####Available IDEs
- **Xamarin Studio (XS):** Mac OS X & Windows. Free.
- **Visual Studio (VS):** Windows only. Optional, but **required** for iOS and Windows Phone development. _Requires Xamarin Business-tier license or above._

**Quick Start Tip:** For the quickest setup on both Mac and Windows, follow setup instructions for Android. This has the fewest **extra** requirements.

###Building with a Mac
If you are using a Mac, you are able to build mobile applications for both iOS and Android. _**There is no support for Windows Phone in OS X.**_

Installation Requirements:

- [Xamarin development tools](http://xamarin.com/download). This installs Xamarin.iOS, Xamarin.Android, the Xamarin Studio IDE, and the Android SDK.
- [Xamarin Android Player](https://xamarin.com/android-player) or equivalent Android emulator.
- (Optional) [Xcode](https://itunes.apple.com/us/app/xcode/id497799835?mt=12). _Required for iOS development._

###Building with Windows
If you are using Windows you may be able to build mobile applications for iOS, Android, and Windows Phone. _Windows 7 and up recommended._

Installation Requirements:

- [Xamarin development tools](http://xamarin.com/download). This installs Xamarin.iOS, Xamarin.Android, the Xamarin Studio IDE, and the Android SDK.
- [Xamarin Android Player](https://xamarin.com/android-player) or equivalent Android emulator.
- Building iOS or Windows applications
  - Xamarin [Business-tier license](https://store.xamarin.com/) or [Business trial](http://developer.xamarin.com/guides/cross-platform/getting_started/beginning_a_xamarin_trial/).
  - [Visual Studio 2013](https://www.visualstudio.com/en-us/news/vs2013-community-vs.aspx) or [Visual Studio 2015](https://www.visualstudio.com/en-us/news/vs2015-vs.aspx).
  - (Optional) Connected [Mac Build Host](http://developer.xamarin.com/guides/ios/getting_started/installation/windows/#Connecting_to_the_Mac_Build_Host). _Required for iOS development._

###Test the Emulator
Let's make sure that the emulator works.

1. Launch **Xamarin Android Player** (or equivalent)
2. Can you start an emulator? Which are available?
   - Download a new device with **Android 5.1.0 API 21** or greater
3. Update Android SDK if necessary
   1. Configure the **Android SDK** Tools and Platform APIs
   		- [Windows](http://developer.xamarin.com/guides/android/getting_started/installation/windows/manual_installation/#Install_Android_SDK) - _Steps 4-6_
   		- [Mac](http://developer.xamarin.com/guides/android/getting_started/installation/mac/manual_installation/#Install_Android_SDK) - _Steps 4-6_
_<small>Documentation inspired by university.xamarin.com.</small>_