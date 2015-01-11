This page documents some of the design decision in Xteq5.

- That the resulting report uses three indicators for the result (Color, [Glyphicon][1] and text) is to make sure the user can clearly see the result. Icons might not be displayed because of technical errors (or screen readers might ignore them), colors can be ignored (if someone is color blind) and text alone does not provide enough visual feedback to easily see what the result is.

- A hash table is used as the result for several reasons: 
  * This object type is often used within PowerShell itself (e.g. in [about_Requires][4] or the new [DSC][3] feature). The inspiration came from this [answer](http://stackoverflow.com/a/10108756/612954) of [Christian Bari](http://christianbari.prosite.com/) on a StackOverflow question
  * It allows later extensions without breaking existing code by using additional keys
  * PowerShell allows a very easy syntax to create a hash table: `$myHashtable = @{Key1 = "Data1"; Key2 = "Data2"}`
  * A "polluted" output stream that contains output the script author created by accident (e.g. strings that are meant as message) would normally break the script. Because a hash table is used, Xteq5 can ignore any output that is **not** a hash table and thus wrong objects will not be a problem. As long as the wrong output is not a hash table of course.


- That the result key is definied as `Data` and not _Value_ (which makes more sense) is because _Value_ might have created confusion as a hash table offers the property `Values` and the method `ContainsValue()`.

- A faulty [module][2] (that is, PowerShell is not able to parse it or when the execution policy does not allow it to be executed) will result in Xteq5 to fail totally and throwing an exception. This was done because the message about the faulty module is generated only **once**. This means, the first asset or test would have included a message about the faulty module and thus fail, but all others would continue to work. The asset or test trying to utilize the module would have no message why the module is not available. This happens because PowerShell preloads all modules at the beginning. This would be very hard to debug and therefore Xteq5 fails when a faulty module is detected.

- Because of _IndentedTextWriter_ Class used in _Xteq5.Engine_, we need FULL PERMISSION trust. I don't know if this is still an issue with .NET 4.5.

- Because JSON does **not** allow comments (see [this answer][5] and [this one][6]), generating a JSON Report in Xteq5 does not use a template. Sorry.  

- The project was in development as _Xteq5_ for a very long time and was intend to collect data (Assets), testing for issues and problems (Tests) and also perform changes (Tasks). The last part was finally abandoned and the project was then renamed to _TestUtil_. But this name was too generic, so it was renamed back to _Xteq5_ in January 2015.

- That the classes within the source code often use smurf naming is because I fail at naming things.


[1]: http://glyphicons.com/
[2]: http://msdn.microsoft.com/en-us/library/dd878324%28v=vs.85%29.aspx
[3]: http://blogs.technet.com/b/privatecloud/archive/2013/08/30/introducing-powershell-desired-state-configuration-dsc.aspx
[4]: http://technet.microsoft.com/en-us/library/hh847765.aspx
[5]: http://stackoverflow.com/a/244858/612954
[6]: http://stackoverflow.com/a/4183018/612954
