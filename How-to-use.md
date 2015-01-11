
##<a name="intro">Introduction</a>

Computer systems today are complex. Some years ago, if software **A** did not run, the reason was “**A** requires **B** and **B** is not installed”. Today it’s more like “**A** does not run because **B** is not working as the value **C** in **D** is not set by **E**”. 

If you want to fix **A** you will search for other users that had the same problem, then try their solution and if it doesn’t work, repeat with the next search result. You repeat all this until you finally are able to track **E** as the reason why **A** does not work. This process can be time consuming. 

Using Xteq5, and given that the necessary test exist, all you need to do is to start it and click a button. Xteq5 will then test your computer for known issues and save the result. The generated HTML report ([Example][_examplereport]) then informs you that **E** is broken and you can fix it directly without checking all the components in between.

This process makes every more sense on computers of bigger companies where dozens of components need to work together to enable you to get your work done. Your administrator can extend Xteq5 to include tests especially for your company, see [[Custom scripts]].

The generated HTML report is self-containing, means you can simply forwarded it by just copying the entire URL from the address bar and pasting it into the "Insert file" dialog of your email or chat application.


##<a name="generate">Generating a report</a>

* Open your start menu (or Start screen) and navigate to programs. 
* Localize the entry "Xteq5" (green icon) and click on it.
* Click on "Generate and display report" to check your computer. This might take a minute.
* The report will automatically be displayed in your default browser.
  * **NOTE:** The report requires a modern browser to be displayed correctly (Internet Explorer 11+, Chrome 35+, Firefox 32+).


##<a name="controls">Additional controls</a>

The scripts Xteq5 executes are stored in a folder, called _Compilation_. You can view the current folder by clicking on `View in Explorer…`. 

This compilation needs to be designed to be used with Xteq5, not every folder on your drive works. If you have selected the wrong folder, you can always use the default one by clicking `Revert to default`.

In case you want to include some custom text on the report that is generated, you can type this text into `Additional text` before clicking on `Generate and display report`.

If you wish to change the format of the resulting report, use the `Format` menu to select it.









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
