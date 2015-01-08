
In order to use the helper functions (_Test-XQActive_ and _Get-XQAssetValue_) **outside of Xteq5**, the module **Xteq5Helpers.psm1** must be available.

If this module is not found, you receive an error message like this:

```PowerShell
Test-XQActive : The term 'Test-XQActive' is not recognized as the name of a cmdlet, function, script file, or operable program. Check the spelling of the 
name, or if a path was included, verify that the path is correct and try again.
At C:\dev\Xteq5\tests\Test1_Test_651 Using Helpers #1.ps1:15 char:5
+ if (Test-XQActive) {
+     ~~~~~~~~~~~~~
    + CategoryInfo          : ObjectNotFound: (Test-XQActive:String) [], ParentContainsErrorRecordException
    + FullyQualifiedErrorId : CommandNotFoundException
```

***

During installation you can select to include additonal modules that will be copied to `"%HOMEPATH%\Documents\WindowsPowerShell\Modules"`. 

If you recieve this error during script development, simply run `Xteq5Setup.exe` again and activate the option.

You can also copy the folder `Xteq5Helpers` from `%ProgramData%\Xteq5\modules` to the above noted path in `%HOMEPATH%`. 

More information about module locations can be found on MSDN: 

* [Windows PowerShell Modules](http://msdn.microsoft.com/en-us/library/dd878324%28v=vs.85%29.aspx)
* [Installing Modules](http://msdn.microsoft.com/en-us/library/dd878350%28v=vs.85%29.aspx)




