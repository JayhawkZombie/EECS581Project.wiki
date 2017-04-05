## How to Install/Run the Engine

---  

This is is pre-pre-pre-pre-alpha.  If you feel so daring, you can do the following to install it.  

---  

The following Third-Party libraries are used:  
*  [SFML](https://www.sfml-dev.org/)  
*  [Thor](http://www.bromeon.ch/libraries/thor/)  
*  [Aurora](http://www.bromeon.ch/libraries/aurora/index.html)  
*  [Selba Ward](https://github.com/Hapaxia/SelbaWard)  
*  [JsonCPP](https://github.com/open-source-parsers/jsoncpp)  
*  [Cereal](http://uscilab.github.io/cereal/)  
*  [Chaiscript](http://chaiscript.com/)  

You will need SFML present on your system if you wish to compile the source code, and you will need a compiler compliant with the C++14 specification.  So...don't use Borland or DevC++.  GCC(with either MinGW or TDM)/VisualStudio are what I'd recommend, and those are the only binaries distributed by the SFML devs.  
You will also need a video card compliant with OpenGL 3.5  
[SMFL](http://www.sfml-dev.org)  
Do not use the prebuilt binaries.  
SFEngine does multi-threaded resource loading and pooling.  SFML 2.4.0 does not support this.  Until the feature is included in a minor/major SFML release, SFEngine will use SFML built using the most recent code from SFML's repo.  
Compiled files for this for Windows, using Visual Studio 2015, are available [here](https://www.dropbox.com/s/6gwgmbxgt21wxgd/WINDOWS_2_4_1.zip?dl=0)


- Download the pre-compiled resources [here](https://www.dropbox.com/s/6gwgmbxgt21wxgd/WINDOWS_2_4_1.zip?dl=0)  
- Extract the folder "WINDOWS_2_4_1" to the following directory: C:\SFML_FILES\"  
  * The following directory should exist C:\SFML_FILES\WINDOWS_241\..."  
  * Inside the WINDOWS_241 folder should be various folders, "include", "lib", etc. There should not be an extra WINDOWS_241 folder  
  *  Inside the Windows_241 folder, extract the following [link](https://www.dropbox.com/s/8rb7532ce7hq5ql/TGUI.zip?dl=0) so that the following directory exists: C:\SFML_FILES\Windows_241\TGUI\  
 
- Download the engine source code anywhere you'd like.  If you clone from the engine repo, you should not need to do anything else.  Try to compile the source code and run the engine.   
-  If you run into issues, ensure the following are set up:  
  * In Project -> Properties -> C++ -> General, add "C:\SFML_FILES\WINDOWS_2_4_1\include" to "Additional include directories.  
  * In Project -> Properties -> C++ -> Preprocessor, add "SFML_STATIC" to "Preprocessor Definitions"  
  * In Project -> Properties -> C++ -> Optimization, set "Optimization" to "Maximize Speed (/O2)"  
  * In Project -> Properties -> C++ -> Code Generation, set "Basic Runtime Checks" to "Default", set "Runtime Library" to "Multi-threaded Debug"  
  * In Project -> Properties -> C++ -> All Options -> set "Warning Level" to "Level3 (/W3)"  
  * In Project -> Properties -> Linker -> General, add "C:\SFML_FILES\WINDOWS_2_4_1\lib\Debug" to "Additional Library Dependencies"  
  * In Project -> Properties -> Linker -> Input, ensure the following dependencies are being added:  
    - sfml-graphics-s-d.lib  
    - sfml-window-s-d.lib  
    - sfml-audio-s-d.lib  
    - sfml-system-s-d.lib  
    - flac.lib  
    - freetype.lib  
    - jpeg.lib  
    - ogg.lib  
    - openal32.lib  
    - vorbis.lib  
    - vorbisenc.lib  
    - vorbisfile.lib  
    - opengl32.lib  
    - winmm.lib  
      * Do not include this if you are not on Windows  
    - sfml-main-d.lib  
- In Project -> Properties -> Linker -> Debugging, set "Generate Debug Info" to "Optimize for Debugging"  
- Hit OK.  
- Make sure that the build target is "Debug" and "x86" (the engine is meant for 32 and 64bit machines, not just 64 bit machines).  
- With all of that in place, the engine should build.


With everything set up correctly, you should be able to run the Engine.