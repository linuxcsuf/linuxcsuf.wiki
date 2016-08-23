### Note: most of these steps also apply to Windows 8.1

***
## Disable "Fast Boot"
1. **Open** the Start Menu and search _Power Options_
2. **Click** on the result and a new window will open
3. On the left pane, **click** _Choose what the power buttons do_
4. **Click** _Change settings that are currently unavailable_
5. Under _Shutdown settings_ **un-check** _Turn on fast startup_

Alternatively, "Fast Boot" can be disabled temporarily by fully shutting down
`shutdown -r -t 0`

## Disable "Secure Boot"
1. **Open** the Start Menu and search _PC Settings_
2. **Click** on the result and a new window will open
3. On the left pane, **click** _Update and recovery_
4. Under _Advanced startup_ **click** _Restart now_
5. A blue fullscreen window will open labeled _Choose an option_
6. **Click** _Troubleshoot_
7. **Click** _Advanced options_
8. **Click** _UEFI Firmware Settings_
9. **Click** _Restart_
10. The computer will reboot into UEFI settings (note: this will vary depending on manufacturer)
11. **Select** the _Security_ or _Authentication_ tab (use arrow keys to navigate)
12. **Select** _Secure Boot_ and disable it (with space key or mouse)
13. Exit and Save (usually **F10**)

Alternatively, there is a button combination to hold on reboot to get into the UEFI settings but it varies per device.

## Resize Windows partition
You will need to make room for Linux on the HDD/SSD by shrinking drive `C:`

1. **Open** the Start Menu and search _disk manage_
2. **Click** on _Create and format hard disk partitions_ and a new window will open
3. **Shrink** the _C:\_ partition (you will need at least 10GB free for popular Linux distributions)

