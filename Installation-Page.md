## Installation Process From Curse Maven:
See This [Guide](https://www.cursemaven.com)  On Installing This Mod As Dependency.  
Just Simple As That!
## Installation Process From Mod File:
1\) Create A Folder In Your Project Folder And Name It. E.G. LIBS  
2\) Paste The Mod File And Name It Which You Can Remember, E.G. MOD.jar (.jar Is File Extension And Is Necessary!)  
3\) In Your `build.gradle` file, in `repositories` block (Make Sure It Is Not One In `buildscript` Block!), add a block called `flatDir`  
&emsp;In That, Type This Line `dir '<folder_name>'` In Your Case, Replace <folder_name> With The Folder Name You Choosed Above,  
4\) Then in `dependencies` Block (Make Sure It Is Not One In `buildscript` Block!), Type `<a> fg.deobf("<group_name>:<file_name>:<version>")`  
&emsp;Now Read Very Carefully, replace `<a>` with `compile` if You Are Using Gradle Version Below 7.1, For Above, replace it with `implementation`,  
&emsp;And Replace <file_name> With The File Name You Choosed Above, And <group_name> and <version>, dosen't matters you can type any thing here,
But I Will Suggest You To Replace <group_name> with a group name such as `net.chauhanDevs` cuz Thats The Group Name I Am using, I Would say do this So You Can Recogenise That This Is The chauhanDevs Dependency, like in curse maven we type `curse.maven` To Identify That It Is The One From Curse Maven, and also `<version>` dosen't matters, it can be any number e.g. 10, 1.1, 8, I Recommend To Set it To Current Version Of Mod You Are Using.    
## **That's It! Re-Compile Or Reload Gradle, It Will Automatically Make The Gradle To Install This Mod In Current Project, You Can You Any Of The Methods Listed Above!**  
### If You Have Any Problem Related To Installing, Please Mention It [Here](https://github.com/LakshyaKAChauhan/PlayerAnimator/issues)!
