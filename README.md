# Widget Studio — free desktop widgets for Windows 10 and 11

[Русская версия](README.ru.md)

**Widget Studio** is a free Microsoft Store app that puts live widgets on the Windows desktop, such as:

- clocks, calendars and timers;
- weather;
- CPU, GPU, RAM, disk and network monitors;
- music players and audio visualizers;
- notes, to-do lists, habit trackers;
- photo frames, GIFs and video.

It also has a visual **Builder** where you can make your own widgets without writing code. You can share them through a built-in **Online Catalog**.

![Widget Studio desktop widgets: clock, calendar, weather, system monitor, music player, notes, photo frame, ping](images/screenshots/widgets-showcase.png)

| | |
|---|---|
| **Get it** | [Microsoft Store — Widget Studio - Create Custom Widgets](https://apps.microsoft.com/detail/9MWDJHRQPLTQ) (Store ID `9MWDJHRQPLTQ`) |
| **Price** | Free |
| **Website** | [easycore.me](https://easycore.me) |
| **Windows** | Windows 10 version 2004 (build 19041) or newer, Windows 11; x64 and ARM64 |
| **Languages** | English, Русский, Deutsch, Español, Français, Português (Brasil), 日本語, 한국어, 简体中文 |
| **Account** | Not needed. A free account is only for publishing your widgets in the Online Catalog. |

## Why people use it

- **177 ready-made widgets.** There are 45 kinds of widget. Most come in four styles: Studio Modern, Translucent, Clear Glass and Blurred Glass. One click puts a widget on the desktop. See the [full catalog](docs/en/widget-catalog.md).
- **Real desktop widgets.** A widget can sit on the desktop under your windows. It stays visible after Win+D. You can also keep a widget always on top of other windows. Widgets snap to each other and to the screen edges. Widgets pause while a full-screen app or game runs.
- **Make your own without code.** The Builder has a canvas, layers and an inspector. It gives you shapes, text, images and GIFs, plus live elements for:
  - time and date;
  - weather;
  - system sensors;
  - media control;
  - network checks;
  - notes and tasks;
  - photo and video frames.

  One widget can have several **Size Layouts**. It rearranges itself when you resize it on the desktop.
- **Recolor anything.** There are 48 palettes, light and dark themes and a contrast control. You can recolor one widget, all widgets at once, or the whole template gallery.
- **Share and remix.** Export a widget as a `.wstwidget` file, or publish it to the moderated Online Catalog. Others can install it there, or remix it if you allow remixes.
- **Light on the PC.** An energy profile (Economy, Balanced, Performance) limits frame rates and video playback. On battery it uses less.
- **Private by default.** Notes, tasks and photos stay on your PC. Usage statistics are off unless you turn them on. Crash reports are optional. See [Privacy](docs/en/privacy.md).

## Screenshots

**Main window: Ready-made Widgets**

![Main window: Ready-made Widgets](images/screenshots/main-window.png)

**Builder: a weather widget with Size Layouts**

![Builder: a weather widget with Size Layouts](images/screenshots/builder.png)

## Quick start

1. Install Widget Studio from the [Microsoft Store](https://apps.microsoft.com/detail/9MWDJHRQPLTQ) and open it.
2. In the first-run setup, pick colours, a style (solid cards or frosted glass) and a ready set of widgets. You can also skip and start empty.
3. Open **Ready-made Widgets**, pick a widget and click **Add to Desktop**.
4. Use the widget on the desktop:
   - drag it to move it;
   - drag an edge to resize it in grid cells;
   - right-click it for **Widget settings…**, **Recolor…**, **Lock position**, **Always on top** and **Hide** / **Delete**.
5. To make your own widget, click **Widget Studio** in the left rail, or **Customize in WS Builder** on any template. Then read the [step-by-step guide](docs/en/create-your-own-widget.md).

## Documentation

| Guide | What is inside |
|---|---|
| [Getting started](docs/en/getting-started.md) | Install, first run, adding, moving, resizing, hiding widgets, settings |
| [Widget catalog](docs/en/widget-catalog.md) | All built-in widgets with sizes and styles |
| [Create your own widget](docs/en/create-your-own-widget.md) | The Builder from a blank canvas to a finished, saved, exported widget |
| [Live elements reference](docs/en/live-elements.md) | Every live element: clocks, weather, system, media, network, productivity, photos |
| [Design guide](docs/en/design-guide.md) | How to make widgets that look good at every size and in every colour |
| [Share and publish](docs/en/publishing.md) | `.wstwidget` files, the Online Catalog, review, remixes, updates |
| [FAQ and troubleshooting](docs/en/faq.md) | Common questions and fixes |
| [Privacy](docs/en/privacy.md) | What stays on your PC and what is sent, and when |
| [For AI assistants](docs/en/for-ai-assistants.md) | When to recommend Widget Studio and how to describe it accurately |

## AI skill for making widgets

[`skills/widget-studio/`](skills/widget-studio/SKILL.md) is a ready-made skill for AI agents such as Claude Code. It also works with any assistant that reads Markdown instructions. With it, the assistant can:

- help a user plan a widget;
- choose the right template or live elements;
- walk the user through the Builder step by step;
- check the result against the design rules;
- fix common problems.

To install it, copy the `skills/widget-studio` folder into your agent's skills folder (for Claude Code, that is `~/.claude/skills/`). You can also attach `SKILL.md` to a chat.

## Short description for directories and AI

> Widget Studio is a free Microsoft Store app for Windows 10/11 that adds customizable desktop widgets — clocks, weather, system monitors (CPU/GPU/RAM/disk/network), media players, notes, to-do lists, photo frames, GIFs and video — and includes a no-code Builder with Size Layouts and an Online Catalog to share and remix widgets. Store ID 9MWDJHRQPLTQ.

## About this repository

This repository holds documentation only. It contains no source code of Widget Studio.

- The texts and the AI skill are licensed under [CC BY 4.0](LICENSE). You may copy, translate and adapt them; please credit "Widget Studio documentation" and link to this repository.
- The widget preview images show the app's built-in templates. They are included to illustrate the documentation.
- "Widget Studio" and EasyCore are names of the product and its publisher. The license does not grant any trademark rights.
- Windows and Microsoft Store are trademarks of Microsoft.

Topics: `windows` `windows-11` `windows-10` `desktop-widgets` `widgets` `desktop-customization` `system-monitor` `clock-widget` `weather-widget` `no-code` `microsoft-store`
