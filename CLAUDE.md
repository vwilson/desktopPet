# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

**eSheep / Desktop Pet** — a Windows desktop application (C# / .NET Framework, WinForms) that renders animated "screen mate" pets that walk, fall, climb windows, and react to the desktop. Pets are defined entirely by an `animations.xml` + sprite-sheet image, so adding a pet requires no code changes. The repo also contains the project's GitHub Pages site (Jekyll) and standalone authoring tools.

## Build & run

There is **no CLI/dotnet build, no test suite, and no linter** — this is an MSBuild/Visual Studio solution targeting .NET Framework 4.7.2. Open a solution in Visual Studio and Build/Run (F5), or use `msbuild` from a Developer Command Prompt.

Two build flavors of the *same* source produce two very different apps, switched by the `PORTABLE` compile constant:

| Solution | Constant | Output | Distribution |
|----------|----------|--------|--------------|
| `src/DesktopPet_Portable.sln` → `DesktopPet_Portable.csproj` | `PORTABLE` defined | Standalone `DesktopPet.exe` (WinExe, x86/x64) | Portable EXE / GitHub releases |
| `src/DesktopPet.sln` → `DesktopPet.csproj` + `src/AppWins/OptionsWindow.csproj` | `PORTABLE` *not* defined | UWP/AppContainer app | Microsoft Store |

- The **shared C# logic** lives in `src/dotNet/` and is compiled by *both* flavors. Code paths diverge via `#if PORTABLE` / `#else` blocks (e.g. settings storage, the options UI, `Main()`).
- Build output goes to `src/../build/` (outside the source tree); `bin/`, `obj/`, `packages/` are gitignored.
- Dependencies (NAudio for sound, Newtonsoft.Json) are restored via NuGet (`packages.config`) and, for the portable build, **embedded into the EXE** as resources — see `EmbeddedAssembly.cs` and the `EmbeddedAssembly.Load(...)` calls in `Program.Main()`.

Other solutions: `Tools/PetEditor.sln` and `Tools/PetTester.sln` are independent WinForms helper apps for authoring/testing pets; `src/DesktopPet.shfbproj` is a Sandcastle doc build that produces `Documentation.chm`.

## Runtime architecture (`src/dotNet/`)

The big picture — how a pet comes alive:

1. **`Program.cs`** — entry point. Parses args (`localxml=`, `webxml=`, `install=`), enforces a max of **2 instances** via named mutexes, loads embedded assemblies, then creates `ProcessIcon` (tray icon) and `StartUp`.
2. **`StartUp.cs`** — the orchestrator/owner. Holds the `FormPet[]` array (capped at `MAX_SHEEPS = 16`), the `Xml` parser, and the `Animations` store. Spawns pets on a timer, handles add/kill/sync of all pets, and reloads everything when the XML or settings file changes on disk. `Program.Mainthread` is the global handle to this instance.
3. **`Xml.cs`** — reads and validates `animations.xml` (against `Resources/animations.xsd`), decodes the base64 sprite sheet and icon, and exposes parsed sprites/dimensions. Critically, it **parses dynamic value expressions** — XML attribute values can be arithmetic strings using variables like `screenW/screenH`, `areaW/areaH`, `imageW/imageH`, `imageX/imageY`, `random`, `randS`. These are evaluated at runtime via `DataColumn.Expression` (see `ParseValue`).
4. **`Animations.cs`** — typed model of the animation graph: `TAnimation` (sequence of frames), `TMovement` (per-step X/Y/interval/opacity), and `TNextAnimation` (what plays next). The "next" link has three triggers — **end of sequence, gravity detected, border detected** — optionally gated by a `TOnly` flag (taskbar / window / etc.) and a probability. If no valid next exists, the pet re-spawns.
5. **`FormPet.cs`** — one borderless top-most `Form` *per pet*. This is the largest/most complex file: it runs the animation timer, moves the window, uses Win32 interop (`NativeMethods`) to detect other windows/taskbar/fullscreen for "walk on windows" behavior, handles mouse dragging, child sprites (`spawn`/`child`), flipping, multi-monitor placement, and the spawn/kill lifecycle.
6. **`ProcessIcon.cs` + `ContextMenus.cs`** — the system-tray icon and its right-click menu (add pet, options, about, load other pets, exit). The menu is the only UI for interacting with the *app* (vs. the pet).
7. **`FormDebug.cs`** — a diagnostics window shown only when the app is launched with **Shift held down**; `StartUp.AddDebugInfo(...)` logs to it.

### Settings & data storage (the main `#if PORTABLE` fork)

- **Portable:** `src/Portable/LocalData.cs` reads/writes a `DesktopPet.config` (App.config-style) file; options UI is the WinForms `src/Portable/Form*.cs` (`FormOptions`, `FormHelp`, `Install`, `AboutBox`).
- **Store/UWP:** `src/LocalData/` (`LocalData.csproj`, `AnimationXML.cs`) stores data in the UWP `ApplicationData.LocalFolder`; options UI is the XAML pages in `src/AppWins/` (`MainPage`, `AppOptionsPage`, `PetSelectionPage`, etc.).
- Both expose the same `MyData` API (`GetScale`, `GetVolume`, `GetAutoStartPets`, `SetXml`, `LoadXML`, `ListenOnXMLChanged`, …) so `dotNet/` code is storage-agnostic. `LocalData/AnimationXML.cs` defines the `XmlData.RootNode` serialization model used to deserialize the pet XML.

When editing shared `dotNet/` code, **check both branches of any `#if PORTABLE` block** — a change that only compiles under one constant will silently break the other flavor.

## Pet definition format (`Pets/`)

Each pet is a folder (e.g. `Pets/esheep64/`) containing `animations.xml`, `icon.png`, and a `README.md`. The XML (namespace `https://esheep.petrucci.ch/`, schema `Resources/animations.xsd`) holds:

- `<header>` — author, title, petname, version, info; the **icon and full sprite sheet are embedded as base64** inside the XML (`<image>` / `<icon>`), so files are large.
- `<animations>` — many `<animation id=...>` blocks, each with `<start>`/`<end>` positions, per-frame `<sequence>` of `<x>/<y>/<interval>/<opacity>`, and `<next>` links.
- `<spawns>` and `<childs>` — entry behaviors and attached/child sprites.

`Pets/pets.json` is the catalog index of available pets used by the web/editor. Values throughout the XML may be the dynamic expressions parsed by `Xml.ParseValue` (see above) rather than plain integers.

## Website & docs (not application code)

- Root Jekyll site (`_config.yml`, `_layouts/`, `_includes/`, `_posts/`, `index.html`, `Pets/*.html`) is published to GitHub Pages (`https://adrianotiger.github.io/desktopPet/`). `_posts/` are blog/changelog entries; `Pets/` doubles as both pet data and per-pet web pages (note the `layout: pet` default in `_config.yml`).
- `docs/` is the generated CHM-equivalent HTML help; `Documentation.chm` and the `.docx` manual are prebuilt artifacts — regenerate rather than hand-edit.
- `Changelog.md` / `Changelog.txt` track released versions.

## Conventions

- Code is heavily XML-doc-commented (`/// <summary>`); the comments feed the Sandcastle help build, so keep them accurate when changing public members.
- Indentation in `dotNet/` mixes tabs and spaces (often summary tags indented oddly); match the surrounding style of the file you edit rather than reformatting.
- The web-embeddable JavaScript port of eSheep is a **separate repo** (`Adrianotiger/web-esheep`), not in this tree.
