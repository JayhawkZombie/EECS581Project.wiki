##Rendering  
---  
The framework contains a number of methods for rendering.  Every method internally calls down to `RenderSFDrawable`, since every primitive being rendered here derives from that class.  

Inside the namespace are the methods:  

    Render::RenderText(sf::Text *ptr)  
    Render::RenderShape(sf::Shape *ptr)  
    Render::RenderVertices(sf::VertexArray *ptr)  
    Render::RenderSprite(sf::Sprite *ptr)  
    Render::RenderSFDrawable(sf::Drawable *ptr)  

Each method also contains a different version with a second parameter taking a sf::FloatRect with the clipping bounds for the object to be rendered  

    Render::RenderText(sf::Text *ptr, const sf::FloatRect &bounds)  
    Render::RenderShape(sf::Shape *ptr, const sf::FloatRect &bounds)   
    Render::RenderVertices(sf::VertexArray *ptr, const sf::FloatRect &bounds)  
    Render::RenderSprite(sf::Sprite *ptr, const sf::FloatRect &bounds)  
    Render::RenderSFDrawable(sf::Drawable *ptr, const sf::FloatRect &bounds)  

To utilize these methods, include the `SFEngine/Source/Headers/Render/Render.h` file, and pass a pointer to the primitive that you wish to draw.  For example:  

    sf::RectangleShape myShape;  
    //...Do stuff, set its size, color, etc
    Render::RenderShape(&myShape);  

You can set a bounding box, so that the element does not get drawn outside of that rectangular region  

    sf::RectangleShapy myShape;
    sf::FloatRect myBounds(100 /*Left*/, 100 /*Top*/, 200 /*Height*/, 400 /*Width*/);
    ///Do stuff
    Render::RenderShape(&myShape, myBounds);  