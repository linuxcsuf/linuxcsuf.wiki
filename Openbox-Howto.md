Openbox is a lightweight stacking window manager.  As far as window
managers are concerned, Openbox is *very* flexible.

## The easy way

Are you running the LXDE desktop?  You are already running Openbox,
plus some additional applications such as a desktop and a panel.  Hack
away!

If you want to try Openbox without the extra LXDE components, you
might be interested in distributions such as Crunchbang and Archbang.
These distributions provide a barebones Openbox environment with a
custom pre-canned configuration.  Hack away!

## Platform

Most likely, you are *not* running Openbox.  Search for it in your
distribution's repository.

In Slackware 14.2, I built the following packages
from [slackbuilds.org](https://slackbuilds.org/).  Only the `openbox`
package is required, but the other packages are helpful.

+ `imlib2` - Image loading library.  This is an optional dependency
  for openbox (to display icons in the root menu).  It is required for
  `tint2`.  *Build this package first.*
+ `openbox` - self-explanatory
+ `obconf` - Openbox configuration utility
+ `obmenu` - Openbox root menu configuration utility
+ `obkey` - Openbox keyboard binding editor
+ `tint2` - Panel for Openbox.  It has taskbar buttons and a system
  tray.  It is also super-configurable.

## Xorg session configuration

I prefer to use `startx` and `.xinitrc` to start Xorg.  The Slackbuild
has a nice `.xinitrc`, which can be installed to your home directory
by running `xwmconfig` and selecting `openbox-session`.  I made one
change--wrap Openbox in an `ssh-agent` context.

	#!/bin/sh
	# $Xorg: xinitrc.cpp,v 1.3 2000/08/17 19:54:30 cpqbld Exp $
	
	userresources=$HOME/.Xresources
	usermodmap=$HOME/.Xmodmap
	sysresources=/etc/X11/xinit/.Xresources
	sysmodmap=/etc/X11/xinit/.Xmodmap
	
	# merge in defaults and keymaps
	[ -f $sysresources ] && /usr/bin/xrdb -merge $sysresources
	[ -f $sysmodmap ] && /usr/bin/xmodmap $sysmodmap
	[ -f $userresources ] && /usr/bin/xrdb -merge $userresources
	[ -f $usermodmap ] && /usr/bin/xmodmap $usermodmap
	
	# Create default user directory & populate it if not already existent
	if [ ! -d $HOME/.config/openbox ]; then
	  mkdir -p $HOME/.config/openbox
	  cat /etc/xdg/openbox/menu.xml > $HOME/.config/openbox/menu.xml
	  cat /etc/xdg/openbox/rc.xml > $HOME/.config/openbox/rc.xml
	fi
	
	if [ -z "$DESKTOP_SESSION" -a -x /usr/bin/ck-launch-session ]; then
	  exec ck-launch-session dbus-launch --exit-with-session ssh-agent openbox-session
	else
	  exec ssh-agent openbox-session
	fi

## The `autostart` script

When starting a new session, Openbox will run
`.config/openbox/autostart` if it is executable.  Openbox will only
run this while starting a new session, so commands are only run once.

Use `autostart` to automatically start applications, such as the panel
Tint2.  If you do not have an `autostart`, grab the default version
from `/etc/xdg/openbox/autostart`.

`autostart` is a shell script, and Openbox will wait for all the
commands to finish.  So, fork long-running tasks to the background by
appending an ampersand `&` to the command.

## Brief tutorial on using Openbox

You may have noticed by now that Openbox has no panel.  That's right!
Openbox is just a window manager.  Read on for tips on setting up
Tint2, a panel designed specifically for Openbox.

A default Openbox session displays a dark gray background.
Right-click on the desktop to display a menu of applications.  This is
called the "root menu".  Select an application to launch it.

Each window has a traditional title bar with an icon, minimize button,
maximize button, and close button.  Windows can be moved around by
dragging the title bar (or Alt-left-click drag).  Windows can be
resized by dragging the appropriate window border (or Alt-right-click
drag).

Minimized windows disappear because there is no panel yet.  They can
be restored using the window list menu.  Middle click on the desktop.
A menu listing all open windows is displayed.  Select the window you
wish to restore.

Important note about desktop environments such as LXDE: in addition to
having a panel, your desktop environment likely has an application
drawing desktop icons.  If this is the case, then the desktop
right-click and middle-click actions will go to the application
drawing the desktop instead of Openbox.

See
[Help:DefaultConfiguration](http://openbox.org/wiki/Help:DefaultConfiguration) on
the Openbox wiki for more information.

## Configuring Openbox

Openbox has four configuration files, all of which are located in
`~/.config/openbox`.  If a configuration file is missing, or if you
wish to refer to system-wide defaults, look in `/etc/xdg/openbox`.

+ `autostart` - Shell script that automatically starts applications
  during session initialization
+ `environment` - Used for setting environment variables for Openbox
+ `menu.xml` - The root menu
+ `rc.xml` - Master config file that contains all openbox settings,
  including keybindings.  This is the file in which we are primarily
  interested.

The following graphical applications are helpful for getting started
with modifying `rc.xml`.

+ `obconf` - Openbox configuration utility
+ `obkey` - Openbox keyboard binding editor

However, they can not adjust every setting.  (E.g. there is currently
no graphical application that can adjust mouse bindings.)  At some
point, you may wish to modify `rc.xml` with a text editor.  When you
do, be sure to tell Openbox to re-read the config files.

	$ openbox --reconfigure

## Panel: Tint2

## Power management

## Fixing the root menu

### Freedesktop.org Applications menu

### Better "Run..." dialog

### Power management
