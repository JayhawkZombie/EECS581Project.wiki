##BaseUIElement  
---  
This is the base class from which UI elements are derived.  

These elements contain a number of methods, as well as function pointers that can be bound for custom behavior.  
The class derives from BaseEngineInterface, which means that every element contains an event handler.  
However, the callbacks in that event handler are used for the elements to do element behavior (like determining if the element was clicked on, was moused over, etc), and not for custom behavior outside of the element.  

The element contains a number of function pointers that can be bound, and those are used for custom behavior.  

Function pointers that can be bound:  
* OnMouseOver  
* OnMouseExit  
* OnMousePress  
* OnMouseRelease  
* OnFocusGained  
* OnFocusLost  

The UI Handler class, which handles managing event passing for a set of UI elements, has a single pointer to an element that is "focused".  That prevents all other elements from being notified of CLICK events, but does not prevent them from being notified of MouseOver or MouseLeft events.  When an element is given focus (usually when a mouse is clicked on them), then the OnFocusGained method is invoked, and when focus is lost (when clicking outside of the element) the OnFocusLost method is invoked.  There is no way to forcefully take focus at the moment.  

Each Element contains a set of MouseTargets and a set of RenderTargets  
The RenderTarget contains a pointer to a drawable element that will be drawn when the UI Handler containing the element is told to render itself.  
The MouseTarget contains a rectangular region in which the UI Handler will check for event occurrences.  If an event occurred outside that box, the element will not be notified.  Custom behavior can be bound to these.  

For example, a Button that wants to be notified when the mouse clicks on it (so that it can change its appearance to reflect that) can do so this way:  

    MouseTarget tgt;
    tgt.MousePressCallback = [this](...args...){this->HandleMousePress(...args...);};  

That mouse target's MousePressCallback function pointer would then be bound to invoke the HandleMousePress method of the button, and then the button can do whatever it needed to for that.  

For render targets:
    
    RenderTarget rtgt;  
    rtgt.SetDrawable(PtrToShape);  
    rtgt.SetDrawBounds(Some sf::FloatRect);  

That render target would then contain a pointer to the button it is supposed to draw, and a rectangle stored to tell where it was supposed to be rendered (the rectangle there can also allow clipping, so an element it rendered outside of a certain area).  

 