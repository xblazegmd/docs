# Adding Text
Text is the simplest UI element in GD. If you are able to read this I assume you know what text is, so let's just get straight to the point.

## Labels
Labels are the simplest way in which text is displayed in the game. Traditionally GD uses `CCLabelBMFont` to display text on the screen, which gets its character data from a **bitmap font** (think of it like a spritesheet for characters). While it works well enough for most cases, `CCLabelBMFont` has a bit of a performance bottleneck since every character is rendered as an individual `CCSprite`.

To solve this, Geode provides an easy-to-use, highly efficient alternative to `CCLabelBMFont` called `geode::Label`. Instead of rendering every character as a `CCSprite`, `geode::Label` renders each characters' texture directly in the GPU, making it **much faster** than `CCLabelBMFont`. On top of this, `geode::Label` also has an improved API, advanced features like **text runs**, supports **unicode glyphs** (if the font you're using contains them), **color tags**, and even **emojis!**

Here's an example of a simple `Label`:

```cpp
#include <Geode/ui/Label.hpp>

using namespace geode::prelude;

auto lb = Label::create("Hello, World!", "bigFont.fnt");
```

Under the hood, `Label` stores its fonts in a `BitmapFont` object. You can also pass in a `BitmapFont` directly to `Label::create`.

```cpp
// Standart GD font
auto fnt = BitmapFont::load("bigFont.fnt");
auto lb = Label::create("Hello, World!", fnt);
```

You can also make an empty `Label` and edit its contents later with `setText`.

```cpp
// This will create an empty label
auto lb = Label::create("bigFont.fnt");
lb->setText("I'm late!");
```

### Basic text options
You can change the text alignment with `setAlignment`.

```cpp
lb->setAlignment(Label::Alignment::Left);
lb->setAlignment(Label::Alignment::Center);
lb->setAlignment(Label::Alignment::Right);
lb->setAlignment(Label::Alignment::Justify); // We can even justify the text!
```

Sometimes you'll find yourself having to automatically resize a label if it gets too big, kinda like how GD handles level names in the search menu. You can achieve this effect with `setLimitLabelWidth`.

```cpp
lb->setLimitLabelWidth(
    200.f,
    1.f, // Text scale
    .1f // Min scale
);
```

If you instead want to limit a label's **height**, you can use `setLimitLabelHeight`.

```cpp
lb->setLimitLabelHeight(30.f, 1.f, .1f);
```

You can also use a **fit box**. Fit boxes act similarly to `setLimitLabelSize`, except fit boxes try to automatically find the best possible line wrap width, filling more area with the largest possible scale. You can add a fit box with `setFixBox`.

```cpp
lb->setFixBox(
    { 200.f, 30.f },
    1.f // Text scale
);
```

If instead you want text to split into multiple lines (i.e. **line wrapping**), you can use `setMaxWidth`.

```cpp
lb->setMaxWidth(150.f);
```

By default line wrapping will not cut off any words. If you want text to break in between lines, you can use `setBreakWords`.

```cpp
lb->setBreakWords(true);
```

You can add kerning to the `Label` with `setExtraKerning`.

```cpp
lb->setExtraKerning(.5f);
```

You can add line spacing with `setLineSpacing`

```cpp
lb->setLineSpacing(1.0f);
```

### Color Tags
GD handles colored text with **color tags**. Color tags are HTML-like tags that change the color of text. Their syntax looks something like this:

```
<cr>Here's some red text!</c>
<cg>Here's some green text!</c>
<cb>Here's some red text!</c>
```

> :information_source: Color tags **always** end with `</c>`. **no matter the tag**

`geode::Label` and other Geode text nodes also allow using **custom colors** with color tags.

```
<c-30e64e>I'm a different color!</c>
```

You can view more information about color tags and their types [here](https://docs.geode-sdk.org/geometrydash/tags#color).

You can create a `Label` with color tags with `Label::createRich`.

```cpp
auto lb = Label::createRich("Here's some <cg>colored text!</c>");
```

You can also enable color tags in an existing `Label` with `setRichText` or `setRichTextEnabled`.

```cpp
lb->setRichText("Here's some <cr>red!</c>");
// You can also enable it directly
lb->setRichTextEnabled(true);
```

### Emojis
`Label` supports all **vanilla emojis** by default. However, you can also add your own **custom emojis!** Let's say we want to add a custom Geode SDK emoji. We can create an `EmojiRegistry`, add our emoji to it, and pass it to the label.

```cpp
// Use "EmojiRegistry::vanillaEmojis()" if you want to keep all vanilla emojis
// "EmojiRegistry::vanillaEmojis()" is shared between all callers so to edit it
// ourselves we need to clone it
auto registry = EmojiRegistry::vanillaEmojis().clone();

// EmojiRegistry expects a static UTF-32 string
static std::u32string sequence = U":geode-sdk:";
registry.insert(sequence, [] {
    // We can create our emoji here!
    return CCSprite::create("geode-sdk-emoji.png"_spr);
});

// Assign the registry to the label
lb->setEmojiRegistry(registry);
```

The second parameter in `insert` is called the **node factory**. The node factory is a lambda function that returns a newly created `CCNode*`. Node factories can also take in more parameters.

```cpp
registry.insert(sequence, [](std::u32string_view str, size_t& idx) {
    // Do something...
});
```

If instead you want to create an emoji from a sprite sheet, you can pass the sprite frame name directly into `insert`.

```cpp
// If you don't want the vanilla emojis and instead want a custom, clean registry
auto registry = EmojiRegistry();

static std::u32string sequence = U":geode-sdk:";
registry.insert(sequence, "geode-sdk-emoji.png"_spr);

lb->setEmojiRegistry(registry);
```

We can also use node factories to add **custom nodes** to the label! Let's say I want to add a button in the middle of the label. I can add an emoji for the button, and register it into an `EmojiRegistry`.

```cpp
// If you don't want the vanilla emojis and instead want a custom, clean registry
auto registry = EmojiRegistry();

static std::u32string sequence = U":button:";
registry.insert(sequence, [] {
    return Button::createWithLabel("Button", "goldFont.fnt", [](Button*) {
        FlAlertLayer::create(
            "Hello!",
            "You pressed my button!",
            "OK"
        )->show();
    });
});

lb->setEmojiRegistry(registry);
```

This is obviously less than ideal, but it gives you a good idea as to what you can make with emojis. You can also add custom nodes with **text runs**.

### Text Runs
Sometimes you may find yourself wanting to edit the properties of specific sections of text. **Color tags** already handle colors and **emojis** already handle custom nodes, but what about things like an underline? Or a strikethrough? Or a different font? Your first thought may be using multiple `Label`s with different properties, however `Label` also offers **text runs**. Runs are sequences of text that have their own font, color and decoration. You can also use runs as another method of adding **custom nodes**.

You can set a label's runs with `setRuns`.

```cpp
std::vector<Label::Run> runs;
runs.push_back(Label::Run {
    .text = "Here's some text!"
});
runs.push_back(Label::Run {
    .text = " ...and here's some red text!",
    .color = ccRED,
});
runs.push_back(Label::Run {
    .text = " ...and here's an underline!",
    .decoration = TextDecorationUnderline
});
runs.push_back(Label::Run {
    .text = " ...and here's a different font!",
    .font = BitmapFont::load("goldFont.fnt")
});
runs.push_back(Label::Run {
    .node = [] {
        return Button::createWithLabel(
            " ...and here's a custom node!",
            "bigFont.fnt"
        );
    }
});

lb->setRuns(std::move(runs));
```

## Text Areas
While definitely possible to make multi-line text, labels are mostly meant for **single-line text**. For multi-line text GD offers the `TextArea` class. `TextArea` however is very basic, buggy, and just messy in general. To solve this, Geode provides the `SimpleTextArea` class, which is an easy-to-use alternative to `TextArea` with more features like **proper text alignment**, **max lines**, **line padding**, and **word wrapping**.

Here's an example of a `SimpleTextArea`:

```cpp
#include <Geode/ui/TextArea.hpp>

using namespace geode::prelude;

auto textArea = SimpleTextArea::create("Hello, SimpleTextArea!", "bigFont.fnt");
this->addChild(textArea);
```

Just like `Label`, you can pass a `BitmapFont` directly to `SimpleTextArea::create`.

```cpp
auto fnt = BitmapFont::load("chatFont.fnt");
auto textArea = SimpleTextArea::create("Hello, SimpleTextArea!", fnt);
```

`SimpleTextArea` also supports color tags!

```cpp
auto textArea = SimpleTextArea::create("Here's some <cb>blue!</c>");
```

### Basic text options
You can change the text alignment with `setAlignment`. Unlike `Label`, `SimpleTextArea` takes in a `CCTextAlignment` instead of a custom enum, which means `SimpleTextArea` **does not support justify**.

```cpp
textArea->setAlignment(kCCAlignmentLeft);
textArea->setAlignment(kCCAlignmentCenter);
textArea->setAlignment(kCCAlignmentRight);
```

With `Label` we could enable text wrapping with `setMaxWidth`. With `SimpleTextArea` we can enable text wrapping `setWrappingMode`.

```cpp
textArea->setWrappingMode(WORD_WRAP); // Word wrapping
textArea->setWrappingMode(SPACE_WRAP); // Space wrapping
textArea->setWrappingMode(CUTOFF_WRAP); // Equivalent to Label::setBreakWords(true);
textArea->setWrappingMode(NO_WRAP); // Disable text wrapping
```

If you only want your text area to show a certain number of lines, you can use `setMaxLines`.

```cpp
textArea->setMaxLines(3);
```

```
Hello world! This is a
beautiful day, isn't
it? I think it is a very...
```

You can add line spacing/padding with `setLinePadding`.

```cpp
textArea->setLinePadding(2.5f);
```

## Markdown
Most of you reading this definitely know about **markdown** (heck, this docs page is written in markdown!). Geode provides support for parsing and rendering markdown text directly in-game, so you don't need to use any external libraries.

### Parsing markdown
You can parse markdown text with `md::parse`. Geode's markdown UI elements already handle parsing for you, so you probably won't interact with this much.

```cpp
auto mdAst = md::parse("Here's some *markdown!*");
```

### MDTextArea
`MDTextArea` is a TextArea made for static markdown content. Here's an example of a simple `MDTextArea`:

```cpp
#include <Geode/ui/MDTextArea.hpp>

using namespace geode::prelude;

auto textArea = MDTextArea::create(
    "# Title\n\n"
    "Here's some basic **markdown** text!",
    100.f // Text area width
);
```

`MDTextArea` supports the following markdown features:
- Headings
- **Bold** and *italic*
- ~~Strikethrough~~ and underline
- Images (sprites and spritesheets)
- [Links](https://www.youtube.com/watch?v=dQw4w9WgXcQ)
- `Code blocks`
- Horizontal rules
- Lists (like this one!)
- Blockquotes
- Tables

Links also have some special protocols! You can link to a GD account with `user:account-id`.

```
Here's my [GD profile!](user:30423631)
```

You can link to a GD level with `level:level-id`.

```
You should play [this level!](level:68668045)
```

You can link to a mod with `mod::mod-id`

```
You should considering downloading [this mod!](mod:capeling.soggy-mod)
```

You can also display mods directly with `<mod:mod-id>`.

```
Here's a very cool mod!

<mod:capeling.soggy-mod>
```

### MDPopup
If you want to create a popup with a `MDTextArea`, you can use Geode's `MDPopup`!

```cpp
#include <Geode/ui/MDPopup.hpp>

using namespace geode::prelude;

MDPopup::create(
    "Hello there!",
    "Here's some nice *markdown text!*. Isn't it cool?",
    "OK"
)->show();
```
