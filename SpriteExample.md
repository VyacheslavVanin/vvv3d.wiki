# Simple Sprite Example

File spriteexample.cpp
```cpp
#include <vvv3d/vvv3d.h>
#include <vvv3d/std/sprites/sprite.h>

class HelloSprite : public vvv3d::Engine
{
public:
    HelloSprite(int argc, char** argv, const char* wname = "Vvv3d Hello Sprite");
    // Engine interface
protected:
    void initialSetup() override;
    void onDraw() override;
    void onResize(int x, int y) override;
private:
    // Camera to watch on our sprite
    vvv3d::Camera camera;

    // Our sprite
    vvv3d::Sprite sprite;
};

HelloSprite::HelloSprite(int argc, char** argv, const char* wname)
    : Engine(argc, argv, wname), camera(), sprite()
{
    onResize(getViewportWidth(), getViewportHeight());
}

void HelloSprite::initialSetup()
{
    vvv3d::ResourceManager& rm = getResourceManager();
    vvv3d::TextureManager&  tm = rm.getTextureManager();

    // Create dummy texture ("black-white checker desk")
    tm.add(vvv3d::makeDummyTexture(256, 256, 32), "coolimage");
    // or you can do
    // tm.add("mycoolimage.png", "coolimage");
    // or just
    // tm.add("mycoolimage.png");

    const vvv3d::Texture& t = tm.get("coolimage");
    sprite.setTexture(t); // Or "coolimiage" or "mycoolimage.png"
    sprite.transform.setScale(t.getWidth(), t.getHeight(), 0);
}

void HelloSprite::onDraw()
{
    // Draw sprite using camera
    drawSprite(camera, sprite);
}

void HelloSprite::onResize(int x, int y)
{
    const float left = -x / 2;
    const float right = x + left;
    const float top = y / 2;
    const float bottom = top - y;
    // Update camera limits
    camera.setOrtho(left, right, bottom, top, -100, 100);
}

int main(int argc, char** argv)
{
    HelloSprite(argc, argv).run();
}
```

Build
```
g++ spriteexample.cpp -lvvv3d
```
