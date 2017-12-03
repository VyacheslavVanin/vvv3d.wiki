# Simple 3d cube

File simple3dcube.cpp
```cpp
#include <vvv3d/vvv3d.hpp>

class HelloCube : public vvv3d::Engine
{
public:
    HelloCube(int argc, char** argv, const char* wname = "Vvv3d Hello Cube");
    // Engine interface
protected:
    void initialSetup() override;
    void onDraw() override;
    void onResize(int x, int y) override;

    vvv3d::Camera    camera;
    vvv3d::Geometry* cube;      // Mesh geometry
    vvv3d::Transform transform; // Model matrix
};

HelloCube::HelloCube(int argc, char** argv, const char* wname)
    : Engine(argc, argv, wname),
      camera(), cube(nullptr), transform() // initialize
{
}

static void initCubeGeometry()
{
    using namespace std;
    // Vertices:
    //            position                  color
    //  (x,          y,         z,         r, g, b)
    static const GLfloat cubeVertices[] = {
         1.000000,   1.000000, -1.000000,  1, 0, 0,
         1.000000,  -1.000000, -1.000000,  0, 1, 0,
        -1.000000,  -1.000000, -1.000000,  0, 0, 1,
        -1.000000,   1.000000, -1.000000,  1, 0, 0,
         1.000000,   1.000000,  1.000000,  0, 1, 0,
         1.000000,  -1.000000,  1.000000,  1, 0, 1,
        -1.000000,  -1.000000,  1.000000,  0, 1, 0,
        -1.000000,   1.000000,  1.000000,  0, 0, 1,
    };
    static const size_t sizeOfVertices  = sizeof(cubeVertices);

    // Indeces
    static const GLuint cubeIndices[] = {
        0, 1, 2,   0, 2, 3,    // One face of two triangles
        4, 7, 6,   4, 6, 5,    // Second face of two triangles
        0, 4, 5,   0, 5, 1,    // Third face
        1, 5, 6,   1, 6, 2,    // ...
        2, 6, 7,   2, 7, 3,
        4, 0, 3,   4, 3, 7,    // Sixth face of two triangles
    };
    static const size_t numIndices =
        sizeof(cubeIndices) / sizeof(cubeIndices[0]);

    // Create Geometry
    auto geom = make_unique<vvv3d::Geometry>(
        cubeVertices, sizeOfVertices, cubeIndices, numIndices,
        vvv3d::VertexAttributes(
            // Vertices consist of position (3*float) and color (3*float)
            {vvv3d::VertexAttribDesc(vvv3d::ATTRIB_LOCATION::POSITION, 3, GL_FLOAT),
             vvv3d::VertexAttribDesc(vvv3d::ATTRIB_LOCATION::COLOR, 3, GL_FLOAT) }),
        GL_TRIANGLES);

    auto& e = vvv3d::Engine::getActiveEngine();
    vvv3d::ResourceManager& rm =  e.getResourceManager();
    vvv3d::GeometryManager& gm = rm.getGeometryManager();
    gm.add("cube", std::move(geom));
}

// Create shader from GLSL source
static void initCubeShader()
{
    static const char* vsh = R"(
    #version 330 core
    uniform mat4 viewProjectionMatrix;
    uniform mat4 modelMatrix;

    in vec3 va_position;
    in vec3 va_color;
    out highp vec3  out_color;

    void main(void)
    {
        gl_Position  = viewProjectionMatrix*modelMatrix*vec4(va_position, 1);
        out_color = va_color;
    }
    )";

    static const char* fsh = R"(
    #version 330 core
    precision mediump float;

    in  vec3 out_color;
    out vec4 color;

    void main(void)
    {
        color = vec4(out_color, 1);
    }
    )";
    auto& e = vvv3d::Engine::getActiveEngine();
    auto& sm = e.getResourceManager().getShaderManager();
    sm.addFromSource("cube", vsh, fsh);
    // Or load shader source from files:
    // sm.add("cube", "supervertexshader.vsh", "superfragmentshader.fsh");
}


void HelloCube::initialSetup()
{
    initCubeGeometry();
    initCubeShader();

    // Setup camera
    const float aspect = (float)getViewportWidth() / (float)getViewportHeight();
    camera.setPerspective(90, aspect, 0, 100);
    camera.lookAt(vvv::vector3f(0, 0, -10),
                  vvv::vector3f(0, 0,   0),
                  vvv::vector3f(0, 1,   0));

    // Setup transform for cube
    transform.setPosition(0, 0, 0);
    transform.setScale(2, 2, 2);
}

void HelloCube::onDraw()
{
    auto& e = vvv3d::Engine::getActiveEngine();
    auto& sm = e.getResourceManager().getShaderManager();
    auto& gm = e.getResourceManager().getGeometryManager();

    // Get shader
    auto& cubeShader   = sm.get("cube");

    // Get geometry
    auto& cubeGeometry = gm.get("cube");

    // Setup shader data
    cubeShader.activate();
    cubeShader.setModel(transform.getModelMatrix());
    cubeShader.setViewProjection(camera.getViewProjection());

    // Draw
    cubeGeometry.draw();

    // Add some motion :)
    transform.rotate(0.05, 0.3, 0.1, 0.5);
}

void HelloCube::onResize(int x, int y)
{
    // Update perspective projection on resize
    const float aspect = (float)x / (float)y;
    camera.setPerspective(45, aspect, 1e-3, 10000);
}

int main(int argc, char** argv)
{
    HelloCube(argc, argv).run();
}
```

Build app:
```
g++ simple3dcube.cpp -lvvv3d -lvvvcfg
```
