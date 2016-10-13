##How to Install/Run the Engine

---  

This is is pre-pre-pre-pre-alpha.  If you feel so daring, you can do the following to install it.  

---  

You will need SFML present on your system if you wish to compile the source code, and you will need a compiler compliant with the C++14 specification.  So...don't use Borland or DevC++.  GCC(either MinGW or TDM)/VisualStudio are what I'd recommend, and those are the only binaries distributed by the SFML devs.  
You will also need a video card compliant with OpenGL 1.1.  
[SMFL](http://www.sfml-dev.org/download/sfml/2.4.0/)  
The Engine was recently updated to ensure compatibility with SFML 2.4.0, the latest stable release.  
If pre-built binaries are present for your system/compiler, download those.  If not, you will need to [compile SFML](http://www.sfml-dev.org/tutorials/2.4/compile-with-cmake.php) yourself.  

Once you have the binaries, place them somewhere on your system.  I'll use D:\SFML here.  

* Create a new project for your IDE.  
* Open your project settings and add the D:\SFML\include folder to your include/search directories.  For Visual Studio, this is under Build/Project > Properties > C/C++ > General > Additional Include Directories  
* Open your project settings and add the D:\SFML\lib folder to your linker's library directories.  For Visual Studio, this is under Build/Project > Properties > Linker > General > Additional Library Directories  
* In the Linker settings, you'll need to add the dependencies.  In Visual Studio, this is in Build > Properties > Linker > Input > Additional Dependeicies  
  * Include the following dependencies:  
    * sfml-graphics-d.lib  
    * sfml-window-d.lib  
    * sfml-audio-d.lib
    * sfml-system-d.lib  
    * opengl32.lib  
    * freetype.lib  
    * jpeg.lib  
    * openal32.lib  
    * flac.lib  

* If you are using Visual Studio, go into Build/Project > Properties > C/C++ > Precompiled Headers > Precompiled Header and set it to "Not Using Precompiled Headers", as the source code is not set up to use this.  It would include Visual Studio-specific headers to use it, which we don't want.  
* Apply all the new settings.  
* Make sure your target platform is x86 and not x86-64  
* Make sure you are building in Debug mode, not Release  
* Build the project  
* Copy the following DLLs to the folder where the executable was created  
  * openal32.dll  
  * sfml-audio-d-2.dll  
  * sfml-graphics-d-2.dll  
  * sfml-system-d-2.dll  
  * sfml-window-d-2.dll  
  * sfml-network-d-2.dll  (we aren't using the network module yet, but we might later)  

With the DLLs in place, you should be able to run the engine