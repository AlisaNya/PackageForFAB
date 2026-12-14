<p align="right"><a href="README.ru.md"><kbd>🌐 Русский</kbd></a></p>

# PackageForFab

A small Windows script that packs an Unreal Engine plugin into ready-to-upload ZIP archives for [Fab](https://www.fab.com/), one archive per engine version.

You develop the plugin with a plain `.uplugin` (no platform lists, no pinned engine version, no marketplace extras). The script produces clean copies with everything Fab expects, without touching your working files.

> Copyright 2026 UnrealEssence. All Rights Reserved.

---

## What it does

For every engine version you enter, the script:

1. **Builds a clean staging copy** of the plugin in a temporary folder. Only an allow-list of folders and files is copied; build output (`Binaries`, `Intermediate`, `Saved`), `.git`, `.vs`, `.idea` and the script itself themselves are left out.
2. **Generates `Config/FilterPlugin.ini`.** Every file or folder outside the standard plugin structure (for example `README.md`, `Docs/`) is listed in it. `Config/` is created if it does not exist. If there is nothing outside the standard structure, no file is created.
3. **Patches the `.uplugin` in the copy** (your original is never modified):
   - `EngineVersion` → `<major>.<minor>.0`
   - `VersionName` → the SemVer you entered
   - `Version` → an integer computed from SemVer (`MAJOR*10000 + MINOR*100 + PATCH`)
   - `SupportedTargetPlatforms` → `["Win64"]`
   - `PlatformAllowList` of every module → `["Win64"]`
4. **Writes a ZIP next to the plugin folder** named:

```
<EngineVersion>_<PluginName>_<SemVer>.zip
e.g. 5.7_MyPlugin_2.0.0.zip
```

Inside the ZIP the files lie in a `<PluginName>/` folder, with forward slashes in entry paths.

## Requirements

- Windows with PowerShell 5.1 or newer (built into Windows 10/11).
- Nothing else to install. The script does **not** need Unreal Engine.

## Installation

Copy one file, `PackageForFab.bat`, into the **root of your plugin**, next to the `.uplugin`. The PowerShell code is embedded in it:

```
MyPlugin/
├─ MyPlugin.uplugin
├─ PackageForFab.bat      <-- add (single file)
├─ Source/
├─ Content/
└─ ...
```

## Usage

1. Double-click `PackageForFab.bat`.
2. Enter engine versions, comma separated: `5.6,5.7,5.8`
3. Enter the plugin version in SemVer form (`MAJOR.MINOR.PATCH`). Press Enter to accept the default, which is `VersionName` from your `.uplugin` (or `1.0.0` if there is none).
4. The archives appear in the folder **above** the plugin folder. The console prints each created path and the contents of the generated `FilterPlugin.ini`.

Example session:

```
Plugin: MyPlugin
Engine versions, comma separated (e.g. 5.6,5.7,5.8): 5.6,5.7
Plugin version, SemVer [1.0.0]: 2.0.0
    FilterPlugin.ini: /README.md, /Docs/...
OK  D:\Plugins\5.6_MyPlugin_2.0.0.zip
    FilterPlugin.ini: /README.md, /Docs/...
OK  D:\Plugins\5.7_MyPlugin_2.0.0.zip
Done.
```

## What goes into the archive

| Included | Excluded |
|---|---|
| `*.uplugin` | `Binaries/`, `Intermediate/`, `Saved/` |
| `Config/`, `Content/`, `Resources/`, `Source/`, `Shaders/`, `Docs/` | `.git/`, `.vs/`, `.idea/` |
| `README*`, `LICENSE*`, `NOTICE*` | the script itself, any other root files |

Folders in the *Standard* set (`Config`, `Content`, `Resources`, `Source`, `Shaders`, `Binaries`, `Intermediate`) are not written to `FilterPlugin.ini`; everything else that ends up in the archive root is.

## Configuration

All settings are at the top of the PowerShell part of `PackageForFab.bat` (open it in a text editor):

| Variable | Purpose |
|---|---|
| `$IncludeFolders` | Root folders copied into the archive |
| `$IncludeFilePatterns` | Root file patterns copied into the archive |
| `$ExcludeDirNames` | Folder names skipped at any depth |
| `$StandardEntries` | Root entries NOT listed in `FilterPlugin.ini` |
| `$Platform` | Target platform written to the `.uplugin` (default `Win64`) |
| `$ZipRootFolderName` | `$true`: files inside a `<PluginName>/` folder; `$false`: files at the ZIP root |

If you add a new top-level folder to your plugin, add its name to `$IncludeFolders`, otherwise it will not be packed.

## Notes and limitations

- The script **packs sources only**. It does not compile the plugin and cannot tell you whether the code builds for a given engine version. Build the plugin with the target engine first (Build Plugin / `RunUAT BuildPlugin`).
- An existing `Config/FilterPlugin.ini` in your plugin is replaced by the generated one in the archive. Your source file is untouched.
- The `Version` integer scheme is this tool's own choice; change `$versionInt` in the script if you need another one.
- `ConvertTo-Json` may change indentation in the `.uplugin` inside the archive; the content stays the same.
- Please verify the first generated archive against Fab's current requirements (structure, `FilterPlugin.ini` format) before submitting.

## Troubleshooting

| Problem | What to do |
|---|---|
| Window closes immediately | Run `PackageForFab.bat` from a `cmd` console to see the error |
| "No .uplugin found" | The files must be in the plugin root next to the `.uplugin` |
| "Bad engine version" | Use the form `5.7`, not `5.7.0` |
| "is not valid SemVer" | Use `MAJOR.MINOR.PATCH`, e.g. `1.2.0` |
| Some folder is missing in the archive | Add it to `$IncludeFolders` |

## Copyright

for customization Copyright string - change this in PackageForFab.ps1 file : $CopyrightLine = '// Copyright 2026 YourSellerName. All Rights Reserved.'

## License

Choose and add a license file for your repository (for example MIT). Note that `LICENSE*` in the plugin root is packed into the archive.
