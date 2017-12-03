# Minimal App Example

File minapp.cpp
```cpp
#include <vvv3d/vvv3d.hpp>

// Subclass
class HelloWorld : public vvv3d::Engine
{
public:
    HelloWorld(int argc, char** argv, const char* wname = "Vvv3d Hello World");
    // Engine interface
protected:
    void initialSetup() override;
    void onDraw() override;
    void onResize(int x, int y) override;
};

HelloWorld::HelloWorld(int argc, char** argv, const char* wname)
    : Engine(argc, argv, wname)
{
}

// Override Engine interface
void HelloWorld::initialSetup() {}
void HelloWorld::onDraw() {}
void HelloWorld::onResize(int x, int y) {}

int main(int argc, char** argv)
{
    // Run your engine
    HelloWorld(argc, argv).run();
}
```

Build app:
```
g++ minapp.cpp -lvvv3d -lvvvcfg
```
