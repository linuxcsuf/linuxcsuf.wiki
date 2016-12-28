Here is information about how to setup particularly troublesome pointing
devices.

## Generic trackpad

TODO

## Logitech M750

Description: blue thumb ball with wireless Logitech "Unifying" receiver

This works out of the box once paired with the Unifying receiver.  Logitech's
Unifying receiver allows you to pair multiple Logitech peripherals with one
receiver, but the configuration utility only runs on Windows.

Some people report the Unifying receiver is pre-paired; some say you
need to pair it using a Windows box.

<http://forums.logitech.com/t5/Mice-and-Pointing-Devices/M570-and-Linux/td-p/545324>

Solaar claims to provide management for the Unifying receiver under Linux:

<https://github.com/pwr/Solaar>

## Logitech Marble Mouse

Description: ambidextrous large red fingerball with black polka dots and a USB
cabled connection.

This works out of the box, but there is no scroll wheel and no button 2.
These can be fixed with some xorg.conf voodoo.  (In fact, this device is more
configurable on Linux than on Windows.)

Consult the [dedicated page on the Arch
Wiki](https://wiki.archlinux.org/index.php/Logitech_Marble_Mouse).  Here is
Kyle's `/etc/X11/xorg.conf.d/10-evdev.conf`.

	#       - - - Logitech Marble Mouse Settings - - -
	#
	#       The Logitech Marble Mouse buttons are mapped [A-D] from left to right: 
	#       A (large); B (small) |  C (small); D (large). 
	#
	#       Preferred options for right-handed usage:
	#       A = normal click [1]  
	#       B = middle-click [2] 
	#       C = middle-click [2] 
	#       D = right-click [3]
	#       Hold button B while rolling trackball to emulate wheel-scrolling. 
	#
	#       Preferred options for left-handed usage:
	#       A = right-click [3]  
	#       B = middle-click [2] 
	#       C = middle-click [2]
	#       D = normal click [1]
	#       Hold button C while rolling trackball to emulate wheel-scrolling.
	#       Pressing both large buttons simultaneously (b) produces a "back" action.

	Section "InputClass"
		Identifier  "Marble Mouse"
		MatchProduct "Logitech USB Trackball"
		MatchIsPointer "on"
	#       MatchDevicePath "/dev/input/event*"
		Driver "evdev"

	#       Physical button #s:     A b D - - - - B C    
	#       Option "ButtonMapping" "1 8 3 4 5 6 7 2 2"   right-hand placement
	#       Option "ButtonMapping" "3 8 1 4 5 6 7 2 2"   left-hand placement
	#       b = A & D 
		Option "ButtonMapping" "1 8 3 4 5 6 7 2 2"

	#       EmulateWheel: Use Marble Mouse trackball as mouse wheel 
	#       Factory Default: 8; Use 9 for right side small button
		Option "EmulateWheel" "true"
		Option "EmulateWheelButton" "8"

	#       EmulateWheelInertia: How far (in pixels) the pointer must move to
	#       generate button press/release events in wheel emulation mode.
	#       Factory Default: 50
		Option "EmulateWheelInertia" "10"

	#       Axis Mapping: Enable vertical [ZAxis] and horizontal [XAxis] scrolling
		Option "ZAxisMapping" "4 5"
		Option "XAxisMapping" "6 7"

	#       Emulate3Buttons: Required to interpret simultaneous press of two large
	#       buttons, A & D, as a seperate command, b.
	#       Factory Default: true
		Option "Emulate3Buttons" "true"
	EndSection

Who uses this?  Kyle

## Logitech TrackMan Wheel

Description: red thumb ball with black polka dots and USB cabled connection

This variant works out of the box just like an ordinary mouse.  Unfortunately,
Logitech does not make it anymore.  This is a collector's item now.  If you
see one that is discarded, pick it up.  (Sometimes people don't know what they
have.)

Who uses this?  Kyle (owns several)
