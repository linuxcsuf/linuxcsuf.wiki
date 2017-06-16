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

The full list of command-line switches is maintained by Peter Beverloo [here](http://peter.sh/experiments/chromium-command-line-switches/).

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
  - Set `#enable-quic` to **Disabled**. This prevents websites from using the QUIC protocol, [which can bypass content blocking extensions](https://www.reddit.com/r/uBlockOrigin/comments/66k0eh/psa_disable_quic_in_your_chromiumbased_browser/).
- Android
  - Set `#enable-ntp-popular-sites` to **Disabled**
  - Set `#enable-ntp-snippets` to **Disabled**. This prevents the stupid news feed from showing up on the New Tab page.

# Plugins

Chromium and Chrome contain several built-in plugins, including:

- *Native Client* (a.k.a. NaCl)
  - Provides a sandbox for other PPAPI plugins, and compiled "nexe" and "pexe" binaries in web applications. NaCl plays an important role in the browser's security by preventing malicious code from escaping the sandbox. It originally helped secure NPAPI plugins such as Java, but NPAPI has already been phased out and is no longer supported in Chromium 45 and later.
- *PDF Viewer*
  - Renders PDF documents inside the browser tab so that you don't have to use a separate application, such as Adobe Reader.
  - Can be disabled via the *PDF Documents* setting under `chrome://settings/content` in Chromium 55 and later.
- *Widevine Content Decryption Module*
  - A content decryption module for EME, allowing for playback of some DRM-protected media. Chromium can be built with or without Widevine; some Linux distros package Widevine separately, and others include it in their base install. Google Chrome and Google Chrome Canary always include Widevine.
  - Can be disabled via the *Protected content* setting under `chrome://settings/content` in Chromium 57 and later.
- *Adobe Flash Player*
  - Renders Flash content inside the browser. Chromium is usually built without Flash, but the settings for Flash remain, just in case. Google Chrome and Google Chrome Canary include Flash, except on Android and iOS.
  - Can be disabled via the *Flash* setting under `chrome://settings/content` in Chromium 55 and later.
- *Google Update*
  - Automatically updates desktop versions of Google Chrome and Google Chrome Canary. This plugin is not included in other browsers.

The `chrome://plugins` page, which existed in Chromium 56 and earlier, allowed you to view and disable installed plugins. It has been [removed in Chromium 57](https://bugs.chromium.org/p/chromium/issues/detail?id=686430), so plugins can no longer be disabled individually (aside from Flash, Widevine, and the PDF viewer).

It's important to note that all of the "classic" browser plugins, including Flash, Java, and Silverlight, are being phased out for security reasons. Unfortunately, if you absolutely need such plugins for a legacy web application, the best options are Internet Explorer (for ActiveX plugins) and SeaMonkey\* (for NPAPI plugins). Be sure to use those browsers only for sites that require the given plugins.

&nbsp;

\* Most Mozilla-based browsers, including outdated versions of Firefox, can be used for this purpose as well.

# Extensions & Apps

If you're on a desktop browser, you can download many useful extensions from the [Chrome Web Store](https://chrome.google.com/webstore). When you click the blue "Add to Chrome" button, you'll be asked to grant any requested permissions. Check these carefully and make sure to only approve trustworthy extensions. (As usual, take reviews and ratings with a grain of salt.)

Google Chrome (and Chrome Canary) ship with the [Google Docs Offline](https://chrome.google.com/webstore/detail/google-docs-offline/ghbmnnjooekpmoecnnnilnnbdlolhkhi) extension, which enables specific functionality in the Docs, Sheets, and Slides webapps. It's a good idea to install this extension if you use a Chromium build that doesn't include it by default.

There are also themes, games, and apps available, but Google is phasing out the latter category [for some reason](http://blog.chromium.org/2016/08/from-chrome-apps-to-web.html). There's an ongoing effort to create a digital archive of Chrome apps, and [NW.js](http://nwjs.io/) seems to be capable of running Chrome apps.

Finally, ChromeOS (and the open-source ChromiumOS) has limited support for running Android apps. The feature is [gradually rolling out to Chromebooks](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-android-apps), and each Android app runs in a resizable window.

# Settings and privacy

Even without extensions, Chromium has a decent set of privacy controls. However, these settings and their documentation mainly apply to desktop and ChromeOS users. Although these settings do not necessarily exclude mobile devices, *it may be best to avoid using Chrome on Android and iOS if you are concerned about privacy*. Other browsers, such as Vivaldi, may have different settings for the following sections.

## Chrome Sync

You can [sign in to Chrome or Chromium with a Google Account](https://support.google.com/chrome/answer/185277) and synchronize your bookmarks, history, passwords, and other settings across devices. However, only passwords are encrypted by default, which means Google can read your bookmarks and history and use it to tailor search results, for instance.

You can [set a custom passphrase for Chrome Sync](https://support.google.com/chrome/answer/1181035) to encrypt all sync data such that Google cannot read it. However, you will need to reset Chrome Sync (which erases sync data from Google's servers) if you forget the custom passphrase.

Because Chrome Sync depends on a Google account, it can be difficult to sign in with multiple Google accounts. Create a separate browser profile for each Google account; or better yet, don't use Chrome Sync at all.

## Search engine

![Material design settings page for search engines](img/chrome_md_settings_searchengines.png)

The default search engine in Chrome and Chromium is, of course, Google. Other built-in search engines include Bing, Yahoo, AOL, and Ask.com. Changing the default search engine will impact searches and search suggestions in the Omnibox, URL suggestions in the Omnibox and `chrome://settings` page, and the appearance of the New Tab page.

If you're on a desktop browser, you can add any search engine you want by navigating to `chrome://settings/searchEngines`, clicking the **Add** button next to *Other search engines*, and filling out the input fields. To make that search engine the default, click the three-dot button to the right of the saved search engine, and click **Make default**.

## Content settings

![Material design content settings page](img/chrome_md_settings_content.png)

The content settings page (`chrome://settings/content`) makes it possible to block or allow cookies, images, JavaScript, and other APIs on a site-by-site basis\*. Each content setting has a global default action, and exceptions can be made for individual sites and wildcard patterns (e.g. `*.google.com`). Below are the most important content settings, accompanied with screenshots:

&nbsp;

\* Although Chrome for Android has several of these settings, it is less flexible about how you can block or allow individual sites. However, if you are signed in with your Google account, any settings synced from desktop Chrome override the Android settings (TODO: needs verification).

### Cookies

![Material design settings page for Cookies](img/chrome_md_settings_content_cookies.png)

You can choose to accept or block cookies, or clear cookies when Chromium exits. The "All cookies and site data" section allows you to view and remove individual cookies and local data storage (used by JavaScript). There is also an option to block third-party sites from reading and setting cookies; we strongly recommend enabling this setting since doing so greatly limits the extent to which advertisers and data brokers can link your different browsing sessions.

### Location

![Material design settings page for Location](img/chrome_md_settings_content_location.png)

You can choose whether to block scripts from using the Geolocation API, or have Chromium prompt you for each website that requests your precise location. (A third option to always allow location access is present in Chromium 58 and earlier.) If you are already blocking JavaScript, you probably won't have to worry about this setting. Note that even without the Geolocation API, websites can still use your public IP address to query services for your approximate location.

### Camera

![Material design settings page for Camera](img/chrome_md_settings_content_camera.png)

You can choose whether to block scripts from using your computer's webcam, or have Chromium prompt you for each website that asks to use the camera. If you are already blocking JavaScript, you probably won't have to worry about this setting. (A drop-down menu for selecting a webcam device is present in Chromium 58 and earlier.)

### Microphone

![Material design settings page for Microphone](img/chrome_md_settings_content_microphone.png)

You can choose whether to block scripts from using your computer's microphone, or have Chromium prompt you for each website that asks to use the microphone. If you are already blocking JavaScript, you probably won't have to worry about this setting. (A drop-down menu for selecting an audio input device is present in Chromium 58 and earlier.)

### Notifications

![Material design settings page for Notifications](img/chrome_md_settings_content_notifications.png)

You can choose whether to block scripts from using the Notifications API, or have Chromium prompt you for each website that asks to send notifications. (A third option to always allow notifications is present in Chromium 58 and earlier.) If you are already blocking JavaScript, you probably won't have to worry about this setting.

### JavaScript

![Material design settings page for JavaScript](img/chrome_md_settings_content_javascript.png)

You can choose whether to load or block JavaScript content. This won't necessarily prevent scripts from being transferred in the HTTP response. Chromium will process `<noscript>` tags when JavaScript is disabled.

### Flash

![Material design settings page for Flash](img/chrome_md_settings_content_flash.png)

You can choose whether to load or block all Shockwave Flash content, have Chromium prompt you for each website that uses Flash, or load only "important" Flash content. The specific options seem to vary between different platforms and Chromium builds, and in any case the *Adobe Flash Player* PPAPI plugin (mentioned earlier) is required in order to use Flash. Before Chromium 55, this permission controlled all plugin content.

### Images

![Material design settings page for Images](img/chrome_md_settings_content_images.png)

You can choose whether to load or block image file formats (like JPEG and PNG). This won't necessarily prevent images from being transferred in HTTP or XHR responses, nor will it block the website's favicon.

### Popups

![Material design settings page for Popups](img/chrome_md_settings_content_popups.png)

You can choose whether to allow or block "pop-ups", which are dialog-like browser windows created by JavaScript or Flash content. Although pop-ups have legitimate uses, they have been far too often abused by malicious advertising scripts and the like. Keep this setting at "Do not allow any site to show pop-ups" except when you absolutely must enable pop-ups.

### PDF documents

![Material design settings page for PDF documents](img/chrome_md_settings_content_pdfdocuments.png)

This is a simple switch (or check box) toggle. If switched on (checked), PDF files will be downloaded and opened in your computer's default PDF viewer. If switched off (unchecked), PDF files will be loaded in a browser tab using the built-in *PDF Viewer* plugin.

### Protected Content

![Material design settings page for Protected Content](img/chrome_md_settings_content_protectedcontent.png)

This is a simple switch (or check box) toggle to enable or disable the *Widevine* plugin, which is used to play some DRM-protected media in the browser.

## Services and "Do Not Track"

![Material design settings page](img/chrome_md_settings_services.png)

The main settings page (`chrome://settings`) has additional privacy controls located directly underneath the *Advanced* dropdown. (In Chromium 58 and earlier, click the ["Show advanced settings..."](img/chrome_old_settings_advanced.png) link.) These additional settings control the "Do Not Track" header and some information that Chromium sends to Google and other services:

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

For more detailed information, see [this whitepaper](https://www.google.com/intl/en/chrome/browser/privacy/whitepaper.html). 

## Passwords and forms

![Material design settings page for Autofill](img/chrome_md_settings_autofill.png)

Chromium has Autofill enabled by default, which remembers certain types of form fields such as your name, email and street addresses, phone numbers, and credit card numbers. [Autofill can leak your information](https://github.com/anttiviljami/browser-autofill-phishing), so disable it if you can.

![Material design settings page for passwords](img/chrome_md_settings_passwords.png)

Chromium also requests to remember usernames and passwords of websites for you. You can even synchronize your passwords across devices with Chrome Sync. However, it's probably better to use a [dedicated password manager](https://github.com/linuxcsuf/linuxcsuf/wiki/Password-basics#password-management-software).

## Incognito

Finally, you can use Incognito tabs as a convenience feature. Incognito tabs store data separately from the main profile, and the browser clears history, cache, and other browsing data from Incognito tabs after all the tabs are closed. It's important to note that Incognito tabs do **not** hide your browsing activity from networked devices, and they do **not** sufficiently hide your identity from websites. If you want to browse with some degree of anonymity, use Tor or a trustworthy VPN service.