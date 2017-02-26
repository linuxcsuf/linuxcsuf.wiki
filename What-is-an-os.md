An operating system (OS) is software that makes your machine usable.

* It talks to the hardware
* It provides a method to load and run other userspace software.
* It provides services to userspace software, the most important of which is a
  file system.

## Kernel

The kernel is the gut of the operating system.  It is the first program that
loads during boot.

The kernel is the software that talks to the hardware.  Specifically, device
drivers talk to hardware.

The kernel provides services to applications in the form of syscalls.  For
instance, if an application wants to write to a file, then it makes a syscall
to the kernel to ask it for a file handle.

The kernel also handles context switching (aka multiprocessing).  There are
several ways to do this, but it generally comes down to interleaving between
many processes at once.

* Non-preemptive - Each process tells the kernel when it may context switch
  between processes.  MacOS (before OS X) and older versions of Windows used
  non-preemptive scheduling.  There is one big problem with this method: a
  process can hold execution however long it wants.
* Preemptive - The kernel sets a hardware timer interrupt to some time, loads
  a process, and then runs it.  If the process does not finish before the
  timer goes off, then it is suspended, the timer is reset, and another
  process is loaded.  This is the method that Linux/Unix uses.

## Userspace

Software that is not part of the kernel is said to be userspace.  Userspace
programs do useful stuff.

* On a Linux system, the most critical userspace utilities are GNU coreutils
  or busybox.
* On BSD systems, the userspace utilities and kernel are developed as part of
  the same project.

The kernel provides a mechanism to run userspace programs at will.  Nowadays,
multiple programs can be run at once.  The kernel manages the lifecycle of
each userspace process.

## Init system

## Desktop
