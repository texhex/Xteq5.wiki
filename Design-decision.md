This page documents some of the design decision in TestUtil.

- That the resulting report uses three indicators for the result (Color, [Glyphicon](http://glyphicons.com/) and text) is to make sure the user can clearly see the result. Icons might not be displayed because of technical errors (or screen readers might ignore them), colors can be ignored (if someone is color blind) and text alone does not provide enough visual feedback to easily see what the result is.

- A hashtable is used as the result since this object type is often used within PowerShell itself (e.g. in [about_Requires](http://technet.microsoft.com/en-us/library/hh847765.aspx) or the new DSC feature) and it also allows later extensions without breaking existing code. The inspiration came from the [answer]((http://stackoverflow.com/a/10108756/612954)) of [Christian Bari](http://christianbari.prosite.com/) on a StackOverflow question

- That the object names within the source code often use smurf naming is because I fail at naming things.
