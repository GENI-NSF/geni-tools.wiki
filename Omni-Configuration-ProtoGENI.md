[[PageOutline]]

These instructions of for Omni users that have a ProtoGENI account. If you have a:
  * portal account, please follow [wiki:OmniConfigure/Automatic these instructions]
  * !PlanetLab account, please configure omni [wiki:OmniConfigure/Manual manually]

== 1. Download your SSL Cert ==
{{{
#!html
<table  border="0" cellpadding="3" cellspacing="0">
  
    <tr>
      <td>
        <ul>
          <li>Login to the ProtoGENI Authority, where you got your account from; e.g. <a href="http://www.emulab.net">http://www.emulab.net</a> or, <a href="https://authority.ilabt.iminds.be"> https://authority.ilabt.iminds.be/</a> or <a href="https://www.uky.emulab.net/"> https://www.uky.emulab.net/</a>. </li>
           <li> OPTIONAL: Click on the `Generate an SSL cert` link on the left of your screen. Make sure you remember the passphrase you use here.  If you have specified the GENI SSL Passphrase during the account creation, you can skip this step </li>
        <!-- <img src="http://trac.gpolab.bbn.com/gcf/raw-attachment/wiki/OmniConfigure/Automatic/generate_cert.png" width="152" height="152" alt="Generate Certificate"/>  -->
           <li> Click on the `Download cert` link on the left of your screen. Click on that and select the option about downloading as a pem file. <br/>
        Save this page under ~/.ssl/geni_cert_pg.pem. You will need to type the path, instead of navigating to the folder. </li>
        <!-- <img src="http://trac.gpolab.bbn.com/gcf/raw-attachment/wiki/OmniConfigure/Automatic/browser_save.png" width="100"/>   <img src="http://trac.gpolab.bbn.com/gcf/raw-attachment/wiki/OmniConfigure/Automatic/save_cert.png" width="300"/> -->
         <ul>
      </td>


      </tr>
   </table>
}}}
== 2. Run the `omni-configure` script ==
{{{
#!html
<table  border="0" cellpadding="3" cellspacing="0">
  
    <tr>
       <td>
     <ul><li>
Open a terminal window and type :<br/> <code>omni-configure -f pg </code> <br/>
You will be asked for your passphrase multiple times. This is the passphrase you used when generating your certificate. 
       </li></ul></td>
     </tr>
   </table>
}}}

This step will produce the configuration file that omni needs. 

== 3. Test your configuration ==
In a terminal window run:
{{{
omni getversion -a ig-gpo
}}}

Your output should look similar to [attachment:wiki:OmniConfigure/Automatic:getversion.out this]. 

== OPTIONAL: Clear the passphrases from your cert and key ==
In the previous `omni` command you had to type your passphrase once. For other `omni` commands you might be asked for your passphrase multiple times and it can become
an unwanted overhead. There is a script that will help you remove the passphrase from you SSL certificate and/or your SSH key that you will use to login to your nodes. 

If you decide to do this run:
   {{{
clear-passphrases 
   }}}
Use the same passphrase as before (last time!). The output to this command should look like [attachment:clear-passphrases.out this].

== Adding multiple users ==
If you want more users to have access to the resources you reserve with Omni, please follow [wiki:OmniConfigure/Manual#B.Configuringmultipleusers these instructions]. 