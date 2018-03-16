## Setup the environment

From freshly installed Windows....

### Git download
- TODO: have nice git `lg2` list


### GCC compiler
Since Eclipse, and Eclipse based things not contain this, this must be downloaded.

Eclipse [help](http://help.eclipse.org/kepler/index.jsp?topic=%2Forg.eclipse.cdt.doc.user%2Fconcepts%2Fcdt_c_before_you_begin.htm) references [Minimalist GNU for Windows](https://sourceforge.net/projects/mingw/files/Installer/): `mingw 0.6.2` installer is a bit weird but works.

>If problems occour:
>
>The compiler access route must be added to `PATH` as follows:
>- see on [stackoverflow](https://stackoverflow.com/questions/5733220/how-do-i-add-the-mingw-bin-directory-to-my-system-path)
>- hungarian windows: környezeti változók -> `PATH` -> Edit, új sor: `C:\Program Files;C:\Winnt;C:\Winnt\System32;c:\mingw\bin` (Rendszerváltozókhoz)


Addig to system path may not help Eclipse to find the MinGW, Eclipse must be set, too.

### Setup Eclipse
 
It is needed to use Sloeber-IDE. Nightly is recommended bot the Oxigen is the new version from [there](https://www.eclipse.org/downloads/download.php?file=/oomph/epp/oxygen/R2/eclipse-inst-win64.exe).

Eclipse comes **without** GCC and it can't know where it is located. Under Project -> Properties -> C/C++ Build -> Environment it must be ensured to give the environment variable which points to installed compiler/linker.

Without that, Eclipse says 'MinGW not found', at build, _Configuration "Debug" uses tool-chain "MinGW GCC" that is unsupported on this system_ error is displayed.


### Download Sloeber IDE
[From website](http://eclipse.baeyens.it/stable.php?OS=Windows) choose proper version. `tar.gz` file should be unziipped (twice) and IDE can be run without install.

## Verify toolchain

With a simple C project from Kristóf, I am tested that Eclipse found gcc. Errors are gone after adding GCC installation folder.
