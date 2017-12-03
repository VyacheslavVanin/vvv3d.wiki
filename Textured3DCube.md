# Textured 3d cube

Very similar to simple 3d cube example.

File textured3dcube.cpp
```cpp
#include <vvv3d/vvv3d.hpp>

class TexturedCube : public vvv3d::Engine
{
public:
    TexturedCube(int argc, char** argv, const char* wname = "Vvv3d Textured Cube");
    // Engine interface
protected:
    void initialSetup() override;
    void onDraw() override;
    void onResize(int x, int y) override;

    vvv3d::Camera    camera;
    vvv3d::Geometry* cube;      // Mesh geometry
    vvv3d::Transform transform; // Model matrix
};

TexturedCube::TexturedCube(int argc, char** argv, const char* wname)
    : Engine(argc, argv, wname),
      camera(), cube(nullptr), transform() // initialize
{
}

static void initCubeGeometry()
{
    using namespace std;
    // Vertices:
    //    position       normal     texcoord
    //  (x,  y,  z,   nx, ny, nz,   u, v)
    static const GLfloat cubeVertices[] = {
         1.0,  1.0,  -1.0,  0.0,   0.0,   -1.0,  0.333134,  0.99980,
         1.0, -1.0,  -1.0,  0.0,   0.0,   -1.0,  0.00020,   0.99980,
        -1.0, -1.0,  -1.0,  0.0,   0.0,   -1.0,  0.00020,   0.666867,
        -1.0,  1.0,   1.0, -1.0,   0.0,    0.0,  0.99980,   0.00020,
        -1.0,  1.0,  -1.0, -1.0,   0.0,    0.0,  0.99980,   0.333134,
        -1.0, -1.0,  -1.0, -1.0,   0.0,    0.0,  0.666867,  0.333134,
         1.0, -1.0,  -1.0,  1.0,   0.0,    0.0,  0.333533,  0.333533,
         1.0,  1.0,  -1.0,  1.0,   0.0,    0.0,  0.666467,  0.333533,
         1.0,  1.0,   1.0,  1.0,   0.0,    0.0,  0.666467,  0.666467,
        -1.0, -1.0,  -1.0, -0.0,  -1.0,    0.0,  0.333533,  0.00020,
         1.0, -1.0,  -1.0, -0.0,  -1.0,    0.0,  0.666467,  0.00020,
         1.0, -1.0,   1.0, -0.0,  -1.0,    0.0,  0.666467,  0.333134,
         1.0,  1.0,   1.0,  0.0,   1.0,    0.0,  0.333134,  0.333533,
         1.0,  1.0,  -1.0,  0.0,   1.0,    0.0,  0.333134,  0.666467,
        -1.0,  1.0,  -1.0,  0.0,   1.0,    0.0,  0.00020,   0.666467,
         1.0, -1.0,   1.0, -0.0,   0.0,    1.0,  0.333133,  0.00020,
        -1.0,  1.0,   1.0, -0.0,   0.0,    1.0,  0.00020,   0.333134,
        -1.0, -1.0,   1.0, -0.0,   0.0,    1.0,  0.00020,   0.00020,
        -1.0, -1.0,   1.0, -1.0,   0.0,   -0.0,  0.666867,  0.00020,
         1.0,  1.0,   1.0,  0.0,   0.0,    1.0,  0.333134,  0.333134,
         1.0, -1.0,  -1.0,  1.0,   0.0,    0.0,  0.333533,  0.333533,
         1.0,  1.0,   1.0,  1.0,   0.0,    0.0,  0.666467,  0.666467,
         1.0, -1.0,   1.0,  1.0,   0.0,    0.0,  0.333533,  0.666467,
        -1.0,  1.0,   1.0,  0.0,   1.0,    0.0,  0.00020,   0.333533,
        -1.0, -1.0,   1.0, -0.0,  -1.0,    0.0,  0.333533,  0.333134,
        -1.0,  1.0,  -1.0,  0.0,   0.0,   -1.0,  0.333134,  0.666867,
    };
    static const size_t sizeOfVertices  = sizeof(cubeVertices);

    // Indeces
    static const GLuint cubeIndices[] = {
        0,   1,   2,  // One face of two triangles
        3,   4,   5,
        6,   7,   8,  // Second face of two triangles
        9,   10,  11,
        12,  13,  14, // Third face
        15,  16,  17,
        3,   5,   18, // ...
        15,  19,  16,
        20,  21,  22,
        12,  14,  23,
        9,   11,  24, // Sixth face of two triangles
        0,   2,   25,
    };
    static const size_t numIndices =
        sizeof(cubeIndices) / sizeof(cubeIndices[0]);

    // Create Geometry
    auto geom = make_unique<vvv3d::Geometry>(
        cubeVertices, sizeOfVertices, cubeIndices, numIndices,
        vvv3d::VertexAttributes(
            // Vertices consist of position (3*float), normale (3*float) and
            // texcoord (2*float)
            {vvv3d::VertexAttribDesc(vvv3d::ATTRIB_LOCATION::POSITION, 3, GL_FLOAT),
             vvv3d::VertexAttribDesc(vvv3d::ATTRIB_LOCATION::NORMAL, 3, GL_FLOAT),
             vvv3d::VertexAttribDesc(vvv3d::ATTRIB_LOCATION::TEXCOORD, 2, GL_FLOAT)
            }),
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
    uniform mat4 modelViewProjectionMatrix;
    uniform mat4 modelMatrix;
    uniform mat3 modelRotation;

    in vec3 va_position;
    in vec3 va_normal;
    in vec2 va_texCoord;
    out highp vec3  out_normal;
    out highp vec3  out_position;
    out highp vec2  out_texCoord;


    void main(void)
    {
        vec4 pos = vec4(va_position, 1);
        gl_Position  = modelViewProjectionMatrix*pos;
        out_position = (modelMatrix*pos).xyz;
        out_normal   = modelRotation * va_normal;
        out_texCoord = va_texCoord;
    }
    )";

    static const char* fsh = R"(
    #version 330 core
    precision mediump float;
    uniform float time;
    uniform sampler2D texture0;

    in  vec3 out_normal;
    in  vec3 out_position;
    in  vec2 out_texCoord;
    out vec4 color;

    vec3 lightPos = vec3(0, 0, -10);

    void main(void)
    {
        float lightIntensity = 70;
        vec3 toLight = lightPos - out_position;
        lightIntensity *= dot( normalize( toLight ), out_normal);
        lightIntensity /= dot( toLight, toLight );
        vec4 diffuseColor = texture2D( texture0, out_texCoord );
        vec3 colorComponent = diffuseColor.rgb;
        color = vec4( lightIntensity*colorComponent, diffuseColor.w);
    }
    )";
    auto& e = vvv3d::Engine::getActiveEngine();
    auto& sm = e.getResourceManager().getShaderManager();
    sm.addFromSource("cube", vsh, fsh);
    // Or load shader source from files:
    // sm.add("cube", "supervertexshader.vsh", "superfragmentshader.fsh");
}

static void initCubeTexture()
{
    auto& e = vvv3d::Engine::getActiveEngine();
    auto& tm = e.getResourceManager().getTextureManager();
    tm.add(vvv3d::makeDummyTexture(256,256,32), "dummy");
}

void TexturedCube::initialSetup()
{
    initCubeGeometry();
    initCubeShader();
    initCubeTexture();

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

void TexturedCube::onDraw()
{
    auto& e = vvv3d::Engine::getActiveEngine();
    auto& sm = e.getResourceManager().getShaderManager();
    auto& gm = e.getResourceManager().getGeometryManager();
    auto& tm = e.getResourceManager().getTextureManager();

    // Get shader
    auto& cubeShader   = sm.get("cube");

    // Get geometry
    auto& cubeGeometry = gm.get("cube");

    auto& texture = tm.get("dummy");

    // Setup shader data
    cubeShader.activate();
    cubeShader.setModelViewProjeciton(camera.getViewProjection()
                                      * transform.getModelMatrix());
    cubeShader.setModelRotation(transform.getRotationMatrix().getRotationPart());
    cubeShader.setTexture0(texture);

    // Draw
    cubeGeometry.draw();

    // Add some motion :)
    transform.rotate(0.05, 0.3, 0.1, 0.5);
}

void TexturedCube::onResize(int x, int y)
{
    // Update perspective projection on resize
    const float aspect = (float)x / (float)y;
    camera.setPerspective(45, aspect, 1e-3, 10000);
}

int main(int argc, char** argv)
{
    TexturedCube(argc, argv).run();
}
```

Build app:
```
g++ textured3dcube.cpp -lvvv3d -lvvvcfg
```
