# Share and publish widgets

[Русская версия](../ru/publishing.md) · [Back to README](../../README.md)

There are two ways to share a widget:

- send a **`.wstwidget` file**;
- publish it to the **Online Catalog** inside Widget Studio.

## Share a file

### Export

Export the widget in one of two ways:

- **My Widgets** → a widget → **Export…**;
- in the Builder: **Export widget (.wstwidget)…**.

The default file name is `<Name> <Version>.wstwidget`. The file is checked when it is written, so it installs as a widget.

### Import

To install a `.wstwidget` file, do one of:

- double-click it;
- drop it on the Widget Studio window;
- use **Import widget** on Home.

The import dialog explains what will happen:

| Situation | Button |
|---|---|
| A new widget | **Add to library** |
| The same widget is already installed | **Reinstall anyway** |
| Another version, or changed content | **Replace installed version**. Running copies switch to it and keep their place and settings. |
| An older version | **Install older version** |
| Made for a newer Widget Studio | **Keep in library (won't run)** until you update the app |

**My Widgets → Details → Check files** verifies that a widget's files are intact.

> A `.wstwidget` file is the finished widget. The editable project is a separate `.wstproj` file, saved with **Save** / **Save as…** in the Builder. Send the project file only if you want someone to keep editing your design.

## The Online Catalog

The **Online Catalog** is a library of widgets made by Widget Studio users.

- **Browsing and installing are free and need no account.**
- Sort by: New, Popular, Top rated, Most downloaded, Most favorited, Recently updated.
- Each widget shows its permissions and the internet connections it makes, before you install it.
- **Download** puts the widget into **My Widgets** after it is checked. Add it to the desktop from there.
- You can **Like** a widget, **Share** a link to it, or **Report** it. Reasons: inappropriate, copyright, spam, harmful. The author does not see who reported.
- **Check for updates** / **Update all** brings installed catalog widgets up to date. Your widget settings are kept.

### Publish your widget

1. Create a free account: click **Sign in** in Widget Studio (the **Account** section). You can sign in with:
   - e-mail and password;
   - **Sign in with Microsoft**;
   - **Sign in with Google**.

   Two-step verification is available.
2. **My Widgets** → your widget → **Publish to Online Catalog…**.
3. Fill in the form:
   - **Version**, for example `1.0.0`;
   - **What is new** (optional);
   - **Styles**: up to three;
   - **Credits for fonts, pictures, sounds** (optional);
   - **Others may publish remixes of it**: tick it to allow remixes.
4. Confirm the permissions the widget needs.
5. Confirm the rights statement: *"I made this widget, or I have the right to use every picture, font, sound and text in it, and I agree that Widget Studio users can download it from the catalog."*
6. Click **Send for review**.

Before upload, Widget Studio checks the widget and stops you, or warns you, if:

- it seems to contain a **password, key or token**;
- it contains **local paths** such as `C:\Users\<name>\…`;
- pictures still carry **metadata** (camera, place, comments);
- it is larger than **50 MB**;
- it has no name; or it has no description or preview (a warning only).

### Review

**Every new widget and every new version is reviewed by a moderator.** A version can be in one of these states:

- Under review
- Published
- Changes requested
- Rejected
- Blocked by the moderators
- Withdrawn

When a version needs changes, fix them and use **Send again**. **Withdraw** removes a version from the catalog. This cannot be undone, but copies that people already installed keep working.

Follow your widgets in **My Publications**.

### What cannot be published

- Built-in templates, and copies of them that only change colours, the name or the words. Build something of your own on top of them instead.
- Content you have no right to share.
- A widget downloaded from the catalog, unless you publish it as a **Remix**. A remix:
  - is only possible when its author allows remixes;
  - always shows the original and its author.

There are daily upload limits and a limit on versions waiting for review.

### Publish an update

Edit the widget in the Builder and **Save to My Widgets**. Then use **Publish to Online Catalog…** again with a higher version number. Users get it through **Check for updates**.
