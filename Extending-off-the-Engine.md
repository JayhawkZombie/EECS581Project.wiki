##Extending off the Engine  
---  
The engine is designed to be modular.  

Every class that is to speak with the engine must derive from `BaseEngineInterface`.  Outside of that, you are pretty much free to handle your internal logic as you see fit.  But keep performance in mind and DO NOT block the main thread with IO.  Do that in a separate thread.  

The engine reserves the right to cut you off if you are negatively impacting performance.  

For example, the UI Handler derives from `BaseEngineInterface`  

    class UIController : public BaseEngineInterface
    {
    public:  
      UIController();
      UIController(const UIController &) = delete;
      ~UIController();

      void AddElement(std::shared_ptr<BaseUIElement>);
      void TickUpdate(const double &delta);
      void Render();
      void OnShutDown();  

The required methods are implemented:  
* TickUpdate  
* Render  
* OnShutDown  

The UI Handler gets called from those 3 methods, then does its internal logic independent of the way the engine operates  

The UI Handler does see `SFEngine` as a friend class, so that `SFEngine` can access all of its private methods, but that is not required to extend off the engine.  