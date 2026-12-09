# SWARM Documentation

[README](README.EN.md) | [Русский](DOCUMENTATION.md)

# Writing a Module

Modules are folders in the `modules/` directory. Thanks to Hot Reload you do not need to restart the application to see changes - just click **"Modules" → "Apply"**.

```text
modules/my_module/
├── metadata.json      # module description (required)
├── module.py          # module code (required)
├── icon.svg           # custom icon (optional)
└── langs/             # translations (optional)
    ├── en_US.json
    └── ru_RU.json
```

## metadata.json

```json
{
  "name": "My Module",
  "version": "1.0.0",
  "author": "YouName",
  "description": "Just this module does...",
  "icon": "★",
  "dependencies": {
    "vault": ">=1.0.0"
  }
}
```
> 💡 **Icons:** If you do not want to write your own icon, use built-in ones (`module`, `play`, `globe`, `settings`, `code`, etc.). Just specify their name in the `icon_name` field (instead of `icon`). Or simply place an `icon.svg` file in the module folder - it will be picked up automatically.

## module.py

A class inheriting from `BaseModule`. One instance for the entire application lifetime.

```python
from PySide6.QtWidgets import QWidget, QLabel, QVBoxLayout
from core.base_module import BaseModule
from core.i18n import tr

class MyModule(BaseModule):
    def create_widget(self) -> QWidget:
        # Returns the main module window
        root = QWidget()
        layout = QVBoxLayout(root)
        layout.addWidget(QLabel(tr("hello", module="my_module")))
        return root
```

### Lifecycle methods

| Method | When called |
| :--- | :--- |
| `on_load(api)` | when the module is loaded - registering services, subscribing to events |
| `create_widget()` | on first opening of the module - returns `QWidget` |
| `retranslate()` | on language change |
| `on_unload(api)` | when the module is unloaded |
| `on_shutdown()` | when the application closes |

---

## Interaction with other modules

The event bus (`api`) is passed to the `on_load` method. With its help modules communicate without direct imports.

**Registering a service:**
```python
api.register_service("my_module", "my.module.greet", lambda name: f"Hello, {name}!")
```

**Calling another module's service and events:**
```python
token = api.call("vault.get", "my_token")
api.emit_event("my.module.done", result="ok")
```

---

# Languages and Translations

Localization is built into the core. You do not need to write complex classes - just create JSON files.

## 1. Translation files
In the application root there is a `langs/` folder (for the core), and each module has its own `modules/my_module/langs/`.

The file format is **flat** (key-value). No nesting.
File `modules/my_module/langs/ru_RU.json`:
```json
{
  "name": "Мой модуль",
  "description": "Короткое описание",
  "hello": "Привет, мир!"
}
```

## 2. Usage in code
Use the `tr()` function. If there is no translation, `default` (or the key itself) is returned.

```python
from core.i18n import tr

# For a module (specify the module key matching the folder name)
text = tr("hello", module="my_module", default="Hello")

# With variable substitution (.format is used)
greeting = tr("greet_user", module="my_module", name="Ivan") 
# JSON: "greet_user": "Hello, {name}!"
```

## 3. Language change (retranslate)
When the user changes the language in settings, the core automatically reads the new JSON files and calls the `retranslate()` method on all loaded modules.

In this method you need to update the text on already created widgets:
```python
def retranslate(self):
    if hasattr(self, 'label'):
        self.label.setText(tr("hello", module="my_module", default="Hello"))
```

> 💡 **Important:** The loader automatically translates the `name` and `description` fields of the module if the JSON has `"name"` and `"description"` keys.

---

# Styles and Themes

Themes allow you to completely change the application's appearance (colors, fonts, icons). All themes are in the `styles/` folder. The built-in `SWARM` theme is used by default if a non-existent theme is selected.

## Theme structure
```text
styles/MyTheme/
├── theme.json         # variables (colors, fonts)
├── style.qss          # styles (CSS)
└── icons.py           # custom SVG icons (optional)
```

## 1. theme.json
Here you set variables. The engine "flattens" nested dictionaries into a flat list of variables.
For example: `colors.bg` becomes the variable `$bg`, and `radius` becomes `$radius`.

```json
{
  "name": "My Cool Theme",
  "colors": {
    "bg": "#1e1e2e",
    "fg": "#cdd6f4",
    "border_hi": "#89b4fa"
  },
  "fonts": {
    "family": "'Arial', sans-serif",
    "size": 12
  },
  "radius": 4
}
```

## 2. style.qss
This is regular CSS, but with `$` used for substituting variables from `theme.json` (`string.Template` syntax).

```css
QWidget {
    background-color: $bg;
    color: $fg;
    font-family: $family;
    font-size: ${size}px;
}
QPushButton {
    border: 1px solid $border_hi;
    border-radius: ${radius}px;
    padding: 6px;
}
```
> ⚠️ *Tip:* The easiest way is to copy the default `style.qss` from the core (in `styles/loader.py`) and gradually change the colors in it, substituting your own variables.

## 3. icons.py (optional)
Allows you to add your own vector icons (SVG) or override standard ones (`settings`, `info`, `module`, etc.). In SVG use `{color}` so the icon is automatically colored to the theme color.

```python
# styles/MyTheme/icons.py

ICONS = {
    "my_icon": '''<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="{color}" stroke-width="2"><circle cx="12" cy="12" r="10"/></svg>'''
}
```

You can use such an icon in a module like this: `"icon_name": "my_icon"` in `metadata.json`.