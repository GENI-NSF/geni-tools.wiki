# Configure Omni Automatically
See http://trac.gpolab.bbn.com/gcf/wiki/OmniConfigure/Automatic

[[PageOutline]]

= How to Automatically configure Omni =

== Should I follow these instructions? ==
'''Yes'''. This is the easiest/quickest way to configure Omni. 

However if ...
  * you want to use a !PlanetLab account
  * you want to use multiple GENI accounts (e.g. your account with emulab.net as well as with portal.geni.net).

... you should [wiki:OmniConfigure/Manual manually configure Omni]. 

== Omni configure script ==

`omni-configure` is a script that will automatically create the configuration file that Omni requires to run. 
The script is intended for new users that want a standard configuration for using Omni. If you are curious, look here for a [wiki:OmniConfigure/FileStructure detailed explanation of the configuration file structure].

If you run into any problems following these steps please send an email to [mailto:gcf-dev@geni.net] with the OS version you are trying this on. 

In these instructions the default options are used. Use `omni-configure -h` to see how to customize the parameters if you need to. 

=== Users with a ProtoGENI Account ===

If you have a ProtoGENI Account (e.g. through www.emulab.net or www.uky.emulab.net) please follow [wiki:OmniConfigure/AutomaticProtoGENI these instructions]

== 1. Download necessary information ==
{{{
#!html
<table  border="0" cellpadding="3" cellspacing="0">
<td>
        <ul>
          <li>Login to the <a href="http://portal.geni.net"> GENI Portal </a> </li>
           <li> Click on `Profile` from the drop-down list that appears when you hover above your username on the top right of the page. </li>
           <img src="http://trac.gpolab.bbn.com/gcf/raw-attachment/wiki/OmniConfigure/Automatic/Profile-cropped.png" width="400" /> 
           <li> Click on the `Configure omni` tab.</li>
           <img src="http://trac.gpolab.bbn.com/gcf/raw-attachment/wiki/OmniConfigure/Automatic/ConfigureOmniTab.png" width="400" /> 
           <li> Click on the `Download your omni data` button under step 2. </li>
           <img src="http://trac.gpolab.bbn.com/gcf/raw-attachment/wiki/OmniConfigure/Automatic/DownloadOmniDataButton.jpg" width="400" />
           <li> If this is the first time you try to access your GENI certificate you will have to generate one. Click on the `generate a certificate` link.</li>
           <img src="http://trac.gpolab.bbn.com/gcf/raw-attachment/wiki/OmniConfigure/Automatic/GenerateCertLink.jpg" width="400" />
           <li> Unless you really understand how SSL certificates work, choose the simple option. Click on the `Generate Combined Certificate and Key File` button and then click on `Close`.  You do not have to download your certificate and key. </li>
           <img src="http://trac.gpolab.bbn.com/gcf/raw-attachment/wiki/OmniConfigure/Automatic/DownloadCertAndKey.jpg" width="350"/> 
           <li> You will be taken back to the download page with the warning.  Reload the page to enable the download button.  If you are a member of more than one project, select which project you would like to be the default one for running experiments in GENI. You can always change the project that is used by the `-r` command line option of Omni. </li>
           <img src="http://trac.gpolab.bbn.com/gcf/raw-attachment/wiki/OmniConfigure/Automatic/SimpleOption.jpg" width="350"/> 
           <li>   Then click on `Download your omni data`.</li> 
        <img src="http://trac.gpolab.bbn.com/gcf/raw-attachment/wiki/OmniConfigure/Automatic/DownloadOmniData.jpg" width="400"/>  
           <li> The bundle will be saved at <code>~/Downloads/omni.bundle</code> 
<!--
              <br> 
              <img src="http://trac.gpolab.bbn.com/gcf/raw-attachment/wiki/Graphics/warning-icon-hi.png" width="30"/> You should never unzip the bundle. If your browser automatically unzips the file please delete the unzipped folder and start over with a new browser. 
-->
           </li>

         <ul>
      </td>
      </tr>
   </table>
}}}
== 2. Run the `omni-configure` script ==
Open a terminal window and type : 
{{{
omni-configure
}}}

or if this is not your first time configuring omni run:

{{{
omni-configure --replace-all
}}}

This step will produce the configuration file that omni needs. 

{{{
#!html
<table id="Table_03" border="0" cellpadding="5" cellspacing="0">
	<tr>
		<td>
			<img src="http://groups.geni.net/geni/attachment/wiki/GENIExperimenter/Tutorials/Graphics/Symbols-Tips-icon.png?format=raw" width="50" height="50" alt="Tip">
               </td>
               <td>
Upgrade to at least <a href="http://trac.gpolab.bbn.com/gcf/wiki/Omni"><code>omni 2.5.3</code></a> before reconfiguring <code>omni</code>.  In addition, to being better behaved, running
<code>    omni-configure --replace-all</code> will act as if you answered "yes" to all questions about replacing files.
               </td>
        </tr>
</table>
}}}



== 3. Test your configuration ==
In a terminal window run:
{{{
omni getversion -a gpo-ig
}}}

Your output should look similar to [attachment:getversion.out this]. 

== Adding multiple users ==
Omni will automatically add all the members of your slice to reserved resources (i.e. all the members of your slice will have an account on reserved computers and will be able to login).

If you want more users to have access to the resources you reserve with Omni, please follow [wiki:OmniConfigure/Manual#B.Configuringmultipleusers these instructions].
