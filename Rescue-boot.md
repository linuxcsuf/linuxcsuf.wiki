If you are reading this, chances are that you are having a very bad day.
Whatever has happened, I'm really sorry, and I hope you might find this
information useful.

The good news: You can almost always boot into some form of recovery
system.

What would make Linux unable to boot?

- Incorrectly configured bootloader (or a missing bootloader)
- Corrupted filesystem
- An upgrade that went wrong (bad kernel, bad userspace utility required
  during boot, etc.)
- A configuration change that had completely unanticipated side-effects

Other reasons you may want to do this:

- You lost the root password
- A service script went rouge and hangs the initialization process

## Single user mode

If the problem is post-boot, try booting in single user mode.  Single user
mode will only let the root user log in and will shut down all services except
for a few required core services.

To boot into single user mode, append `single` to the kernel arguments.
In Grub, this can be done by pressing `e` (for edit), navigating down to
the `kernel` line, and appending `single` to the line.

If the init system itself is corrupted, then try to append `init=/bin/sh` to
the kernel arguments. This tells Linux to use `/bin/sh` (Bourne Shell) as the
init system.  This gives a *very* rudimentary recovery system.

A running system can also be switched to single user mode without a
reboot.

    # telinit 1

Newer systems that use systemd require the following command.  Your mileage
may vary.  (Frequently, logind hangs when returning to multi-user mode.)

    # systemctl isolate rescue.target

Once in single user mode, you can make whatever changes you want and
then bring the system back up by rebooting it, or exiting the recovery
shell.

Depending on the distribution, you may need to remount read-only
filesystems as read-write:

    # mount -o remount,rw /

## LiveCD with basic partitioning

If the system refuses to boot, obtain a copy of
[SystemRescueCd](http://www.sysresccd.org/).  Alternatively, use your
distribution's live disc.

After booting the live medium, you will need to mount your root partition.
The following commands were originally from the SuSE Linux Administration
Guide.

First, mount the root partition on `/mnt`.  Your root partition may have
a different name.

    # mount /dev/sda1 /mnt
    # ls /mnt

Mount the `/dev` filesystem

    # mount --bind /dev /mnt/dev

Change root into the mounted filesystem.  This spawns a shell with a clean
environment.

    # chroot /mnt /bin/su -

Mount some basic system-related filesystems.

    # mount /proc
    # mount /sys

Mount everything in `/etc/fstab`.

    # mount -a

Make whatever changes you need/want.

## LiveCD with LVM

Look for LVM volume groups and volumes.  Note any names of volumes in which
you are interested.

    # vgscan
    # vgs
    # lvs

Activate the volumes.

    # vgchange -ay

At this point, each logical volume shows up under `/dev/mapper` in the form
`<vgname>-<volname>`.

Mount the root partition

    # mount /dev/mapper/<vgname>-<volname> /mnt
    # ls /mnt

Proceed with the rescue as specified in the above section.

When you are done, you can deactivate the volumes.

    # vgchange -an

## LiveCD with LUKS encrypted volume

Open the LUKS container.  This will ask you for the key.

    # cryptsetup luksOpen /dev/sda2 rescueluks

There is a device file called `/dev/mapper/rescueluks` that represents the
unlocked LUKS container.

Depending on the setup, there might be an LVM volume or a raw partition inside
the LUKS container.  Proceed according to one of the above sections.

When you are done, you can close the LUKS container.

    # cryptsetup luksClose rescueluks

Source: `README_CRYPT.TXT` from the Slackware 14.2 DVD.

## SELinux and file context labels

If your target system uses SELinux (e.g. RHEL or CentOS) and you boot
with a non-SELinux-aware configuration (e.g. `init=/bin/sh` or a live
rescue CD), then you will need to trigger a relabeling process.
Otherwise, SELinux will prevent the system from performing basic tasks
with files that you touched during your rescue session.

To trigger a system-wide relabel of all files: before rebooting,
create a `.autorelabel` file in the root directory of the root
partition of the target system.

	# touch .autorelabel

Then, reboot.

When booting the target system, the screen will go black for some time
while the relabeling process runs.  This process can take a while
depending on how many files are in the file system.  Then, the target
system will reboot and boot normally.

## See also

- [Steve Litt - How Linux Boots][litt1] - Everything that happens
  between POST and a login screen

[litt1]: http://troubleshooters.com/linux/diy/howboot.htm

<!-- vi: set tw=78 et sw=4 ts=4 : -->
