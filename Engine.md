##SFEngine  
---  
This the main Engine class.  

The Engine class contains the main logic to handle control flow, timing, window management, and thread execution.  

The class contains 3 public methods:  

    UINT32 Go(int argc, char **argv)  
    UINT32 Init(int argc, char **argv)  
    UINT32 Startup()  

The class contains 2 private methods:  

    void Shutdown()  
    void GameLoop()  

It also contains some other private methods, used for event handling:  

    void HandleWindowClosed();

    void HandleWindowResized();

    void HandleWindowLostFocus();

    void HandleWindowGainedFocus();

    void HandleMouseMovement(const sf::Vector2i &v);

    void HandleMousePress(const sf::Vector2i &v, const sf::Mouse::Button &b);

    void HandleMouseRelease(const sf::Vector2i &v, const sf::Mouse::Button &b);

    void HandleKeyPress(const sf::Keyboard::Key &k);  

    void HandleKeyRelease(const sf::Keyboard::Key &k);   

Each method comes paired with a function pointer with the same signature, used for binding its event handler to those methods  

    //bound to void HandleWindowClosed();
    std::function<void(void)> Callback_HandleWindowClosed;

    //bound to void HandleWindowResized();
    std::function<void(void)> Callback_HandleWindowResized;

    //bound to void HandleWindowLostFocus();
    std::function<void(void)> Callback_HandleWindowLostFocus;

    //bound to void HandleWindowGainedFocus();
    std::function<void(void)> Callback_HandleWindowGainedFocus;

    /bound to void HandleMouseMovement(const sf::Vector2i &v);
    std::function<void(const sf::Vector2i &v)> Callback_HandleMouseMovement;

    //bound to void HandleMousePress(const sf::Vector2i &v, const sf::Mouse::Button &b);
    std::function<void(const sf::Vector2i &v, const sf::Mouse::Button &b)> Callback_HandleMousePress;

    //bound to void HandleMouseRelease(const sf::Vector2i &v, const sf::Mouse::Button &b);
    std::function<void(const sf::Vector2i &v, const sf::Mouse::Button &b)> Callback_HandleMouseRelease;

    //bound to void HandleKeyPress(const sf::Keyboard::Key &k);
    std::function<void(const sf::Keyboard::Key &k)> Callback_HandleKeyPress;

    //bound to void HandleKeyRelease(const sf::Keyboard::Key &k);
    std::function<void(const sf::Keyboard::Key &k)> Callback_HandleKeyRelease;  

To start the engine, simply call `Engine.Go(argc, argv)` and pass the parameters from the command line arguments in `main`  

To Engine is designed to be modular, so pieces can be added without immense complications in the main engine logic  
See [Building off the Engine](https://github.com/JayhawkZombie/EECS581Project/wiki/Extending-off-the-Engine)  