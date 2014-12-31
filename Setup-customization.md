## Silent installation and remove commands

* As setup tool [Inno Setup][1] is used so the command line parameters are easy.

**Silent Install command:**

 `start /wait "Install" "C:\path\to\setup\TestUtilSetup.exe" /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /CLOSEAPPLICATIONS /NORESTARTAPPLICATIONS /LOG="%TEMP%\TestUtil_Setup_Log.txt"`
  
**Silent remove:**
 
 `start /wait "Remove" "C:\Program Files\TestUtil\unins000.exe" /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /LOG="%TEMP%\TestUtil_Remove_Log.txt"`

## Installing TestUtil to a network path

* Except some harmless registry settings, all the setup does it to copy some files. Therefore it’s completely OK to run TestUtil from a network path. However, the performance will be greatly reduced since each file causes network traffic

* Therefore, it is suggested to first install TestUtil locally (see parameters above) and then configure it to load assets and tests from a network share
* First, copy **all** files from `“%PROGRAMDATA%\TestUtil\"` to a network share. For example, copy them to `\\server\tools\TestUtilFiles`. The folder structure should be exactly the same as in the source folder (`\\server\tools\TestUtilFiles\assets`,`\\server\tools\TestUtilFiles\modules`etc.)

* Next, configure TestUtil to use this path. To do so, open `TestUtil.exe.config` from `C:\Program Files\TestUtil\32bit` **AND** `C:\Program Files\TestUtil\64bit`. Change the XML entry `Folder` to the path where you have copied the files to. In this example, it should look like this (excerpt from file)
```xml
    <applicationSettings>
        <TestUtilGUI.Properties.Settings>
            <setting name="Folder" serializeAs="String">
              <value>\\server\tools\TestUtilFiles</value> 
            </setting>
            <setting name="FolderIsRelative" serializeAs="String">
                <value>False</value>
            </setting>
        </TestUtilGUI.Properties.Settings>
    </applicationSettings>
```
>**IMPORTANT:** This must be done two times, because TestUtil contains a x86 (folder `32bit`) and a x64 (folder `64bit`) executable.

* Start `TestUtilLauncher.exe` and see if it works. When these entries are in place, the user cannot change the folder and a message is displayed. 

* Include these XML changes in your installation script and you are done.

>**IMPORTANT:** Always use `TestUtilLauncher.exe` as the entry point, **NOT** `TestUtil.exe`. The launcher will make sure that the matching bitness version (32 or 64 bit) is started.

* For more advanced scenarios, you can use the parameter `FolderIsRelative`. If this value is true, TestUtil will append `FolderPath` to the path it was started from. For example, if `FolderPath` is `..\..\files` and TestUtil.exe is located at `\\server\somepath\tools\TestUtil\32bit`, the resulting folder will be `\\server\somepath\tools\files`.

## User configuration location

*  The user configuration can be found in a sub folder in `"%HOMEPATH%\AppData\Local\TestUtil"` e.g. `C:\Users\User1\AppData\Local\TestUtil`


[1]:http://www.jrsoftware.org/isinfo.php