# Controllers-OFF

[Русский](README.md) · **English**

> This app was built to make my own life easier while playing **DaggerFall Online**.
> Whenever a controller with potentiometers is plugged into the PC, **DFO** shows a phantom cursor.
> The problem exists in both the browser and the desktop build.
> I got tired of crawling under the desk to unplug my wheel, so I wrote this app.

## Screenshot

![ControllersOff panel](docs/screenshot.png)

## Features

- Lives in the tray: left-clicking the icon opens a compact panel next to the tray, another click or Esc closes it.
- The list of connected HID devices (wheels, shifters, joysticks, gamepads, custom vendor collections) is grouped by type, each row has its own on/off switch.
- "Keyboard & mouse" turns everything off except input devices. The button is disabled when there is nothing to turn off.
- "Restore initial state" turns back on the devices the app switched off in this or a previous session.
- Right-click on the tray icon: open the panel, "Enable all" (panic switch that turns on everything the app has ever left off), exit.
- Settings: theme (system/dark/light), autostart, language (RU/EN), picking the main keyboard and mouse when there is more than one.
- Enabling and disabling devices requires administrator rights — the app asks for UAC itself.
- Windows stops reporting switched-off devices in enumeration, so the app remembers them and restores them on exit.

## Requirements

- Windows 10/11 x64.
- Nothing to install: the build is self-contained, .NET is inside.

## Portable build

1. Unpack the archive.
2. Run `ControllersOff.exe` (~65 MB, no .NET needed). No installation needed, settings live in `%LOCALAPPDATA%\ControllersOff`.
3. The app starts in the tray. To have it come up with the system, turn on autostart in the settings.

The diagnostic log is written to `%LOCALAPPDATA%\ControllersOff\toggle.log`.

## Building from source

To build the app yourself instead of downloading the executable from Releases, you need Windows 10/11 x64, [Git](https://git-scm.com/downloads), and the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) (the SDK, not just the runtime). An internet connection is required to download NuGet dependencies.

Open PowerShell and run:

```powershell
git clone https://github.com/keranick/contollers-off.git
cd contollers-off
dotnet publish src/ControllersOff/ControllersOff.csproj -p:PublishProfile=win-x64
```

The portable build is in `artifacts\portable\`. Run `ControllersOff.exe` from that folder; copy the entire folder if you move it. The build includes .NET, so the target computer does not need it installed.

Optionally, build the solution and run the tests before publishing:

```powershell
dotnet build ControllersOff.sln
dotnet test ControllersOff.sln
```

