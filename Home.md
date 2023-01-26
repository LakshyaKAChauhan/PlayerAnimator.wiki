## Installation Process From Curse Maven:
See This [Guide](https://www.cursemaven.com)  On Installing This Mod As Dependency.  
Just Simple As That!
## Installation Process From Mod File:
1\) Create A Folder In Your Project Folder And Name It. E.G. LIBS  
2\) Paste The Mod File And Name It Which You Can Remember, E.G. MOD.jar (.jar Is File Extension And Is Necessary!)  
3\) In Your `build.gradle` file, in `repositories` block (Make Sure It Is Not One In `buildscript` Block!), add a block called `flatDir`  
&emsp;In That, Type This Line `dir '<folder_name>'` In Your Case, Replace <folder_name> With The Folder Name You Choosed Above,  
&emsp;Then in `dependencies` Block (Make Sure It Is Not One In `buildscript` Block!), Type `<a> fg.deobf("<group_name>:<file_name>:<version>")`  
$emsp;Now Read Very Carefully, replace <a> with `compile` if You Are Using Gradle Version Below 7.1, For Above, replace it with `implementation`
### If You Have Any Problem Related To Installing, Please Mention It [Here](https://github.com/LakshyaKAChauhan/PlayerAnimator/issues)!
