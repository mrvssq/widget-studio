# Live elements reference

[Русская версия](../ru/live-elements.md) · [Back to README](../../README.md)

Live elements are the Builder components that bring data and interaction into a widget. You can find them in the Builder's **Components** toolbox. Each one has **Element settings** in the Inspector. A user can also change those settings on the desktop with **Widget settings…**.

Data is read on your PC, with a few exceptions: weather, news, ping, website checks and the public IP need the internet. Elements that need special access ask for **permission** first.

## Time & Calendar

| Element | What it shows / does | Main settings |
|---|---|---|
| **Digital Clock** | The time, as one text or as separate fields | Time Field, Time Format (*Widget Studio* / 12-hour (AM/PM) / 24-hour), Show Seconds |
| **Analog Clock** | A clock face with hands | Show Second Hand |
| **Flip Clock** | Flip cards for hours and minutes, with a flip animation | Time Format, Show Seconds |
| **World Clock** | The time in another city, as a digital, analog or flip clock | City, Clock Style, City Label / Label, Show Date |
| **Date** | Today's date or one part of it | Date Format, Displayed Field, Custom Format |
| **Month Calendar** | The month grid with today marked, and buttons to the previous and next month | Calendars |
| **Stopwatch** | A stopwatch with start and reset | Precision |
| **Countdown** | A timer from 1 second to 99:59:59 | Hours, Minutes, Seconds, Precision, On Completion, Notify When Finished |
| **Pomodoro** | Focus and break cycles | Focus Duration, Short Break, Long Break, Sessions Before Long Break, Auto Start Next Phase, Notify on Completion |
| **Time Matrix** | A period as dots (days, weeks or months), with the time left | Title, Period, Length, Start Date, End Date, Dots, Show Remaining Time, Show Percentage |

## Weather

Weather data comes from the Norwegian Meteorological Institute (MET Norway, api.met.no). City names come from GeoNames.

| Element | What it shows | Main settings |
|---|---|---|
| **Weather** | Current conditions with an icon, temperature, humidity and wind | Location (*Use App Location* / *Custom Location*), City, Temperature Unit, Wind Speed Unit, Show Humidity, Show Wind |
| **Hourly Forecast** | The next hours | Hours, Show Precipitation |
| **Daily Forecast** | The coming days | Days |

*Use App Location* uses **Settings → Location for widgets**. There you can **Detect automatically** or **Find** a city. Only the place, rounded to about 1 km, is sent to the weather service.

## System

| Element | What it shows / does | Main settings |
|---|---|---|
| **CPU Usage** | Processor load: a number and a bar | — |
| **CPU Frequency** | Current clock speed (MHz/GHz) | Frequency Mode, Details |
| **RAM Usage** | Memory in use: a number, a bar, sizes | — |
| **GPU Usage** | Graphics card load, with the adapter name | GPU |
| **VRAM Usage** | Video memory in use | GPU |
| **Disk Space** | Used and free space on a drive | Drive, Progress Value (used / free) |
| **Disk Activity** | Busy % and read/write speed | Disk |
| **Network Speed** | Download and upload speed | Network Adapter, Speed Units (MB/s or Mbps) |
| **Battery** | Charge, charging state, time left (laptops) | — |
| **Device Battery** | Charge of a Bluetooth mouse, keyboard, headset or game controller | Device |
| **System Uptime** | Time since Windows started, or awake time | Uptime Mode, Time Format, Details |
| **History Graph** | A line, area or bar graph of CPU, RAM, GPU, VRAM, disk, disk activity, network down/up, battery, device battery or CPU frequency | Metric, History Duration (30 / 60 / 300 s) |
| **PC Power Timer** | Sleep, shut down, restart or lock the PC after a time or at a set time. Only runs after you press Start, and warns 1 minute before. | Action, When, Interval (up to 30 days), Unit, Date and time |
| **Monitor Control** | A brightness slider for one monitor, and a **Turn off screen** button with a 5-second countdown you can cancel | Monitor, Turn Off Delay, Show Brightness, Show Power Button, Show Monitor Name, Button Text |
| **Multi-Monitor Control** | A brightness slider for every monitor, and **Turn off all screens** | Show Title, Show Turn Off All Screens, Button Text |

Brightness control works on monitors that support DDC/CI and on laptop screens.

## Media

Media elements work with the apps that show their media in Windows' media controls, such as Spotify, browsers and the Apple Music app. **Media Source** chooses which app to follow.

| Element | What it shows / does | Main settings |
|---|---|---|
| **Track Info** | Title, artist, album or app name | Displayed Field |
| **Album Art** | The cover of what is playing | Image Source, When Artwork Unavailable |
| **Play/Pause**, **Previous Track**, **Next Track** | Playback buttons | — |
| **Playback Progress** | Position in the track, with times | Time Display |
| **System Volume** | The volume, with a slider | Output Device |
| **Mute** | Mute / unmute | — |
| **Audio Visualizer** | Spectrum Bars, Waveform or Circular Spectrum that move with the sound playing on the PC | — |
| **Vinyl**, **CD Compact Disc** | A spinning record or CD with the cover art | Rotation Mode |

## Productivity

Everything you type stays on your PC.

| Element | What it does | Main settings |
|---|---|---|
| **Sticky Note** | A note you type right on the desktop | — |
| **To-Do List** | Tasks you add and tick off on the desktop | — |
| **Shortcut Panel** | Apps and websites as icons; add more with **+** | Shortcuts, View |
| **Counter** | Count with + and − | Initial Value, Step, Use Minimum / Minimum, Use Maximum / Maximum |
| **Habit Tracker** | Mark a habit day by day in a month calendar, with streaks | Habit Name |

## Internet & Utilities

| Element | What it shows / does | Main settings |
|---|---|---|
| **Ping** | Latency, average, jitter, packet loss, and a graph | Host, Interval, Timeout (1000–5000 ms), Show Graph, Show Statistics |
| **Network Traffic** | Data sent and received over time. This is not a speed test. | History, Show Graphs |
| **Website Uptime** | Whether a website answers, and how fast | Website URL (http/https), Check Interval, Timeout (3000–15000 ms) |
| **RSS Feed** | Headlines from RSS/Atom feeds. A click opens the article in the browser. | News Source(s), Update Interval, Max Items (1–20), Date Format, Show Title / Description / Date / Source |
| **Connection Info** | Adapter, connection type, local addresses, gateway, DNS, link speed | — |
| **Public IP** | Your public IP address, looked up only with your permission and at most every 30 s | Public IP Lookup |
| **Web Search** | A search box that opens results in the browser | Search provider |

## Photos & Decorative

| Element | What it shows | Main settings |
|---|---|---|
| **Media Frame** | A picture, a GIF or a video. It can show one file, or a folder of files one after another. | Source (*Widget's Own* / *File* / *Folder* / *Widget's Own and a Folder*), Content, Folder, Interval, Transition, Random Order, Next Video, Media Playback, Frame Shape, Display Mode, filters (Pixel Size, Intensity) |

- Supported files: JPG, PNG, WebP, BMP, GIF, MP4 (H.264).
- Files on the PC are read in place. They are never copied or changed.
- A folder shows its first 200 files.
- Video plays muted by default.
- The **energy profile** limits how many videos play at once:

  | Profile | Videos at once | Frame rate |
  |---|---|---|
  | Economy | 1 | up to 15 fps |
  | Balanced | 4 (2 on battery) | 30 fps |
  | Performance | 8 (4 on battery) | 60 fps |

## Permissions

A widget declares what it needs. A widget from another author asks before it uses any of these:

- Network
- System info
- Reads a folder
- Writes a folder
- Notifications
- Location
- Clipboard
- Opens apps
- Global hotkey
- Calendar
- Media control

Widgets cannot run scripts or programs of their own. They can only use the built-in elements described on this page.
