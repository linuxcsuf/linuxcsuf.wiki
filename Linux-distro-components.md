## Basics
A proper distribution (Live-only distros not included) includes
* a [package manager](https://en.wikipedia.org/wiki/Package_manager) 
* one or more package repositories
* tailored configuration files
* documentation
* (optionally) one or more pre-configured [Desktop Environments](https://en.wikipedia.org/wiki/Desktop_environment)

## Distros
* **Major base distros and derivatives**: 
    * Arch Linux
        * Manjaro
    * Debian
        * Ubuntu
        * Knoppix
    * Fedora
        * Red Hat Enterprise (commercial)
        * CentOS (free rebuild of Red Hat Enterprise)
    * Gentoo
    * openSUSE
        * SuSE Linux Enterprise (commercial)
    * Slackware

## Package philosophy
The Linux package paradigm is unlike those you may be familiar with: downloading software from random websites (Windows) or from "App Stores" (Mobile). All the components of the OS are individually packaged and dependent on other packages. Binary packages are uploaded to a central location and mirrored to participating trusted servers. Source packages are compiled and packaged locally from a provided text file "recipe" and downloaded source code.

## Package manager overview

| Tool set | Used in | Notes |
| -------- | ------- | ----- |
| apt-get | Debian family | Provides many features to handle dependency resolution. |
| emerge | Gentoo family | Compiles everything from source based on a set of configurable flags called USE flags |
| pacman | Arch Linux family | Very fast.  It has a nice shell-based build system. |
| pkgtools | Slackware family | Consists of shell scripts (installpkg, upgradepkg, removepkg) that use tar to extract software.  There is no dependency resolution. |
| yum | Red Hat Enterprise and clones | Python wrapper around rpm that can download packages from remote repos |
| dnf | Fedora | A rewrite of yum that is supposedly faster |


## Key points
Things to look for while [distro hopping](https://www.reddit.com/r/DistroHopping): 

* *Maintenance*: 
    * package quality vs quantity
    * stable == old and bleeding-edge == experimental
    * can the package manager adapt to complex situations ?
    * ease of building your own packages
* *Upgrade path*: 
    * rolling-release (incremental)
    * upgrade-by-release (usually months)
    * re-install required
    * discontinued
* *Documentation*: 
    * chat
    * forums
    * release notes
    * start guide
    * wiki

---
## GUI
Dependent on the vastness and variety of packages available in your distro's repos, you can change out individual components or switch to an entirely different desktop environment. 

These Desktop Environments (DEs) often bundle together a [Window Manager](https://en.wikipedia.org/wiki/Window_manager), [Login/Display Manager](https://en.wikipedia.org/wiki/Display_manager), a [dock](https://en.wikipedia.org/wiki/Comparison_of_desktop_application_launchers)/[panel](https://en.wikipedia.org/wiki/Gnome-panel) as well as applications (built with a specific GUI toolkit) such as a text editor, calculator, image viewer, video player, web browser, etc.

* **Popular Desktop Environments**: 
    * [Cinnamon](http://cinnamon.linuxmint.com)
    * [Enlightenment/E17](http://www.enlightenment.org)
    * [Gnome](https://www.gnome.org)
    * [KDE](http://kde.org)
    * [LXDE](http://lxde.org)
    * [MATE](http://mate-desktop.org)
    * [Unity](http://unity.ubuntu.com)
    * [XFCE](http://www.xfce.org)

* **Common Window Managers**:
    * Standalone
        * [Awesome](http://awesome.naquadah.org)
        * [Compiz](https://en.wikipedia.org/wiki/Compiz) with or without Emerald
        * [dwm](http://dwm.suckless.org/)
        * [Fluxbox](http://www.fluxbox.org)
        * [FLWM](http://flwm.sourceforge.net)
        * [i3](http://i3wm.org/)
        * [OpenBox](http://openbox.org)
        * [JWM](http://joewing.net/projects/jwm)
        * [Window Maker](http://windowmaker.org/)
    * Part of a Desktop Environment
        * Marco (MATE)
        * Metacity (GNOME2)
        * Muffin (Cinnamon)
        * Mutter (GNOME3)
        * Plasma, Kwin (KDE)

* **Major GUI toolkits**: 
    * GTK2
    * [GTK](http://www.gtk.org/screenshots/index.php) (GTK3)
    * QT4
    * [QT](https://qt-project.org) (QT5)
    * [TK](http://www.tcl.tk)
    * [wxWidgets](https://www.wxwidgets.org)
    * [FLTK](http://www.fltk.org/)
    * Java [AWT](https://en.wikipedia.org/wiki/Abstract_Window_Toolkit)
    * Java [SWING](https://en.wikipedia.org/wiki/Swing_%28Java%29)
    * Java [SWT](http://www.eclipse.org/swt/)
    * [Mono](http://www.mono-project.com)
    * Motif

* **Popular Display Managers**: 
    * [GDM](https://en.wikipedia.org/wiki/GNOME_Display_Manager) (Gnome)
    * KDM (KDE)
    * [LightDM](https://en.wikipedia.org/wiki/LightDM)
    * [SLiM](http://slim.berlios.de/)

You can theme entire DEs or individual components: WMs, GUI toolkits, icon sets, mouse cursor, display manager, widgets ([conky](https://en.wikipedia.org/wiki/Conky_%28software%29)), etc.

* **Display Servers**: [X.org's X11](https://en.wikipedia.org/wiki/X11) (referred to as "X"), [Wayland](https://en.wikipedia.org/wiki/Wayland_%28display_server_protocol%29), and Canonical's [Mir](https://en.wikipedia.org/wiki/Mir_%28display_server%29).

## Timeline
[Linux distribution timeline](http://futurist.se/gldt/): [**here**](http://futurist.se/gldt/wp-content/uploads/12.10/gldt1210.png)

***
![image](http://futurist.se/gldt/wp-content/uploads/12.10/gldt1210.png)
