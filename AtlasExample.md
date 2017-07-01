# Atlas Example

Same as Sprite Example.
Atlas store several images on single texture. That can improve performance due
to reduced texture switches.

File atlasexample.cpp
```cpp
#include <vvv3d/vvv3d.h>
#include <vvv3d/std/sprites/sprite.h>

class HelloAtlas : public vvv3d::Engine
{
public:
    HelloAtlas(int argc, char** argv, const char* wname = "Vvv3d Hello Atlas");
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

HelloAtlas::HelloAtlas(int argc, char** argv, const char* wname)
    : Engine(argc, argv, wname), camera(), sprite()
{
    onResize(getViewportWidth(), getViewportHeight());
}

void HelloAtlas::initialSetup()
{
    vvv3d::ResourceManager& rm = getResourceManager();
    vvv3d::TextureManager&  tm = rm.getTextureManager();

    // Create texture Atlas of size 512x512 that hold list of images
    vvv3d::TextureAtlas ta(512, 512, {
                        "images/image1.png", "images/image2.png",
                        "images/image3.png", "images/image4.png",
                        "images/image5.png", "images/image6.png",
                        "images/image7.png", "images/image8.png",
                        "images/image9.png", "images/image10.png",
                        "images/image11.png", "images/image12.png",
                        "images/image13.png", "images/image14.png",
                        "images/image15.png",
                    });
    tm.addAtlas(std::move(ta));

    // get one of texture from atlas exactly the same as we done before in
    // Sprite Example
    const vvv3d::Texture& t = tm.get("images/image1.png");
    sprite.setTexture(t);
    sprite.transform.setScale(t.getWidth(), t.getHeight(), 0);
}

void HelloAtlas::onDraw()
{
    drawSprite(camera, sprite);
}

void HelloAtlas::onResize(int x, int y)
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
    HelloAtlas(argc, argv).run();
}
```

Build
```
g++ atlasexample.cpp -lvvv3d
```
