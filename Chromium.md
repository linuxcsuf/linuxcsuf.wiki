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

**Update:** Starting in Chrome 57, the `chrome://plugins` page is disabled, and [all plugins are enabled with no option to disable them](https://bugs.chromium.org/p/chromium/issues/detail?id=686430). It is still possible to use the content settings page (`chrome://settings/content`) to manage Flash, Widevine (via "Protected content") and the PDF viewer.

It's important to note that all of the "classic" browser plugins, including Flash, Java, and Silverlight, are being phased out for security reasons. Unfortunately, if you absolutely need such plugins for a legacy web application, the best options are Internet Explorer (for ActiveX plugins) and SeaMonkey\* (for NPAPI plugins). Be sure to use those browsers only for sites that require the given plugins.

&nbsp;

\* Most Mozilla-based browsers, including outdated versions of Firefox, can be used for this purpose as well.

# Extensions & Apps

If you're on a desktop browser, you can download many useful extensions from the [Chrome Web Store](https://chrome.google.com/webstore). When you click the blue "Add to Chrome" button, you'll be asked to grant any requested permissions. Check these carefully and make sure to only approve trustworthy extensions. (As usual, take reviews and ratings with a grain of salt.)

There are also themes, games, and apps available, but Google is phasing out the latter category [for some reason](http://blog.chromium.org/2016/08/from-chrome-apps-to-web.html). There's an ongoing effort to create a digital archive of Chrome apps, and [NW.js](http://nwjs.io/) seems to be capable of running Chrome apps.

Finally, ChromeOS (and the open-source ChromiumOS) has limited support for running Android apps. The feature is [gradually rolling out to Chromebooks](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-android-apps), and each Android app runs in a resizable window.

# Privacy

Even without extensions, Chromium has a decent set of privacy controls. The [content settings page](img/chromium_new_settings_content.png) (`chrome://settings/content`) makes it possible to block or allow cookies, images, JavaScript, and other APIs on a site-by-site basis\*. Even if you don't change most of these settings, it's a good idea to block third-party cookies and set Flash permissions\*\* to "Block sites from running Flash"  for security reasons.

The main settings page (`chrome://settings`) has additional privacy controls, though you may have to toggle the [*Advanced* dropdown](img/chromium_new_settings_advanced.png) to see them. These additional settings control the "Do Not Track" header and some information that Chromium sends to Google and other services:

- *Use a web service to help resolve navigation errors*
  - This setting allows Chromium to detect problems when you cannot reach a webpage. In most cases, the URL (minus any GET parameters) is sent to Google in order to provide helpful information.
  - Enabled by default.
- *Use a prediction service to help complete searches and URLs typed in the address bar*
  - This setting allows your default search engine to provide search suggestions; as you type in the Omnibox, the typed text is sent to the search provider. (In other words, if Google is your default search engine, the search text you type is sent to Google.) Since the default search engine affects other features, such as the New Tab page, you may want to change the default search engine in addition to disabling this setting.
  - Enabled by default.
- *Use a prediction service to load pages more quickly*
  - This setting enables a local prediction service, which attempts to guess which pages will be requested, and pre-fetch them. This consumes bandwidth and allows the pre-fetched website to set cookies, even if you do not actually visit the page.
  - This setting does **not** control the pre-fetching of links when a webpage marks links with the `rel="prefetch"` or `rel="next"` attributes. Such links are *always* pre-fetched unless you block third-party cookies.
  - Enabled by default.
- *Automatically report details of possible security incidents to Google*
  - This setting helps enhance Safe Browsing (below) by sending website security information to Google periodically, and whenever a website is blocked by Safe Browsing.
  - Disabled by default.
- *Protect you and your device from dangerous sites*
  - This setting enables the Google Safe Browsing service, which periodically downloads domain blocklists from Google. If the browser attempts to connect to a website on the blocklist, the connection will be blocked and [a big red warning](https://www.google.com/intl/en/chrome/assets/common/images/screenshots/privacy/03-malware.png) will appear. In addition, if a website is not on the blocklist but appears suspicious, the browser will send some page information to Google for analysis.
  - Enabled by default.
- *Automatically send usage statistics and crash reports to Google*
  - This setting does pretty much what it says; it sends Google telemetry (which features of Chrome you use, how often you use them, etc.) and crash reports. The Chrome developers use this information to fix bugs and focus on improving features that are used the most.
  - Only available in *Google Chrome* and *Google Chrome Canary*.
  - Disabled by default, although Chrome will prompt you upon either download or first launch of the browser.
- *Send a "Do Not Track" request with your browsing traffic*
  - This setting enables the HTTP header `DNT: 1`, which requests websites to disable their usual tracking behavior. However, [websites do not necessarily respect this header](https://en.wikipedia.org/wiki/Do_Not_Track#Effectiveness).
  - Disabled by default.
- *Use a web service to help resolve spelling errors*
  - This setting enables Google's spell-checking service for text fields on websites (except for password fields); as you type, the content of the text field is sent to Google. Since Chromium also supports local spell-checking, it's not necessary to enable this setting.
  - Disabled by default.
- For more detailed information, see [this whitepaper](https://www.google.com/intl/en/chrome/browser/privacy/whitepaper.html). 

Finally, you can use Incognito tabs as a convenience feature. Incognito tabs store data separately from the main profile, and the browser clears history, cache, and other browsing data from Incognito tabs after all the tabs are closed. It's important to note that Incognito tabs do **not** hide your browsing activity from networked devices, and they do **not** sufficiently hide your identity from websites. If you want to browse with some degree of anonymity, use Tor or a trustworthy VPN service.

&nbsp;

\* Although Chrome for Android has several of these settings, it is less flexible about how you can block or allow individual sites. However, if you are signed in with your Google account, any settings synced from desktop Chrome override the Android settings (TODO: needs verification).

\*\* Since Chrome 55; previously, this permission also controlled other plugin content and the ideal setting was "Let me choose when to run plugin content".