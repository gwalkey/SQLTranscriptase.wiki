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
* Load and Verify the DLL Version with <br>
**Add-Type -Path 'C:\Program Files\PackageManagement\NuGet\Packages\Microsoft.SqlServer.SqlManagementObjects.160.2004021.0\lib\net462\Microsoft.SqlServer.Smo.dll'**
* You cant use the generic **Add-Type -AssemblyName “Microsoft.SqlServer.Smo”** anymore , because it will load an
older version of the DLLs, or a version from the GAC. 
* NuGet does not install these into the GAC
* Version 1.60 has a dependency on .NET 4.62 or .NET Standard 2.0, so you also need to install those runtimes first
* See Nuget Versions with: Find-Package -Name "Microsoft.SqlServer.SqlManagementObjects" -AllVersions -Source "https://www.nuget.org/api/v2"
* See your installed versions with: get-package | where-object {$_.name -match 'SqlManagementObjects'} |sort version | ogv
Or, you can install the latest SQL Developer or SSMS on your box, as SMO is included these as well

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



