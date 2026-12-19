<div align="center">

# Sidearm

**Fast native mouse & keyboard automation for Windows, with full Razer Naga support without Synapse.**

Remap buttons, gestures, layers, pop-up menus, composable text snippets, macros
and per-app profiles across **Razer Naga V2 HyperSpeed / V3 Pro**, **any USB
mouse or keypad**, and your **built-in keyboard**, without Razer Synapse,
WebView2 or Node.

[![Platform: Windows](https://img.shields.io/badge/Platform-Windows%2010%2F11-blue.svg)](#requirements)
[![Latest release](https://img.shields.io/github/v/release/danscMax/Sidearm)](https://github.com/danscMax/Sidearm/releases/latest)
[![Issues](https://img.shields.io/github/issues/danscMax/Sidearm)](https://github.com/danscMax/Sidearm/issues)

[**English**](#replace-razer-synapse) | [**Русский**](#замена-razer-synapse) | [**Download / Скачать**](https://github.com/danscMax/Sidearm/releases/latest)

<sub>Official downloads & issue tracker for Sidearm. Source code is maintained privately.</sub>

</div>

---

## Replace Razer Synapse

Sidearm talks to the mouse directly over its vendor HID protocol and writes the
button layout into the mouse's **onboard memory**, the same thing Synapse does,
without Synapse, Razer Central or any Razer background service. You can uninstall
Synapse completely.

### What Sidearm already replaces

| Synapse feature | Sidearm |
|---|---|
| Remap the 12 thumb buttons, top buttons, wheel, Mouse 4/5 | ✅ written into the mouse's onboard memory |
| Hypershift (second layer while a button is held) | ✅ any trigger button: right / left / wheel click / Mouse 4 / Mouse 5; on a held press only, so a quick press stays a normal click |
| Keyboard shortcuts on buttons | ✅ including modifier-only holds (push-to-talk Alt+Shift) |
| Macros | ✅ with timing, text and launch steps |
| DPI, Smart Polling Rate (up to 8000 Hz) & DPI Clutch (up to 50 000 DPI) | ✅ per profile, applied on profile switch, plus optional per-profile RawAccel |
| Razer Chroma RGB lighting | ✅ static, breathing, spectrum, brightness, per-profile colour and low-battery flash |
| Battery level | ✅ in the app, as a badge on the tray icon, low-battery warning (< 10 %, once a day) |
| Buttons keep working with the app closed | ✅ on exit the chosen profile is stored in the mouse: keys, shortcuts, mouse buttons and the Hypershift layer work without Sidearm |
| Profiles per application | ✅ automatic switching by the foreground window |
| Import your Synapse setup | ✅ import of Synapse profiles |
| Protection against Razer software | ✅ a guard notices when Razer software overwrites the mouse and puts your layout back |

### Not supported yet

- Firmware updates and wireless dongle pairing still need Razer's own tools.
- Horizontal scroll (wheel tilt) under Hypershift while Sidearm is **closed**: the
  mouse has no onboard record for tilt. It works while Sidearm runs.
- Text snippets, macros and app launches only run while Sidearm runs (the mouse
  firmware can only play keys and mouse buttons on its own).
- The HyperShift 2 and HS + HS2 layers work only while Sidearm runs (the mouse's own
  memory has two layers).

### More than Synapse

| Feature | Description |
|---|---|
| **9 action types** | Shortcut, mouse action, text snippet, macro, app launch, media key, profile switch, context menu, disable |
| **Press patterns** | Every button has its own action for a press, a hold, a double press and a triple press |
| **Four layers** | Standard, HyperShift, **HyperShift 2** and **HS + HS2**. On the Naga V3 Pro the right button holds HyperShift 2, set per profile: a quick press is still a right click, and profiles without it keep the right button as it is (holding it in games works). Only the V3's right button switches the layer. Held together with the ring-finger HyperShift button, it opens the fourth layer |
| **Per-app profiles & tray switcher** | Excel, VS Code, the browser: each gets its own layout, switched automatically, with a live app-rule tester and a sticky tray profile switcher with **Auto** reset |
| **My Menus & folder-synced menus** | Dedicated catalog of pop-up menus with safe read-only preview, clickable usage counters, multi-column submenus, hover tips, live search and menus synced straight from a folder of files |
| **Composable snippet library** | Reusable text snippets with `{snippet:<id>}`, `{date:...}`, `{clipboard}`, `{input:...}` chips (also usable as macro steps), batch-add to menus, live preview and in-place quick-edit |
| **Built-in Keyboard device** | Profile-scoped shortcuts, single keys (`F13-F24`, `Numpad`, etc.) and optional Keyboard HyperShift (`CapsLock` / `Right Alt`) with an interactive keyboard map |
| **Game mode & input protection** | Instant pause hotkey (`Ctrl+Alt+P`), per-profile raw input passthrough for games/anti-cheat, overlay/OSD suppression and bare-LMB lockout guard |
| **Live macro recorder & drag-and-drop** | Record sequences live and drag buttons, menu items, macro steps, profiles, onboard slots and snippet chips directly |
| **Live diagnostics** | Press a button and see how it resolves: window -> profile -> binding -> action |
| **Heatmap** | Which buttons you actually use |
| **On-screen notifications** | Profile switches shown in a corner of the screen |
| **Portable** | One folder, no installer, settings stored next to the exe |

### Supported devices

- **Razer Naga V2 HyperSpeed**: full native support (onboard memory, DPI, polling rate, battery).
- **Razer Naga V3 Pro** (2.4 GHz receiver, 12-button side plate): full native support (side and top buttons, wheel, HyperShift under the ring finger, HyperShift 2 on the right button, DPI, battery, and onboard profile slots). Works together with a V2 HyperSpeed.
- **Razer Naga V2 Pro, Naga Pro, Naga X**: recognised (DPI, polling rate and battery work; buttons work as a custom device). **Own one?** Press **Help verify** on the mouse's Performance tab to open a [Device Report](https://github.com/danscMax/Sidearm/issues/new?template=device_report.yml).
- **Built-in Keyboard**: profile-scoped shortcuts and optional Keyboard HyperShift (`CapsLock` / `Right Alt`) out of the box on every PC.
- **Any other mouse or macro pad**: add it as a custom device via Windows Raw Input.

![Sidearm main view: 3D mouse map and 4 layers](assets/main-view-en.png)

### Visual tour

| Interactive Keyboard & HyperShift | Composable Snippet Library |
|---|---|
| ![Built-in Keyboard visual map](assets/keyboard-en.png) | ![Snippet library with live chips](assets/snippets-en.png) |

| Radial Orbit Cursor Menu | Popup Menu with Submenus & Search |
|---|---|
| ![Orbit radial cursor menu](assets/orbit-menu-en.png) | ![Quick menu popup with submenus](assets/quick-menu-en.png) |

| Sensor, Smart Polling 8000 Hz & RGB | 5 Onboard Hardware Memory Banks |
|---|---|
| ![Sensor, DPI stages and Chroma RGB](assets/sensor-en.png) | ![Onboard memory bank slots](assets/memory-en.png) |

## Installation

- **Installer (recommended):** download `Sidearm-Setup-vX.Y.Z.exe` from [Releases](https://github.com/danscMax/Sidearm/releases/latest) and run it (digitally signed, 1-click per-user install, no admin rights required).
- **Portable:** download `Sidearm-Portable-vX.Y.Z.zip`, unpack anywhere, and run `Sidearm.exe` (settings stay in `data/` next to it).
- On first start the onboarding sets up your mouse or keyboard in seconds.

Razer Synapse is **not** required. If it is installed, quit it and turn off its
autostart: while it runs it rewrites the mouse.

### Requirements

- **Windows 10** (1809+) or **Windows 11** (standalone native executable, no WebView2 required).

### Support & Feedback

- Bug reports & feature requests: [GitHub Issues](https://github.com/danscMax/Sidearm/issues/new/choose)
- Direct contact: `hello@emperon.ru`

---

<div align="center">

## Замена Razer Synapse

</div>

**Sidearm** - быстрая нативная автоматизация мыши и клавиатуры для Windows плюс полная замена Razer Synapse для Naga V2 HyperSpeed и Naga V3 Pro.
Настраивает кнопки, жесты, 4 слоя, всплывающие меню, фразы с вложенными шаблонами, макросы и профили под приложения на **Razer Naga**, **любой USB-мыши** и **встроенной клавиатуре** без Razer Synapse, WebView2 и Node.

Этот репозиторий является официальной витриной Sidearm для скачивания сборок, отчётов по устройствам и обратной связи (исходный код закрыт).

### Что Sidearm уже заменяет

| Функция Synapse | Sidearm |
|---|---|
| Переназначение 12 боковых, верхних кнопок, колеса, Mouse 4/5 | ✅ записывается во встроенную память мыши |
| Hypershift (второй слой, пока зажата кнопка) | ✅ любая кнопка-триггер: правая / левая / колесо / Mouse 4 / Mouse 5; можно только на удержание, короткое нажатие остаётся обычным кликом |
| Сочетания клавиш на кнопках | ✅ включая удержание одних модификаторов (push-to-talk Alt+Shift) |
| Макросы | ✅ с задержками, вставкой текста и запуском программ |
| DPI, Smart Polling Rate (до 8000 Гц) и DPI-клатч (до 50 000 DPI) | ✅ свои для каждого профиля, плюс переключение профилей RawAccel |
| Подсветка Razer Chroma RGB | ✅ статика, дыхание, спектр, яркость, цвет по профилю и мигание при низком заряде |
| Заряд батареи | ✅ в приложении, значком на иконке в трее, предупреждение при заряде ниже 10 % (раз в сутки) |
| Кнопки работают при закрытой программе | ✅ при выходе выбранный профиль записывается в мышь: клавиши, сочетания, кнопки мыши и слой Hypershift работают без Sidearm |
| Профили под приложения | ✅ автоматически по активному окну |
| Импорт настроек Synapse | ✅ импорт профилей Synapse |
| Защита от ПО Razer | ✅ если ПО Razer перезапишет мышь, Sidearm заметит и вернёт вашу раскладку |

### Пока не поддерживается

- Обновление прошивки и привязка беспроводного донгла (нужны утилиты Razer).
- Слои HyperShift 2 и «HS + HS2» работают только с запущенным Sidearm (в памяти мыши два слоя).
- Горизонтальная прокрутка (наклон колеса) на Hypershift при **закрытом** Sidearm (у мыши нет записи в памяти для наклона; при запущенном Sidearm работает).
- Текстовые сниппеты, макросы и запуск программ работают только с запущенным Sidearm.

### Поддерживаемые устройства

- **Razer Naga V2 HyperSpeed**: полная поддержка (память мыши, DPI, частота опроса, заряд).
- **Razer Naga V3 Pro** (приёмник 2,4 ГГц, панель на 12 кнопок): полная поддержка (боковые и верхние кнопки, колесо, HyperShift под безымянным пальцем, HyperShift 2 на правой кнопке, DPI, заряд и слоты профилей в памяти мыши).
- **Razer Naga V2 Pro, Naga Pro, Naga X**: распознаются (DPI, частота опроса и заряд работают; кнопки как у своего устройства). **Есть такая мышь?** Нажмите **«Помочь проверить»** на вкладке сенсора и отправьте [отчёт об устройстве](https://github.com/danscMax/Sidearm/issues/new?template=device_report.yml).
- **Встроенная клавиатура**: профильные хоткеи, одиночные клавиши и клавишный HyperShift (`CapsLock` / правый `Alt`) из коробки.
- **Любая другая мышь или макропад**: добавляются через живой радар Raw Input.

![Sidearm главный вид: 3D-схема мыши и 4 слоя](assets/main-view-ru.png)

### Интерфейс в деле

| Интерактивная клавиатура и HyperShift | Библиотека фраз с умными чипами |
|---|---|
| ![Карта встроенной клавиатуры](assets/keyboard-ru.png) | ![Библиотека фраз с чипами](assets/snippets-ru.png) |

| Радиальное меню «Орбита» у курсора | Всплывающее меню с подменю и поиском |
|---|---|
| ![Меню Орбита у курсора](assets/orbit-menu-ru.png) | ![Всплывающее меню с подменю](assets/quick-menu-ru.png) |

| Сенсор, Smart Polling 8000 Гц и RGB | Встроенная память и 5 банков мыши |
|---|---|
| ![Сенсор, ступени DPI и RGB](assets/sensor-ru.png) | ![Слоты встроенной памяти](assets/memory-ru.png) |

### Установка

- **Установщик (рекомендуется):** скачайте `Sidearm-Setup-vX.Y.Z.exe` из [Releases](https://github.com/danscMax/Sidearm/releases/latest) и запустите (цифровая подпись, установка в 1 клик без прав администратора).
- **Портативная версия:** скачайте `Sidearm-Portable-vX.Y.Z.zip`, распакуйте в любую папку и запустите `Sidearm.exe` (настройки хранятся в папке `data/` рядом).
- При первом запуске мастер настроит мышь или клавиатуру за пару кликов.

Razer Synapse **не нужен**. Если он установлен, закройте его и отключите автозапуск: пока он работает, он перезаписывает мышь.

**Требования:** Windows 10 (1809+) или Windows 11 (нативный автономный exe, WebView2 не нужен).

**Связь и баги:** [GitHub Issues](https://github.com/danscMax/Sidearm/issues/new/choose) или `hello@emperon.ru`.

---

<div align="center">

<sub>Keywords: Razer Synapse alternative, replace Razer Synapse, Razer Naga V2 HyperSpeed software,
Naga V3 Pro software, Naga button remapping without Synapse, альтернатива Razer Synapse, замена Synapse, программа для Razer Naga.</sub>

</div>
