
Automation, Batch run etc.


##<a name="options">Parameters</a>

**-Help**: Displays the help screen

```Xteq5CLI.exe -Help```


**-Run**: Required. Executes all scripts in a compilation path and returns if there were any issues detected (see **Return codes**). If used without `-File`, no report will be saved. 

```Xteq5CLI.exe -Run```


**-Path**: Optional. Path to compilation that contains assets and test and should be executed. If missing, the default path from ProgramData is assumed.
 
```Xteq5CLI.exe -Run -Path:\\server1\Xteq5Compilation\``` 
 

**-Format**: Optional. Format of the report that should be generated. If missing, `HTML` is assumed. If set, requires parameter `-Filename` to have an effect.

```Xteq5CLI.exe -Run -Format HTML -Filename C:\Temp\Report.html"``` 


**-Filename**: Optional. Fully qualified filename of the generated report. 

```Xteq5CLI.exe -Run -Format HTML -Filename "C:\Temp Reports\The report.html"```

**-Text**: Optional. When used with `-Filename`, adds _value_ to the report to indentify the source or reason why the report was created. If set, requires parameter `-Filename` to have an effect.
 
```Xteq5CLI.exe -Run -Format HTML -Filename "C:\Temp Reports\The report.html" -Text "From login.bat"```

##<a name="returncode">Return codes</a>

Depending on the result of the execution, Xteq5CLI.exe will return the following:

**0 (ERROR_SUCCESS)**: Execution worked and no issues were detected

**13 (ERROR_INVALID_DATA)**: Execution worked, but at least one asset or test has the status FATAL, MAJOR or MINOR

**22 (ERROR_BAD_COMMAND)**: Something did not work at all: Path not found, wrong arguments, PowerShell broken etc.

 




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
