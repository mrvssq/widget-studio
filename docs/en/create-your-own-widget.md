# Create your own widget in the Builder

[Русская версия](../ru/create-your-own-widget.md) · [Back to README](../../README.md)

The **Builder** is Widget Studio's visual widget editor. You place components on a canvas and add live elements such as clocks, weather, sensors and media controls. Then you make the widget fit several sizes and save it to your library. You don't write any code.

This guide covers the whole path from the first click to a finished widget, and ends with a worked example.

---

## 1. Open the Builder

There are three ways to start:

| Start | How | Result |
|---|---|---|
| **From scratch** | Left rail → **Widget Studio**, then **New widget** | An empty 2×2-cell widget (212×212 px), no background, rounded corners |
| **From a template** | **Ready-made Widgets** → a template → **Customize in WS Builder** | Your own copy of the template; the original stays as it is |
| **From your library** | **My Widgets** → a widget → **Edit in Widget Studio** | Your own widget is edited in place. Someone else's widget opens as your own copy (a remix). |

> **Tip:** Starting from a template is the fastest way to a good result. Its layouts, spacing and colours are already tuned for every size.

The Builder opens in **its own window** beside the main window. If you close it with unsaved changes, it asks you to **Save**, **Don't save** or **Cancel**.

## 2. Find your way around

![The Builder](../../images/screenshots/builder.png)

```
┌─────────────┬──────────────────────────────┬──────────────┐
│ Components  │                              │  Inspector   │
│ (toolbox,   │           Canvas             │  (properties │
│  searchable)│   (your widget, zoomable)    │   of the     │
│             │                              │   selection) │
│             │                              ├──────────────┤
│             │  Layouts bar: Default, 2×1…  │   Layers     │
└─────────────┴──────────────────────────────┴──────────────┘
```

- **Components** (left) is the toolbox. Type in **Search components** to filter it.
- **Canvas** (centre) shows the widget:
  - zoom from 50% to 1600% (Ctrl + mouse wheel, **Fit to screen**, **Actual size (100 %)**);
  - smart guides snap to edges and centres.
- **Inspector** (right, top) shows the properties of what is selected. With nothing selected, it shows the widget itself.
- **Layers** (right, bottom) is the stacking order:
  - drag items to reorder them;
  - right-click for **Duplicate**, **Hide/Show**, **Lock/Unlock**, **Group/Ungroup**, **Copy Appearance**, **Paste Appearance**, **Delete**.
- **Toolbar:** **New widget**, **Open project**, **Save**, **Save as…**, Undo/Redo, Group/Ungroup, order buttons (**Bring to front**, **Send to back**, **Bring forward**, **Send backward**), **Preview**, **Export widget (.wstwidget)…**, **Save to My Widgets**, **Builder tutorial**.

### Keyboard shortcuts

| Keys | Action |
|---|---|
| Ctrl+Z / Ctrl+Y (or Ctrl+Shift+Z) | Undo / Redo (200 steps) |
| Ctrl+C / Ctrl+V / Ctrl+D | Copy / Paste / Duplicate |
| Ctrl+G / Ctrl+Shift+G | Group / Ungroup |
| Ctrl+A | Select all |
| Arrows / Shift+Arrows | Nudge by 1 px / 10 px |
| Delete | Delete the selection |
| Ctrl+S / Ctrl+Shift+S | Save / Save as |
| Esc | Clear the selection or cancel |

## 3. Set the widget's size

Widgets live on a grid of **cells** (1 cell = 100 px, with 12 px between cells). A widget can be from **1×1 to 6×5 cells**.

- Drag the grips on the canvas edges, or type the width and height in cells at the bottom and right edges of the widget (Enter applies, Esc cancels).
- Common sizes: 1×1 (a tiny dial), 2×1 (a time or a value), 2×2 (a square card), 4×2 (a wide dashboard).

## 4. Add components

To add a component, do one of:
- **double-click** it in the toolbox;
- select it and press **Enter**;
- **drag** it onto the canvas.

### Basic components

| Component | Use it for |
|---|---|
| **Background** | Fills the whole widget with one colour or a 2–3 colour gradient (with an angle). Add it first. |
| **Text** | Labels and your own text. Font, size, weight, letter and line spacing, alignment, wrapping, max lines. |
| **Image / GIF** | A picture or an animated GIF. Crop and frame it on the canvas. |
| **Rectangle**, **Circle**, **Triangle**, **Pentagon**, **Hexagon** | Cards, dividers, dots, badges. Fill or gradient, stroke, corner radius (rectangle). |

### Live elements

Live elements are where widgets get their data and their interactivity. They are grouped in the toolbox:

- **Time & Calendar:** Digital, Analog, Flip and World clocks, Date, Month Calendar, Stopwatch, Countdown, Pomodoro, Time Matrix.
- **Weather:** Weather, Hourly Forecast, Daily Forecast.
- **System:** CPU, GPU, RAM, VRAM, Disk Space, Disk Activity, Network Speed, Battery, Device Battery, Uptime, History Graph, PC Power Timer, Monitor Control, Multi-Monitor Control.
- **Media:** Track Info, Album Art, Play/Pause, Previous and Next Track, Playback Progress, System Volume, Mute, Audio Visualizer, Vinyl, CD.
- **Productivity:** Sticky Note, To-Do List, Shortcut Panel (apps and websites), Counter, Habit Tracker.
- **Internet & Utilities:** Ping, Network Traffic, Website Uptime, RSS Feed, Connection Info, Public IP, Web Search.
- **Photos & Decorative:** Media Frame. It shows a picture, a GIF or a video: one file, or a whole folder in turn.

Every live element has its own **Element settings** in the Inspector, such as city, units, time format, drive, monitor, media source or website. For each element's settings, see the [Live elements reference](live-elements.md).

A live element is made of **parts**: for example a clock's hours, a separator and minutes, or a CPU monitor's value, bar and label. You can select each part on the canvas or in **Layers** and style it like any component.

> **No data binding needed.** You don't wire data sources by hand. Drop a live element, set its options, and it updates by itself.

## 5. Style with the Inspector

Select one or more components, then edit them in the Inspector:

- **Position and size:** X, Y, Width, Height, **Rotation, °**, **Scale X/Y, %**.
- **Opacity** and **Visible**.
- **Fill:** one colour, or up to three for a gradient, with an angle slider. Use the eyedropper (**Pick from the canvas**) to reuse a colour.
- **Text:** font, size, weight, alignment, spacing, wrap, max lines.
- **Shape:** stroke colour and width, corner radius.

More tools:
- If several selected components differ in a value, the Inspector shows **Mixed**.
- **Reset to defaults** returns a component to its standard look.
- **Copy Appearance** / **Paste Appearance** in the Layers menu copies a style from one component to another.

### Fonts

- Click **Add custom font…** to use your own font, or **Import TTF / OTF to my library…**.
- Font groups: Built-in, Digital / LCD, Y2K, Graffiti, Pixel, Typewriter / Mono, Other Decorative, Custom.
- A custom font is embedded in the widget, so it looks the same on other PCs. If a font is not embedded, the Builder warns you that other PCs will use a fallback.

### GIFs and pictures

**Choose a GIF** has two tabs:
- **My Computer**: your own files;
- **Online Library**: free CC0 / public-domain GIFs from Openverse and Wikimedia Commons.

GIF limits: up to 25 MB, 4096 px per side and 5000 frames.

### Video and photo folders

Use **Media Frame** for video and photo folders.
- Pictures: JPG, PNG, WebP, BMP, GIF. Video: MP4 (H.264), muted by default.
- **Source** can be:
  - files stored inside the widget (up to 50);
  - one file on your PC;
  - a folder on your PC (the first 200 files are shown).
- Files on your PC are read where they are. They are never copied or changed.
- Options: auto next, interval, transitions, random order, frame shape, display mode, filters (pixel, glitch).

## 6. Make it fit every size: Size Layouts

A widget can have several **Size Layouts**. When the user resizes the widget on the desktop, Widget Studio switches to the layout that matches the new size.

1. Design the **Default Layout** first, at the largest size the widget should have.
2. In the **Layouts** bar, click **Add Layout**. Pick the smaller size (for example 2×1) and a layout to **Start from**.
3. If the content does not fit, the Builder asks **Adapt the content automatically?** Choose:
   - **Automatically**: it rescales and repositions for you;
   - **Without adaptation**: you arrange everything yourself.
4. In the new layout, change only:
   - position, size, rotation and visibility of components;
   - a text's size;
   - an image's framing.

   Colours, fonts and everything else in the look are shared and set in the Default Layout.
5. Hide what doesn't fit. A small clock might show only the time, without the date and seconds.
6. **Same as the Default Layout** removes a component's changes in the current layout.

The **Widget Information** panel lists **Available sizes (from Layouts)**. Users see these sizes on your widget's card.

## 7. Preview it for real

Click **Preview** to run the widget as it would run on the desktop:
- clocks tick;
- sensors and weather show sample or live data;
- buttons, sliders and lists work.

Resize the preview by its edges to check each Size Layout. Pick a size in **Preview size**. Actions that need permission are refused in preview. Click **Stop Preview** to go back to editing.

## 8. Describe it: Widget Information

Open **Widget Information** and fill in:

| Field | Notes |
|---|---|
| **Widget name** | Up to 80 characters. If empty, a name is given when you save. |
| **Description** | Up to 200 characters. Say what the widget shows and who it is for. |
| **Tags** | Up to 10 tags, each up to 30 characters (for example `clock`, `minimal`, `gaming`). |
| **Categories (automatic)** | Filled from the elements you used |
| **Features** | Filled automatically: Animated / Interactive / Live data |
| **Allow Recolor** | Lets users recolor your widget. Also: **Keep the background color when recoloring**, **Keep the border color when recoloring**. |
| **Permissions** | What the widget needs (network, location, media control, opening apps…). Users are asked before a widget uses them. |
| **Widget preview** | The cover picture. Click **Refresh Preview** after big changes. |

## 9. Save, use and share

| Button | What happens |
|---|---|
| **Save** / **Save as…** | Saves the editable **project** file (`.wstproj`). Use it to keep working later or on another PC. |
| **Save to My Widgets** | Puts the finished widget into your library. The first time, a dialog asks for **Name**, **Description** and **Tags**; later saves update the widget without asking. Then go to **My Widgets → Add to desktop**. |
| **Export widget (.wstwidget)…** | Writes a single file you can send to anyone. The file is checked so it installs as a widget. |

Before saving, the Builder checks the widget. If some elements reach outside it, you can **Fix** that, **Save anyway**, or **Cancel**.

To publish your widget for everyone, see [Share and publish](publishing.md).

### Limits to keep in mind

| Limit | Value |
|---|---|
| Widget size | 1×1 to 6×5 cells |
| Components per widget | 500 |
| Video in a widget / widget package | 50 MB |
| GIF | 25 MB, 4096 px per side, 5000 frames |
| Files inside one Media Frame | 50 |
| Undo history | 200 steps |

---

## Worked example: a "Desk Dashboard" widget (4×2 with a 2×1 layout)

**Goal:** a wide widget with the time, the date, today's weather and CPU load. It shrinks to a 2×1 clock with the temperature.

1. **Widget Studio → New widget.** Drag the right edge to **4** cells and the bottom edge to **2** cells.
2. Add **Background**. Set **Fill** to two colours for a soft gradient (for example deep blue to violet), with an angle of 135°.
3. Add **Digital Clock**:
   - In its Element settings, set **Time Format** to *Widget Studio* (it follows **Settings → Regional formats**) and **Show Seconds** to off.
   - Place it at the top-left. Make the time part large (about 56) and bold.
4. Add **Date**. Choose a long date format and put it under the time in a smaller, lighter text (about 16, 70% opacity).
5. Add **Weather**:
   - Set **Location** to *Use App Location* so it uses **Settings → Location**.
   - Turn **Show Wind** off.
   - Put it on the right half, temperature first.
6. Add **CPU Usage** under the weather. Keep the value and the bar, and make the bar thin (6 px high, rounded).
7. Align everything with the guides. Keep equal margins (16–20 px) from the widget's edges.
8. **Add Layout → 2×1**, **Start from: Default**, **Automatically**. Then fix it by hand:
   - hide the date and CPU Usage;
   - keep the time on the left and the temperature on the right;
   - shrink the time's text size to fit.
9. **Preview.** Resize between 4×2 and 2×1 and check both layouts.
10. **Widget Information:**
    - name: "Desk Dashboard";
    - description: "Time, date, weather and CPU at a glance";
    - tags: `clock`, `weather`, `cpu`, `dashboard`;
    - turn on **Allow Recolor**.
11. **Save to My Widgets**, then **My Widgets → Desk Dashboard → Add to desktop**.
12. Optional:
    - **Export widget (.wstwidget)…** to share the file;
    - **My Widgets → Publish to Online Catalog…** to share it with everyone.

More design advice: [Design guide](design-guide.md).
