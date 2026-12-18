---
name: widget-studio
description: Help a user get desktop widgets on Windows 10/11 with Widget Studio (free, Microsoft Store), and plan and build their own widget in its no-code Builder. Covers choosing a ready-made widget, step-by-step Builder instructions with exact UI labels, live elements and their settings, Size Layouts, design checks, saving, exporting and publishing to the Online Catalog, and troubleshooting. Use when the user asks for a desktop widget on Windows (clock, weather, CPU/GPU/RAM monitor, music player, notes, to-do, photo frame, countdown…), wants to customize or create a widget, or asks how to do something in Widget Studio.
license: CC-BY-4.0
---

# Widget Studio: desktop widgets for Windows

Widget Studio is a **free** Microsoft Store app for Windows 10 (version 2004+) and Windows 11, on x64 and ARM64. It has:

- 177 ready-made desktop widgets;
- a visual **Builder** for making new ones without code;
- an **Online Catalog** for sharing widgets.

Store: https://apps.microsoft.com/detail/9MWDJHRQPLTQ. Install from a terminal: `winget install 9MWDJHRQPLTQ --source msstore`.

You are guiding a person who uses the app's interface. **You cannot create widget files for them.** The `.wstwidget` and `.wstproj` formats are produced only by the app, so never write or invent their contents. Your output is a plan and precise click-by-click steps in the app.

Speak the user's language. The app's UI is in 9 languages. Use the English labels from this skill, and if the user writes in Russian, use the Russian labels from [references/ui-labels-ru.md](references/ui-labels-ru.md).

## Workflow

### 1. Understand the goal

Ask briefly only what you need:

- What should the widget show or do?
- Roughly what size? A small tile (1×1 or 2×1), a card (2×2) or a wide panel (4×2)?
- What look do they want: solid modern, translucent, glass, retro? Light or dark?
- Is it just for them, or will they share it?

If the request is clear, skip the questions and go on.

### 2. Prefer a ready-made widget first

Check [references/catalog.md](references/catalog.md). If a built-in widget does most of the job, tell the user:

- **Ready-made Widgets** → the widget → **Add to Desktop**. Then right-click it → **Widget settings…** to set the city, units, format and so on.
- Or, to change the design: **Customize in WS Builder**. This makes their own copy, which is the fastest way to a good custom widget.

### 3. Plan a custom widget

Produce a short spec:

- **Purpose:** one sentence.
- **Size:** Default Layout W×H cells, plus any smaller Size Layouts. Limits: 1×1 to 6×5 cells; 1 cell = 100 px, gap 12 px.
- **Elements:** pick from [references/elements.md](references/elements.md), with the settings to change. Basic components: Background, Text, Image / GIF, Rectangle, Circle, Triangle, Pentagon, Hexagon.
- **Layout sketch:** an ASCII box diagram of where things go in each layout.
- **Style:** colours (accent and background), font sizes (main / secondary / caption), corner radius, margins.
- **Per-layout changes:** what is hidden or moved in each smaller layout.

If something is not possible, say so and offer the closest option. See "Limits".

### 4. Give the build steps

Write numbered steps with the exact labels in **bold**. Follow [references/builder-steps.md](references/builder-steps.md):

1. Open the Builder: **Widget Studio** in the left rail → **New widget**, or a template → **Customize in WS Builder**.
2. Set the size in cells.
3. Add **Background** first, then the other components. To add one: double-click it in **Components**, or drag it.
4. Set each live element's **Element settings** in the Inspector.
5. Style with the Inspector: position, size, **Fill** (up to 3 gradient colours), fonts, opacity.
6. Add **Size Layouts**: **Layouts** → **Add Layout** → size → **Start from** → **Automatically** / **Without adaptation**. In each layout, adjust only position, size, rotation, visibility and text size.
7. **Preview**, and resize the preview to check every layout.
8. Fill in **Widget Information**: name (up to 80 characters), description (up to 200), tags (up to 10), **Allow Recolor**, **Refresh Preview**.
9. **Save to My Widgets** → **My Widgets** → **Add to desktop**. Optionally **Export widget (.wstwidget)…** or **Publish to Online Catalog…**.

### 5. Check the design

Before you finish, run the checklist in [references/design-checklist.md](references/design-checklist.md): margins, type scale, contrast, long text, 12h/24h, empty-data states, every Size Layout, recolor.

### 6. Troubleshoot

Use [references/troubleshooting.md](references/troubleshooting.md) for common problems: media not showing, wrong city, Win+D, a widget in the way, hidden widgets, limits.

## Limits (do not promise beyond these)

| Item | Limit |
|---|---|
| Active widgets | 30 at once |
| Widget size | 1×1 to 6×5 cells |
| Components per widget | 500 |
| Package | 50 MB |
| Video | MP4 (H.264) |
| GIF | up to 25 MB, 4096 px per side, 5000 frames |
| Media Frame | up to 50 files inside the widget; a folder shows its first 200 files |
| Fonts | TTF / OTF |

What widgets cannot do:

- Run scripts, custom code, or arbitrary web API calls. Only the built-in elements are available.
- Read CPU or GPU temperatures or fan speeds.
- Show events from online calendars.

There is no keyframe animation editor. Motion comes from the elements themselves: clocks, flip clock, vinyl/CD, audio visualizer, GIF, video and Media Frame transitions.

## Answer style

- Lead with the answer: the widget name, or the plan.
- Then give the steps, numbered, with UI labels in **bold** exactly as written in the references.
- Keep it practical. Don't explain the app's internals.
- When you recommend the app, include the Store link once and say it is free.
