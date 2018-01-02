[Openbox][] is a lightweight stacking window manager.  As far as
window managers are concerned, Openbox is *very* flexible.

Unlike most other barebones window managers, Openbox actually has sane
defaults, except for the fact that there is no panel.  No problem!
Just use `tint2`, a panel program that also has sane defaults.

This article is intended as an addon to my [Window-Maker-Howto][].

[Screenshot](img/landru-2017-12-31.png)

[Openbox]: http://openbox.org/
[Window-Maker-Howto]: https://github.com/linuxcsuf/linuxcsuf/wiki/Window-Maker-Howto
[my rc.xml]: https://github.com/KlipperKyle/dotfiles/blob/master/openbox/rc.xml
[my menu.xml]: https://github.com/KlipperKyle/dotfiles/blob/master/openbox/menu.xml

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
run this while starting a new session, not on restarts, so commands
are only run once.

Use `autostart` to automatically start applications, such as the panel
Tint2.  If you do not have an `autostart`, grab the default version
from `/etc/xdg/openbox/autostart`.

`autostart` is a shell script, and Openbox will wait for all the
commands to finish.  So, fork long-running tasks to the background by
appending an ampersand `&` to the command.

`autostart` is also the place to set wallpaper.  I prefer the default
solid color.

	xsetroot -solid \#303030 &

`xsetroot` works fine if you desire your wallpaper to be a solid
color.  Some people use image loaders such as `feh` to set a bitmap
wallpaper.  On Slackware, there is already a program from Window Maker
that can set a bitmap wallpaper: `wmsetbg`.

## Brief tutorial on using Openbox

You may have noticed by now that Openbox has no panel.  That's right!
Openbox is just a window manager.  Read on for tips on setting up
Tint2, a panel designed specifically for Openbox.

A default Openbox session displays a dark gray background.
Right-click on the desktop to display a menu of applications.  This is
called the "root menu".  Select an application to launch it.

Each window has a traditional title bar with an icon, minimize button,
maximize button, and close button.  Windows can be moved around by
dragging the title bar (or Alt-left-click drag in the client area).
Windows can be resized by dragging the appropriate window border (or
Alt-right-click drag in the client area).

Minimized windows disappear because there is no panel yet.  They can
be restored with the window list menu.  Middle-click on the desktop.
A menu listing all open windows is displayed.  Select the window you
wish to restore.

Important note about desktop environments such as LXDE: in addition to
having a panel, your desktop environment likely has an application
drawing desktop icons.  If this is the case, then the desktop
right-click and middle-click actions will go to the application
drawing the desktop instead of Openbox.

See [Help:DefaultConfiguration][] on the Openbox wiki for more
information on how to use Openbox.

[Help:DefaultConfiguration]: http://openbox.org/wiki/Help:DefaultConfiguration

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

The following graphical application is useful for getting started with
modifying `menu.xml`.

+ `obmenu` - Openbox menu configuration utility

However, the graphical applications cannot adjust every setting.
(E.g. there is currently no graphical application that can adjust
mouse bindings.)  At some point, you may wish to modify the config
files with a text editor.  When you do, be sure to tell Openbox to
re-read the config files.

	$ openbox --reconfigure

Openbox will re-read the config files without restarting.

See the [Help:Configuration][] page on the Openbox wiki for in-depth
coverage of what can be configured in `rc.xml`.

Keybindings can be modified by changing the contents of the
`<keyboard>` element.  See [Help:Bindings#Key_bindings][]
and [Help:Actions][] on the Openbox wiki for instructions on how to
manually customize keybindings.  In particular, I find the
`GrowToFill` and `DirectionalCycleWindows` commands are really useful.

Remapping the mouse bindings requires a manual edit of `rc.xml`.
Openbox has sane defaults, but if you really want to customize the
mouse bindings, read [Help:Bindings#Mouse_bindings][] on the Openbox
wiki.  Then, browse through the contents of the `<mouse>` element in
`rc.xml`.

As for myself, I have grown used to a few quirks in Window Maker that
let me focus a window without bringing it to the front.  So, I sifted
through `<mouse>` with a fine-toothed comb and wrangled it into a form
that I am happy with.  Openbox is the first window manager I have seen
that has easily-customizable mouse bindings.

If you are curious, refer to [my rc.xml][].

The root menu can be customized by modifying `menu.xml`.  Again, the
`obmenu` application is helpful for getting started, but sometimes it
is easier to edit `menu.xml` with a text editor.

Feel free to refer to [my menu.xml][].

[Help:Configuration]: http://openbox.org/wiki/Help:Configuration
[Help:Bindings#Key_bindings]: http://openbox.org/wiki/Help:Bindings#Key_bindings
[Help:Actions]: http://openbox.org/wiki/Help:Actions
[Help:Bindings#Mouse_bindings]: http://openbox.org/wiki/Help:Bindings#Mouse_bindings

## Panel: Tint2

Now, let's add a panel.  Run `tint2`.  Run `tint2conf` to tweak it to
perfection.

Add the following line to `~/.config/openbox/autostart` to
automatically start `tint2` when Openbox starts.

	tint2 &

I have also added menu options to `menu.xml` to stop and restart
`tint2`.

	<item label="Restart tint2">
	  <action name="Execute">
	    <execute>sh -c &quot;killall tint2 ; sleep 1 ; exec tint2&quot;</execute>
	  </action>
	</item>
	<item label="Stop tint2">
	  <action name="Execute">
	    <execute>killall tint2</execute>
	  </action>
	</item>
	<item label="tint2conf">
	  <action name="Execute">
	    <execute>tint2conf</execute>
	  </action>
	</item>


## Power management

I am reusing [my slacklock script][] from my [Window-Maker-Howto][].

I then added the following items to `menu.xml`.  (Notice the
`<prompt>` elements, which make a confirmation dialog display.)

	<menu id="power" label="Power">
	  <item label="Suspend">
	    <action name="Execute">
	      <execute>slacklock suspend</execute>
	      <prompt>Are you sure you want to suspend?</prompt>
	    </action>
	  </item>
	  <item label="Hibernate">
	    <action name="Execute">
	      <execute>slacklock hibernate</execute>
	      <prompt>Are you sure you want to hibernate</prompt>
	    </action>
	  </item>
	  <item label="Hybrid Sleep">
	    <action name="Execute">
	      <execute>slacklock hybsleep</execute>
	      <prompt>Are you sure you want to hybrid-sleep?</prompt>
	    </action>
	  </item>
	  <item label="Reboot">
	    <action name="Execute">
	      <execute>slacklock reboot</execute>
	      <prompt>Are you sure you want to reboot?</prompt>
	    </action>
	  </item>
	  <item label="Shut Down">
	    <action name="Execute">
	      <execute>slacklock off</execute>
	      <prompt>Are you sure you want to shut down?</prompt>
	    </action>
	  </item>
	</menu>

And don't forget about locking.  I put it at the top level of my root
menu.  (See [my menu.xml][])

	<item label="Lock Screen">
	  <action name="Execute">
	    <execute>slacklock lock</execute>
	  </action>
	</item>


[my slacklock script]: https://github.com/KlipperKyle/dotfiles/blob/master/bin/slacklock

## Freedesktop.org Applications menu

In [my menu.xml][], I have a list of frequently used applications
followed by a "More..." menu option that displays a categorized list
of all applications installed.  For this, I use `xdg_menu` from
the [Window-Maker-Howto][].

	<menu execute="xdg_menu --format openbox3-pipe --root-menu /etc/xdg/menus/applications.menu" id="applications" label="More..."/>

## Adding a "Run..." dialog

Openbox has no obvious "run" dialog by default.  I am a fan of
`dmenu_run`.  I have the following keybinding in [my rc.xml][] to
launch `dmenu_run`.

	<keybind key="W-d">
	  <action name="Execute">
	    <command>dmenu_run -b -fn monospace:size=10</command>
	  </action>
	</keybind>

Note: this conflicts with the default rule to `ToggleShowDesktop`.
So, delete the default `ToggleShowDesktop` rule.

## System tray

`tint2` provides a system tray.  I use `volumeicon` (available from
slackbuilds.org) to control volume.

## GTK and QT themes

This is a continual pain point on desktop Linux.  No one can agree
what looks good, so you must hack your way around bad design and poor
taste.

As of 2017-12-31, I am using `gtk-theme-Greybird` from slackbuilds.org
for a unified GTK2/GTK3 look.  This is the default theme from Xubuntu.
It's not perfect, but I like it better than Adwaita.  (Don't forget to
build the `murrine` package first.)

Someday, I may solve this problem with [Blueshell][].

[Blueshell]: https://gitlab.com/KlipKyle/Blueshell
