# Gui Example

File guiexample.cpp
```cpp
#include <vvv3d/vvv3d.hpp>
#include <vvv3d/vvv3dgui.hpp>

class HelloGui : public vvv3d::Engine
{
public:
    HelloGui(int argc, char** argv, const char* wname = "Vvv3d Hello Gui");

    // Engine interface
protected:
    void initialSetup() override;
};

HelloGui::HelloGui(int argc, char** argv, const char* wname)
    : Engine(argc, argv, wname)
{ }

void HelloGui::initialSetup()
{
    // There two ways
    // 1. use declarative way
    auto markdown = R"(
forms
    view type="panel" x=300 y=20 color="1177DD"
        title type="label" text="Declarative Demo" font="bold"
        label1 type="label" text="Label demo"
        hl type="hlayout" padding=15
            button1 type="button" text="Button1"
            button2 type="button" text="Button2"
        le type="lineedit" text="LineEdit Demo"
        le2 type="lineedit" text="Custom Colors Demo",
                            bgcolor="gray", color="red",
                            cursor_color="lime" halign="center"
    )";
    gui().load(markdown);

    // Access widgets from markdown
    auto b1 = gui().get<vvv3d::ButtonText>("button1");
    auto b2 = gui().get<vvv3d::ButtonText>("button2");
    b1->addOnClickAction([this](){gui().setText("label1", "Button1 pressed");});
    b2->addOnClickAction([this](){gui().setText("label1", "Button2 pressed");});
    
    auto le = gui().get<vvv3d::LineEdit>("le");
    le->addOnPressEnterAction(
            [this](const auto& text) {
                gui().setText("label1", text);
                gui().setText("le", "");
            });
    
    // 2. or create widgets by hands
    auto vl = new vvv3d::VerticalLayout();
    auto panel = new vvv3d::Panel(
        vl, new vvv3d::ColorRectWidget(vvv3d::Color(0.1, 0.8, 0.6, 0.5)));
    panel->setBorder(15);

    panel->setPosition(20, 20);
    panel->setSize(250, 200);

    auto* text = new vvv3d::TextWidget("Hello World!!!");
    text->setSize(250, 5);

    auto hl = new vvv3d::HorizontalLayout();
    hl->setPadding(10);

    auto button1 = new vvv3d::ButtonText("Button 1");
    button1->addOnClickAction([text]() { text->setText("Button 1 pressed"); });

    auto button2 = new vvv3d::ButtonText("Button 2");
    button2->addOnClickAction([text]() { text->setText("Button 2 pressed"); });

    auto line_edit = new vvv3d::LineEdit();
    line_edit->setSize(250, 30);
    line_edit->addOnPressEnterAction(
        [text](const std::string& str) { text->setText(str); });

    hl->addWidget(button1);
    hl->addWidget(button2);
    panel->addWidget(text);
    panel->addWidget(hl);
    panel->addWidget(line_edit);

    gui().addWidget(panel);
}

int main(int argc, char** argv)
{
    HelloGui(argc, argv).run();
}
```

Build
```
g++ guiexample.cpp -lvvv3d -lvvvcfg
```

Result:

[[gui_example.png]]