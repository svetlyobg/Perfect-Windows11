# Perfect-Windows11

![License](https://img.shields.io/github/license/svetlyobg/Perfect-Windows11)
![GitHub repo size](https://img.shields.io/github/repo-size/svetlyobg/Perfect-Windows11)
![GitHub top language](https://img.shields.io/github/languages/top/svetlyobg/Perfect-Windows11)
![GitHub language count](https://img.shields.io/github/languages/count/svetlyobg/Perfect-Windows11)
![GitHub pull requests](https://img.shields.io/github/issues-pr/svetlyobg/Perfect-Windows11)
![GitHub issues](https://img.shields.io/github/issues/svetlyobg/Perfect-Windows11)
![Twitter Follow](https://img.shields.io/twitter/follow/svkosev?style=social)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2)](https://www.linkedin.com/in/svetlozar-kosev-m-sc-it-278058144/)

[Български](#български) · [English](#english)

---

## Български

Колекция от практични настройки на регистъра (Registry tweaks) и съвети за персонализиране на Windows 11.

> [!WARNING]
> **Направете резервно копие (backup) на Windows Registry преди да извършвате каквито и да е промени.** След прилагане на промените може да е необходимо рестартиране на Windows Explorer или на компютъра.

### Изисквания

- Windows 11
- Команден прозорец с администраторски права (**Run as Administrator**) за командите, които променят `HKEY_CLASSES_ROOT` и `HKEY_LOCAL_MACHINE`

### Връщане на Windows Photo Viewer

Запазете следното съдържание като `.reg` файл и го стартирайте:

```reg
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\SOFTWARE\Classes\.bmp]
@="PhotoViewer.FileAssoc.Tiff"

[HKEY_CURRENT_USER\SOFTWARE\Classes\.gif]
@="PhotoViewer.FileAssoc.Tiff"

[HKEY_CURRENT_USER\SOFTWARE\Classes\.ico]
@="PhotoViewer.FileAssoc.Tiff"

[HKEY_CURRENT_USER\SOFTWARE\Classes\.jpeg]
@="PhotoViewer.FileAssoc.Tiff"

[HKEY_CURRENT_USER\SOFTWARE\Classes\.jpg]
@="PhotoViewer.FileAssoc.Tiff"

[HKEY_CURRENT_USER\SOFTWARE\Classes\.png]
@="PhotoViewer.FileAssoc.Tiff"

[HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.gif\OpenWithProgids]
"PhotoViewer.FileAssoc.Tiff"=hex(0):

[HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.ico\OpenWithProgids]
"PhotoViewer.FileAssoc.Tiff"=hex(0):

[HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.jpeg\OpenWithProgids]
"PhotoViewer.FileAssoc.Tiff"=hex(0):

[HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.bmp\OpenWithProgids]
"PhotoViewer.FileAssoc.Tiff"=hex(0):

[HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.jpg\OpenWithProgids]
"PhotoViewer.FileAssoc.Tiff"=hex(0):

[HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.png\OpenWithProgids]
"PhotoViewer.FileAssoc.Tiff"=hex(0):
```

Източник: [Britec's Website](https://briteccomputers.co.uk/posts/5-best-registry-hacks-for-windows-11-2/)

### Добавяне на програма в контекстното меню

Изпълнете в Command Prompt като администратор (пример с Notepad):

```cmd
reg add "HKEY_CLASSES_ROOT\Directory\Background\shell\Notepad" /ve /d "Open with Notepad" /f
reg add "HKEY_CLASSES_ROOT\Directory\Background\shell\Notepad\command" /ve /d "C:\Windows\notepad.exe" /f
```

### Изключване на Bing търсенето в менюто Start

```cmd
reg add "HKEY_CURRENT_USER\Software\Policies\Microsoft\Windows\Explorer" /v DisableSearchBoxSuggestions /t REG_DWORD /d 1 /f
```

### Връщане на старото контекстно меню

```cmd
reg add "HKEY_CURRENT_USER\SOFTWARE\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32" /ve /d "" /f
```

### Спиране на автоматичните актуализации в Windows 11

> [!CAUTION]
> Спирането на автоматичните актуализации може да остави системата без важни корекции за сигурност. Проверявайте и инсталирайте актуализациите ръчно.

Изпълнете в Command Prompt като администратор:

```cmd
reg add "HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate" /f
reg add "HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU" /f
reg add "HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU" /v NoAutoUpdate /t REG_DWORD /d 1 /f
```

### Лиценз

Този проект е лицензиран под [MIT License](LICENSE).

---

## English

A collection of practical Windows 11 registry tweaks and tips for customizing the operating system.

> [!WARNING]
> **Make sure to back up your Windows Registry before making any changes.** Restarting Windows Explorer or your computer may be required for changes to take effect.

### Requirements

- Windows 11
- Elevated Command Prompt (**Run as Administrator**) for commands modifying `HKEY_CLASSES_ROOT` and `HKEY_LOCAL_MACHINE`

### Bring Back Windows Photo Viewer

Save the following as a `.reg` file and run it:

```reg
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\SOFTWARE\Classes\.bmp]
@="PhotoViewer.FileAssoc.Tiff"

[HKEY_CURRENT_USER\SOFTWARE\Classes\.gif]
@="PhotoViewer.FileAssoc.Tiff"

[HKEY_CURRENT_USER\SOFTWARE\Classes\.ico]
@="PhotoViewer.FileAssoc.Tiff"

[HKEY_CURRENT_USER\SOFTWARE\Classes\.jpeg]
@="PhotoViewer.FileAssoc.Tiff"

[HKEY_CURRENT_USER\SOFTWARE\Classes\.jpg]
@="PhotoViewer.FileAssoc.Tiff"

[HKEY_CURRENT_USER\SOFTWARE\Classes\.png]
@="PhotoViewer.FileAssoc.Tiff"

[HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.gif\OpenWithProgids]
"PhotoViewer.FileAssoc.Tiff"=hex(0):

[HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.ico\OpenWithProgids]
"PhotoViewer.FileAssoc.Tiff"=hex(0):

[HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.jpeg\OpenWithProgids]
"PhotoViewer.FileAssoc.Tiff"=hex(0):

[HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.bmp\OpenWithProgids]
"PhotoViewer.FileAssoc.Tiff"=hex(0):

[HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.jpg\OpenWithProgids]
"PhotoViewer.FileAssoc.Tiff"=hex(0):

[HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.png\OpenWithProgids]
"PhotoViewer.FileAssoc.Tiff"=hex(0):
```

Source: [Britec's Website](https://briteccomputers.co.uk/posts/5-best-registry-hacks-for-windows-11-2/)

### Add a Program to the Context Menu

Run in an elevated Command Prompt (Notepad example):

```cmd
reg add "HKEY_CLASSES_ROOT\Directory\Background\shell\Notepad" /ve /d "Open with Notepad" /f
reg add "HKEY_CLASSES_ROOT\Directory\Background\shell\Notepad\command" /ve /d "C:\Windows\notepad.exe" /f
```

### Disable Bing Search from the Start Menu

```cmd
reg add "HKEY_CURRENT_USER\Software\Policies\Microsoft\Windows\Explorer" /v DisableSearchBoxSuggestions /t REG_DWORD /d 1 /f
```

### Bring the Old Context Menu Back

```cmd
reg add "HKEY_CURRENT_USER\SOFTWARE\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32" /ve /d "" /f
```

### Stop Automatic Updates on Windows 11

> [!CAUTION]
> Disabling automatic updates can leave your system without important security patches. Check for and install updates manually.

Run in an elevated Command Prompt:

```cmd
reg add "HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate" /f
reg add "HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU" /f
reg add "HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU" /v NoAutoUpdate /t REG_DWORD /d 1 /f
```

### License

This project is licensed under the [MIT License](LICENSE).
