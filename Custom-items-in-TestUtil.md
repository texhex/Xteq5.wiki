Not finished!

I'm still trying to get this done.

***************

**TODO: Write about write-warning**

**TODO: Add notice that TU will loop over all results until it find a hashtable

**TODO: Add Test-TUActive and Get-TUAssetValue

**TODO: Pre-definied variables: $TestUtilEngineVersion, $TestUtilAssets, $TestUtilActive

**TODO: Why not enforce Best Pract. automatically? Because of side effects! 

**	$VerbosePreference  = Continue
	- Use this for debugging a script within TestUtil
**

***************


##<a name="bestpractices"> Best Practices Header </a>

```PowerShell
#Short description of script
#Author name
#v1.02

#Script requires PowerShell 4.0 or higher - http://blogs.msdn.com/b/powershell/archive/2009/02/06/requires-your-scripts.aspx
#require -version 4.0

#Guard against common code errors - http://technet.microsoft.com/en-us/library/ff730970.aspx
Set-StrictMode -version 2.0

#Terminate on errors - http://blogs.technet.com/b/heyscriptingguy/archive/2010/03/08/hey-scripting-guy-march-8-2010.aspx
$ErrorActionPreference = 'Stop'

```

##<a name="assets"> Assets </a>

An asset collects information about the environment and displays it. The data can also be retrieved by a test. 

* All assets need to be saved to the `\assets` sub folder. 
* Assets can currently only return STRING, BOOL, INT or VERSION within `.Data`. Any other data type will be brutally converted to string. 


They only support the following two states:

* Does not apply (empty `Data`)
* Successful (`Data` contains something)

If there is an error while executing the script for an asset, the result will be **Fatal**.


##<a name="assetexample"> Asset examples </a>

>**NOTE:** All examples use `$Result` as the variable name for the result, but this name is **NOT** required.

```powershell
#The variable name you use is not important, just the fields (.Data etc.) are important
$MyNameIsBond_JamesBond = @{Data = "Some data"; Text = "Asset description"}

#short form of: write-output $MyNameIsBond_JamesBond
$MyNameIsBond_JamesBond
```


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

Return the version of PowerShell used:

```powershell
#Create the hashtable
$Result = @{Data = ""; }
#Store the PowerShell version in DATA
$Result.Data=$PSVersionTable.PSVersion
#Add the variable as output. This is the same as: write-output $Result
$Result
```

##<a name="assets"> Assets </a>

* Result can be:

* Major (alias Fail)
* Minor
* DoesNotApply (alias n/a)
* Success (alias OK)
* Inconclusive

The case (upper or lowercase) for testresult does not count. SUCCESS is handled the same way as succESS or SuCCeSS.


##<a name="further">Further reading</a>

* [Understanding Streams, Redirection, and Write-Host in PowerShell](http://blogs.technet.com/b/heyscriptingguy/archive/2014/03/30/understanding-streams-redirection-and-write-host-in-powershell.aspx)

* [Effective PowerShell Item 7: Understanding “Output”](http://rkeithhill.wordpress.com/2007/09/16/effective-powershell-item-7-understanding-output/)

* [Suppressing return values in PowerShell functions](http://blogs.msdn.com/b/powershell/archive/2006/07/31/suppressing-return-values-in-powershell-functions.aspx)

* [about_Return](http://technet.microsoft.com/en-us/library/hh847760.aspx)

* [Working with Hash Tables](http://technet.microsoft.com/en-us/library/ee692803.aspx)

* TestUtil does not support Write-Host: 
  * [Write-Host Considered Harmful](http://www.jsnover.com/blog/2013/12/07/write-host-considered-harmful/)
  * [Stop using write-host](http://powershell.com/cs/blogs/donjones/archive/2012/04/06/2012-scripting-games-commentary-stop-using-write-host.aspx)



