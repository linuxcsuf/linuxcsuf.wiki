This page provides advice for setting up Chromium (or a Chromium-based browser), and is written specifically for Linux, macOS, and Windows. However, some information also applies to Android, ChromeOS, and ChromiumOS.

# Installation

If you're using Linux, it's recommended to get Chromium from your package manager. If you're using macOS or Windows, it's recommended to download Chrome from the Google website. If you're using Android (with Google Apps), download or update Chrome from the Play Store.

(There is a Chrome-branded iOS app, but it uses WebKit instead of Blink, and is severely lacking in features; thus, it isn't mentioned any further here.)

If you don't like Chrome, Vivaldi is an actively-developed browser based on Chromium, with several power-user-friendly features. Opera and Brave are also notable.

- [Chromium (Desktop)](https://www.chromium.org/getting-involved/download-chromium)
- [Chromium (Android)](https://f-droid.org/app/com.anddevw.getchromium)
- [Google Chrome](https://www.chromium.org/getting-involved/dev-channel)
- [Vivaldi](https://vivaldi.com/download/)

# Command-Line Switches

Each browser can be run with additional options specified in a command line. To do this, you can open a Command Prompt or Terminal window and type the name/path to the browser executable, followed by the switches you want to run. (On Windows, you can also create a shortcut file or Batch script and add the switches there.) The commands (for default installations) are as follows:

- Linux
  - Chromium: `/usr/bin/chromium-browser` 
  - Google Chrome: `/usr/bin/google-chrome` 
  - Vivaldi: `/usr/bin/vivaldi` 
- macOS
  - Chromium: `/Applications/Chromium.app/Contents/MacOS/Chromium` 
  - Google Chrome: `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome` 
  - Google Chrome Canary: `/Applications/Google Chrome Canary.app/Contents/MacOS/Google Chrome Canary` 
  - Vivaldi: `/Applications/Vivaldi.app/Contents/MacOS/Vivaldi` 
- Windows (substitute `%ProgramFiles(x86)%` for `%ProgramFiles%` if you install a 32-bit browser on 64-bit Windows)
  - Chromium: Run `chrome.exe` in your downloaded build (there's no installer for Chromium)
  - Google Chrome: `%ProgramFiles%\Google\Chrome\Application\chrome.exe` 
  - Google Chrome Canary: `%LocalAppData%\Google\Chrome SxS\Applicaton\chrome.exe` 
  - Vivaldi
    - (installed per-user): `%LocalAppData%\Vivaldi\Application\vivaldi.exe` 
    - (installed for all users): `%ProgramFiles%\Vivaldi\Application\vivaldi.exe` 

The full list of command-line switches is [maintained by Peter Beverloo](http://peter.sh/experiments/chromium-command-line-switches/).

# Profiles

Each browser has a default User Data directory (the directory that holds your settings, history, cookies, etc.), and may have a second default directory (used only for cache). These default directories are as follows:

- Linux
  - Chromium: `~/.config/chromium` (and `~/.cache/chromium` for cache)
  - Google Chrome: `~/.config/google-chrome` (and `~/.cache/google-chrome` for cache)
  - Vivaldi: `~/.config/vivaldi` (and `~/.cache/vivaldi` for cache)
- macOS
  - Chromium: `~/Library/Application Support/Chromium` 
  - Google Chrome: `~/Library/Application Support/Google/Chrome` 
  - Google Chrome Canary: `~/Library/Application Support/Google/Chrome Canary` (previously `Chrome SxS`)
  - Vivaldi: `~/Library/Application Support/Vivaldi` 
- Windows
  - Chromium: `%LocalAppData%\Chromium\User Data` 
  - Google Chrome: `%LocalAppData%\Google\Chrome\User Data` 
  - Google Chrome Canary: `%LocalAppData%\Google\Chrome SxS\User Data` 
  - Vivaldi: `%LocalAppData%\Vivaldi\User Data` 

If you want to specify a custom directory to use for User Data, add the following command-line switch to your browser (adjust the part between quotes to fit your filesystem arrangement):

  `--user-data-dir="path/to/myUserDataDirectory"` 

You can leave out the quotes if your path doesn't contain any spaces or special characters (depending on your shell). Some Chrome Canary builds don't parse the quotes correctly, which leads to an error message and causes Chrome Canary to launch with the default User Data directory instead.

In addition, each User Data directory has one or more profile subdirectories. The first one is named "Default", and the others are "Profile 1", "Profile 2", etc. If you know which profiles are which, and you want to open a specific profile first, add the following command-line switch to your browser (again, use a name that fits what you see in your filesystem):

  `--profile-directory="Profile 3"` 

# Flags

Many of Chromium's hidden settings are accessible from the Flags page. Navigate to `chrome://flags` (or `vivaldi://flags` in Vivaldi), make any changes you wish, and quit/restart the browser to apply your changes. Here are some good changes to make (use **Ctrl+F** to locate the following codes):

- Desktop
  - Set `#overscroll-history-navigation` to **Disabled**. This prevents Chromium from navigating backwards or forwards with certain laptop trackpad gestures (which are almost always unintentionally activated).
  - Set `#enable-fast-unload` to **Enabled**. This can sometimes speed up closing many browser tabs at once.
- Android
  - Set `#enable-ntp-popular-sites` to **Disabled**
  - Set `#enable-ntp-snippets` to **Disabled**. This prevents the stupid news feed from showing up on the New Tab page.

# Plugins

You can see which plugins are installed by navigating to `chrome://plugins`. They include the PDF viewer, Widevine (for playback of some DRM-protected media), and Adobe Flash. You can disable these if you wish, and you can use the `--disable-bundled-ppapi-flash` command-line switch to start Chrome with Flash disabled.

**Update:** Starting in Chrome 57, the `chrome://plugins` page is disabled, and [all plugins are enabled with no option to disable them](https://bugs.chromium.org/p/chromium/issues/detail?id=686430). It is still possible to manage Flash and the PDF viewer in the content settings page (`chrome://settings/content`).

It’s important to note that all of the "classic" browser plugins, including Flash, Java, and Silverlight, are being phased out for security reasons. Unfortunately, if you absolutely need such plugins for a legacy web application, the best options are Internet Explorer (for ActiveX plugins) and SeaMonkey\* (for NPAPI plugins). Be sure to use those browsers only for sites that require the given plugins.

&nbsp;

\* Most Mozilla-based browsers, including outdated versions of Firefox, can be used for this purpose as well.

# Extensions & Apps

If you're on a desktop browser, you can download many useful extensions from the [Chrome Web Store](https://chrome.google.com/webstore). When you click the blue "Add to Chrome" button, you'll be asked to grant any requested permissions. Check these carefully and make sure to only approve trustworthy extensions. (As usual, take reviews and ratings with a grain of salt.)

There are also themes, games, and apps available, but Google is phasing out the latter category [for some reason](http://blog.chromium.org/2016/08/from-chrome-apps-to-web.html). There's an ongoing effort to create a digital archive of Chrome apps, and [NW.js](http://nwjs.io/) seems to be capable of running Chrome apps.

Finally, ChromeOS (and the open-source ChromiumOS) has limited support for running Android apps. The feature is [gradually rolling out to Chromebooks](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-android-apps), and each Android app runs in a resizable window.

# Privacy

Even without extensions, Chromium has a decent set of privacy controls. It is possible to block or allow cookies, images, JavaScript, and other APIs on a site-by-site basis\*. You can also enable the "Do Not Track" header if you wish. Even if you don't change any other settings, it's a good idea to block third-party cookies and set plugin permissions\*\* to "Let me choose when to run plugin content" for security reasons.

You can also control some of the settings that send information to Google and other services. They are detailed in [this whitepaper](https://www.google.com/intl/en/chrome/browser/privacy/whitepaper.html). (TODO: elaborate on these service settings)

Finally, you can use Incognito tabs as a convenience feature. Incognito tabs store data separately from the main profile, and the browser clears history, cache, and other browsing data from Incognito tabs after all the tabs are closed. It's important to note that Incognito tabs do **not** hide your browsing activity from networked devices, and they do **not** sufficiently hide your identity from websites. If you want to browse with some degree of anonymity, use Tor or a trustworthy VPN service.

&nbsp;

\* Although Chrome for Android has several of these settings, it is less flexible about how you can block or allow individual sites. However, if you are signed in with your Google account, any settings synced from desktop Chrome override the Android settings (TODO: needs verification).

\*\* Starting in Chrome 55, this permission specifically controls Flash; the ideal (and eventual default) setting is "Block sites from running Flash".