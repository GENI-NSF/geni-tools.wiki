# Omni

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

The Omni client is distributed either as part of the [http://trac.gpolab.bbn.com/gcf/wiki GENI Control Framework] (GCF) software package or alone as a Mac or Windows binaries. [[br]]

The current version of Omni is '''2.10'''. Look [#OlderVersions here] for older versions. 

To use Omni:

<ol>
 <li> Download the software in the appropriate form:
    <ul>
         <li><a href="http://software.geni.net/local-sw/download&software=gcf-2.10.tar.gz" target="_blank">Download the source</a> (for use on Linux/Unix system) </li>
         <li> <a href="http://software.geni.net/local-sw/download&software=omniTools-2.10-win-setup.exe" target="_blank">Download binaries for Windows</a></li>
         <li><a href="http://software.geni.net/local-sw/download&software=omniTools-2.10-mac.dmg" target="_blank">Download binaries for Mac OS</a></li>
         <li>Or get <a href="http://trac.gpolab.bbn.com/gcf/wiki/GettingGcf">older versions</a>.</li>
     </ul>
   </li>
 <li> Install the software 
     <ul>
         <li><a href="http://trac.gpolab.bbn.com/gcf/wiki/QuickStart">Install from source</a></li>
         <li><a href="http://trac.gpolab.bbn.com/gcf/wiki/MacOS">Install the Mac binaries</a></li> 
         <li><a href="http://trac.gpolab.bbn.com/gcf/wiki/Windows">Install the Windows binaries</a></li>
     </ul>
 </li>
 <li> <a href="http://trac.gpolab.bbn.com/gcf/wiki/OmniConfigure/Automatic">Configure omni</a> </li>
</ol>

## Omni Documentation
 * [OmniOverview OmniOverview] provides a complete list of instructions, commands, and options for using Omni.
 * [wiki:HowTo/SpecifyAggregatesInOmni How to Specify Aggregates In Omni]
 * [wiki:HowTo/SpecifyRSpecsInOmni How to Specify RSpecs In Omni]
 * [wiki:HowTo/UseCHAPIInOmni How to Leverage the CH API and Portal accounts in Omni]

## Tutorials

 * [http://groups.geni.net/geni/wiki/GENIExperimenter/Tutorials/HelloOmni Hello Omni] is  a simple introductory tutorial about using Omni. It will help you setup your environment and run a simple GENI experiment that will walk you through most of the Omni commands. This example does not include any !OpenFlow aggregates, so if you want to also do a more advanced !OpenFlow tutorial refer to the next set of tutorials. 

 * [http://groups.geni.net/geni/wiki/HowToUseOmni Omni workflow]  is a complete example and workflow for using Omni.
                                [[Image(Omni-Workflow.jpg, 35%)]] 

## Help using Omni

If you find yourself in need of help, here are some resources for you:

 * OmniTroubleShoot  - solutions to common Omni problems 
 * [https://groups.google.com/forum/#!forum/geni-users Subscribe] to the geni-users mailing list to share tips and get help. Archives of the list are available here: https://groups.google.com/forum/#!forum/geni-users


### Scripting Examples
Omni can be used as a library in custom Python scripts. Here are some simple examples that you can use as references to learn more about scripting with Omni:
 * OmniScriptingWithOptions - An example script that uses Omni as a library and combines both Omni and its own command line arguments
 * OmniScriptingExpiration - A minimal script using Omni as a library that gets slice expiration times for all of an experimenter's slices
