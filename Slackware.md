Slackware is a very traditional Linux distro with some surprisingly modern
software.  It does a few things differently than other distros.

Slackware is the brainchild of Patrick Volkerding, who has developed it since
the very early days of Linux (early 90s).

## Installation

As of Slackware 14.2, there are 3 DVDs.  All of them may be downloaded from a
mirror close to you.  Alternatively, if you wish to support Slackware
financially, you may purchase the 3-disc set from the Slackware Store.
Purchased sets also come with some paid support.

* 32-bit (`x86`) installation disc
* 64-bit (`x86_64` Slackware64) installation disc
* Source disc

The installation discs have a few excellent howtos in the root directory.
Read them.  The installation section of this document is purposefully short
because the howtos are very good.

The installer is a simple ncurses-based interface.  Partition your disks with
`fdisk` first and then run `setup`.

The recommended full install (everything minus KDEi) takes up 8.2 GiB in
Slackware 14.2.  In a Virtual Machine (VM) configuration, you will want at a
minimum:

* 16 GiB root partition (XFS works fine)
* Swap partition

After installing the system, you will probably want to add a user.  Slackware
has a helpful script for that.  Run `adduser`.

## Boot process

### Bootloader (LILO)

Slackware uses LILO (The Linux Loader).  LILO's config file is
`/etc/lilo.conf`.  After modifying it, rerun `lilo`.

LILO is installed directly to the Master Boot Record (MBR) and stored the raw
block location of the kernel.  So, whenever upgrading the kernel, you must
re-run `lilo` to reinstall LILO with the new location of the kernel image.

By default, Slackware does not use an initrd.  It mounts the root filesystem
as read-only during early boot.  There is no need for a separate `/boot`
partition unless you are doing something unusual.

Note: if you are using qemu's VirtIO disk driver, you may need to add the
following line to `lilo.conf` to make it index VirtIO disks correctly.

    disk=/dev/vda bios=0x80 max-partitions=7

### UEFI

There is UEFI support.  See the readme on the installation disc.  (TODO:
expand section)

### Init scripts

Slackware uses BSD-like init scripts.  They are located in `/etc/rc.d`.  The
first one to run is `rc.S`.  Then, `rc.M` is executed.  To enable a service,
simply `chmod +x` it.  To start a custom daemon, simply call it from
`rc.local`, which is the last script to run on boot.

When Slackware shuts down, it sends SIGTERM to everything it can.  (Not very
orderly, but it works.)

There is also a `/etc/init.d` directory (symlinked to `/etc/rc.d/init.d`) with
a `functions` script inside it.  This is for compatibility with other distros.
Scripts in there *will not* start automatically.  Call them from `rc.local` to
start them on boot.  There is also some support for sysvinit style scripts.
Read `rc.sysvinit` for more info.

## Firewall

Create a new init script called `rc.firewall`.  The script `rc.inet2` looks
for `rc.firewall` and executes it if it exists.

Create `/etc/rc.d/rc.firewall`:

    #!/bin/sh
    #
    # rc.firewall
    #

    # Load iptables
    if [ "$1" = "start" -o "$1" = "restart" ] ; then
            echo "$0: Starting firewall..."
            [ -f /etc/iptables ] && iptables-restore /etc/iptables
            [ -f /etc/ip6tables ] && ip6tables-restore /etc/ip6tables
    elif [ "$1" = "stop" ] ; then
            iptables -F
            iptables -X
            iptables -t nat -F
            iptables -t nat -X
            iptables -t mangle -F
            iptables -t mangle -X
            iptables -t raw -F
            iptables -t raw -X
            iptables -t security -F
            iptables -t security -X
            iptables -P INPUT ACCEPT
            iptables -P FORWARD ACCEPT
            iptables -P OUTPUT ACCEPT
            ip6tables -F
            ip6tables -X
            ip6tables -t nat -F
            ip6tables -t nat -X
            ip6tables -t mangle -F
            ip6tables -t mangle -X
            ip6tables -t raw -F
            ip6tables -t raw -X
            ip6tables -t security -F
            ip6tables -t security -X
            ip6tables -P INPUT ACCEPT
            ip6tables -P FORWARD ACCEPT
            ip6tables -P OUTPUT ACCEPT
    else
            echo "$0: Unknown action \"$1\"" 1>&2
    fi

There are many ways to setup a firewall.  The simplest is probably using
`iptables-save` and `iptables-restore`.  The idea is to setup your iptables
rules and then save them using `iptables-save`.  The saved rules can be
reloaded later using `iptables-restore`.

The following commands will setup a simple stateful firewall that allows in
ping and SSH.  Blocked connections are logged to the kernel ring buffer.  (Use
`dmesg` to display kernel ring buffer.)

    # Setup basics
    iptables -P FORWARD DROP
    iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
    iptables -A INPUT -s 127.0.0.0/8 -d 127.0.0.0/8 -i lo -j ACCEPT
    iptables -A INPUT -p icmp -j ACCEPT
    iptables -A INPUT -p tcp --dport 22 -j ACCEPT
    iptables -P INPUT DROP

    # Setup logging
    iptables -N logdrop
    iptables -A logdrop -m limit --limit 5/m --limit-burst 10 -j LOG
    iptables -A logdrop -j DROP
    iptables -A INPUT -j logdrop

    # Save it
    iptables-save > /etc/iptables

    # Now do the same for IPv6
    ip6tables -P FORWARD DROP
    ip6tables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
    ip6tables -A INPUT -s ::1/128 -d ::1/128 -i lo -j ACCEPT
    ip6tables -A INPUT -p icmp -j ACCEPT
    ip6tables -A INPUT -p tcp --dport 22 -j ACCEPT
    ip6tables -P INPUT DROP
    ip6tables -N logdrop
    ip6tables -A logdrop -m limit --limit 5/m --limit-burst 10 -j LOG
    ip6tables -A logdrop -j DROP
    ip6tables -A INPUT -j logdrop
    ip6tables-save > /etc/ip6tables

To modify the firewall rules, use the `-I` parameter of `iptables` to insert a
new rule in a specified position.  Then, run `iptables-save` again to make the
rule permanent.  This is in effect a dynamic firewall without any Red Hat
voodoo (`firewalld`).

## Desktop environments

Slackware supports several desktop environments.  Run `xwmconfig` to bring up
an ncurses selection box.

* KDE := KDE 4 (Volkerding's favorite)
* XFCE := Small GTK2 (soon to be GTK3) environment
* Fluxbox
* Blackbox
* WindowMaker := NeXTSTEP clone
* FVWM2 := Motif clone
* TWM := very basic

By default, the system boots to a console.  So, you need to login and run
`startx` to get to a graphical desktop.

Slackware can be configured to launch a display manager (graphical login
prompt).  Simply change the default runlevel in `/etc/inittab` from 3 to 4.

## Package management

What package management?

No, really!  Package management in Slackware is very rudimentary.  Packages
are tarballs.  When a package is extracted, a list of its files is logged to a
file in `/var/log/packages/`.  When a package is upgraded or removed, this log
is moved to `/var/log/removed_packages/`.

### pkgtool

Run `pkgtool` to bring up an ncurses menu which can be used to install
packages and run system administration tasks.

### installpkg, upgradepkg, removepkg

Use `installpkg` to install a new package.

*Do not use `installpkg` to upgrade an existing package.*  If you do, files
from the old package will be left behind (because the new package is extracted
over the old one).

`installpkg` will also happily clobber files of other packages, so make sure
to run `installpkg --warn` to list any file conflicts *before* installing a
new package.

`removepkg` does the opposite.  It removes a package.  Be careful not to
remove critical packages.

`upgradepkg` installs a new package onto the system and then removes any files
from the old package that are not in the new package.  Note that packages are
"upgraded" if the version numbers do not match; i.e. `upgradepkg` can also
silently downgrade a package.

* `--install-new` := also install new packages
* `--reinstall` := reinstall an existing package that has the same version
  number.

### slackpkg

`slackpkg` is the de facto update client.  Uncomment your local mirror from
`/etc/slackpkg/mirrors`.  Then, blacklist any package sets that you ignored
during the install.

    vim /etc/slackpkg/mirrors
    echo 'kdei/*' >> /etc/slackpkg/blacklist

Pull in the project's PGP key.

    slackpkg update gpg

Now, synchronize your local cache and update.  The following does a full
"distro sync".

    slackpkg update
    slackpkg install-new
    slackpkg upgrade-all
    slackpkg clean-system

### sbopkg

Slackware contains a lot, but it doesn't contain everything.  Fortunately,
there is a website of buildscripts:  <https://www.slackbuilds.org/>

`sbopkg` is a third-party tool that can build packages in batch operation.  It
can be found at <https://sbopkg.org/>

Once installed, run `sbopkg` and select sync.  This will pull in
slackbuilds.org via rsync.  (If you are at a site where rsync is blocked, you
can alternatively perform a git clone via HTTPS.  However, this will break checksum
verification.)

A queue file is just a list of packages to build.  Install your queuefile to
`/var/lib/sbopkg/queues/` and then run the following to build and
automatically install each package in sequence.

    sbopkg -i foobar.sqf

Note that there is no warning if packages clobber other files.  You may wish
to build in a VM.

Alternatively, you can build without installing packages.  This is safer, but
the packages in the queue cannot depend on each other.

    sbopkg -b foobar.sqf

### Other repos (Alien Bob)

Alien Bob maintains his own set of buildscripts and binary packages.  Some
useful ones:

* Libreoffice := Yes, he just saved you half a day of compiling
* VLC with statically linked codecs := It will play anything you throw at it.
  However, you must install `libdvdcss` (see next section) to be able to play
  most commercial DVDs.

<http://www.slackware.com/~alien/slackbuilds/>

## Some snags

No distro is perfect.  Slackware simply sucks less.

### ISO-8859-1 is default (instead of UTF-8)

The problem is that a [few (old) programs don't work nicely with
UTF-8][utf8_shell].  However, it is possible to enable UTF-8 everywhere.

[utf8_shell]: http://www.linuxquestions.org/questions/slackware-14/slackware-and-utf8-shell-4175533901/

Step 1: Modify `/etc/profile.d/lang.sh` and `/etc/profile.d/lang.csh`.  This
is a matter of commenting/uncommenting.

`lang.sh` should contain

	export LANG=en_US.UTF-8
	export LC_COLLATE=C

`lang.csh` should contain

	setenv LANG en_US.UTF-8
	setenv LC_COLLATE C

Step 2: Modify the boot parameters in `/etc/lilo.conf` so that the UTF-8 tty
is enabled.

	# Append any additional kernel parameters:
	append="vt.default_utf8=1"

Step 3: Make the changes apply.  Logging out/in should do in a pinch.
However, a full reboot is eventually required to make the changes apply
everywhere.

Note: In the next version of Slackware (after 14.2), [UTF-8 will be enabled by
default][utf8_default].  I verified this myself on 2016-12-30 by downloading
the `etc-14.2-x86_64-8.txz` package from `slackware-current`.

[utf8_default]: https://slackblogs.blogspot.com/2016/07/next-slackware-will-use-utf-8-by-default.html

### Media codecs

Background info: there are three types of codecs:

* Good := They are maintained well and have no patent issues.  Slackware ships
  with them.
* Bad := They are maintained poorly or not at all.  Slackware *does not* ship
  with them.
* Ugly := They have patent issues, but are otherwise maintained well.
  Slackware *does not* ship with them, but you may need them to be a "normal"
  person who absorbs the same mass media culture as everyone else.

You will need to compile the "ugly" (patent-inhibited) codecs if you desire to
use them.  Here is a sample `sbopkg` queue that adds ability to play MP3,
encode MP3, play MP4/AAC, and play ALAC among other things.  Also, `libdvdcss`
allows you to play commercial DVDs.  Run this queue with `sbopkg -i`.

    gst-libav
    opencore-amr
    lame
    libdvdcss
    libmpeg2
    x264
    gst-plugins-ugly
    ffmpeg | LAME=yes OPENCORE=yes X264=yes

Some things that require more research:

* There is some scope overlap in the above sequence.  Notably, gst-libav does
  at least 90% of the work.
* Audacious will not play "ugly" codecs.  There appear to be some [additional
  plugins](https://slackbuilds.org/result/?search=audacious) that are
  required.
* `xmms` also refuses to play some formats.  It also has a bunch of
  [additional plugins](https://slackbuilds.org/result/?search=xmms).
* There are a bunch of [legacy gst0
  plugins](https://slackbuilds.org/result/?search=gst0) that may add codec
  support to other applications.
* `xine` doesn't always play "ugly" codecs

## More information

Wow!  You have read this far.  You must be interested!

### Official resources

* [Slackware.com](http://www.slackware.com/) - The official website
* [Slackware Documentation Project](https://docs.slackware.com/) - a
  wiki of howtos and tutorials.
* [LinuxQuestions.org forum](https://www.linuxquestions.org/questions/forumdisplay.php?forumid=14) -
  The officially endorsed forum for Slackware questions.  The entire
  LinuxQuestions.org forum has a Slackware bias.
* [Slackware Linux Essentials](http://www.slackbook.org/) - a
  (slightly dated) book about Slackware.  It is included on the
  Slackware DVD.

### Unofficial resources

* [LinuxQuestions Slackware FAQ](http://wiki.linuxquestions.org/wiki/Slackware-FAQ)
* [SlackBuilds.org](https://slackbuilds.org/) - Build scripts for
  building packages above and beyond what is in the Slackware
  distribution.
* [AlienBob's Blog](https://alien.slackbook.org/blog/)
* [AlienBob's package repository](http://www.slackware.com/~alien/)
* [The old SlackWiki](https://slackwiki.com/Main_Page)

### Editorial, news, and blog coverage

* [Package and dependency management shouldn't put you off Slackware](https://docs.slackware.com/slackware:package_and_dependency_management_shouldn_t_put_you_off_slackware) -
  Ruari's thoughts
* [Making the Case for Slackware in 2018](https://hackaday.com/2018/01/30/making-the-case-for-slackware-in-2018/) -
  Hackaday
