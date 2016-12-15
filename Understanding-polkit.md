Yep!  You read that correctly.  After reading this page, you should have a
basic understanding of how polkit achieves its voodoo magic.  Most
importantly, you will also know where to look for more info.

The definitive reference for polkit is of course [man 8 polkit][man].

## What polkit does

Basic terminology:  (Think back to CPSC 351)

* Subject := a user
* Action := a privileged duty that (generally) requires some authentication.
* Result := the action to take given a subject/action pair and a set of rules.
  This may be to continue, to deny, or to prompt for a password.
* Rule := a piece of logic that maps a subject/action pair to a result.

Polkit takes a tuple--action and subject--and maps it to some degree of
authentication requirements (called a *result*).  The possible results are

* `no` := not authorized.  A harshly worded message is displayed and Santa is
  notified.
* `yes` := authorized.  There is no password prompt.  No questions are asked.
* `auth_self` := prompts for subject's password.
* `auth_self_keep` := prompts for subject's password and remembers it for a
  short time.
* `auth_admin` := prompts for an admin's password.  By default, an admin is
  root or anyone else under the "wheel" Unix group.
* `auth_admin_keep` := prompts for an admin's password and remembers it for a
  short time.

## Important directories

* `/etc/polkit-1/rules.d` := User-supplied rules.  These are JavaScript
  scripts.
* `/usr/share/polkit-1/rules.d` := Distro-supplied rules.  Do not change these
  because they will be overwritten by the next upgrade.
* `/usr/share/polkit-1/actions` := Default policies for each action.  These
  tell polkit whether to allow, deny, or prompt for a password.

## ConsoleKit and logind

ConsoleKit attempts to enumerate *seats* (groupings of monitor/keyboard/mouse)
and *sessions* (login sessions of users).  It then attempts to determine which
sessions are active.  Only one session per seat may be active at a time.

The key word is "attempt."  ConsoleKit is rather fragile and will choke on
e.g. Xvnc sessions.

The most important attributes that ConsoleKit calculates are the boolean
values `active` and `is-local`.  To list sessions as tracked by ConsoleKit,
run

	ck-list-sessions

Under newer systemd distros, run

	loginctl

For local X11 sessions, both `active` and `is-local` should be true.

Polkit uses data gathered by ConsoleKit to provide rules for three domains,
which each have a default rule specified by each action in
`/usr/share/polkit-1/actions`.

* `allow_any` := any session (even remote sessions)
* `allow_inactive` := `is-local == true` and `active == false`
* `allow_active` := `is-local == true` and `active == true`

Each domain is set to one of the aforementioned *results*.

Notice that the vast majority of actions have `allow_active` set to
`auth_admin`, but `allow_any` and `allow_inactive` are set to `no`.  This
means that you will be prompted for an admin password if you are on a local
active session (as defined by ConsoleKit).  Otherwise, you will be flat-out
denied.  If ConsoleKit is broken, then you will likely fall into the
"otherwise" situation.  This is cause of much griping on the Internet.

## Example rule: force password prompt for all subjects and actions

The following rule will tell polkit to prompt all subjects for the admin
password regardless of which action is called.  This may be useful on headless
systems, especially those administered remotely because most default polkit
rules block remote sessions.

	/* /etc/polkit-1/rules.d/49-passwd_global.rules
	 *
	 * Allow members of the users group to execute any actions
	 * with password authentication, similar to su.
	 * <https://wiki.archlinux.org/index.php/Polkit#Bypass_password_prompt>
	 */
	polkit.addRule(function(action, subject) {
		if (subject.isInGroup("users")) {
			return polkit.Result.AUTH_ADMIN;
		}
	});

This is actually JavaScript.  The functions and variables are described in
[polkit(8)][man].  There is no need to reload polkit.  Polkit monitors the
rules directories for file additions/changes and applies them automatically.

Let's break this down:

* Add a rule to polkit.  The rule specifies
	* If the user is in the Unix group "users", prompt the user for the
	  admin password.

This rule applies everywhere regardless of session status.  Check the [Arch
Wiki Polkit article][arch] for more advanced examples of rules.

## Why not use su?

Good question.

## Additional notes

* Ignore any advice on the Internet about INI-like files called pkauthority
  files.  These typically end with the `.pkla` file extension.  pkauthority
  style configuration files have been deprecated for some time.
* The original ConsoleKit has been deprecated.  Now, systemd-logind provides
  the same service that ConsoleKit used to provide.  For distros that do not
  rely on systemd, there is a fork called [ConsoleKit2][consolekit2].
* An admin is defined to be anyone under "wheel" Unix group.  If no one is
  under the "wheel" group, then polkit will prompt for the root password.
* There is a lot of whining on the Internet about polkit and ConsoleKit but
  very little useful information.  The intent of this article is to balance
  out the crap with some useful information.

[man]: https://www.freedesktop.org/software/polkit/docs/latest/polkit.8.html
[consolekit2]: https://consolekit2.github.io/ConsoleKit2/
[arch]: https://wiki.archlinux.org/index.php/Polkit#Examples
