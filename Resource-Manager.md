##Resource Manager  
--- 
The Engine contains a multi-threaded resource manager and loader that you should take advantage of.  Loading items from disk, especially textures and large configuration files, is quite slow.  Loading should be done in a thread that is not the main thread so that the Engine can continue to operate smoothly.  

The Engine can only respond to events and render from inside the main thread, so blocking the main thread with file IO will stall the main thread and can lead to a multitude of negative issues:  

* FPS Stuttering  
* Slow animations  
* Missed events  
* Barrage of events that piled up  
* Process marked unresponsive  
* Process killed  

The worst thing would be if the Engine's main process was killed or marked as unresponsive.  Thus, all file IO should be done in a separate thread.  
The resource manager does this and had a dedicated thread that can be woken up when there are new resources in the queue.  

To use the resource manager, include the `SFEngine/Source/Headers/Resources/ResourceManager.h` file (though you shouldn't have to if you have already included the `BaseEngineInterface.h` file)  
The following methods are available for you to use:  

    void RequestTexture(const std::string &filepath, const std::string &ID, 
                        std::function<void(std::shared_ptr<sf::Texture>, const std::string &)> callback);  
    void RequestFont(const std::string &filepath, const std::string &ID, 
                        std::function<void(std::shared_ptr<sf::Font>, const std::string &)> callback);  
    void RequestVertexShader(const std::string &filepath, const std::string &ID, 
                        std::function<void(std::shared_ptr<sf::Shader>, const std::string &)> callback);  
    void RequestFragmentShader(const std::string &filepath, const std::string &ID, 
                        std::function<void(std::shared_ptr<sf::Texture>, const std::string &)> callback);  

Methods for requesting a whole chunk of resources at once are also available:  

    void RequestTexture(std::vector<DoubleStringPair> &Info, 
                        std::function<void(std::shared_ptr<sf::Texture>, const std::string &)> callback);  
    void RequestFont(std::vector<DoubleStringPair> &Info, 
                        std::function<void(std::shared_ptr<sf::Font>, const std::string &)> callback);  
    void RequestVertexShader(std::vector<DoubleStringPair> &Info, 
                        std::function<void(std::shared_ptr<sf::Shader>, const std::string &)> callback);  
    void RequestFragmentShader(std::vector<DoubleStringPair> &Info, 
                        std::function<void(std::shared_ptr<sf::Texture>, const std::string &)> callback);  

`DoubleStringPair` is just a typedef'd `std::pair<std::string, std::string>` to make it more readable.  `DoubleStringPair.first` is the filepath, and `DoubleStringPair.second` is the ID you chose for the resource.  

You can also poll the size of the pools the resource manager is currently managing:  

    std::size_t GetSizeOfTexturePool() const;  
    std::size_t GetSizeOfVertexShaderPool() const;  
    std::size_t GetSizeOfFragmentShaderPool() const;  
    std::size_t GetSizeOfFontPool() const;  

Each method returns the number of bytes used in the heap to store each of those items.  

Of important note is the face that the callbacks you send have this signature:  

    void SomeName(std::shared_ptr<ResourceType>, const std::string &ID)  

Almost all dynamic resources in this engine are allocated using "smart pointers", in this case `std::shared_ptr` because everything containing a reference to the resource needs to be in control of the lifetime of the resource.  One can use `std::unique_ptr` is you want the memory managed and want to enforce that only one reference control the lifetime of the resource.  

Example Usage:  

    std::shared_ptr<sf::Texture> someTexture;  
    ResourceManager->RequestTexture("Filepath", "SomeID", 
                                    [this](std::shared_ptr<sf::Texture> ptr, const std::string &str) 
                                          {this->SomeCallback(ptr, str);}
                                    );  
    //Alternative syntax  
    std::function<void(std::shared_ptr<sf::Texture>, const std::string &str) callback = std::bind(&MyClass::SomeCallback, this, std::placeholders::_1, std::placeholders::_2);  

    //Elsewhere in code
    SomeCallback(std::shared_ptr<sf::Texture> tex, const std::string &ID)  
    {
      myShape.setTexture(tex.get());
    }  

Exactly what syntax you use is, for now, an area of little concern.  I prefer the first, as the syntax seems far less verbose, but that is a topic for discussion outside this document.  
When you request a resource, you must give the file path, and an ID to identify it with.  Choose some unique ID, because the resource manager will first search to see if a resource exists in the pool before loading.  If a resource exists with  that ID, the pointer to that resource will be given to you instead of a pointer to the resource you really wanted.  
When your callback is invoked, after the resource is done loading, the ID is sent back to you so that you know which resource was given to you.  This is more helpful if you request many resource of the same type (like a chunk of textures) so that you are aware of which one you are getting and you can use it appropriately.  

Do not store the pointer that the `std::shared_ptr` contains internally (ie do not store the pointer retrieved by calling `.get()`.  Always just save the smart pointer given to you  

    SomeCallback(std::shared_ptr<sf::Texture> tex, const std::string &ID)  
    {
      mySharedPtr = tex;
    } 