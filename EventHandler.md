##EventHandler  
---  
EventHandler is the class in the Engine directly responsible for handling events (hence the name).  

The class contains a set of member methods, which the engine can call directly, and a set of function pointers, which can be rebound to invoke custom behavior.  

###Methods  
void BindCallback(Events type, function_pointer)  
There are 4 of these methods, each of which takes a function pointer of a different signature  

These are called to bind the function pointers stored in the event handler  
The possible event types are:  
* MouseDown  
* MouseRelease  
* MouseOver  
* MouseExit  
* MouseMoved  
* KeyPressed  
* KeyReleased  
* TextEntered  
* WindowResized  
* LostFocus  
* GainedFocus  
* WindowClosed  
* MouseScrolled  

With most object, no callback needs to be bound for the WindowClosed, LostFocus, and GainedFocus callbacks, since the engine core will handle those directly.  If you bind them, your methods will never be called anyway.  

example:  

    void MyClass::KeyWasPressed(const sf::Keyboard::Key &key)...  
    
    //somewhere else in code, like on constructor  
    std::function<void(const sf::Keyboard::key &key)> callbackPointer = std::bind(&MyClass::KeyWasPressed, this, std::placeholders::_1);  
    MyHandler.BindCallback(Events::KeyPressed, callbackPointer);  

Or you can use Lambas, which I think look a lot cleaner  
  
    void MyClass::KeyWasPressed(const sf::Keyboard::Key &key)...  
    
    //Somewhere else in code  
    MyHandler.BindCallback(Events::KeyPressed, 
        [this](const sf::Keyboard::Key &key)
        {
          this->KeyWasPressed(key);
        }
    );  

In any case, use BindCallback to bind a function pointer to be called when a specific event occurs (and an engine level above yours hasn't already consumed that event)  

Callbacks that can be rebound:  
* ftnCallback_MouseMovement    
* ftnCallback_MouseOver  
* ftnCallback_MouseExit  
* ftnCallback_MousePress  
* ftnCallback_MouseRelease  
* ftnCallback_MouseScroll  
* ftnCallback_KeyPress  
* ftnCallback_KeyRelease  
* ftnCallback_TextEntered  
* ftnCallback_WindowClosed  
* ftnCallback_WindowResized  

In addition, there are member methods in the event handler class that are called by the engine itself, which cannot be rebound.  These methods are a way for the event handler to do something it needs to in addition to allowing custom behavior.  For game objects in a level, none will ever need to use those methods.  By default, those methods will simply invoke the callbacks that were bound for custom behavior and do nothing else.  