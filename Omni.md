# Omni

<img align="left" width="170" height="150" src="images/omni-pic.png">

Omni is a GENI command line tool for reserving resources at GENI
[aggregate managers](http://groups.geni.net/geni/wiki/GENIGlossary#Aggregate)
via the
[GENI AM API](http://groups.geni.net/geni/wiki/GeniApi)
using user accounts issued by a GENI clearinghouse.

An _aggregate manager_ is a software server that provides resources to clients based
on the GENI aggregate manager API. A _clearinghouse_ provides users with GENI accounts
(credentials). The Omni client communicates with a user's clearinghouse to create
slices, enumerate available GENI aggregates, and access user and slice credentials
which Omni uses when reserving resources from the available aggregates.

## Getting Omni

The Omni client is distributed either as part of the [GENI Tools](https://github.com/GENI-NSF/geni-tools)
software package or alone as Mac or Windows binaries.

The current version of Omni is **2.10**. Older versions are available on the
[releases](https://github.com/GENI-NSF/geni-tools/releases) page or via git.

To use Omni:

1. Download the software in the appropriate form:
   * [Download the source](https://github.com/GENI-NSF/geni-tools/archive/v2.10.tar.gz)
     (for use on Linux/Unix systems)
   * [Download binaries for Windows](https://github.com/GENI-NSF/geni-tools/releases/download/v2.10/omniTools-2.10-win-setup.exe)
   * [Download binaries for MacOS](https://github.com/GENI-NSF/geni-tools/releases/download/v2.10/omniTools-2.10-mac.dmg)
2. Install the software
   * [Install from source](https://github.com/GENI-NSF/geni-tools/wiki/QuickStart)
   * [Install the Windows binaries](https://github.com/GENI-NSF/geni-tools/wiki/Windows)
   * [Install the Mac binaries](https://github.com/GENI-NSF/geni-tools/wiki/MacOS)
3. [Configure omni](https://github.com/GENI-NSF/geni-tools/wiki/Omni-Configuration-Automatically)

## Omni Documentation]

* [Omni Overview](https://github.com/GENI-NSF/geni-tools/blob/master/README-omni.txt) provides a
  complete list of instructions, commands, and options for using Omni.
* [How to Specify Aggregates In Omni](https://github.com/GENI-NSF/geni-tools/wiki/How-To-Specify-Aggregates)
* [How to Specify RSpecs In Omni](https://github.com/GENI-NSF/geni-tools/wiki/How-To-Specify-RSpecs)
* [How to Leverage the CH API and Portal accounts in Omni](https://github.com/GENI-NSF/geni-tools/wiki/Use-Clearinghouse-APIs)

## Tutorials

* [Hello Omni](http://groups.geni.net/geni/wiki/GENIExperimenter/Tutorials/HelloOmni) is
  a simple introductory tutorial about using Omni. It will help you setup your environment
  and run a simple GENI experiment that will walk you through most of the Omni commands.
  This example does not include any OpenFlow aggregates, so if you want to also do a more
  advanced OpenFlow tutorial refer to the next set of tutorials. 

* [Omni workflow](http://groups.geni.net/geni/wiki/HowToUseOmni) is a complete example
  and workflow for using Omni.

    ![Omni Workflow](images/Omni-Workflow.jpg)

## Help using Omni

If you find yourself in need of help, here are some resources for you:

* [Troubleshooting Omni](https://github.com/GENI-NSF/geni-tools/wiki/Omni-Troubleshooting) - solutions
  to common Omni problems 
* Join the [geni-users google group](https://groups.google.com/forum/#!forum/geni-users)
  to share tips and get help.

### Scripting Examples

Omni can be used as a library in custom Python scripts. Here are some simple examples that you can use as references to learn more about scripting with Omni:

* [Omni Scripting With Options](https://github.com/GENI-NSF/geni-tools/wiki/Omni-Scripting-Example-With-Options) - An example script that uses Omni as a library and combines both Omni and its own command line arguments
* [Omni Scripting With Expiration](https://github.com/GENI-NSF/geni-tools/wiki/Omni-Scripting-Example-Showing-Expiration) - A minimal script using Omni as a library that gets slice expiration times for all of an experimenter's slices
