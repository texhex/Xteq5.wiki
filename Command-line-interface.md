
##<a name="general">General</a>

Depending on your environment, you might want to run Xteq5 silently (without user interaction) and process the results. An example for this is a Group Policy that adds a Schedules Task to run Xteq5 each week and process the results with SQL Server Integration Services (SQLIS). 

For this type of operation `Xteq5CLI.exe` (_Xteq5 **C**ommand **L**ine **I**nterface_) exists. 


##<a name="options">Parameters</a>

**-Help**: Displays the help screen

```Xteq5CLI.exe -Help```


**-Run**: Required. Executes all scripts in a compilation path and returns if there were any issues detected (see **Return codes**). If used without `-File`, no report will be saved. 

```Xteq5CLI.exe -Run```


**-Path**: Optional. Path to compilation that contains assets and test and should be executed. If missing, the default path from ProgramData is assumed.
 
```Xteq5CLI.exe -Run -Path "\\server1\Xteq5Compilation\"``` 
 

**-Format**: Optional. Format of the report that should be generated; allowed values are `HTML`, `XML` and `JSON`. If missing, `HTML` is assumed. Requires parameter `-Filename` to have an effect.

```Xteq5CLI.exe -Run -Format XML -Filename "C:\Temp\Report.xml"``` 


**-Filename**: Optional. Fully qualified filename of the generated report. 

```Xteq5CLI.exe -Run -Format HTML -Filename "C:\Temp Reports\The report.html"```


**-Text**: Optional. When used with `-Filename`, adds a custom text to the report to indentify the source or reason why the report was created. Requires parameter `-Filename` to have an effect.
 
```Xteq5CLI.exe -Run -Format HTML -Filename "C:\Temp Reports\The report.html" -Text "From login.bat"```

##<a name="returncode">Return codes</a>

Depending on the result of the execution, Xteq5CLI.exe will return the following:

**0 (ERROR_SUCCESS)**: Execution worked and no issues were detected

**13 (ERROR_INVALID_DATA)**: Execution worked, but at least one asset or test has the status FATAL, MAJOR or MINOR

**22 (ERROR_BAD_COMMAND)**: Something did not work at all: Path not found, wrong arguments, PowerShell broken etc.

 
##<a name="example">Example script</a>

This executes Xteq5CLI.exe using a script from the default installation location and checks the return code of Xteq5CLI.exe.   
 

```bat
REM First step is to find out if this is a x64 or a x86 machine.
REM This happens in order to start the correct version (bitness match) of Xteq5CLI.

SET BITNESS=64bit
IF "%PROCESSOR_ARCHITECTURE%" == "x86" ( 
	if not defined PROCESSOR_ARCHITEW6432 SET BITNESS=32bit
)

REM Clear errorlevel variable, just to be sure
SET ERRORLEVEL=

REM Since Xteq5 is always installed into the native ProgramFiles folder, we can use the path directly
"C:\Program Files\Xteq5\%BITNESS%\Xteq5CLI.exe" -Run -Path "C:\dev\git\Xteq5\scripts" -Format XML -Filename "C:\Temp\result.xml" -Text "From BatchTestBAT"
SET RETURN_CODE=%ERRORLEVEL%

REM Write found RETURN CODE
echo Error level is %RETURN_CODE%

REM Check the result with a STRING operator to avoid side effects
IF "%RETURN_CODE%"=="0" GOTO good
IF "%RETURN_CODE%"=="13" GOTO issuesfound
IF "%RETURN_CODE%"=="22" GOTO hell

REM We expected that this line will not be executed because of the GOTO commands.
REM If we are here, it means an unknown return code has been returned (e.g. 9009 for file not found). 
REM Go to hell in this case.
goto hell


:good
echo.
echo All is good.
echo.
goto ENDE


:issuesfound
echo.
echo Some issues were found
echo.
goto ENDE


:hell
echo.
echo Fatal error during run!
echo.
goto ENDE



:ENDE
pause

```



_(Here should be a clever code example of generating an XML report and then using PowerShell to check if the computer is pending a reboot and informing the user. But I forgot to include it.)_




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
