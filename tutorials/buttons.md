# Buttons
One of the most common UI elements in GD is the humble **button**. I'm sure you already know what it is, so let's get straight to the point.

GD traditionally creates its buttons using the `CCMenuItemSpriteExtra` class, which is a GD-specific derivation of `CCMenuItemSprite`. They are, however, quite tedious to work with. Since they are a `CCMenuItem`, they **must be a child of `CCMenu` in order to work**, and writing callbacks requires making a separate callback function, which can make your code unnecessarily verbose.

To solve this, Geode provides an easy-to-use alternative to `CCMenuItemSpriteExtra` called `geode::Button`. They are not a `CCMenuItem`, so **they do not need to be a child of `CCMenu` to work**. They also do not require a separate callback function, and instead use **lambda callbacks** (see ["Callbacks"](#callbacks) for more info).

If you still need to use `CCMenuItemSpriteExtra`, see the [**CCMenuItemSpriteExtra**](#using-ccmenuitemspriteextra) section.

## Creating buttons
Let's say we want to create a button with some text and a standard button background. The most common option is GD's `ButtonSprite` class, however, you can also use Geode's [`ButtonBackgroundSprite`](https://docs.geode-sdk.org/classes/geode/ButtonBackgroundSprite/) class.
```cpp
bool MyLayer::init() {
    // ...

    // This creates our sprite
    auto btnSpr = ButtonBackgroundSprite::create("Hi mom!", "goldFont.fnt");

    // Use `createWithNode` if you want to create the button with a node (`CCNode`).
    // `ButtonBackgroundSprite` here is a node.
    auto btn = Button::createWithNode(btnSpr, [](Button*) {
        // This is our callback!
        log::info("My button was pressed!");
    });
    this->addChild(btn);
    
    // ...
}
```

This creates a button with the caption `Hi mom!`.

## Using Sprites
Let's say we instead want to make a button with the standard play button sprite. You *could* make a `CCSprite` and pass it to `Button::createWithNode`, however, you can also use `Button::createWithSprite` and `Button::createWithSpriteFrameName`.

```cpp
bool MyLayer::init() {
    // ...

    // If the sprite is in a sprite sheet we use "Button::createWithSpriteFrameName"
    // "GJ_playBtn2_001" *is* in a sprite sheet so we create the button like this
    auto btn = Button::createWithSpriteFrameName(
        "GJ_playBtn2_001.png",
        [](Button*) {
            log::info("My button was pressed!");
        }
    );
    this->addChild(btn);
    
    // ...
}
```

This creates a button with the standard play button sprite.

## Using Labels
Sometimes when making mods you will find yourself wanting to add clickable text (like the username labels in comments). You *could* make a `geode::Label` and pass it to `Button::createWithNode`, however, you can also use `Button::createWithLabel`.

```cpp
bool MyLayer::init() {
    // ...
     
    auto btn = Button::createWithLabel(
        "Here's some text!",
        "goldFont.fnt", // The label's font
        [](Button*) {
            log::info("My button was pressed!");
        }
    );
    this->addChild(btn);
    
    // ...
}
```

This will create a button with a label as its child. Do note that **this is not the same as using `ButtonSprite` or `ButtonBackgroundSprite`**

## Callbacks
Button callbacks are passed as the last parameter to the `Button` class. `Button` uses **lambda callbacks** instead of the usual menu selector callbacks used in `CCMenuItemSpriteExtra`. Since lambdas are treated as objects, you can also store lambdas as variables.

```cpp
// "Button*" is required for button callbacks, more info below
auto cb = [](Button*) {
    log::info("My precious callback!");
};

auto btn = Button::createWithNode(
    /* sprite */,
    std::move(cb) // You generally don't want to copy a lambda
);
```

You can view more info about lambdas [here](https://www.w3schools.com/cpp/cpp_functions_lambda.asp)

### Captures
Sometimes you'll find yourself wanting to access aditional variables through lambdas. For example, let's say we want to make a basic click counter. For that we would need the callback to increment the click counter by 1 and edit the click counter label. To solve this, we can use **lambda captures**.

All lambdas start with the **capture clause**, which are the square brackets at the beginning of the lambda. In there we can specify all of the variables we want to capture. In this case however we're only interested in capturing the current layer we're in, so we can access its members. So we can capture the `this` pointer to access those members. Here's a basic click counter using captures:

```cpp
class MyLayer : public CCLayer {
protected:
    int m_counter = 0; // The click counter
    Label* m_label; // The label that displays the number of clicks

    bool init() {
        if (!CCLayer::init()) return false;

        m_label = Label::create("Click the label to start", "bigFont.fnt");
        m_label->setPosition(100.f, 150.f);
        this->addChild(m_label);

        auto btn = Button::createWithNode(
            ButtonBackgroundSprite::create("Click me!", "goldFont.fnt"),
            [this](Button*) {
                // Since we captured "this" we can now access our class' members!
                m_counter++;
                m_label->setText(
                    fmt::format(
                        "You clicked {} time{}",
                        m_counter, m_counter > 1 ? "s" : ""
                    ),
                );
            }
        )
        btn->setPosition(100.f, 100.f);
        this->addChild(btn);

        return true;
    }
};
```

### The Sender
Button callbacks take in a `Button*` parameter. This is known as **the sender**. The sender is a pointer to the button that triggered the callback. We can use this to modify the button whenever it gets clicked. To demonstrate this, here's the previous click counter example, except this time, **the counter is displayed in the button itself**:

```cpp
class MyLayer : public CCLayer {
protected:
    int m_counter = 0;

    bool init() {
        if (!CCLayer::init()) return false;

        auto btn = Button::createWithNode(
            ButtonBackgroundSprite::create("Click me!", "goldFont.fnt"),
            [this](Button* sender) {
                m_counter++;

                // Only use "static_cast" if you're the one who owns the button, otherwise use "typeinfo_cast".
                auto spr = static_cast<ButtonBackgroundSprite*>(sender->getDisplayNode());
                spr->setString(
                    fmt::format(
                        "You clicked {} time{}",
                        m_counter, m_counter > 1 ? "s" : ""
                    ),
                );
            }
        )
        btn->setPosition(100.f, 100.f);
        this->addChild(btn);
         
        return true;
    }
};
```

### "Shared" callbacks
Sometimes you may run into cases where two buttons do the same thing (but maybe a little bit differently). For instance, suppose we want to extend the click counter with a decrement button as well. You *could* write a separate callback for both, but then if you want to edit something in the callback, you'd have to edit it on **all** callbacks, which would be redundant. You can however make a "shared" callback function which you'd call in every button's callback.

```cpp
class MyLayer : public CCLayer {
protected:
    int m_counter = 0;
    Label* m_label = nullptr; // Label that displays the number of clicks

    // Our "shared" callback
    void updateCounter(int delta) {
        m_counter += delta;
        m_label->setText(fmt::format("Clicked: {}", m_counter));
    }

    bool init() {
        if (!CCLayer::init()) return false;

        m_label = Label::create("Clicked: 0", "bigFont.fnt");
        m_label->setPosition(100.f, 150.f);
        this->addChild(m_label);

        // Increment button
        auto incrementBtn = Button::createWithNode(
            ButtonSprite::create("+1"),
            // We call our shared callback here
            [this](Button*) { this->updateCounter(1); }
        );
        incrementBtn->setPosition(100.f, 100.f);
        this->addChild(incrementBtn);

        // Decrement button
        auto decrementBtn = Button::createWithNode(
            ButtonSprite::create("-1"),
            [this](Button*) { this->updateCounter(-1); }
        );
        decrementBtn->setPosition(100.f, 60.f);
        this->addChild(decrementBtn);

        return true;
    }
};
```

## Using CCMenuItemSpriteExtra
> :information_source: It is **recommended** you use [`CCMenuItemExt`](#ccmenuitemext) for making your own `CCMenuItemSpriteExtra` buttons, as they remove a lot of the boilerplate that comes with menu selectors

Throughout this tutorial we've been using Geode's `Button` class for all of our button needs. However it is still worth knowing how to use GD's `CCMenuItemSpriteExtra` class, or at least the basics of it. This is because **you'll likely have to interact with `CCMenuItemSpriteExtra` (to an extent) when modding** (especially when hooking). Here's an example of a simple button using `CCMenuItemSpriteExtra`:

```cpp
class MyLayer : public CCLayer {
protected:
    bool init() {
        // ...
        
        auto btn = CCMenuItemSpriteExtra::create(
            ButtonBackgroundSprite::create("Hi mom!", "goldFont.fnt"),
            this,
            // CCMenuItemSpriteExtra uses menu selectors for callbacks, more info about them below
            menu_selector(MyLayer::onButton)
        );

        // Since "CCMenuItemSpriteExtra" is a "CCMenuItem", we need a "CCMenu" to hold our button
        auto menu = CCMenu::create();
        menu->addChild(btn);
        
        this->addChild(menu);
        
        // ...
    }

    void onButton(CCObject*) {
        log::info("My button was pressed!");
    }
};
```

This creates a `CCMenuItemSpriteExtra` with the caption `Hi mom!`.

> :warning: If you want to make a `CCMenuItem` bigger or smaller, **resize the sprite, not the button**. This is because scaling the button itself **will cause its scale to reset when it is clicked**. Geode's `Button` class does not have this limitation and can be scaled directly

## Menu Selectors
`CCMenuItemSpriteExtra` callbacks are called **menu selectors**, and are passed as the third argument to `CCMenuItemSpriteExtra::create`. Menu selectors are non-static class member functions that return `void` and take a single `CCObject*` parameter. For example, this is a menu selector:

```cpp
class MyLayer : public CCLayer {
public:
    void onButton(CCObject* sender);
};
```

While you can call your menu selectors in any way you wish, it is conventional to have all menu selectors' names be in the form of `onAction`. To assign a menu selector to a `CCMenuItem`, you can use the `menu_selector` macro.

```cpp
auto btn = CCMenuItemSpriteExtra::create(
    /* sprite */,
    this,
    menu_selector(MyLayer::onButton)
);
```

### Menu Selector Senders

Just like with Geode's `Button` callbacks, menu selectors also take in a pointer to the button that we clicked, except this time they are passed as a `CCObject`. You can cast it back to `CCMenuItemSpriteExtra` using `static_cast`:

```cpp
void MyLayer::onButton(CCObject* sender) {
    auto btn = static_cast<CCMenuItemSpriteExtra*>(sender);
    // Do something with the button...
}
```

### Passing more parameters to menu selectors
With Geode's `Button` we could call a "shared" callback from our main callback and pass in some extra parameters depending on what button was pressed. We *could* make a menu selector for all of our `CCMenuItem`s and have that call the "shared" callback, however, we can also use **tags**. We can assign a specific tag to our individual buttons, assign them the same menu selector, and access the tag directly from our callback. Here's the previous counter example with tags:

```cpp
class MyLayer : public CCLayer {
protected:
    int m_counter = 0;
    Label* m_label;

    bool init() {
        if (!CCLayer::init()) return false;

        m_label = Label::create("Clicked: 0", "bigFont.fnt");
        m_label->setPosition(100.f, 150.f);
        this->addChild(m_label);

        auto menu = CCMenu::create();

        // Increment button
        auto incrementBtn = CCMenuItemSpriteExtra::create(
            ButtonBackgroundSprite::create("+1", "bigFont.fnt"),
            this,
            menu_selector(MyLayer::onUpdateCounter)
        );
        // We can pass in a tag to our button
        incrementBtn->setTag(1);
        incrementBtn->setPosition(100.f, 100.f);
        menu->addChild(incrementBtn);

        // Decrement button
        auto decrementBtn = CCMenuItemSpriteExtra::create(
            ButtonBackgroundSprite::create("-1", "bigFont.fnt"),
            this,
            menu_selector(MyLayer::onUpdateCounter)
        );
        decrementBtn->setTag(-1);
        decrementBtn->setPosition(100.f, 60.f);
        menu->addChild(decrementBtn);

        this->addChild(menu);
        return true;
    }

    void onUpdateCounter(CCObject* sender) {
        m_counter += sender->getTag();
        m_label->setText(fmt::format("Clicked: {}", m_counter));
    }
};
```

Tags, however, only work with **integers**. If you want to pass other data types like strings, you should use [`setUserObject`](https://docs.geode-sdk.org/classes/cocos2d/CCNode#setUserObject) instead.

## CCMenuItemExt
While they work fine for most situations, menu selectors quickly become a bit tedious to work with. If you want to use a `CCMenuItem` but don't want to use menu selectors, Geode offers `CCMenuItemExt`. `CCMenuItemExt` is a wrapper around `CCMenuItem` that adds convenient factory methods to create existing `CCMenuItem` classes with **lambda callbacks**. `CCMenuItemExt` still requires being a child of `CCMenu` to work however, so Geode's `Button` class is still recommended for most cases.

Here's an example of a simple button using `CCMenuItemExt`:

```cpp
bool MyLayer::init() {
    // ...

    auto btn = CCMenuItemExt::createSpriteExtra(
        ButtonBackgroundSprite::create("Hi mom!", "bigFont.fnt"),
        [](CCMenuItemSpriteExtra*) {
            log::info("My button was pressed!");
        }
    );

    auto menu = CCMenu::create();
    menu->addChild(btn);

    this->addChild(menu);

    // ...
}
```

Callbacks for `CCMenuItemExt` are around the same as Geode's `Button` callbacks (see ["Callbacks"](#callbacks) for more info).

## Based button sprites
Geode comes with a concept known as **based button sprites**, which are button sprites that come with common GD button backgrounds and let you add your own sprite on top. These are useful for texture packs, as texture packers can just style the bases and don't have to individually make every mod fit their pack's style.

> :information_source: This section only explains how to create based button sprites from a sprite frame name. For other creation methods, check the documentation of each button sprite class.

## Circle button sprites
By using [CircleButtonSprite](https://docs.geode-sdk.org/classes/geode/CircleButtonSprite/), you can create button sprites similar to the buttons at the bottom of the main menu.

### Example
Here's an example on how you can create a circle button sprite programmatically:

```cpp
#include <Geode/ui/BasedButtonSprite.hpp>

using namespace geode::prelude;

// ...

auto spr = CircleButtonSprite::createWithSpriteFrameName(
    "sprite.png"_spr, // The sprite that will be added on top of the button background. _spr adds the mod prefix at the start and is required for using a custom sprite. _spr is not required when using GD's sprites.
    1.0f, // The scale of the sprite (float)
    CircleBaseColor::Green, // Available options: Blue, Cyan, DarkAqua, DarkPurple, Gray, Green, Pink
    CircleBaseSize::Medium // Available options: Big, BigAlt, Large, Medium, MediumAlt, Small, SmallAlt, Tiny
);
```
## Category button sprites
By using [CategoryButtonSprite](https://docs.geode-sdk.org/classes/geode/CategoryButtonSprite/), you can create button sprites for category buttons, i.e. the big buttons in the create tab.

### Example
Here's an example on how you can create a category button sprite programmatically:

```cpp
#include <Geode/ui/BasedButtonSprite.hpp>

using namespace geode::prelude;

auto spr = CategoryButtonSprite::createWithSpriteFrameName(
    "sprite.png"_spr, // The sprite that will be added on top of the button background. _spr adds the mod prefix at the start and is required for using a custom sprite. _spr is not required when using GD's sprites.
    1.0f, // The scale of the sprite (float)
    CategoryBaseColor::Green,
    CategoryBaseSize::Big
);
```

## Account button sprites
By using [AccountButtonSprite](https://docs.geode-sdk.org/classes/geode/AccountButtonSprite/), you can create button sprites with a cross base, like the buttons in the main menu.

### Example
Here's an example on how you can create an account button sprite programmatically:

```cpp
#include <Geode/ui/BasedButtonSprite.hpp>

using namespace geode::prelude;

auto spr = AccountButtonSprite::createWithSpriteFrameName(
    "sprite.png"_spr, // The sprite that will be added on top of the button background. _spr adds the mod prefix at the start and is required for using a custom sprite. _spr is not required when using GD's sprites.
    1.0f, // The scale of the sprite (float)
    AccountBaseColor::Blue, // Available options: Blue, Gray, Purple
    AccountBaseSize::Normal
);
```
## Editor button sprites
By using [EditorButtonSprite](https://docs.geode-sdk.org/classes/geode/EditorButtonSprite/), you can create button sprites with the same base as the right-side action buttons in the level editor.

### Example
Here's an example on how you can create an editor button sprite programmatically:

```cpp
#include <Geode/ui/BasedButtonSprite.hpp>

using namespace geode::prelude;

auto spr = EditorButtonSprite::createWithSpriteFrameName(
    "sprite.png"_spr, // The sprite that will be added on top of the button background. _spr adds the mod prefix at the start and is required for using a custom sprite. _spr is not required when using GD's sprites.
    1.0f, // The scale of the sprite (float)
    EditorBaseColor::LightBlue, // Available options: LightBlue, Green, Orange, DarkGray, Gray, Pink, Teal, Aqua, Cyan, Magenta, DimGreen, BrightGreen, Salmon
    EditorBaseSize::Normal
);
```
