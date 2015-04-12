# Development Environment configuration

## Sources download

### Command-line Subversion

  * Checkout sources from the SVN repository (https://data-14.googlecode.com/svn/trunk/)

### Eclipse project

  * Install CDT, Subclipse and Mylyn
  * Import a SVN project from the location https://data-14.googlecode.com/svn/ (select the version you want, usually "trunk") as a new C project named "data-14".
> > In the "Select Confiurations" section go to the "Advanced settings..." and configure the "C/C++ Build".
  * **TODO**


## Software build

### Linux

  * **TODO**

  * **NOTE**: If the kernel module is not able to find redirfs modules version information, just copy Module.symvers from its directory to the filter directory: it will be merged on next compilation.

### Windows

  * To compile the Windows module, download the [Windows Driver Kit (WDK)](http://www.microsoft.com/whdc/DevTools/WDK/WDKpkg.mspx) or use a previuos [Installable File System (IFS) Kit](http://www.microsoft.com/whdc/DevTools/IFSKit/default.mspx) CD.

  * The dispatcher needs the [Windows Platform SDK](http://msdn2.microsoft.com/en-us/windowsserver/bb980924.aspx) that includes the [Debugging Tools](http://www.microsoft.com/whdc/resources/downloads.mspx) (so you need to download the [kernel symbols](http://www.microsoft.com/whdc/devtools/debugging/symbolpkg.mspx) only). The latest covers [Windows Server 2008](http://www.microsoft.com/downloads/details.aspx?FamilyId=F26B1AA4-741A-433A-9BE5-FA919850BDBF).

  * **TODO**

## Virtual machine setup

### Linux

  * Operating System setup and debugging with [KVM](KVM.md)

### Windows

  * **TODO**: Use it with Qemu or other virtualization software (two serial consoles, one for the kernel debugger the other for the console).
  * **I still can't understand how to make this work!** - Download [Windows XP Embedded](http://msdn2.microsoft.com/en-us/embedded/aa731409.aspx) trial edition and build a 120-day Windows installation with no GUI and serial console.