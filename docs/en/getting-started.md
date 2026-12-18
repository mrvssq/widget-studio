# Getting started with Widget Studio

[Русская версия](../ru/getting-started.md) · [Back to README](../../README.md)

## Install

1. Open the [Microsoft Store page](https://apps.microsoft.com/detail/9MWDJHRQPLTQ) and click **Get** (or **Install**). The app is free. You can also open the Store app, search for **Widget Studio**, and install "Widget Studio - Create Custom Widgets".
2. Requirements:
   - Windows 10 version 2004 (build 19041) or newer, or Windows 11;
   - an x64 or ARM64 PC.
3. Widget Studio starts with Windows by default, so your widgets come back after a restart. You can turn this off in **Settings → Startup → Start with Windows**.

## First run

The first-run setup has three steps. You can **Skip** them all and start with an empty desktop.

1. **Colours.** Pick a palette for your widgets.
2. **Style.** Choose **Solid cards** or **Frosted glass**.
3. **Ready set.** Add a small set of widgets in one click (for example a daily-focus desk, a classic desk or a tech desk).

A short tutorial then shows the main window. You can restart it later in **Settings → Tutorial**.

## The main window

![Widget Studio main window](../../images/screenshots/main-window.png)

The rail on the left has these items:

| Item | What it is for |
|---|---|
| **Home** | Your workspace at a glance: active widgets, widgets in your library, monitors, energy profile, plus quick actions (**Add widget**, **Import widget**, **Recolor All Widgets**, **Auto Arrange Widgets**) |
| **My Widgets** | Your library: widgets you made, imported or downloaded. Search, filter (All / Active / Inactive / Updates) and sort them. |
| **Ready-made Widgets** | The gallery of 177 built-in templates by category and style ([catalog](widget-catalog.md)) |
| **Online Catalog** | Widgets made and published by other people |
| **Widget Studio** | Opens the **Builder** in its own window, where you create and edit widgets |
| **Settings** | Appearance, language, performance, startup, location, units, privacy, account, about |

Widget Studio also has a tray icon. Its menu has: **Show Widget Studio**, **Open Widget Builder**, **Recolor All Widgets**, **Auto Arrange Widgets** and **Exit**.

## Add a widget to the desktop

There are several ways to add a widget:

- **Ready-made Widgets → Add to Desktop.** Each card shows the widget's sizes ("Size Layouts"). Use the arrows on the preview to see each size.
- **My Widgets → Add to desktop** adds a widget from your library.
- **Online Catalog → Download.** The widget is checked and goes into **My Widgets**. Add it to the desktop from there.
- **Import widget** opens a `.wstwidget` file. You can also drag the file onto the main window or double-click it in Explorer.

A new widget appears on your main monitor near the top-right corner, next to the widgets already there. Some widgets ask for one or two things first in **Quick Setup**, such as a city or a website.

**Limit:** 30 widgets can be active at once. Heavy widgets (video, many animations) may show a performance warning. You can add one anyway, or switch to a higher energy profile.

## Move, resize and arrange

- **Move:** drag the widget by any empty area.
- **Resize:** drag an edge or a corner.
  - Widgets resize in **grid cells**: 1 cell = 100 px, 2 cells = 212 px, 3 cells = 324 px (12 px gaps).
  - Many widgets have several **Size Layouts**. A digital clock, for example, shows just the time when small and adds seconds and the date when larger. Resizing switches the layout automatically.
- **Snap:** widgets snap to their neighbours, to cells inside their neighbours, and to the screen edges (12 px inset). Turn this off in **Settings → Widgets → Snap to nearby widgets**.
- **Auto Arrange Widgets** (Home or tray) lines the widgets up on each monitor from the top right.
- Widgets work on every monitor. Drag them wherever you like.

## The widget's own menu

Hover over a widget to see a small bar: **Widget Settings**, **Lock position**, **Always on top** / **On the desktop**, **More options**.

Right-click a widget for its full menu:

| Command | What it does |
|---|---|
| **Refresh now** / **Retry now** | Fetches the data again (weather, network, news) |
| **Widget settings…** | That widget's own settings (city, units, clock format, media source, folder, …) |
| **Recolor…** | Changes the widget's colours: palettes, light/dark theme, contrast |
| **Reset Colors** | Returns to the original colours |
| **Lock position** | Stops accidental moving and resizing |
| **Fade when idle** | Makes the widget semi-transparent until you point at it |
| **Always on top** | Keeps the widget above all windows. Otherwise it sits on the desktop, under your windows. |
| **Hide from Desktop** | Hides it but keeps its data and settings; show it again from **My Widgets → Active widgets** |
| **Delete from Desktop…** | Removes this copy from the desktop. The widget itself stays in **My Widgets**. |

### Desktop vs. always on top

- **On the desktop** (the default): the widget lives above the wallpaper and under every app window. **Win+D** (Show desktop) does not hide it.
- **Always on top**: the widget floats over all windows. It hides automatically while a full-screen app or game runs on that monitor.

Widgets pause while a full-screen app runs on their monitor. This saves power and does not get in the way of games.

## Manage everything at once

**My Widgets → Active widgets** lists every widget that is on the desktop. From there you can:

- show, hide, lock, recolor or delete one widget, or many at once (multi-select);
- **Edit positions** of the widgets;
- **Start again** a widget that stopped.

## Settings worth knowing

| Setting | Where | Notes |
|---|---|---|
| Language | Settings → Appearance | 9 languages; default follows Windows |
| App theme | Settings → Appearance | System, Light or Dark (for the app window) |
| Energy profile | Settings → Performance | **Economy** (fewer frames, one video at a time), **Balanced** (default), **Performance** (full rate). **Check this PC again** suggests a profile. |
| Start with Windows / Start minimized | Settings → Startup | On by default |
| Snap to nearby widgets | Settings → Widgets | Applies to all widgets |
| Location for widgets | Settings → Location | **Detect automatically** or **Find** a city; used by the weather widgets |
| Regional formats | Settings → Regional formats | Date and time format, °C/°F, km/miles, km/h – m/s – mph, mm/inches. Weather widgets can override these per widget. |
| Crash reports, usage statistics | Settings → About | See [Privacy](privacy.md) |

## Closing and quitting

- **Minimizing** or **closing** the main window keeps the widgets running. Closing hides the window to the tray icon; click the icon or choose **Show Widget Studio** to bring it back.
- **Exit** in the tray menu quits Widget Studio and removes its widgets from the screen.
- Your widgets and their positions come back the next time it starts.

Next: [Create your own widget →](create-your-own-widget.md)
