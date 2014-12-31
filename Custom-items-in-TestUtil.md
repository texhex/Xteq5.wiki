Not finished!

I'm still trying to get this done.

***************

**TODO: Write about write-warning**

**	$VerbosePreference  = Continue
	- Use this for debugging a script within TestUtil
**

***************

## Asset result

>**NOTE:** All examples use `$Result` as the variable name to return - this name is **NOT** required.

```powershell
#The variable name you use is not important, just the fields (.Data etc.) are important
$MyNameIsBond_JamesBond = @{Data = "Some data"; Text = "Asset description"}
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


##<a name="further">Further reading</a>

* [Understanding Streams, Redirection, and Write-Host in PowerShell](http://blogs.technet.com/b/heyscriptingguy/archive/2014/03/30/understanding-streams-redirection-and-write-host-in-powershell.aspx)

* [Effective PowerShell Item 7: Understanding “Output”](http://rkeithhill.wordpress.com/2007/09/16/effective-powershell-item-7-understanding-output/)

* [about_Return](http://technet.microsoft.com/en-us/library/hh847760.aspx)

* TestUtil does not support Write-Host: 
  * [Write-Host Considered Harmful](http://www.jsnover.com/blog/2013/12/07/write-host-considered-harmful/)
  * [Stop using write-host](http://powershell.com/cs/blogs/donjones/archive/2012/04/06/2012-scripting-games-commentary-stop-using-write-host.aspx)



