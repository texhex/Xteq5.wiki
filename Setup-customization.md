## Silent installation and remove commands

* As setup tool [Inno Setup][1] is used so the command line parameters are easy.

**Silent Install command:**

 `start /wait "Install" "C:\path\to\setup\TestUtilSetup.exe" /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /CLOSEAPPLICATIONS /NORESTARTAPPLICATIONS /LOG="%TEMP%\TestUtil_Setup_Log.txt"`
  
**Silent remove:**
 
 `start /wait "Remove" "C:\Program Files\TestUtil\unins000.exe" /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /LOG="%TEMP%\TestUtil_Remove_Log.txt"`

## Installing TestUtil to a network path

* Except  



[1]:http://www.jrsoftware.org/isinfo.php