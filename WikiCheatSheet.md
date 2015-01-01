<!-- Nochmal test-->
<!-- Und nochmal -->
<!-- Wann klappt das denn endlich -->

see https://github.com/adam-p/markdown-here/wiki/Markdown-Here-Cheatsheet

Big Header H1
====
Not that big (H2)
---

## A normal header
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.

##<a id="link_me">A header with link _link_me_</a>

Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.

##<a name="link_me">A header with name _link_me_</a>

Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.


## Important information
> **Important:** Some important info here. 

## Strikethrough
Strikethrough uses two tildes: ~~Scratch this.~~

## Other formats
**Bold**

_Italics_

**_Bold and Italics_**

## Unorder lists
- One Item
- Second item

Is this still on one line?


## Inline code
Inline `code` has `back-ticks around` it.


## PowerShell syntax highlight
```powershell
#Script requires PowerShell 4.0 or higher - http://blogs.msdn.com/b/powershell/archive/2009/02/06/requires-your-scripts.aspx
#require -version 4.0

#Guard against common code errors - http://technet.microsoft.com/en-us/library/ff730970.aspx
Set-StrictMode -version 2.0

#Terminate on errors - http://blogs.technet.com/b/heyscriptingguy/archive/2010/03/08/hey-scripting-guy-march-8-2010.aspx
$ErrorActionPreference = 'Stop'

#Shortest version possible. Just the data, no name and no description
$myReturn = @{Data = "Asset #004 Data"}

$myReturn

```

## Other stuff

Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.

***
Horizontal lines
***

Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.

## Tables

Markdown | Less | Pretty
--- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3
*Still* | `renders` | **nicely**
foo|bar|batz


```
Stuff in Block

Line 3
Line 4

Line 6
```
## Inner links

Directly link wiki page by name:
[[Setup customization]]

Wiki page link with alternate text:
[[Text for user here|PageNameGoesHere]]  

[[Go Home|Home]]


## Image in this wiki need direct links
View the image in the master branch, select image info in your browser, then copy the link

Example Logo from _\images\ folder

![A logo](https://raw.githubusercontent.com/texhex/testutil/master/images/testutil_small.png)

Works also with ref style image links

![A logo][_logo_full_url]


## Image for readme.md given that a folder _images_ exist
![A logo](images/testutil_big.png)

## Referenced image for readme.md given that a folder _images_ exist
![A logo ref][_logo]

Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.

## Adding images directly to the wiki

http://nerdwin15.com/2013/08/adding-images-to-github-wiki-repo/


[_logo_full_url]: https://raw.githubusercontent.com/texhex/testutil/master/images/testutil_small.png
[_logo]:images/testutil_small.png
[direct-ref-image]: https://my.site.com/image.jpg


<!--
Edited locally
-->


