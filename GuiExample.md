# Gui Example

File guiexample.cpp
```cpp
#include <vvv3d/vvv3d.h>
#include <vvv3d/vvv3dgui.h>

class HelloGui : public vvv3d::Engine
{
public:
    HelloGui(int argc, char** argv, const char* wname = "Vvv3d Hello Gui");

    // Engine interface
protected:
    void initialSetup() override;
    void onDraw() override;
    void onResize(int x, int y) override;

private:
    vvv3d::GuiLayer gui;
};

HelloGui::HelloGui(int argc, char** argv, const char* wname)
    : Engine(argc, argv, wname), gui()
{
    onResize(getViewportWidth(), getViewportHeight());
}

void HelloGui::initialSetup()
{
    auto vl = new vvv3d::VerticalLayout();
    vl->setExpandToFitContent(true);
    auto panel = new vvv3d::Panel(
        vl, new vvv3d::ColorRectWidget(vvv3d::Color(0.1, 0.8, 0.6, 0.5)));

    panel->setPosition(20, 20);
    panel->setSize(300, 200);

    auto* text = new vvv3d::TextWidget("Hello World!!!");
    text->setSize(250, 5);

    auto hl = new vvv3d::HorizontalLayout();
    hl->setPadding(10);

    auto button1 = new vvv3d::ButtonText("Button 1");
    button1->addOnClickAction([text]() { text->setText("Button 1 pressed"); });

    auto button2 = new vvv3d::ButtonText("Button 2");
    button2->addOnClickAction([text]() { text->setText("Button 2 pressed"); });

    auto le = new vvv3d::LineEdit();
    le->setSize(250, 30);
    le->addOnPressEnterAction(
        [text](const std::string& str) { text->setText(str); });

    hl->addWidget(button1);
    hl->addWidget(button2);
    panel->addWidget(text);
    panel->addWidget(hl);
    panel->addWidget(le);

    gui.addWidget(panel);
    gui.setVisible(true);
}

void HelloGui::onDraw()
{
    gui.draw();
    gui.processInputEvents(getInput());
}

void HelloGui::onResize(int x, int y)
{
    gui.resize(x, y);
}

int main(int argc, char** argv)
{
    HelloGui(argc, argv).run();
}
```

Build
```
g++ guiexample.cpp -lvvv3d
```
