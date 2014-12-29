This page documents some of the design decision in TestUtil.

***

- That the resulting report uses three indicators for the result (Color, [Glyphicon](http://glyphicons.com/) and text) is to make sure the user can clearly see the result. Icons might not be displayed because of technical errors (or screen readers might ignore them), colors can be ignored (if someone is color blind) and text alone does not provide enough visual feedback to easily see what the result is.

- As the result, a hashtable is used since this object type is often used within PowerShell itself (e.g. in [about_Requires](http://technet.microsoft.com/en-us/library/hh847765.aspx) or the new DSC feature) and it also allows later extensions without breaking existing code. The inspiration came from the answer of [Christian Bari](http://christianbari.prosite.com/) from a StackOverflow [question](http://stackoverflow.com/questions/10106217/how-would-i-return-an-object-or-multiple-values-from-powershell-to-executing-c-s)
