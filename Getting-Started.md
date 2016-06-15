**Install the module**

The first thing is to install the module from the Powershell Gallery by launching an elevated Powershell prompt and running the following command:

     Install-Module Cloud-App-Security

**Set the MCAS credential to be used to connect to your MCAS tenant**

The next step is to set a credential to be used to connect to MCAS. Once set, this is present for the remainder of your Powershell session. Run the following command:

     Get-CASCredential -TenantUri contoso.portal.cloudappsecurity.com

When prompted for a password, enter the API token that you can get from the web console of MCAS. To get it, login to the MCAS web console, click on the person silhouette in the upper right, then the gear next to your user name, then "API token" on the left.  Once there, click "Generate new token" to generate a token. That token will have the same rights in MCAS as your user account. Use it as the password for Get-CASCredential.