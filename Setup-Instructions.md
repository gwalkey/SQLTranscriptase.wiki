Unzip into a folder of your choice<br>
Start a Powershell Console in that folder and run the master script **00_RunAllScripts.ps1**<br>
Passing in optional SQL Server [instance], [username], [password] parameters<br>
(The scripts default to [locahost])<br>
Each Script will create a sub-folder with the contents of the scripting action

<h3>Dependencies</h3>

**DacFx Framework:**<br>
Docs<br>
https://docs.microsoft.com/en-us/sql/tools/sqlpackage-download?view=sql-server-ver15<br>
Direct Download:<br>
https://go.microsoft.com/fwlink/?linkid=2113703<br>
Changelog<br>
https://docs.microsoft.com/en-us/sql/tools/release-notes-sqlpackage?view=sql-server-ver15<br>

**SMO:**<br>
MS has changed the deployment of SQL SMO to a NuGet package<br>
https://docs.microsoft.com/en-us/sql/relational-databases/server-management-objects-smo/installing-smo?view=sql-server-ver15<br>
* In an elevated Powershell session
* Install-Package Microsoft.SqlServer.SqlManagementObjects -skipdependencies
* Load and Verify the DLL Version with 
* Now you can Add-Type the assemblies from this folder for Windows Powershell 5.1:<br>
C:\Program Files\PackageManagement\NuGet\Packages\Microsoft.SqlServer.SqlManagementObjects.150.18208.0\lib\net45
* You cant use the generic Add-Type -AssemblyName “Microsoft.SqlServer.Smo” anymore , because it will load an<br>
older version, or a versaion from the GAC. NuGet doesn not install this into the GAC

Or, you can install the latest SQL Developer or SSMS on your box, as SMO is included there as well

**Active Directory**<br>
If you want to resolve Login Group Members, you will need the RSAT (AD) Powershell Module.<br>
Note RSAT only works in Windows Powershell 5.1<br>
There is NO Active Directory module for Powershell 6/7<br>
When it comes out, Powershell 6/7 will become useful

**RSAT for Windows 7:**<br>
https://www.microsoft.com/en-us/download/details.aspx?id=7887

**RSAT for Windows 8.0**<br>
https://www.microsoft.com/en-us/download/details.aspx?id=28972

**RSAT for Windows 8.1**<br>
https://www.microsoft.com/en-us/download/details.aspx?id=39296

**RSAT for Windows 10**<br>
Windows 10 RSAT is more complicated:<br>
There is a separate download for each Windows 10 Build<br>
After the October 2018 Build, RSAT is a "Feature On Demand" install<br>
You will need to reinstall RSAT after a major Windows 10 Build upgrade! 



