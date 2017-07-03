# Virtual machine advice

There are some tips and tricks that you learn from experience.  This
is a generic compilation of some advice learned from using Oracle
VirtualBox, libvirt, qemu-kvm, VMware Workstation, VMware ESXi, and
Microsoft Hyper-V.

Use this guide with our HOWTO guide
to [Set up a virtual machine](Set-up-a-virtual-machine).

## Thin versus Thick provisioning

Different hypervisors have different terminology (e.g. qemu calls
"thick" "preallocation=full").  However, the concept is generally the
same.

* Thin - The virtual disk is initialized as a tiny file.  As data is
  written to the disk, its size grows.  *The size never shrinks.*
* Thick - The virtual disk occupies its full size on disk.  The disk
  size remains constant.

Generally, thick is better because it prevents you from
over-provisioning disk space, and disk access is allegedly faster.
However, if a snapshot of the disk is taken, then the whole disk
becomes copy-on-write, and it is basically thinly provisioned again.

VMware has two types of thick provisioning: lazy and eager.  Lazy will
reserve a chunk of disk space.  Eager will reserve a chunk of disk
space and zero it out.  Use lazy mode when possible to save time.

QEMU disks have a third mode of allocation.  The disk images could be
sparse files.  Both the raw and QCOW2 formats support sparse mode.

A sparse file is a file that has a fixed size, but its blocks are
dynamically allocated as data is written to it.  So, a sparse disk
image will have a very large size (e.g. 4 GiB) when viewed with `ls`.
However, it will have a very small size (e.g. 400 MiB) when viewed
with `du`.  This is because the zero blocks in the file are never
physically allocated on the disk until they are used.

Sparse disk files are similar to thin provisioning in that space is
dynamically allocated.  Like thinly provisioned disk images, sparse
files grow but never shrink.  The only difference is that the task of
growing the disk image is deferred to the filesystem driver.

Care must be taken when copying/moving a sparse file between
filesystems, otherwise the file will be expanded to its full size.

## Sizing hard disks

It is always easier to grow a virtual disk rather than shrink it.
This is because growing a virtual disk simply appends zeros to its
end.  Some hypervisors (e.g. VMware) can even do this while the VM is
running.  After that, simply expand your filesystem by adjusting the
partition table.  Some filesystems (e.g. XFS) can be expanded while
they are mounted.  (See `xfs_growfs(8)`.)

However, shrinking a hard disk truncates blocks off of its end.  So,
the filesystem must be shrunk first, then the partition table
adjusted.  Then, you must quite literally measure twice and cut the
disk once.  Any mistake could be fatal to the contents of the disk.

## Partitioning

Partitioning goes hand in hand with the unique way that virtual disks
can be easily grown (but not shrunk).

Some distributions will allow you to customize the partitioning scheme
very easily (e.g. Slackware).  In an ideal scenario, try this:

* 1st disk: data disk (root partition)
* 2nd disk: swap space

If you want a separate home partition, add another disk and give it a
single partition for `/home`.  Do the same for any other filesystems
that you want to separate from the root partition (with possible
exception of `/boot`).

This way, any filesystem is easy to resize without the added
requirement of moving other filesystems around.

Side note: always use a swap space.  Swap space will make the
oom_killer less deadly (among other reasons).

However, this is an ideal configuration.  Some installers are not very
flexible.  Also, some hypervisors barf when given too many disks
(e.g. 1st generation Hyper-V VMs can only have up to two disks).  In
this case, you will need to double-up.

Here is a simple configuration that can fit on one disk:

* 1st disk
	* (optional) /boot
	* / (root partition)
	* swap parition

Boot partition is optional.  Some setups recommend it; some don't.

Always put the swap partition last.  This makes it easy to resize
anything you might want to:

* To resize the root partition: destroy the swap, grow the disk image,
  grow the root partition, and then create a new swap partition at the
  end.  Update `/etc/fstab` accordingly.  (Swaps contain no valuable
  data and are therefore easy to reinitialize.)
* To resize the swap partition, expand the disk image and then create
  a new (larger) swap partition.  Update `/etc/fstab` accordingly.

## Running multiple hypervisors

If hardware accelerated virtualization is used, then generally only
one hypervisor can run simultaneously.

## Clock synchronization

**Always use NTP.**  End of story.

NTP is very good at keeping a clock running continuously in step with
another clock.  If there is a situation where NTP panics due to large
time discrepancies, you can adjust the "panic threshold" by inserting
something like the following into `/etc/ntp.conf`.  (This only applies
to ntpd, not chrony or systemd-timesyncd.)

	tinker panic 2400

The value given is a number of seconds.  If the time difference
between the local clock and network time exceeds the panic value, then
ntpd will quit.  The default is 600 seconds.  Setting panic to 0 will
cause ntpd to never panic.

There is one rare case involving older VMware software where NTP is
not recommended.  This is where all the bad advice to avoid NTP came
from.  Ignore this bad advice.  It is obsolete.

Hyper-V is another curious case.  Hyper-V always initializes the
"hardware clock" of a VM to the host's local time.  This means that
either Windows must be set to UTC or the VM must be set to use local
time for its hardware clock.  Also, the VM's "hardware clock" on
Hyper-V is extremely imprecise.  *Use NTP.*  (TODO: need links)
