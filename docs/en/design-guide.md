# Design guide: widgets that look good everywhere

[Русская версия](../ru/design-guide.md) · [Back to README](../../README.md)

A widget lives on someone's desktop for months. It sits on top of a wallpaper you have never seen, at sizes you did not plan for, in colours the user picks. These rules are the ones the built-in templates follow.

## 1. One job per widget

- Decide what the widget is **for** in one sentence, for example "the time and today's weather at a glance".
- Show the main value large and everything else smaller. A reader should get the answer in under a second.
- If you have more than three groups of information, make a bigger widget with clear cards, or make two widgets.

## 2. Size and grid

- A cell is 100 px, and the gap between cells is 12 px. Plan in cells: 1×1, 2×1, 2×2, 3×2, 4×2 are the common sizes.
- Keep an even margin of **12–20 px** from the widget's edges. Inner cards should have the same corner radius and the same padding.
- Align to the smart guides. Elements that belong together should share a left edge or a centre line.

## 3. Typography

- Use one font family, or two at most: one for numbers, one for labels.
- Build a clear scale. For example: 56 for the main value, 16 for secondary text, 12–13 for captions. Text smaller than about 11 px is hard to read on a desktop.
- Give numbers enough width. Clocks change width as the digits change, so leave room for the widest time (e.g. "23:58" or "12:58 PM").
- Give related lines tight spacing (a label right above its value) and unrelated lines a larger gap.
- If you use a custom font, embed it (Builder → **Add custom font…**) so it looks the same on other PCs.

## 4. Colour and contrast

- Text needs contrast with its background: about **4.5:1** for small text and 3:1 for big numbers, bars and icons.
- Prefer a background (solid, gradient or glass-like translucency) over bare text on the wallpaper. The wallpaper can be anything.
- Use one accent colour for the important things (the bar, the current day, the active button).
- Turn on **Allow Recolor** so users can match the widget to their desk. Test it with **Recolor…**:
  - with a light palette and a dark palette;
  - with **Contrast** turned up.
- If a part has to keep its colour when recolored, use **Keep the background color when recoloring** or **Keep the border color when recoloring**.

## 5. Size Layouts: design for every size

- Design the **Default Layout** at the largest size first. Then add smaller layouts with **Add Layout**.
- In smaller layouts, **remove** information instead of shrinking it. A 2×1 clock shows the time; a 4×2 clock can add seconds, the date and a calendar strip.
- Check that hidden parts stay hidden in each small layout, and that nothing crosses the widget's edge. The Builder warns you about content outside the widget when you save.
- Preview every size: run **Preview** and resize the preview by its edges.

## 6. Data states

Live data is not always there. Check in Preview how the widget looks:

- before the first data arrives (weather loading, no music playing);
- with long text (long song titles, long city names, other languages: German and Russian words are long);
- with 12-hour time ("12:59 PM") and with 24-hour time.

Use **Max lines** and wrapping for text that can grow, so it never spills out of its card.

## 7. Motion and power

- Animation catches the eye. Use it for one thing at most: a ticking second hand, a flip, a spinning record.
- Video and large GIFs cost battery. Keep them short and small, and remember that the **Economy** energy profile plays only one video at a time.

## 8. Interaction

- Buttons and sliders should be at least about 24×24 px.
- Leave empty areas for dragging. Users move widgets by grabbing an empty spot.
- Clicks on fully transparent areas pass through to the desktop. A widget without a background is "click-through" between its parts.

## 9. Before you share

Check this list before you share a widget:

- [ ] The name says what it is; the description says what it shows (up to 200 characters).
- [ ] Up to 10 useful tags.
- [ ] The cover is fresh (**Refresh Preview**).
- [ ] Every Size Layout is checked in Preview.
- [ ] It works with recolor in light and dark palettes.
- [ ] No personal data: no paths with your user name, no keys or passwords, no private photos you did not mean to share.
- [ ] You own, or may use, every picture, font and text inside.
