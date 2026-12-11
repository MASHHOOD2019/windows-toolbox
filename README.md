# Windows Toolbox

A free, open-source Windows utility in one Python file.

One menu for the jobs every Windows user needs sooner or later:
see system info, clean junk files, remove preinstalled bloatware,
manage startup apps, and install essential free software. Nothing
is deleted, removed, or changed without showing you exactly what
will happen and asking first.

## Screenshots

![Windows Toolbox system information on Linux](screenshots/windows-toolbox/windows-toolbox-system-info.png)

![Windows Toolbox Windows-only options on Linux](screenshots/windows-toolbox/windows-toolbox-windows-gate.png)

Both images are real terminal output from running `toolbox.py`
on this Linux VM on 11 Dec 2026. Option 1, system information,
works and reports the real machine: Linux, 6.5 GB used / 7.8 GB
total RAM, 7.5 GB free disk. Options 2 to 5 each print that they
need Windows 10/11 and change nothing. The tool does not crash
on Linux; it gates cleanly and exits with code 0.

## What is real, and what is not

Real: the whole tool is one file, `toolbox.py`, version 1.0.0
in the code, Python 3.10 or newer, with no third-party packages.
System information reads the OS, computer name, CPU, RAM, uptime,
and free disk space. Disk cleanup deletes files inside the temp
folders only, and only after you say yes. The debloat list covers
8 named preinstalled third-party apps, and only the ones you pick
are removed. Disabled startup apps are backed up in the registry
so they can be restored. The installer uses winget, and only
installs the apps you pick from its list of 8.

Not real: there is no graphical interface, only the text menu.
There is no restore point before changes; that is listed in the
repo's roadmap, not in the code. Cleanup does not touch browser
caches or update leftovers; those are also roadmap items, not
current behaviour. The tool does not scan the whole disk for
junk, and it does not remove system apps or Microsoft apps; the
debloat list deliberately leaves those out. No speed or
space-saving numbers are claimed here, because none were
measured.

## Menu

| Choice | What it does |
|---|---|
| 1. System information | OS, computer name, CPU, RAM used / total, uptime, free space per drive |
| 2. Disk cleanup | Deletes files inside the temp folders, then offers to empty the Recycle Bin |
| 3. Remove bloatware | Scans for listed preinstalled apps, removes only the ones you pick |
| 4. Startup apps | Lists startup apps, disables one with a backup, or restores a backed-up one |
| 5. Install essential apps | Installs picked apps with winget |
| 0. Exit | Closes the tool |

## How it works

`toolbox.py` is plain Python using only the standard library:
`ctypes`, `os`, `platform`, `shutil`, `subprocess`, and `sys`.
`IS_WINDOWS` is true only when `sys.platform == "win32"`, and
`require_windows()` prints "needs Windows 10/11" and returns
early for the cleanup, debloat, startup, and installer actions
on any other system.

- System information: on Windows, RAM comes from
  `GlobalMemoryStatusEx` through `ctypes` and uptime from
  `GetTickCount64`. On other systems the same two values come
  from `/proc/meminfo` and `/proc/uptime`. Drives come from
  `shutil.disk_usage`. Sizes are printed with `format_bytes`,
  which steps through B, KB, MB, GB, TB.
- Disk cleanup: the targets are the folder in the `TEMP`
  environment variable and `C:\Windows\Temp` (from `SystemRoot`).
  It prints each folder and its size first, asks "Delete these
  temp files?", and only then deletes the files inside them with
  `clean_folder`, which walks each folder and removes files; it
  never deletes the folders themselves. Emptying the Recycle Bin
  is a second, separate question, done with PowerShell
  `Clear-RecycleBin -Force`.
- Remove bloatware: the list in the code is 8 patterns with plain
  labels: `*CandyCrush*`, `*Disney*`, `*Netflix*`,
  `*SpotifyAB.SpotifyMusic*`, `*TikTok*`, `*Instagram*`,
  `*Facebook*`, `*Pinterest*`. It finds installed matches with
  PowerShell `Get-AppxPackage <pattern>`, shows the numbered
  list, and removes only the numbers you type, with
  `Remove-AppxPackage`, after a second confirmation. Typing 0,
  an empty choice, or an invalid number removes nothing.
- Startup apps: entries are read from the Windows Run keys,
  `HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Run`
  and the same path under `HKEY_LOCAL_MACHINE`, using `winreg`.
  Disabling deletes the value from its Run key, but first saves
  the name and command under
  `HKEY_CURRENT_USER\SOFTWARE\WindowsToolbox\Backup`. Restoring
  writes the backed-up value back into the current-user Run key.
  The code only reads and writes these two Run keys and the one
  backup key.
- Install essential apps: the list in the code is 8 apps with
  their winget ids: Google Chrome (`Google.Chrome`), Brave
  Browser (`Brave.Brave`), Visual Studio Code
  (`Microsoft.VisualStudioCode`), VLC media player
  (`VideoLAN.VLC`), 7-Zip (`7zip.7zip`), Notepad++
  (`Notepad++.Notepad++`), Git (`Git.Git`), Discord
  (`Discord.Discord`). If `winget` is not found, it says so and
  tells you to install App Installer from the Microsoft Store.
  Each install runs `winget install --id <id> -e
  --accept-source-agreements --accept-package-agreements` and
  reports done or failed with winget's exit code.

Every destructive step asks twice in plain words: once by picking
a number, once with a `y/n` confirmation. Answering anything
other than `y` cancels it.

## How to run

These steps were run on this Linux VM on 11 Dec 2026: the
menu opens, option 1 prints real system information, and
options 2 to 5 each print that they need Windows 10/11. The
tool exits with code 0.

```bash
python toolbox.py
```

On Windows 11, if `python` opens the Microsoft Store instead,
the repo's README says to try `py toolbox.py` first. If that
also fails, install Python from python.org and tick "Add
python.exe to PATH" during setup. If Python is installed but
`python` still opens the Store, turn off the `python.exe` and
`python3.exe` app execution aliases in Settings > Apps >
Advanced app settings > App execution aliases.

Pick a number from the menu. Every destructive action asks for
confirmation first.

## Requirements

- Windows 10 or 11 (options 2 to 5; option 1 also works elsewhere)
- Python 3.10 or newer
- No third-party packages needed
- winget, for option 5 only (App Installer from the Microsoft Store)
- Some actions, such as removing apps and emptying the Recycle
  Bin, may ask for administrator approval

## License

MIT. This tool is not affiliated with Microsoft.
