##Rendering  
---  
The framework contains a number of methods for rendering, most of which do not have to be called manually, but will be called by the engine, UI handler, or other classes for you.  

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