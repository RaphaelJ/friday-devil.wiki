DevIL C libraries do not come with friday-devil. Those trying to use friday-devil on Windows can use the following procedue:

1. Download prebuilt Windows binaries and header files. These are currently hosted from [sourceforge](http://sourceforge.net/projects/openil) in the "DevIL Windows SDK" folder. You will need either x86 or the x64 variant depending on which version of GHC you are using.

1. Extract the archive somewhere on your hard drive such as `C:\DevIL-1.7.8-x64`.

1. Unpack friday-devil with `cabal unpack friday-devil`.

1. Edit the "friday-devil.cabal" file so that the "Extra-Libraries" field specifies "DevIL" instead of "IL".

    `Extra-Libraries: DevIL`

1. install friday-devil with `cabal install friday-devil --extra-lib-dirs=c:\devil-1.7.8-x64 --extra-include-dirs=c:\devil-1.7.8-x64\include`.