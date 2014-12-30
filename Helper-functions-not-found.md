In order to use the helper functions for PowerShell (**Test-TUActive** and **Get-TUAssetValue**), the module **TestUtilHelpers.psm1** must be available.

If this module is not found, you receive an error message like this:

```powershell
Test-TUActive : The term 'Test-TUActive' is not recognized as the name of a cmdlet, function, script file, or operable program. Check the spelling of the 
name, or if a path was included, verify that the path is correct and try again.
At C:\dev\TestUtil\tests\Test1_Test_651 Using Helpers #1.ps1:15 char:5
+ if (Test-TUActive) {
+     ~~~~~~~~~~~~~
    + CategoryInfo          : ObjectNotFound: (Test-TUActive:String) [], ParentContainsErrorRecordException
    + FullyQualifiedErrorId : CommandNotFoundException
```

***

This module is included with the installation and is stored in `"%PROGRAMDATA%\TestUtil\modules"`. During installation, this file is also copied to the modules path of the current user: `"%HOMEPATH%\Documents\WindowsPowerShell\Modules"` to make the functions in it available for all PowerShell sessions.

You can solve this error by either running setup.exe again or copying the folder `TestUtilHelpers` from `%ProgramData%` to the above noted path in `%HOMEPATH%`. 

More information about module locations can be found on MSDN: 

* [Windows PowerShell Modules](http://msdn.microsoft.com/en-us/library/dd878324%28v=vs.85%29.aspx)
* [Installing Modules](http://msdn.microsoft.com/en-us/library/dd878350%28v=vs.85%29.aspx)




