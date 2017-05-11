# Welcome to the geni-tools wiki

The geni-tools project provides a reference implementation of the
[GENI Aggregate Manager API](http://groups.geni.net/geni/wiki/GeniApi). It consists of:

* [omni](https://github.com/GENI-NSF/geni-tools/wiki/Omni) - A command line client for
  reserving GENI resources via the GENI Aggregate Manager API  
* `gcf-am` - A reference implementation of a GENI Aggregate Manager
* `gcf-ch` - A reference implementation of a GENI Clearinghouse

## Getting Started

1. Download the software in the appropriate form:
   * [Download the source](https://github.com/GENI-NSF/geni-tools/archive/v2.10.tar.gz)
     (for use on Linux/Unix systems)
   * [Download binaries for Windows](https://github.com/GENI-NSF/geni-tools/releases/download/v2.10/omniTools-2.10-win-setup.exe)
   * [Download binaries for MacOS](https://github.com/GENI-NSF/geni-tools/releases/download/v2.10/omniTools-2.10-mac.dmg)
2. Install the software
   * [Install from source](https://github.com/GENI-NSF/geni-tools/wiki/QuickStart)
   * [Install the Windows binaries](https://github.com/GENI-NSF/geni-tools/wiki/Windows)
   * [Install the Mac binaries](https://github.com/GENI-NSF/geni-tools/wiki/MacOS)
3. Configure the software using one or both of the following:
   * [Configure omni](https://github.com/GENI-NSF/geni-tools/wiki/Omni-Configuration-Automatically): 
     For experimenters that want to use the command line tool to reserve resources in GENI.
   * [Configure gcf](https://github.com/GENI-NSF/geni-tools/wiki/GCF-Quick-Start): For developers
     that want to test with or build on top of the reference aggregate and clearinghouse. To
     actually test gcf you probably also need to
     [configure omni](https://github.com/GENI-NSF/geni-tools/wiki/Omni-Configuration-Automatically).

## Upgrading

* To upgrade Windows binaries, [wiki:Windows#Uninstall uninstall] the existing version and then [wiki:Windows install] the new version.
* To upgrade Mac binaries, [wiki:MacOS#Uninstall uninstall] the existing version and then [wiki:MacOS install] the new version.
* For UNIX, follow the [wiki:QuickStart#Upgrade upgrade] instructions.

## Reference Documentation

* [wiki:Omni Overview of Omni]. This includes installation instructions, tutorials and [wiki:OmniOverview detailed documentation for Omni].
* [wiki:OmniTroubleShoot Common errors using Omni]
* Using Omni to run [wiki:AmApiAcceptanceTests acceptance tests that verify AM API compliance]

## Getting Help

* Omni users should [https://groups.google.com/forum/#!forum/geni-users subscribe] to geni-users@googlegroups.com to be notified of updates to omni and to get help with omni problems. 
* For help with gcf send email to gcf-developers@googlegroups.com or [https://groups.google.com/forum/#!forum/gcf-developers subscribe].  
