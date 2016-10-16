##How to Install/Run the Engine

---  

This is is pre-pre-pre-pre-alpha.  If you feel so daring, you can do the following to install it.  

---  

You will need SFML present on your system if you wish to compile the source code, and you will need a compiler compliant with the C++14 specification.  So...don't use Borland or DevC++.  GCC(with either MinGW or TDM)/VisualStudio are what I'd recommend, and those are the only binaries distributed by the SFML devs.  
You will also need a video card compliant with OpenGL 3.5  
[SMFL](http://www.sfml-dev.org)  
Do not use the prebuilt binaries.  
SFEngine does multi-threaded resource loading and pooling.  SFML 2.4.0 does not support this.  Until the feature is included in a minor/major SFML release, SFEngine will use SFML built using the most recent code from SFML's repo.  
Compiled files for this for Windows, using Visual Studio 2015, are available [here](https://www.dropbox.com/s/4kw506ug4wqbke8/SFML_FILES.zip?dl=0)

Extract the files so the following structure exists: C:\SMFL_FILES\WINDOWS 

* Create a new project for your IDE.  
* Open your project settings and add the C:\SFML_FILES\WINDOWS\include folder to your include/search directories.  For Visual Studio, this is under Build/Project > Properties > C/C++ > General > Additional Include Directories  
* Open your project settings and add the C:\SFML_FILES\WINDOWS\lib\DEBUG folder to your linker's library directories.  For Visual Studio, this is under Build/Project > Properties > Linker > General > Additional Library Directories  
* In the Linker settings, you'll need to add the dependencies.  In Visual Studio, this is in Build > Properties > Linker > Input > Additional Dependeicies  
  * Add the following under "Linker > Input > Additional Dependencies":  
    * sfml-graphics-s-d.lib
    * sfml-window-s-d.lib
    * sfml-audio-s-d.lib
    * sfml-system-s-d.lib
    * flac.lib
    * freetype.lib
    * jpeg.lib
    * ogg.lib
    * openal32.lib
    * vorbis.lib
    * vorbisenc.lib
    * vorbisfile.lib
    * opengl32.lib
    * winmm.lib
    * sfml-main-d.lib

* If you are using Visual Studio, go into Build/Project > Properties > C/C++ > Precompiled Headers > Precompiled Header and set it to "Not Using Precompiled Headers", as the source code is not set up to use this.  It would include Visual Studio-specific headers to use it, which we don't want.  
* Apply all the new settings.  
* Make sure your target platform is x86 and not x86-64  
* Make sure you are building in Debug mode, not Release  
* Build the project  
* SFEngine is now built statically, so you do not need to copy DLLs.  

With everything set up correctly, you should be able to run the Engine.