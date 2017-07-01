# Gui Example

File guiexample.cpp
```cpp
#include <vvv3d/vvv3d.h>
#include <vvv3d/vvv3dgui.h>

class HelloWorld : public vvv3d::Engine
{
public:
    HelloWorld(int argc, char** argv, const char* wname = "Vvv3d Hello World");

    // Engine interface
protected:
    void initialSetup() override;
    void onDraw() override;
    void onResize(int x, int y) override;

private:
    // Add Gui layer
    GuiLayer gui;
};

HelloWorld::HelloWorld(int argc, char** argv, const char* wname)
    : Engine(argc, argv, wname), gui()
{
    onResize(getViewportWidth(), getViewportHeight());
}

void HelloWorld::initialSetup()
{
    // Add widgets
    auto vl = new VerticalLayout();
    vl->setExpandToFitContent(true);
    auto panel = new Panel(vl,
                           new ColorRectWidget(vvv3d::Color(0.1, 0.8, 0.6, 0.5)));

    panel->setPosition(20, 20);
    panel->setSize(300, 200);

    auto* text = new TextWidget("Hello World!!!");
    text->setSize(250, 5);

    auto hl = new HorizontalLayout();
    hl->setPadding(10);

    auto button1 = new ButtonText("Button 1");
    button1->addOnClickAction([text]()
                              {text->setText("Button 1 pressed");});

    auto button2 = new ButtonText("Button 2");
    button2->addOnClickAction([text]()
                              {text->setText("Button 2 pressed");});

    auto le = new LineEdit();
    le->setSize(250, 30);
    le->addOnPressEnterAction([text](const std::string& str)
                              {text->setText(str);});

    hl->addWidget(button1);
    hl->addWidget(button2);
    panel->addWidget(text);
    panel->addWidget(hl);
    panel->addWidget(le);

    gui.addWidget(panel);
    gui.setVisible(true);
}

void HelloWorld::onDraw()
{
    // Draw gui
    gui.draw();

    // Process input
    gui.processInputEvents(getInput());
}

void HelloWorld::onResize(int x, int y)
{
    // Resize Gui layer on resize window
    gui.resize(x, y);
}

int main(int argc, char** argv)
{
    HelloWorld(argc, argv).run();
}
```

Build
```
g++ guiexample.cpp -lvvv3d
```
