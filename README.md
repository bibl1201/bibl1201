# Desktop Folders — Android-Style App Folders for Windows

A lightweight C# WPF application that gives you Android-style app folders on your Windows desktop.

---

## Features

- **Draggable folder icons** on your desktop with a colored rounded-square look
- **Popup app grid** on click — just like Android, showing your app icons in a panel
- **Full customization**: folder name, accent color (12 presets), any apps you want inside
- **Right-click context menu** to edit or delete folders
- **System tray icon** for quick access
- **Run on startup** toggle built in (no manual registry editing)
- **Positions saved** — folders remember where you dragged them

---

## Requirements

- **Windows 10 or 11**
- **.NET 6 SDK** — download from https://dotnet.microsoft.com/download/dotnet/6.0
- **Visual Studio 2022** (Community is free) — or just use the `dotnet` CLI

---

## How to Build & Run

### Option A: Visual Studio
1. Open `DesktopFolders.sln` in Visual Studio 2022
2. Press **F5** to build and run

### Option B: Command Line
```bash
cd DesktopFolders
dotnet build
dotnet run
```

### Option C: Publish as a standalone .exe
```bash
cd DesktopFolders
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true
```
The `.exe` will appear in `bin\Release\net6.0-windows\win-x64\publish\`.

---

## How to Use

1. **Launch the app** — a system tray icon appears (bottom-right taskbar)
2. **Right-click the tray icon** → "New Folder" to create your first folder
3. **Name it and pick a color**, then click "+ Add App" to browse for `.exe` files
4. The folder widget appears on your desktop — **drag it** anywhere
5. **Click the folder** to open the app grid popup — click any app to launch it
6. **Right-click the folder widget** to edit or delete it
7. Enable **"Run on Startup"** from the tray menu so it starts automatically

---

## File Structure

```
DesktopFolders/
├── App.xaml / App.xaml.cs         — Application entry, tray icon, startup
├── Models/
│   └── AppFolder.cs               — Data models + JSON persistence
├── Views/
│   ├── FolderWidgetWindow.xaml    — The desktop folder icon widget
│   ├── FolderPopupWindow.xaml     — The app grid popup
│   └── FolderEditorWindow.xaml    — Create/edit folder dialog
└── Themes/
    └── Default.xaml               — Base styles
```

Data is stored at: `%AppData%\DesktopFolders\folders.json`

---

## Customization Tips

- To **add more colors**, edit the `PresetColors` array in `FolderEditorWindow.xaml.cs`
- To **change popup style**, edit `FolderPopupWindow.xaml`
- To **change the folder icon size**, adjust `Width`/`Height` in `FolderWidgetWindow.xaml`
- To **add URL/shortcut support**, extend `AppEntry` with a `ShortcutPath` and handle in `FolderPopupWindow`
