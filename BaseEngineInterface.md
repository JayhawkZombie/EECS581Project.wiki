BaseEngineInterface  
---  
This class is the highest-level that the engine can directly communicate with.  


###Methods  
3 methods are contained in the class that must be overwritten by anything that derives from it  

* void TickUpdate(double delta)  
  * Called every frame, with the amount of time passed since the last frame was updated  
* void Render()  
  * Called every frame to tell elements to render themselves  
* void OnShutdown()  
  * Called when the engine is shutting down to tell elements to clean up their resources  

###Event Handler  
Every instance of an object derived from this contains an EventHandler object, which can be used to notify the object that an event occurred