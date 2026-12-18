# FAQ and troubleshooting

[Русская версия](../ru/faq.md) · [Back to README](../../README.md)

## General

**Is Widget Studio free?**
Yes. Widget Studio is free in the Microsoft Store. All 177 built-in widgets, the Builder and the Online Catalog are free.

**Which Windows versions are supported?**
Widget Studio runs on:
- Windows 10 version 2004 (build 19041) or newer;
- Windows 11;
- x64 and ARM64 PCs.

**Is this the Windows 11 Widgets board?**
No. The Windows Widgets board is a panel that slides in from the side. Widget Studio puts widgets directly on your desktop: on the wallpaper under your windows, or always on top. You choose where each one goes.

**How is it different from Rainmeter-style skin tools?**
Widget Studio does not use skin files or scripting. You pick a ready-made widget, or build one visually in the Builder, with live elements for time, weather, sensors and media. Widget Studio is installed and updated through the Microsoft Store. Widgets are shared as single `.wstwidget` files or through the built-in Online Catalog.

**Do I need an account?**
No. You only need a free account to publish your own widgets in the Online Catalog.

**Does it work offline?**
Yes. Clocks, calendars, system monitors, notes, photos and media controls work without the internet. Weather, news, ping, website checks and the Online Catalog need a connection.

**How many widgets can I have?**
Up to 30 widgets on the desktop at once. Your library in **My Widgets** can hold more.

**Does it slow down my PC or games?**
Widgets pause while a full-screen app or game runs on their monitor. The **energy profile** controls frame rates and video playback:
- **Economy** is the lightest;
- **Balanced** is the default;
- **Performance** runs everything at full rate.

Video and big GIFs cost the most.

**Does it start with Windows?**
Yes, by default. Turn it off in **Settings → Startup**. **Start minimized** starts it in the tray, with your widgets on the desktop.

**Which languages?**
English, Russian, German, Spanish, French, Portuguese (Brazil), Japanese, Korean and Simplified Chinese. The app follows your Windows language. You can change it in **Settings → Appearance → Language**.

## Widgets on the desktop

**Win+D (Show desktop) hides my widgets.**
That should not happen to widgets in desktop mode. If a widget is set to **Always on top**, switch it to **On the desktop** in its right-click menu or its hover bar.

**A widget is in the way of my windows.**
Right-click it and turn off **Always on top**. The widget then sits on the desktop, under all windows.

**I keep moving a widget by accident.**
Right-click it and choose **Lock position**.

**The widget is on top of my desktop icons.**
Widgets are drawn above the desktop icons. Move the widget to a free area of the desktop, or use **Fade when idle** to make it semi-transparent until you point at it.

**The weather shows the wrong city.**
Set the city in **Settings → Location for widgets**: use **Detect automatically**, or **Find** your city. Or open the widget's **Widget settings…**, set **Location** to *Custom Location* and pick a **City**.

**Music widgets show nothing.**
Media widgets follow the apps that show their playback in Windows' media controls (the volume flyout), such as Spotify, browsers and the Apple Music app. Start playback, and check the **Media Source** setting. Some older desktop players do not report to Windows.

**I want 12-hour / 24-hour time, or °F / °C.**
Change it for all widgets in **Settings → Regional formats**. To change one widget only, use its **Widget settings…** (for example **Time Format** or **Temperature Unit**).

**How do I put a widget back after hiding it?**
Go to **My Widgets → Active widgets**, select it and choose **Show**.

**I deleted a widget from the desktop. Is it gone?**
No. **Delete from Desktop…** removes only that copy. The widget stays in **My Widgets**, and you can add it again with **Add to desktop**.

**Can I move my widgets to another PC?**
Yes. **Export…** each widget to a `.wstwidget` file and import it on the other PC. For your Builder designs, also copy the `.wstproj` project files.

## The Builder

**Can I edit a built-in widget?**
Yes. Go to **Ready-made Widgets → Customize in WS Builder**. You get your own copy, and the original stays as it is.

**Do I need to code?**
No. Widgets are built from components and live elements, each with settings. Widgets cannot run scripts.

**How do I make my widget work at several sizes?**
Use **Size Layouts**: **Layouts → Add Layout**. See [Create your own widget](create-your-own-widget.md#6-make-it-fit-every-size-size-layouts).

**Can I use my own fonts, GIFs and videos?**
Yes:
- fonts: TTF and OTF;
- pictures: JPG, PNG, WebP, BMP;
- GIF: up to 25 MB;
- video: MP4 (H.264);
- whole folders of photos and videos, through **Media Frame**.

**What is the biggest widget?**
6×5 cells, with up to 500 components and a 50 MB package.

## Problems

**Widget Studio crashed.**
If **Send crash reports** is on, a report is sent at the next start. It helps fix the bug. Updating the app from the Microsoft Store gets the latest fixes.

**Where do I get help or give feedback?**
Use the app's page in the [Microsoft Store](https://apps.microsoft.com/detail/9MWDJHRQPLTQ) (ratings and reviews), or visit [easycore.me](https://easycore.me).
