GNU Screen is a terminal multiplexer that supports remote attaching and
detaching of sessions.

## Terminology

* *Session* - an instance of GNU Screen. A session has one or more windows,
  and can be attached to any terminal on the system.
* *Window* - a single terminal within a session. A window usually runs a shell
  within it, but it can be made to run another program entirely.
* *Attach* - the process of associating a session with a terminal so that the
  user can directly interact with the session.
* *Detach* - the process of backgrounding a session. When a session is
  detached, everything within it continues to run.

## Invocation

To create a new session:

	$ screen
	$ screen -S kyle        # Create a new session named "kyle"

To detach a session, press `[Ctrl]`+`[A]` followed by `[D]`. 

**Note:** to keep the process running, you must detach before exiting/disconnecting `ssh`.

To list all sessions:

	$ screen -ls

To reattach a named session:

	$ screen -dr kyle

	$ screen -dR kyle       # Create the session if necessary

	$ screen -Dr kyle       # Log out other session

	$ screen -DR kyle       # Log out other session and create the
	                        # session if necessary. This is the
	                        # preferred method.

	$ screen -x kyle        # Attach (resume) the screen, but do not detach the
	                        # screen from anywhere else

To enable logging:

	$ screen -L               # appends to log file `~/.screenlog.0`
	$ less -r ~/.screenlog.0  # view contents of the log file

Complete example: 

`$ screen [options] [session name] [command(s)]`

* `-d` starts a screen session and immediately detaches from it 
* `-m` forces creating a new session 
* `-S` lets you give the session a name 
* `-L` enables logging to `~/.screenlog.0`

Becomes:

`$ screen -dmSL workstuff myscript.sh`


While inside a screen session, running `screen` will run a command in a new
window in the same session. For instance, to run `top` in a new window:

	$ screen top

## Screen commands

From inside a screen session screen commands are preceded by `Ctrl-A`
(abbreviated `^A`).

By default, the control key for GNU Screen is `Ctrl-A`. However, some
distributors change the control key by modifying the `escape` line in
`.screenrc`.

* `^A c` - Create a new window
* `^A A` - Rename the current window (i.e. `Ctrl-A` followed by `Shift-A`)
* `^A n` - Goto next window
* `^A p` - Goto previous window
* `^A 0`, `^A 1`, `^A 2`, ... - Goto numbered window
* `^A d` - Detach from the current session (background it)
* `^A k` - Kill a window
* `^A q` - End the screen session and kill everything in it
* `^A Esc` - Enter the VIM-like scrollback mode. From within scrollback mode,
	* `Ctrl-Y` - Scroll up
	* `Ctrl-E` - Scroll down
	* `Ctrl-B` - Back one screen
	* `Ctrl-F` - Forward one screen
* `^A l` - Redraw the screen (useful if you fat-finger the reset function on
  your terminal)
* `^A ?` - Display a list of frequently used commands

TODO: document the copy/paste feature in scrollback mode

## Screen statuslines

TODO (Will a brave soul please step up?)

## See Also

* ["GNU Screen" on Arch Wiki][ArchWiki]
* `tmux`
* `wemux`

[ArchWiki]: https://wiki.archlinux.org/index.php/GNU_Screen
