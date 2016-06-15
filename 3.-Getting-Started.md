**Install the module**

The first thing is to install the module from the Powershell Gallery by launching an elevated Powershell prompt and running the following command:

     Install-Module Cloud-App-Security

**Set the MCAS credential for your MCAS tenant**

The next step is to set a credential to be used to connect to MCAS. (Once the module is installed, you do not to use an elevated Powershell prompt.) To set the credential for MCAS for your Powershell session, run the following command:

     Get-CASCredential -TenantUri contoso.portal.cloudappsecurity.com

When prompted for a password, enter the API token that you can get from the web console of MCAS. To get it, login to the MCAS web console, click on the person silhouette in the upper right, then the gear next to your user name, then "API token" on the left.  Once there, click "Generate new token" to generate a token. That token will have the same rights in MCAS as your user account. Use it as the password for Get-CASCredential. To validate that the credential is present in your session, run:

     $CASCredential

If you see output like the following, then the credential is present in your session. (Note that the credential is not authenticated until you attempt to use another cmdlet to interact with MCAS.

     UserName                                                Password
     --------                                                --------
     contoso.portal.cloudappsecurity.com System.Security.SecureString


**Go do some stuff with MCAS**

Now, you can use the remaining module cmdlets to interact with MCAS. A good first interaction, is to view all medium and high severity alerts by running:

     Get-CASAlert -Severity High,Medium

Happy hunting!!!
