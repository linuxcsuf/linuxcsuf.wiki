## Purpose
People are often confused about what 64-bit means and if their computer "has it".

## Support
The following desktop/laptop processors are x86_64 (64-bit):
* Any AMD CPU since 2003
* Nearly any Intel CPU since 2006
* Any Intel branded Core2, i3, i5, i7

_note:_ exceptions include some Intel Atom series older than 2013

## History
On Windows, you'll often see "x64" which is a bastardized term. The "x86" architecture came from the series of CPU numbers popularized by the "IBM PC". Quite often 32-bit x86 packages will often be compiled for i586 (first Pentium) or i686 (up to Pentium III, M, Core1). Debian incorrectly labels them as i386 even though they compile for the i586 instruction set.

[See this timeline](https://en.wikipedia.org/wiki/Template:Intel_processor_roadmap)

On Linux, you'll note the 64-bit x86 architecture being referred to as [x86_64](https://en.wikipedia.org/wiki/X86-64) (or x86-64) and sometimes "AMD64"; there is a reason for that. In 2001, Intel released their 64-bit [IA-64](https://en.wikipedia.org/wiki/IA-64) "Itanium" CPUs, which lacked backwards compatibility with the ubiquitous x86 architecture, namely 32-bit applications were not supported on a hardware level. There was a huge backlash, particularly from the Windows community, so when AMD came along with their version that had support for 64-bit **and** 32-bit (and 16-bit), Intel was forced to make a deal with AMD to license their technology.

Finally, there was [x32](https://en.wikipedia.org/wiki/X32_ABI), which is a compile-time software hack, that uses 32-bit pointers rather than 64-bit pointers to reduce the memory footprint of programs.

***

_note:_ this page does not cover ARM, MIPS, PPC or other architectures