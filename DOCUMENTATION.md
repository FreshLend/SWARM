# Документация SWARM

[README](README.md) | [English](DOCUMENTATION.EN.md)

# Написание модуля

Модули - это папки в директории `modules/`. Благодаря Hot Reload вам не нужно перезапускать приложение, чтобы увидеть изменения — просто нажмите **«Модули» → «Применить»**.

```text
modules/my_module/
├── metadata.json      # описание модуля (обязательно)
├── module.py          # код модуля (обязательно)
├── icon.svg           # своя иконка (опционально)
└── langs/             # переводы (опционально)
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
> 💡 **Иконки:** Если вы не хотите писать свою иконку, используйте встроенные (`module`, `play`, `globe`, `settings`, `code` и др.). Просто укажите их имя в поле `icon_name` (вместо `icon`). Либо просто положите файл `icon.svg` в папку модуля - он подхватится сам.

## module.py

Класс-наследник `BaseModule`. Один экземпляр на всё время работы приложения.

```python
from PySide6.QtWidgets import QWidget, QLabel, QVBoxLayout
from core.base_module import BaseModule
from core.i18n import tr

class MyModule(BaseModule):
    def create_widget(self) -> QWidget:
        # Возвращает главное окно модуля
        root = QWidget()
        layout = QVBoxLayout(root)
        layout.addWidget(QLabel(tr("hello", module="my_module")))
        return root
```

### Методы жизненного цикла

| Метод | Когда вызывается |
| :--- | :--- |
| `on_load(api)` | при загрузке модуля - регистрация сервисов, подписка на события |
| `create_widget()` | при первом открытии модуля - возвращает `QWidget` |
| `retranslate()` | при смене языка |
| `on_unload(api)` | при выгрузке модуля |
| `on_shutdown()` | при закрытии приложения |

---

## Взаимодействие с другими модулями

Шина событий (`api`) передается в метод `on_load`. С её помощью модули общаются без прямых импортов.

**Регистрация сервиса:**
```python
api.register_service("my_module", "my.module.greet", lambda name: f"Hello, {name}!")
```

**Вызов чужого сервиса и события:**
```python
token = api.call("vault.get", "my_token")
api.emit_event("my.module.done", result="ok")
```

---

# Языки и переводы

Локализация встроена в ядро. Вам не нужно писать сложные классы - достаточно создать JSON-файлы.

## 1. Файлы переводов
В корне приложения есть папка `langs/` (для ядра), а у каждого модуля - своя `modules/my_module/langs/`.

Формат файла **плоский** (ключ-значение). Никаких вложенностей.
Файл `modules/my_module/langs/ru_RU.json`:
```json
{
  "name": "Мой модуль",
  "description": "Короткое описание",
  "hello": "Привет, мир!"
}
```

## 2. Использование в коде
Используйте функцию `tr()`. Если перевода нет, вернется `default` (или сам ключ).

```python
from core.i18n import tr

# Для модуля (указываем ключ модуля, совпадающий с именем папки)
text = tr("hello", module="my_module", default="Hello")

# С подстановкой переменных (используется .format)
greeting = tr("greet_user", module="my_module", name="Ivan") 
# JSON: "greet_user": "Привет, {name}!"
```

## 3. Смена языка (retranslate)
Когда пользователь меняет язык в настройках, ядро автоматически читает новые JSON-файлы и вызывает метод `retranslate()` у всех загруженных модулей. 

В этом методе вам нужно обновить текст на уже созданных виджетах:
```python
def retranslate(self):
    if hasattr(self, 'label'):
        self.label.setText(tr("hello", module="my_module", default="Hello"))
```

> 💡 **Важно:** Загрузчик автоматически переводит поля `name` и `description` модуля, если в JSON есть ключи `"name"` и `"description"`.

---

# Стили и темы

Темы позволяют полностью изменить внешний вид приложения (цвета, шрифты, иконки). Все темы лежат в папке `styles/`. Встроенная тема `SWARM` используется по умолчанию, если выбрана несуществующая.

## Структура темы
```text
styles/MyTheme/
├── theme.json         # переменные (цвета, шрифты)
├── style.qss          # стили (CSS)
└── icons.py           # кастомные SVG иконки (опционально)
```

## 1. theme.json
Здесь вы задаете переменные. Движок "сплющивает" вложенные словари в плоский список переменных.
Например: `colors.bg` станет переменной `$bg`, а `radius` станет `$radius`.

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
Это обычный CSS, но с использованием `$` для подстановки переменных из `theme.json` (синтаксис `string.Template`).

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
> ⚠️ *Совет:* Проще всего скопировать дефолтный `style.qss` из ядра (в `styles/loader.py`) и постепенно менять в нем цвета, подставляя свои переменные.

## 3. icons.py (опционально)
Позволяет добавить свои векторные иконки (SVG) или переопределить стандартные (`settings`, `info`, `module` и т.д.). В SVG используйте `{color}`, чтобы иконка красилась в цвет темы автоматически.

```python
# styles/MyTheme/icons.py

ICONS = {
    "my_icon": '''<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="{color}" stroke-width="2"><circle cx="12" cy="12" r="10"/></svg>'''
}
```

Использовать такую иконку в модуле можно так: `"icon_name": "my_icon"` в `metadata.json`.