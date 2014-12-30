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




[1]:http://www.jrsoftware.org/isinfo.php