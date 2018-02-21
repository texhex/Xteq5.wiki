Xteq5 is designed for extensibility using PowerShell scripts. At the end, all it does is executing normal PowerShell scripts (_*.ps1_) and presenting the result in a (hopefully) user friendly way.

It supports **Assets**, which collect information about the environment/computer and **Tests**, that check if something is as expected or not. Shared code can be stored in standard PowerShell modules. 

To develop your own asset or test, you can use the PowerShell script environment of your choice as the scripts will run fine outside Xteq5. The script is only required to return a hash table with the key `Data` which will be used as the result. 

**Asset executed using PowerShell ISE:**
![ise result][_example1ise] 

**Same script inside the Xteq5 HTML report:**
![report result][_example1report] 

Please use [PowerShell ISE](http://technet.microsoft.com/en-us/library/dd315244.aspx) or [PowerGUI](http://www.powergui.org) to develop your scripts. Notepad.exe and running Xteq5 after each change is only something for people that like pain.

## <a name="concept">Concept</a>

The basic idea behind Xteq5 is that you do not debug each issue manually, but instead create a **Test** (a PowerShell script) to check if a condition is as expected (Test succeeds) or not (Test fails). 

Imagine that your company is required to have _TotalSuperApp_ installed on each PC. Given that you can detect this software by the registry path `HKLM\Software\TotalSuperApp`, you can write a test like this:

```powershell
$Result = @{Data = ""}

 if (test-path HKLM:\SOFTWARE\TotalSuperApp) {
    $Result.Data="OK"
 } else {
    $Result.Data="Fail"
 }

Write-Output $Result
```

When `HKLM\SOFTWARE\TotalSuperApp` exists, OK is returned so everything is fine. If the registry path does not exist, the test fails (FAIL). 

> **IMPORTANT:** This code is missing a lot of details and is only for illustration. DO NOT use it as a template. 

Instead of trying to remember every issue you might have solved already, you simply create a test to check for this single issue. When another PC is reporting a problem, simply run Xteq5 and all tests will be executed in a few seconds. The report then informs you what is wrong.

If you do this for each major issue you detect, you will have built a library of tests that are executed in seconds and save you hours of manually searching for the issue. This is also useful since some issues interact with each other, so running Xteq5 on a machine with a complete new issue might reveal something that helps you to identify the new issue faster.

Because of this it is also important to understand that the best way to use Xteq5 is to have **one** folder (called _Compilation_ in Xteq5) for all your tests and assets, even if the requirements differ between locations, departments or computers. 

Each test can also return “n/a” (The test does not apply), which indicates that this test does not need (or can) be executed. You can create an Asset (for example “Is HR Department”: True/False) and then access this value from a test and decide if the test should run or not. 

Also please note that an **Asset** is not intend to be used to check for a something that is required. You can of course create an Asset “TotalSuperApp_Version” but if a version of TotalSuperApp is required, create a test that FAILS if the expected version is not installed. 


## <a name="bestpractices">Best Practices Header</a>

Beside that the script must return a hash table, there is no other requirement for a script to be executed successfully within Xteq5.

However, it is recommended that you add this header to your script as it makes things a lot easier:

```PowerShell
#(Your name)
#(Version of script)

#This script requires PowerShell 4.0 or higher 
#requires -version 4.0

#Guard against common code errors
Set-StrictMode -version 2.0

#Terminate script on errors 
$ErrorActionPreference = 'Stop'

```

The first two lines there should contain some data about the author and at least the script version. For example:
```PowerShell
#Author: Rainer Zufall
#v1.0
```

**#requires:** Defined which minimum PowerShell version is required to execute this script. For more details, please see [#requires your scripts](http://blogs.msdn.com/b/powershell/archive/2009/02/06/requires-your-scripts.aspx).

```PowerShell
#This script requires PowerShell 4.0 or higher 
#requires -version 4.0
```

**Set-StrictMode:** Out of the box, PowerShell does not enforce coding rules. For example, if you declare a variable `$tempData="important"` but have a typo when trying to use it (`$zempData`), PowerShell will assume that you want to create a new variable named `$zempData`. 

This can lead to very hard to find errors. Using `Set-StrictMode -version 2.0` prevents this type of errors. For more details, please see [Set-StrictMode Cmdlet](http://technet.microsoft.com/en-us/library/ff730970.aspx).

```PowerShell
#Guard against common code errors
Set-StrictMode -version 2.0
```

**$ErrorActionPreference:** By default, scripts continue to run although an error has happened. This can lead to situations where the result is the exact opposite of what should happen. By using this command a script will be terminated when an error is detected. For more details, please see [How Can I Use $ErrorActionPreference to Control Cmdlet Handling of Errors](http://blogs.technet.com/b/heyscriptingguy/archive/2010/03/08/hey-scripting-guy-march-8-2010.aspx) 

```PowerShell
#Terminate script on errors 
$ErrorActionPreference = 'Stop'
```

Again, none of these commands are necessary and Xteq5 does not enforce them either (because of possible side effects); but it is **strongly recommended** to include them in your scripts.


## <a name="resulthashtable">Result hash table name</a>

All examples use `$Result` as the variable name for the hash table that is returned, but this name is **NOT** required.

```powershell
#The variable name you use is not important, just the fields (.Data etc.) are important
$MyNameIsBond_JamesBond = @{Data = "Some data"; Text = "Asset description"}

#short form of: write-output $MyNameIsBond_JamesBond
$MyNameIsBond_JamesBond
```


## <a name="asset">Asset script</a>

An asset retrieves information about the environment (computer, user, software, settings etc.) and display it for the user to review. If data was returned, this data can also be retrieved by a test. All assets need to be saved to the `\assets` sub folder of the compilation folder.  

>**NOTE:** Assets can currently only return STRING, BOOL, INT or VERSION in `Data`. Any other data type will be brutally converted to string. 

Assets support the following states:

* _Does not apply_ (empty `Data` or `Data` contains `n/a`)
* _Successful_ (`Data` is not empty, `$null` or `n/a`)
* If there is an error executing the script, _Fatal_ (Crashed) will be used as the result.

Please keep the following in mind when developing your own asset:

* An asset should return a usable value, or nothing at all (_Does not apply_): 
  * Value found: `$Return.Data = "367.1.2.3"`
  * Nothing found: `$Return.Data = "n/a"`
  * **DO NOT** return non informative data:
     * `$Return.Data = "0.0.0.0"`
* An asset should be named in a positive manner:
  * `$Return.Name = "IsLaptop"`
  * `$Return.Data = $true`
  * **DO NOT** use a negated name as double negation can lead to confusion:
     * `$Return.Name = "IsNotADesktop"`
     * `$Return.Data = $true`
* The name of an asset should make it clear what the assets shows:
  * `$Return.Name = "Graphics Card Type"`
  * **DO NOT** use a name that is only an acronym:
    * `$Return.Name = "GPU"`
* The filename of your asset should be descriptive  
  * `ACME GraphicsCard_Type.ps1`
  * `IsLaptop.ps1`
  * **DO NOT** use a filename that starts with **-** (minus)
    * `-Wrong Free Memory.ps1`   
* Please use the <a href="#best-practices-header">Best Practices Header</a> whenever possible




##<a name="assetexample">Asset examples</a>

Return that this asset does not apply to the system by returning an empty string in `Data`.
```powershell
$Result = @{Data = ""; }
$Result
```

Using `$null` does also work:
```powershell
$Result = @{Data = $null; }
$Result
```

Returning `n/a` can also be used for _Does not apply_ 
```powershell
$Result = @{Data = "n/a"; }
$Result
```


Return the version of PowerShell used:
```powershell
#Create the hash table
$Result = @{Data = ""; }

#Store the PowerShell version in DATA
$Result.Data=$PSVersionTable.PSVersion

#Add the variable as output. This is the same as: write-output $Result
$Result
```

If you want to provide a detailed description what the asset is good for, return a value for `Text`.
```powershell
#Create the hash table
$Result = @{Data = ""; Text = "This text will be displayed in the report as detailed description"; }

#This value will be shown on the report as the result
$Result.Data="Some data"

$Result
```

By default, the file name of the script (without _.ps1_) will be used as the name for the asset. If you want to change this, return a value for `Name`.
```powershell
#Create the hash table
$Result = @{Data = ""; Name = "My custom asset name"; Text = "This text will be displayed in the report as detailed description"; }

$Result.Data="Some data"

$Result
```

The contents of the hash table can be changed at any time. 
```powershell
#Create the hashtable
$Result = @{Data = "Data missing"; Name = "What name"; Text = "I do not care"; }

#Use other values
$Result.Data="Correct data"
$Result.Name="Better name"
$Result.Text="Just an example"

$Result
```




## <a name="tests">Test script</a>

A test checks if a condition is in a wanted state, or not.  _Condition_ means anything you define, from registry values, software availability, directory existence up to the current state of a network adapter. Anything you can access with PowerShell can be used.

All tests need to be saved to the `\tests` sub folder of the compilation folder and can return the following:

Status (Alias) | Meaning
--- | --- 
**Major** (Fail) | A major issue was found
**Minor** | A little irregularity was found
**Inconclusive** | The test did not find enough data to conclude a result
**Success** (OK) | The test found no issues
**Does not apply** (n/a) | The test does not apply 

Please keep the following in mind when developing your own tests:

* A test should check one, and only one, condition:
  * A wrong result from a test can lead to more confusion than having no test at all. Hence, the smaller a test is, the less likely it contains a coding error that could lead to an incorrect result.
 * Always prefer several individual and smaller tests over one big test
 * If you test reports anything else than _Success_ or _Does not apply_, and the name of the test is not unambiguously, return a detailed description in `Text`
* A test should be named in a positive manner:
 * `$Return.Name = "TotalSuperAppInstalled"`
 * `$Return.Data = $true`
  * **DO NOT** use a negated name as double negation can lead to confusion:
     * `$Return.Name = "TotalSuperAppNotInstalled"`
     * `$Return.Data = $false`
* The name of a test should make it clear what is tested
 * `$Return.Name = "Office 2010 Installed"`
 * **DO NOT** use a name that is only understandable by insiders
     * `$Return.Name = "MSOv14 found"`
* The filename of your test should be descriptive  
 * `ACME TotalSuperApp Installed.ps1`
 * `Office 2010 SP1 Installed.ps1`
 * **DO NOT** use a filename that starts with **-** (minus)
    * `-Enough C Space.ps1`    
* If your test checks a list, stop the test as soon as you find one incorrect item:
  * For example, a test that checks the environment variable `%PATH%` for non-existing paths, should stop as soon as an non-existing path is found
 * **DO NOT** try to include all incorrect items as this is confusing for the user
* Please use the <a href="#best-practices-header">Best Practices Header</a> whenever possible



## <a name="testcorreclty">Writing tests correctly</a> 

It is very important to think about the condition you want to check and if the result does really reflect the situation. 

* Imagine a scenario where ACME Corp. uses a software called _TotalSuperApp_. 
* In order to use it correctly, _XEnhancements_ is required to be installed that enhances _TotalSuperApp_: .  
* _XEnhancements_ registes itself in the registry value `HKCU\Software\TotalSuperApp\ExtensionDllPath`, so _TotalSuperApp_ is able to use the DLL
* If the value doesn’t exist, _TotalSuperApp_ is useless for ACME Corp as important functions are missing. 

At first glance, all that is needed is a single test that checks if `HKCU\Software\TotalSuperApp\ExtensionDllPath` exists. But this would leave out three important conditions:

* Although the registry value might exist, it could point to a nonexistent file
* Even if the registry value exists, _TotalSuperApp_ might not be installed at all
* _XEnhancements_ might not be installed at all 
 
To check this correctly, a total of three tests is required:
* _TotalSuperApp_ is installed (return MAJOR if not)
* _XEnhancements_ is installed (return MAJOR if not)
* ExtensionDllPath registry value exists and points to an existing file (return MAJOR if not)

  
## <a name="testexample">Test examples</a>

To indicate that the test _Does not apply_, you can use an empty string, `n/a` or `$null`:  
```powershell
#this all means DoesNotApply
$Result = @{Data = ""; }
$Result = @{Data = "n/a"; }
$Result = @{Data = $null; }
$Result
```

To indicate that the test did not find any issues, use `Success` or `OK`:
```powershell
$Result = @{Data = "Success"; }
$Result = @{Data = "OK"; }
$Result
```

To indicate that a major issue was found, use `Major` or `Fail`:
```powershell
$Result = @{Data = "Major"; }
$Result = @{Data = "Fail"; }
$Result
```

To indicate that a minor, not that important, issue was found, use `Minor`:
```powershell
$Result = @{Data = "Minor"; }
$Result
```

To indicate that your script is missing data to provide a correct result, use `Inconclusive`. Please note that this should only be used when the test is about a condition that is **optional**. If you do not have enough data for a result for a required condition, the better matching result is `Major`. 
```powershell
$Result = @{Data = "Inconclusive"; }
$Result
```
 
>**NOTE:** The capitalization (upper or lowercase) for any of these result does not count. `SUCCESS` is handled the same way as `succESS` or `SuCCeSs`.

If you want to provide a detailed description what the test is good for, return a value for `Text`.

```powershell
$Result = @{Data = "n/a"; Text = "Some explanation"; }

$Result
```

If your script reports either `Major`, `Minor` or `Inconclusive`, Xteq5 will "promote" the value of `Text` to a description what went wrong, because the original text (What the test checks) isn't that important any more.

```powershell
$Result = @{Data = "Major"; Text = "Detailed description why MAJOR is reported"; }

$Result
```

This allows you to provide default data when a test isn't required:

```powershell
 #Default values. 
 $Result = @{Data = "n/a"; Text = "If TotalSuperApp is installed, check if it has the required /Decoration registry path"; }

 if (test-path HKCU:\SOFTWARE\TotalSuperApp) {
    
    #TotalSuperApp is found, start check 
    if (-Not (test-path HKCU:\SOFTWARE\TotalSuperApp\Decoration)) {
       #Value was not found! Return MAJOR
       $Result.Data="Fail"
       
       #Provide a text for the user 
       $Result.Text="Registry path TotalSuperApp\Decoration not found!"

       #Provide the exact path in details
       write-output "Registry path HKCU:\SOFTWARE\TotalSuperApp\Decoration not found"
    }

 } else {
    #TotalSuperApp is not installed, use default values which will result in "DoesNotApply" 
 }   

 $Result
```

By default, the file name of the script (without _.ps1_) will be used as the name for the test. If you want to change this, return a value for `Name`.
```powershell
#Create the hash table
$Result = @{Data = ""; Name = "MyTest"; Text = "Detailed description"; }

$Result.Data="OK"

$Result
```

The contents of the hash table can be changed at any time. 
```powershell
#Create the hashtable
$Result = @{Data = "Major"; Name = "No name"; Text = "I do not care"; }

#Use other values
$Result.Data="OK"
$Result.Name="Better name"
$Result.Text="Just an example"

$Result
```

## <a name="assetvaluesintest">Using asset values from tests</a>

 In case you want to start several tests depending of a given configuration, you can check this in each test separately. However, you can also create one asset and use the result of this asset using the helper function `Get-XQAssetValue` (from module `Xteq5Helpers`, automatically included). 

* First, create an asset that retrieves the data:

```powershell
#set to DoesNotApply by default
$Result = @{Data = "n/a"; Name = "TotalSuperApp_Installed"; Text = "Is TotalSuperApp installed"; }

 if (test-path HKCU:\SOFTWARE\TotalSuperApp) {    
    #TotalSuperApp is found
    $Result.Data=$true
 }   

$Result
```

* Access this value inside a test using `Get-XQAssetValue`:

```powershell

#Default is MAJOR because we expect TotalSuperApp to be installed
$Result = @{ Data = "Major"; Text= "Is TotalSuperApp installed"}  


#Retrieve the value from asset TotalSuperApp_Installed
#Define $false as the default value if this asset is not available or did not return anything 
$valueasset = Get-XQAssetValue "TotalSuperApp_Installed" $false
  
if ($valueasset -eq $true) {    
    $Result.Data="OK";
    $Result.Text="TotalSuperApp is installed, enjoy your trip" 
} else {  
    #Either the asset TotalSuperApp_Installed didn’t find the software,
    #or we are running outside Xteq5
    
    $Result.Data="Major" #that we set this again is just for illustration
    $Result.Text="TotalSuperApp is not installed"
}  

$Result 
```

* `Get-XQAssetValue` uses the variable `$Xteq5Assets` (a hash table) which contains the values of all assets that were executed successful. It does not contain entries for assets that did not apply or where script errors were found.


## <a name="modules">Modules</a>

* If you find yourself writing the same code over and over again, you can also create a `module`, put that code inside it and copy to the folder `modules`. This way, the custom functions are available directly in all assets or tests. 

* Please note that not all pre-installed modules are available on every platform. For example, the module `NetAdapter` is only available on Windows 8/Server 2012 (or higher) but not on Windows 7 ([Source](http://community.spiceworks.com/topic/408975-get-netadapter-not-available-in-powershell-4-0-on-windows-7)). 
* To check if a module is available, you can use the function `Test-MPXModuleAvailable` (from `MPXmodule`)
```powershell
if (Test-MPXModuleAvailable "NetAdapter") {
   #module available
} else {
   #module is missing...
}
``` 


## <a name="psvars">Variables</a>

When Xteq5 is executed, additonal variables are available.

* `$Xteq5EngineVersion` contains the binary version of Xteq5. Here's an example for an asset:
 
```powershell
$Result = @{Name = "Xteq5Engine_Version"; Data = ""; Text = "Version of Xteq5 used"}
$Result.Data=$Xteq5EngineVersion
$Result
```

* The variable `$Xteq5Active` always contains `$true` and can be used to detect if the script is executed by Xteq5:

```powershell
$Result = @{Name = "ExecutedFromXteq5"; Data = ""; Text = "Is this script executed with Xteq5 or not"}

if (test-path variable:Xteq5Active) {
   #Executed within Xteq5
   $Result.Data="Running in Xteq5"
 } else {
   #Not running within Xteq5
   $Result.Data= "Xteq5 is nowhere to be seen"
}

$Result
```

* The module `Xteq5Helpers` is automatically installed with Xteq5 and contains a function `Test-XQActive` that makes this test a little bit easier. 

```powershell
if (Test-XQActive) {    
   #Executed within Xteq5
   $Result.Data="Running in Xteq5"
} else {
   #Not running within Xteq5
   $Result.Data= "Xteq5 is nowhere to be seen"
}
```

##<a name="advanced">Additional notes</a>


* If, for whatever reason, you want to add additional fields to the hash table, you can. Xteq5 ignores any fields it does not know:

```powershell
$result = @{Data = "Data read by Xteq5"; Text = "Description"}

#Now add some fields to this hashtable
$result.MyAdditonalField1 = "Some data"
$result.VersionOfPSObject = [PSObject].Assembly.GetName().Version
$result.___FirstField ="First!"

#Xteq5 will ignores the additional fields
$result
```

* In case you wish to return additional data, you can simply add a string to the output of your script. Xteq5 will display this additional text when you click on your script (asset or test) within the HTML report.  

```powershell
write-output "This is some data"
write-output "Using variables is possible. Free space in MB $freespace"

#write-output is not required so you can just write 
"This is some data"
"Using variables is possible. Free space in MB $freespace"
```

* You can also use `write-warning` to generate a warning message:
```powershell
write-warning "something did not work!". 
```
* The cmdlets `write-verbose` or `write-debug` can also be used, but please remember that these require changing `$VerbosePreference` or `$DebugPreference` before.

## <a name="wow64">WoW64 woes</a>

When using a 64 bit version of Windows, 32 bit programs will be partially virtualized with a subsystem called **WoW64** (**W**indows 32-bit **o**n **W**indows **64**-bit). This is done to avoid that 32 bit applications change files or registry values that are reserved for 64 bit applications.

However, this also means that if your script is executed using a 32 bit process (PowerShell Console or Xteq5), you script can **not** access anything that is 64 bit related.

Xteq5 tries its best to avoid this situation and always starts the version that matches the bitness of the Windows used, but this does not stop any user from manually launching `Xteq5.exe` from the `\32bit` folder on a 64 bit version of Windows.

The module `MPXModule` contains the cmdlet `Test-MPXWoW` which will return `$true` if your script (aka the host process) is affected by WoW64.  


More details about WoW:
* [Wikipedia on WOW64](http://en.wikipedia.org/wiki/WoW64)
* [Registry Keys Affected by WOW64]( http://msdn.microsoft.com/en-us/library/aa384253%28v=vs.85%29.aspx)
* [File System Redirector](http://msdn.microsoft.com/en-us/library/windows/desktop/aa384187%28v=vs.85%29.aspx)
* [32-bit and 64-bit Application Data in the Registry](http://msdn.microsoft.com/en-us/library/ms724072.aspx)
* [Accessing 64 bit registry from 32 bit application](http://stackoverflow.com/a/10533865/612954)

>**NOTE:** Xteq5 also contains a test (_-Executed as native process.ps1_) that fails if WoW64 is active. 

## <a name="further">Further reading</a>

**Return values and PowerShell streams**
* [Understanding Streams, Redirection, and Write-Host in PowerShell](http://blogs.technet.com/b/heyscriptingguy/archive/2014/03/30/understanding-streams-redirection-and-write-host-in-powershell.aspx)
* [Effective PowerShell Item 7: Understanding “Output”](http://rkeithhill.wordpress.com/2007/09/16/effective-powershell-item-7-understanding-output/)
* [Suppressing return values in PowerShell functions](http://blogs.msdn.com/b/powershell/archive/2006/07/31/suppressing-return-values-in-powershell-functions.aspx)
* [about_Return](http://technet.microsoft.com/en-us/library/hh847760.aspx)

**Hash tables**

* [Working with Hash Tables](http://technet.microsoft.com/en-us/library/ee692803.aspx)

**Modules**

* [Windows PowerShell Modules](http://msdn.microsoft.com/en-us/library/dd878324%28v=vs.85%29.aspx)
* [Installing Modules](http://msdn.microsoft.com/en-us/library/dd878350%28v=vs.85%29.aspx)
* [How to Create PowerShell Script Modules and Module Manifests](http://mikefrobbins.com/2013/07/04/how-to-create-powershell-script-modules-and-module-manifests/)
* [PowerShell SnapIns vs. Modules](http://blog.codeinside.eu/2013/03/08/powershell-snapins-vs-modules/)

**Xteq5 does not support Write-Host** 

* [Write-Host Considered Harmful](http://www.jsnover.com/blog/2013/12/07/write-host-considered-harmful/)
* [Stop using write-host](http://powershell.com/cs/blogs/donjones/archive/2012/04/06/2012-scripting-games-commentary-stop-using-write-host.aspx)



<!-- List of links from HOME.md -->
[_system_requirements]: https://github.com/texhex/Xteq5/blob/master/README.md#system-requirements
[_contribute]: https://github.com/texhex/Xteq5/blob/master/README.md#contributions

[_downloads]: https://github.com/texhex/Xteq5/releases
[_license]: https://github.com/texhex/Xteq5/blob/master/licenses/LICENSE.txt

[_home]: https://github.com/texhex/Xteq5/

[_example1ise]: https://raw.githubusercontent.com/texhex/Xteq5/master/images/example1_ise.png
[_example1report]: https://raw.githubusercontent.com/texhex/Xteq5/master/images/example1_report.png

[_texhexgithub]: https://github.com/texhex/
[_texhexhomepage]: http://www.texhex.info/

[_examplereport]:http://texhex.github.io/Xteq5/examplereport.html

[_wiki]: https://github.com/texhex/xteq5/wiki
[_wiki_howto]: https://github.com/texhex/xteq5/wiki/How-to-use
[_wiki_customscripts]: https://github.com/texhex/xteq5/wiki/Custom-scripts
<!-- E N D E -->




