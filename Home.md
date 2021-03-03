# Welcome to the geni-tools wiki

NOTE: Installation packages for Mac/Windows/Linux are no longer being built. Please use the instructions for building from source

The geni-tools project provides a reference implementation of the
[GENI Aggregate Manager API](http://groups.geni.net/geni/wiki/GeniApi). It consists of:

* [omni](https://github.com/GENI-NSF/geni-tools/wiki/Omni) - A command line client for
  reserving GENI resources via the GENI Aggregate Manager API  
* `gcf-am` - A reference implementation of a GENI Aggregate Manager
* `gcf-ch` - A reference implementation of a GENI Clearinghouse

## Getting Started

1. Download the software in the appropriate form:
   * [Download the source](https://github.com/GENI-NSF/geni-tools/archive/v2.11.tar.gz)
     (for use on Linux/Unix systems)
   * DEPRECATED: [Download binaries for Windows](https://github.com/GENI-NSF/geni-tools/releases/download/v2.10/omniTools-2.10-win-setup.exe)
   * DEPRECATED: [Download binaries for MacOS](https://github.com/GENI-NSF/geni-tools/releases/download/v2.10/omniTools-2.10-mac.dmg)
2. Install the software
   * [Install from source](https://github.com/GENI-NSF/geni-tools/wiki/QuickStart)
   * DEPRECATED:[Install the Windows binaries](https://github.com/GENI-NSF/geni-tools/wiki/Windows)
   * DEPRECATED:[Install the Mac binaries](https://github.com/GENI-NSF/geni-tools/wiki/MacOS)
3. Configure the software using one or both of the following:
   * [Configure omni](https://github.com/GENI-NSF/geni-tools/wiki/Omni-Configuration-Automatically): 
     For experimenters that want to use the command line tool to reserve resources in GENI.
   * [Configure gcf](https://github.com/GENI-NSF/geni-tools/wiki/GCF-Quick-Start): For developers
     that want to test with or build on top of the reference aggregate and clearinghouse. To
     actually test gcf you probably also need to
     [configure omni](https://github.com/GENI-NSF/geni-tools/wiki/Omni-Configuration-Automatically).

## Upgrading

* DEPRECATED:To upgrade Windows binaries,
  [uninstall](https://github.com/GENI-NSF/geni-tools/wiki/Windows#uninstall)
  the existing version and then
  [install](https://github.com/GENI-NSF/geni-tools/wiki/Windows) the new version.
* DEPRECATED:To upgrade Mac binaries,
  [uninstall](https://github.com/GENI-NSF/geni-tools/wiki/MacOS#uninstall)
  the existing version and then
  [install](https://github.com/GENI-NSF/geni-tools/wiki/MacOS) the new version.
* For UNIX, follow the [upgrade instructions](https://github.com/GENI-NSF/geni-tools/wiki/QuickStart#upgrade).

## Reference Documentation

* [Overview of Omni](https://github.com/GENI-NSF/geni-tools/wiki/Omni).
  This includes installation instructions, tutorials and 
  [detailed documentation for Omni](https://github.com/GENI-NSF/geni-tools/blob/master/README-omni.txt).
* [Common errors using Omni](https://github.com/GENI-NSF/geni-tools/wiki/Omni-Troubleshooting)
* Using Omni to run [acceptance tests that verify AM API compliance](https://github.com/GENI-NSF/geni-tools/wiki/AM-API-Acceptance-Tests)

## Getting Help

* Omni users should join the [geni-users google group](https://groups.google.com/forum/#!forum/geni-users)
  to be notified of updates to omni and to get help with omni problems. 
* For help with other geni-tools programs, developers should join the
  [gcf-developers google group](https://groups.google.com/forum/#!forum/gcf-developers)
