##<a name="commands">Silent installation and remove commands</a>

* As setup tool [Inno Setup][1] is used.

**Silent Install command:**

 `start /wait "Install" "C:\path\to\setup\Xteq5Setup.exe" /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /CLOSEAPPLICATIONS /NORESTARTAPPLICATIONS /LOG="%TEMP%\Xteq5_Setup_Log.txt"`
  
**Silent remove:**
 
 `start /wait "Remove" "C:\Program Files\Xteq5\unins000.exe" /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /LOG="%TEMP%\Xteq5_Remove_Log.txt"`

##<a name="network">Installing Xteq5 to a network path</a>

* Except some harmless registry settings, all the setup does it to copy some files. Therefore it’s completely OK to run Xteq5 from a network path. However, the performance will be greatly reduced since each file causes network traffic

* Therefore, it is suggested to first install Xteq5 locally (see parameters above) and then configure it to load assets and tests from a network share
* First, copy **all** files from `“%PROGRAMDATA%\Xteq5\"` to a network share. For example, copy them to `\\server\tools\Xteq5Files`. The folder structure should be exactly the same as in the source folder (`\\server\tools\Xteq5Files\assets`,`\\server\tools\Xteq5Files\modules`etc.)

* Next, configure Xteq5 to use this path. To do so, open `Xteq5.exe.config` from `C:\Program Files\Xteq5\32bit` **AND** `C:\Program Files\Xteq5\64bit`. Change the XML entry `Folder` to the path where you have copied the files to. In this example, it should look like this (excerpt from file)
```xml
    <applicationSettings>
        <Xteq5GUI.Properties.Settings>
            <setting name="Folder" serializeAs="String">
              <value>\\server\tools\Xteq5Files</value> 
            </setting>
            <setting name="FolderIsRelative" serializeAs="String">
                <value>False</value>
            </setting>
        </Xteq5GUI.Properties.Settings>
    </applicationSettings>
```
>**IMPORTANT:** This must be done two times, because Xteq5 contains a x86 (folder `32bit`) and a x64 (folder `64bit`) executable.

* Start `Xteq5Launcher.exe` and see if it works. When these entries are in place, the user cannot change the folder and a message is displayed. 

* Include these XML changes in your installation script and you are done.

>**IMPORTANT:** Always use `Xteq5Launcher.exe` as the entry point, **NOT** `Xteq5.exe`. The launcher will make sure that the matching bitness version (32 or 64 bit) is started.

* For more advanced scenarios, you can use the parameter `FolderIsRelative`. If this value is true, Xteq5 will append `FolderPath` to the path it was started from. For example, if `FolderPath` is `..\..\files` and Xteq5.exe is located at `\\server\somepath\tools\Xteq5\32bit`, the resulting folder will be `\\server\somepath\tools\files`.

##<a name="userfolder">User configuration location</a>

*  The user configuration can be found in a sub folder in `"%HOMEPATH%\AppData\Local\Xteq5"` e.g. `C:\Users\User1\AppData\Local\Xteq5`


[1]:http://www.jrsoftware.org/isinfo.php