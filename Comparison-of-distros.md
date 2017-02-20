Ugh!  Another page comparing Linux distros?  Why?  Because we can.  Some of us
in the LUG have had personal experience with a wide variety of distros and can
shed some light on the subject.

Claiming one's distribution is better than someone else's generally draws the
ire of the Internet.

## Debian family

### Debian

TODO

### Ubuntu

Use cases: Desktop

Pros:

* Very easy to install on a desktop.
* Good hardware support.  Things for the most part just work out of the box.
* Lots of information about it is accessible via web search
* LTS updates get support for 3-5 years.
* Upgrading between versions via package manager is encouraged.
* Supports several desktop environments: Unity, KDE 5, XFCE, MATE, and LXDE

Cons:

* There is a lot of bad/incorrect/misinformed information about the tools.
  Most of these are blog articles.  However, the official forums are also full
  of bad information.
* Hardly anyone who uses it understands the APT package manager, so there is a
  strong "shotgun" approach to troubleshooting package installation issues.
* Most people don't like the default desktop.  Fortunately, there are respins
  with other desktop environments.

## Red Hat family

### Fedora

Use cases: Desktop

Pros:

* Bleeding edge
* Red Hat like.  Red Hat Enterprise Linux and CentOS are based off of it.
  (Learn Red Hat if you want to work with Linux professionally.)
* Installations can be automated using kickstart files.

Cons:

* The installer (anaconda) is very confusing.  The partitioner screen is
  particularly horrible and unintuitive.  Fortunately, the redeeming grace is
  kickstart automation.
* New releases are every 6 months.  Releases are supported for about 12
  months.  Upgrading from one release to the next is pretty much mandatory.
* Default desktop is GNOME 3.  Some people loathe GNOME 3.  Fortunately, the
  community supports other desktops.
* systemd

### Red Hat Enterprise (RHEL) / CentOS

Red Hat is a commercial distribution sold with a support contract.  However,
its sources are freely distributed.  CentOS is a freely available rebuild of
RHEL without Red Hat branding.

Use cases: Server, office workstation

Pros:

* Very stable.  Support for each major version lasts 10 years.
* Used very heavily in the corporate world.  (If you want a Linux job, learn
  RHEL/CentOS.)
* RHEL comes with a support contract.  You can contact Red Hat with any
  problem you have.

Cons:

* The installer (anaconda) is very confusing.  The partitioner screen is
  particularly horrible and unintuitive.  Fortunately, the redeeming grace is
  kickstart automation.
* Usable as a desktop, but it is not really designed as a desktop distribution
* systemd everywhere

## SuSE family

### OpenSUSE

Use cases: Office desktop, server

Pros:

* Excellent installer.  The installer has menus for just about everything, and
  it supports automated installs.
* Decent graphical system configuration utilities (YaST)
* Very configurable.  Several desktop environments are supported.
* The Leap releases are based on SuSE Linux Enterprise, so they are solid.

Cons:

* Media codecs can be difficult to get working (according to Dedoimedo)

### SuSE Linux Enterprise

Use cases: Server, office desktop

* Excellent installer.  The installer has menus for just about everything, and
  it supports automated installs.
* Very solid.  Each release is supported in the form of service packs for 5+
  years.
* Decent graphical system configuration utilities (YaST)
* Very configurable.  Several desktop environments are supported.
* Support contract.  You can contact SuSE with any problem you have.

Cons:

* Commercial distro ($$$)
* Software currency tends to lag behind other distros.
* Version 12 introduced systemd

## Arch Linux family

### Arch Linux

Use cases: Desktop, container

Pros:

* Bleeding edge
* Many desktops available
* Easy to tweak
* General purpose.  You can install only what you want.
* Development libraries are installed with the binary packages.
* Rolling release
* Arch User Repository (AUR) contains almost every package out there.
* Excellent wiki

Cons:

* The rolling release nature causes ABIs to break when you least expect them.
  Therefore, you must recompile/reinstall 3rd party software.
* There is no QA process.  Broken packages occasionally leak their way to
  mainline.  Moreover, the developers will tell you to downgrade the package
  rather than pulling the bad package from mainline.
* Elitism in the community

### Antergos

Use cases: Desktop

Pros:

* Arch Linux with a friendly installer
* Sticks to vanilla Arch Linux as much as possible

Cons:

* Users of vanilla Arch Linux will yell at you if you ask for help on their
  forum

### Manjaro

Use cases: Desktop

Pros:

* Install images for several desktops
* Upstream Arch packages are put through QA and released in 2-week batches
* The Manjaro team maintains a substantial number of additional packages
* systemd can be replaced with openrc

Cons:

* Users of vanilla Arch Linux will yell at you if you ask for help on their
  forum
* Manjaro team encourages its users to use AUR (and in fact, the default
  install comes with `yaourt`).  However, AUR is supposed to support only
  vanilla Arch Linux.  So far, there have been no conflicts, but the situation
  is a powder keg waiting to blow up.

## Other Linux

### Gentoo

Use cases: Workstation, server

Pros:

* You can choose almost any combination of system components that you want.
* Configuration is done at compile-time everywhere, so the system is optimized
  to what you want.
* Default init system is openrc, but systemd can be used instead

Cons:

* Everything must be compiled from source
* Setup time takes several days to several weeks

### Slackware

Use cases: Desktop/workstation, home/small business server

Pros:

* Very stable, more so than Red Hat.  Support lasts 5+ years for each release.
* Very traditional in a Unix-like sense
* Very smart community
* Excellent documentation included on the installation DVD
* For the most part, everything works out of the box.
* System comes with everything needed for 90% of use/development
* Slackbuilds.org: website with buildscripts for the other 10%.  There is a
  tool called `sbopkg` that can automate compilation from slackbuilds.org.
* systemd-free.  There is a system of BSD-like init scripts.
* Development libraries are already installed.

Cons:

* You almost always need to install everything.  This makes the "base" install
  very large (8.2 GiB in 14.2).
* Integration with mass management (so called DevOps) tools is far behind.
  Although it is possible to automate the installation, you must throw
  together your own ramdisk that boots and runs your own custom script that
  installs Slackware from somewhere.
* Kerberos and PAM are not in the mainline distribution
* Distribution development is more "closed" than other distributions.
* Package manager does not support automatic dependencies.
* If something is not in the distro, you have to work hard to install it if it
  has many dependencies that are also not in the distro.

### Alpine

Use cases: containerization, old systems

Pros:

* Uses busybox
* Very lightweight
* Arch Linux like package management (APKBUILD)
* Uses openrc instead of systemd

Cons:

* busybox does some things differently than GNU coreutils
* Requires a lot of knowledge to get a desktop running

## True Unix

### FreeBSD

TODO

### OpenBSD

TODO: OpenBSD is supposed to be secure and locked down by default

### OpenIndiana/Hipster

TODO

## Other non-Unix

TODO: Plan 9
