There is a very strong "Arch evangelism taskforce" on the Internet,
particularly Reddit.  Unfortunately, this means that there is a lot of
misinformation and opinions based off of this misinformation.

Arch Linux is not the Holy Grail that some netizens would like you to believe.
Let's clarify some points that Arch fans frequently make.

## Rolling release: double-edged sword

The biggest selling point of Arch Linux is its rolling release system of
distributing upgrades.  There are no point releases in Arch Linux.  Every time
you upgrade, you are at the latest version of the system that Arch Linux has
to offer you.

This is great if the goal is to run against the latest libraries.  Testing
software on Arch Linux can find issues that have yet to surface in other
distros.

But there is a huge downside: the system is constantly changing.  There is no
stable API or ABI.  Any software outside of the distribution must be
recompiled and relinked when a new ABI comes around.  (And the new ABI usually
comes around at the least opportune time.)

## The Arch Way: not what you think it is

The [Arch Way][] is a manifesto written by Arch users.  This is a problem
because Arch Linux is driven entirely by the developers.  The developers make
decisions regardless of popular opinion.  This means that the Arch Way has
relatively little meaning and should be read with a great deal of salt.

[Arch Way]: https://wiki.archlinux.org/index.php/Arch_Linux#Principles

In particular, this paragraph does not reflect reality:

> Arch is a pragmatic distribution rather than an ideological one. The
> principles here are only useful guidelines. Ultimately, design decisions are
> made on a case-by-case basis through developer consensus. Evidence-based
> technical analysis and debate are what matter, not politics or popular
> opinion.

Design decisions are made through developer consensus.  Technical analysis and
debate do not matter in the end; what the developers agree on is final.  As
far as politics, the developers can at times seem like they are removed from
reality.  Popular opinion is generally irrelevant, especially after the
developers make a decision.

Summary: four legs good, two legs *better*.

## Arch Linux is *not* stable

Arch Linux is the opposite of stable.  It is bleeding edge.  See the note in
"Rolling release" about ABI breakage.

The developers strive to package as quickly as possible the latest "stable"
versions of software.  Unfortunately, this means that Arch Linux users are
also the first to find bugs in new releases of software.  Also, because Arch
tries to push out packages as quickly as possible, very little integration
testing is done.

This means that things break fairly often.  Sometimes it is upstream's fault;
sometimes it is Arch's fault.  Regardless, there is one repeating pattern:
Arch Linux developers will not pull a broken package unless it does
irreparable harm to the system.  Instead, they will tell you to downgrade
indefinitely until either they package a good build or upstream fixes the
problem.  Until then, you are stuck with a broken package.

There is a common counterargument on the Internet:

> When stuff broke, it was always my fault rather than Arch's.

Good for you!  You haven't been bitten by a real breakage yet.  Consider
yourself fortunate.

## The Arch User Repository (AUR) could be better

The AUR is a large collection of buildscripts.  I.e. it has scripts that fetch
the package source, compile it, and create a package.

The bash-based build system is one of the most elegant features of Arch Linux
(specifically pacman).  Each package has a shell script spec (called a
PKGBUILD) that defines all the steps that need to be performed to build a
package.  Then, the package is built using fakeroot.

There are many tools for managing packages built from AUR.  However, none of
them are supported by Arch Linux.  There is a lot of fighting about which tool
is best, and "real" users will smugly tell you to build the packages manually
without an AUR helper.

Another thing that gets lost in the evangelism is the fact that other distros
have potentially better AUR-like systems out there.

* The openSUSE build system (OBS) is a community package repo that also
  outputs *binary* builds of the packages.  (It also supports Arch Linux.)
  This means no compiling.
* Debian has a very large collection of already compiled binary software.
  This also means no compiling.

## Arch Linux can teach you Linux

Arch Linux can teach you Linux if distro construction is your goal.  The
install process forces you to construct a custom system from binary
components.  During maintenance you learn how to troubleshoot broken software
(because sometimes software does not talk to other software correctly, and
sometimes a broken package gets pushed).

However, if you want to work with Linux professionally, then Arch Linux is not
the distro for you.  Red Hat and SUSE dominate the enterprise world.  Your
time is better spent learning them instead.

The reality is that there is no "one way" to learn Linux (just like how there
is no "one way" to learn any particular skill).  For some reason, the Internet
has picked Arch Linux and will passionately defend its decision.

## Ubuntu expatriate syndrome

Of particular note is the number of Arch users who moved to Arch Linux from
Ubuntu.  This is interesting because it means there is something about Arch
Linux that Ubuntu lacks.

Background info: read [Mandrake Expatriate Syndrome][mes], and substitute
"Mandrake" with "Ubuntu" and "Gentoo" with "Arch Linux".

[mes]: http://greenfly.org/mes.html

Some possible theories:

* More transparency into system software
* The "just works" philosophy of Ubuntu no longer holds when the system is
  broken.  It is harder to fix something that has many layers of abstraction.
* "Expert advice" in Ubuntu is usually worse compared to expert advice in
  other distributions.
* Documentation: Ubuntu has relatively little, but Arch Linux has a big wiki.

## Arch alternatives

Before deciding on Arch, seriously ask yourself: what is the system going to
be used for?

It is possible to run Arch Linux (or Arch-likes) without diving head first
into distro construction.

* Manjaro - The Manjaro project pulls packages from Arch Linux and stabilizes
  them every two weeks.  Manjaro also builds some of their own packages.
  Manjao has a nice installer and various sets of pre-canned package
  configurations.
* Antergos - Arch Linux with a nice installer

Perhaps bleeding edge is too unstable, or maybe rolling release is the wrong
approach.  Here are some non-Arch distros that generally teach users "a lot
about Linux."

* Gentoo - Everything is compiled from source based on a set of system-wide
  USE flags.  Don't want PulseAudio?  Disable its USE flag and recompile the
  system.  Gentoo is designed for building custom distros.  ChromeOS is based
  off of it, and a few datacenters use a master Gentoo image to deploy across
  hundreds of machines.
	* Funtoo - Daniel Robbins, the creator of Gentoo, went on to develop
	  his own spin of Gentoo.  Funtoo comes working out of the box, but
	  still retains all the Gentoo stuff underneath.
* [Slackware](Slackware) - It's a lot more Unix-like than other Linux distros.
  The package management tools are rather spartan, but there is an AUR-like
  repository at slackbuilds.org.  The degree of transparency in the system
  components is very high, so you can learn very easily about how the system
  works.  As a platform, it is very stable.  Updates don't break things, and
  the system has remained very consistent despite popular trends rising and
  falling in other distros.
* openSUSE - They support several desktop environments, and there is the open
  build service (OBS).  The installer is unmatched in flexibility, and it
  supports automated installations.  If your goal is to learn how
  distributions work, put together custom openSUSE builds using Kiwi or SUSE
  studio.  (And this knowledge carries over into the world of enterprise
  computing because of the popularity of SUSE Enterprise Linux.)
* Debian - Everything is precompiled, but the system is very customizable for
  a binary distro.  Pick and choose the components you want.

## Conclusion

Arch Linux is overhyped.  Feel free to play with it.  (The package build
system is really nice.)  However, beware breakages caused by its rolling
release nature.

There are many things to learn about Linux, and many ways to "learn Linux."
Start by exploring what interests you.
