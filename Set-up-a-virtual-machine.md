A _virtual machine_ (VM) is a software-based implementation of a computer's hardware. A common use case for virtual machines is to run one operating system (the guest) within another one (the host).

## Pros

* Easier to set up, compared with dual-booting
* You can use Linux and your host OS simultaneously (alternatively, you can use a Linux host and run Windows in a VM)
* VMs run in a sandbox, so it's difficult for malware in the guest to infect the host or other guests
* Most VMs use dynamically-allocated storage, which consumes less disk space compared to native partitioning
* Snapshots can be used to backup and restore the state of the VM (e.g. to recover from damage caused by malware)

## Cons

* Requires sufficient memory (at least 4 GB recommended for a Windows host)
* Hardware virtualization support (AMD-V or Intel VT-x) is strongly recommended
* Transferring files in and out of the VM can be tricky
* Slight performance losses

Any recent (e.g. 2010 or newer) x86-64 PC will likely satisfy the criteria for memory and hardware virtualization.

## Enable hardware virtualization

The following steps are based on Windows 8/10 and UEFI:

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
11. **Select** the _Configuration_ or _Advanced_ tab (use arrow keys to navigate)
12. **Select** _Virtualization Technology_ and enable it (with space key or mouse)
13. Exit and Save (usually **F10**)

Alternatively, and for older BIOS-based PCs, there is a button combination to hold on reboot to get into the firmware settings; however, it varies per device.

## Download a hypervisor and distro

There are several free and paid software packages for virtualization, but [Oracle VM VirtualBox](https://www.virtualbox.org/) is recommended as it is free, (mostly) open-source, and cross-platform. Follow the instructions to download and install VirtualBox for your host OS. If you are using a Professional version of Windows and want to run a 64-bit VM in VirtualBox, [make sure Hyper-V is **disabled**](http://www.howtogeek.com/76532/how-to-install-or-enable-hyper-v-virtualization-in-windows-8/).

If you don't already have a Linux distribution downloaded, this is a good time to do so. A list of popular distros can be found [here](http://distrowatch.com/). Make sure the file you download is a .iso file.

## Create the VM
1. **Open** VirtualBox (if it isn't already open), and **click** _New_.
2. Type in a name for the VM. VirtualBox tries to select the OS type and version based on the name, but you may have to use the dropdown menus to set it manually. (The choices here help initialize some recommended settings.)  **Click** _Next_.
3. Use the slider to set the memory usage for the VM. (Most Linux distros can run just fine with 1 GB of RAM or less; Windows needs at least 2 GB.) **Click** _Next_.
4. Make sure _Create a virtual hard disk now_ is selected, then **click** _Create_.
5. Make sure _VDI (VirtualBox Disk Image)_ is selected (you can select something else if you know what you're doing), then **click** Next.
6. If you're asked whether to use _Dynamically allocated_ storage, make sure it is selected, then **click** _Next_.
7. Use the slider to set the maximum storage capacity for the VM. (The default value is usually fine.) **Click** _Create_.

## Boot and install Linux
1. In the VirtualBox interface, make sure the VM you created is selected, then **click** _Start_.
2. The first time you start the VM, VirtualBox will ask you to select a disk image to boot from.
   1. **Click** the folder-and-arrow icon, then find the .iso file you downloaded.
   2. **Click** _Open_, then **click** _Start_.
4. Follow the standard instructions for using/installing your distro.

## Tips and tricks

Would you like to wrangle virtual machines to make them work for you?
Check out the [Virtual machine advice](Virtual-machine-advice) page.

