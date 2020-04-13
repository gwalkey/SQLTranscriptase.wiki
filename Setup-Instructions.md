Unzip into a folder of your choice<br>
Start a Powershell Console in that folder and run the master script **00_RunAllScripts.ps1**<br>
Passing in optional SQL Server [instance], [username], [password] parameters<br>
(The scripts default to [locahost])<br>
Each Script will create a sub-folder with the contents of the scripting action

<h3>Dependencies</h3>
Creating SQL Server Documentation using Powershell

Setup NuGet Package Provider
1) Nuget
In an Elevated Powershell session, type:
Register-PackageSource -Name Nuget -Location "http://www.nuget.org/api/v2" –ProviderName Nuget -Trusted
Install-PackageProvider NuGet

1a) Install DacFx DLLs
In an Elevated Powershell session, type:
Install-Package Microsoft.SqlServer.DacFx.x64

1b) Install SMO Dlls
In an Elevated Powershell session, type:
Install-Package Microsoft.SqlServer.SqlManagementObjects -skipdependencies

Load and Verify the installed DLL Versions exist and can be loaded:
Add-Type -Path 'C:\Program Files\PackageManagement\NuGet\Packages\Microsoft.SqlServer.SqlManagementObjects.160.2004021.0\lib\net462\Microsoft.SqlServer.Smo.dll'
Add-Type -Path 'C:\Program Files\PackageManagement\NuGet\Packages\Microsoft.SqlServer.DacFx.x86.150.4573.2\lib\net46\Microsoft.SqlServer.Dac.dll'

List Available Nuget Package Versions with: 
Find-Package -Name "Microsoft.SqlServer.SqlManagementObjects" -Source "https://www.nuget.org/api/v2"
Find-Package -Name "Microsoft.SqlServer.DacFx.x64" -Source "https://www.nuget.org/api/v2"

See your installed versions with: 
get-package | where-object {$_.name -match 'SqlManagementObjects'} |sort version
get-package | where-object {$_.name -match 'DacFx'} |sort version

Active Directory:
If you want to resolve AD Group Members, you will need the RSAT (AD) Powershell Module.

RSAT for Windows 7:
https://www.microsoft.com/en-us/download/details.aspx?id=7887

RSAT for Windows 8.0
https://www.microsoft.com/en-us/download/details.aspx?id=28972

RSAT for Windows 8.1
https://www.microsoft.com/en-us/download/details.aspx?id=39296

RSAT for Windows 10
Installing Windows 10 RSAT is more complicated:
There is a separate download for each Windows 10 Build
After the October 2018 Build, RSAT became a "Feature On Demand"
Also, you will need to reinstall RSAT after a major Windows 10 Build upgrade!