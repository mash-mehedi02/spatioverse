# SPATIOVERSE - BUILD & PUBLISH GUIDE
## Desktop Application Build & Online Distribution

---

## 📦 STEP 1: BUILD RELEASE VERSION

### **A. Clean Build**
```powershell
cd C:\dev\Celestia
Remove-Item -Path "build" -Recurse -Force -ErrorAction SilentlyContinue
New-Item -Path "build" -ItemType Directory | Out-Null
cd build

# Configure CMake
cmake .. -G "Visual Studio 17 2022" `
    -DCMAKE_TOOLCHAIN_FILE="C:\dev\vcpkg\scripts\buildsystems\vcpkg.cmake" `
    -DENABLE_QT6=ON `
    -DENABLE_WIN=OFF `
    -DCMAKE_BUILD_TYPE=Release `
    -A x64

# Build Release
cmake --build . --config Release -j 8
```

### **B. Verify Executable**
```powershell
# Executable location
$exePath = "C:\dev\Celestia\build\src\celestia\qt6\Release\spatioverse-qt6.exe"
Test-Path $exePath
```

---

## 📁 STEP 2: CREATE DISTRIBUTABLE PACKAGE

### **A. Create Package Directory**
```powershell
$packageDir = "C:\dev\SpatioVerse_Release_v3.0"
New-Item -ItemType Directory -Path $packageDir -Force | Out-Null

# Create subdirectories
New-Item -ItemType Directory -Path "$packageDir\bin" -Force | Out-Null
New-Item -ItemType Directory -Path "$packageDir\data" -Force | Out-Null
New-Item -ItemType Directory -Path "$packageDir\textures" -Force | Out-Null
New-Item -ItemType Directory -Path "$packageDir\models" -Force | Out-Null
```

### **B. Copy Executable & DLLs**

**Script:** `CREATE_PACKAGE.ps1`
```powershell
# Copy executable
Copy-Item "C:\dev\Celestia\build\src\celestia\qt6\Release\spatioverse-qt6.exe" `
    -Destination "$packageDir\bin\SpatioVerse.exe"

# Copy Qt6 DLLs (from vcpkg)
$qtDlls = @(
    "Qt6Core.dll",
    "Qt6Gui.dll",
    "Qt6Widgets.dll",
    "Qt6OpenGL.dll",
    "Qt6OpenGLWidgets.dll"
)

$vcpkgQtPath = "C:\dev\vcpkg\installed\x64-windows\bin"
foreach ($dll in $qtDlls) {
    if (Test-Path "$vcpkgQtPath\$dll") {
        Copy-Item "$vcpkgQtPath\$dll" -Destination "$packageDir\bin\"
    }
}

# Copy Qt6 plugins
$qtPlugins = @(
    "platforms\qwindows.dll",
    "styles\qwindowsvistastyle.dll"
)

$vcpkgPluginsPath = "C:\dev\vcpkg\installed\x64-windows\plugins"
foreach ($plugin in $qtPlugins) {
    $destDir = "$packageDir\bin\" + (Split-Path $plugin -Parent)
    New-Item -ItemType Directory -Path $destDir -Force | Out-Null
    Copy-Item "$vcpkgPluginsPath\$plugin" -Destination "$destDir\"
}

# Copy other dependencies
$otherDlls = @(
    "celestia.dll",  # If built as DLL
    "msvcp140.dll",
    "vcruntime140.dll",
    "vcruntime140_1.dll"
)

# Find and copy from build directory
Get-ChildItem "C:\dev\Celestia\build\src\celestia\qt6\Release\*.dll" | 
    ForEach-Object { Copy-Item $_.FullName -Destination "$packageDir\bin\" }
```

### **C. Copy Data Files**
```powershell
# Copy all data files
Copy-Item "C:\dev\SpatioVerseRuntime\data\*" `
    -Destination "$packageDir\data\" -Recurse -Force

# Copy textures
Copy-Item "C:\dev\SpatioVerseRuntime\textures\*" `
    -Destination "$packageDir\textures\" -Recurse -Force

# Copy models (if any)
if (Test-Path "C:\dev\SpatioVerseRuntime\models") {
    Copy-Item "C:\dev\SpatioVerseRuntime\models\*" `
        -Destination "$packageDir\models\" -Recurse -Force
}

# Copy shaders
if (Test-Path "C:\dev\SpatioVerseRuntime\shaders") {
    Copy-Item "C:\dev\SpatioVerseRuntime\shaders\*" `
        -Destination "$packageDir\shaders\" -Recurse -Force
}
```

### **D. Create README & License**
```powershell
# Create README.txt
@"
SPATIOVERSE v3.0
================

A real-time 3D space simulation application.

INSTALLATION:
1. Extract all files to a folder (e.g., C:\Program Files\SpatioVerse)
2. Run bin\SpatioVerse.exe

SYSTEM REQUIREMENTS:
- Windows 10/11 (64-bit)
- OpenGL 2.1 compatible graphics card
- 2GB RAM minimum
- 500MB free disk space

CONTROLS:
- Click planets to select
- G = Go to selected object
- H = Return to Sun
- Mouse drag = Rotate view
- Scroll = Zoom

For more information, visit: [Your Website/GitHub]

Copyright 2025, Mehedi Hasan
"@ | Out-File -FilePath "$packageDir\README.txt" -Encoding UTF8

# Copy license (if you have one)
# Copy-Item "LICENSE.txt" -Destination "$packageDir\"
```

---

## 🔧 STEP 3: CREATE INSTALLER (OPTIONAL)

### **Option A: Using Inno Setup (Recommended)**

**Download:** https://jrsoftware.org/isdl.php

**Script:** `installer.iss`
```iss
[Setup]
AppName=SpatioVerse
AppVersion=3.0
AppPublisher=Mehedi Hasan
AppPublisherURL=https://yourwebsite.com
DefaultDirName={pf}\SpatioVerse
DefaultGroupName=SpatioVerse
OutputDir=installer
OutputBaseFilename=SpatioVerse_Setup_v3.0
Compression=lzma2
SolidCompression=yes
ArchitecturesAllowed=x64
ArchitecturesInstallIn64BitMode=x64

[Files]
Source: "C:\dev\SpatioVerse_Release_v3.0\*"; DestDir: "{app}"; Flags: ignoreversion recursesubdirs

[Icons]
Name: "{group}\SpatioVerse"; Filename: "{app}\bin\SpatioVerse.exe"
Name: "{commondesktop}\SpatioVerse"; Filename: "{app}\bin\SpatioVerse.exe"

[Run]
Filename: "{app}\bin\SpatioVerse.exe"; Description: "Launch SpatioVerse"; Flags: nowait postinstall skipifsilent
```

**Build Installer:**
```powershell
# Install Inno Setup, then:
& "C:\Program Files (x86)\Inno Setup 6\ISCC.exe" installer.iss
```

### **Option B: Using NSIS (Alternative)**

**Download:** https://nsis.sourceforge.io/

**Script:** `installer.nsi`
```nsis
!define APPNAME "SpatioVerse"
!define VERSION "3.0.0"
!define COMPANYNAME "Mehedi Hasan"
!define DESCRIPTION "3D Space Simulation"

InstallDir "$PROGRAMFILES64\${APPNAME}"
RequestExecutionLevel admin

Page directory
Page instfiles

Section "Install"
    SetOutPath "$INSTDIR"
    File /r "C:\dev\SpatioVerse_Release_v3.0\*"
    
    CreateShortcut "$DESKTOP\${APPNAME}.lnk" "$INSTDIR\bin\SpatioVerse.exe"
    CreateShortcut "$SMPROGRAMS\${APPNAME}.lnk" "$INSTDIR\bin\SpatioVerse.exe"
SectionEnd
```

---

## 🌐 STEP 4: PUBLISH ONLINE

### **Option A: GitHub Releases (Free, Recommended)**

**Steps:**
1. **Create GitHub Repository:**
   ```bash
   cd C:\dev
   git init
   git add .
   git commit -m "Initial release v3.0"
   git remote add origin https://github.com/yourusername/spatioverse.git
   git push -u origin main
   ```

2. **Create Release:**
   - Go to GitHub repo → Releases → "Draft a new release"
   - Tag: `v3.0.0`
   - Title: `SpatioVerse v3.0.0`
   - Description: Release notes
   - Upload: `SpatioVerse_Setup_v3.0.exe` (installer)
   - Upload: `SpatioVerse_v3.0.zip` (portable version)

3. **Download Link:**
   ```
   https://github.com/yourusername/spatioverse/releases/download/v3.0.0/SpatioVerse_Setup_v3.0.exe
   ```

### **Option B: Personal Website**

**Upload Files:**
- Upload installer to your website
- Create download page
- Add screenshots, description

**Example Structure:**
```
yourwebsite.com/
  └── downloads/
      └── spatioverse/
          ├── SpatioVerse_Setup_v3.0.exe
          ├── SpatioVerse_v3.0.zip
          └── README.txt
```

### **Option C: File Sharing Services**

**Free Options:**
- **Google Drive** - Share public link
- **Dropbox** - Share public link
- **OneDrive** - Share public link
- **MediaFire** - Direct download links

**Steps:**
1. Upload installer to service
2. Get public/share link
3. Share link on social media/website

### **Option D: Software Distribution Platforms**

**Free Platforms:**
- **SourceForge** - https://sourceforge.net/
- **Fosshub** - https://www.fosshub.com/
- **Softpedia** - https://www.softpedia.com/

**Steps:**
1. Create account
2. Submit your application
3. Wait for approval
4. Get download page

---

## 📋 STEP 5: CREATE PORTABLE VERSION

**For users who don't want installer:**

```powershell
# Create ZIP package
$zipPath = "C:\dev\SpatioVerse_v3.0_Portable.zip"
Compress-Archive -Path "$packageDir\*" -DestinationPath $zipPath -Force

# Users can extract and run directly
```

**Portable Version Benefits:**
- No installation needed
- Can run from USB drive
- No admin rights required

---

## ⚖️ STEP 6: LICENSE CONSIDERATIONS

### **Important:**
SpatioVerse is based on **Celestia** which uses **GPL v2 license**.

**Requirements:**
1. **Must include GPL license** in distribution
2. **Must provide source code** (or link to it)
3. **Cannot change license** to proprietary

**What to Include:**
```
LICENSE.txt (GPL v2)
COPYING (GPL v2 text)
README.txt (with license info)
```

**Example README License Section:**
```
LICENSE:
-------
SpatioVerse is based on Celestia, which is licensed under the 
GNU General Public License v2.

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation.

For full license text, see LICENSE.txt file.

Source code available at: https://github.com/yourusername/spatioverse
```

---

## 🎯 STEP 7: AUTOMATION SCRIPT

**Complete Package Creation Script:** `BUILD_PACKAGE.ps1`

```powershell
# Build Package Script
param(
    [string]$Version = "3.0.0"
)

Write-Host "Building SpatioVerse Package v$Version" -ForegroundColor Cyan

$packageDir = "C:\dev\SpatioVerse_Release_v$Version"
$buildDir = "C:\dev\Celestia\build\src\celestia\qt6\Release"

# 1. Clean and create package directory
Remove-Item -Path $packageDir -Recurse -Force -ErrorAction SilentlyContinue
New-Item -ItemType Directory -Path "$packageDir\bin" -Force | Out-Null
New-Item -ItemType Directory -Path "$packageDir\data" -Force | Out-Null

# 2. Copy executable
Write-Host "Copying executable..." -ForegroundColor Yellow
Copy-Item "$buildDir\spatioverse-qt6.exe" -Destination "$packageDir\bin\SpatioVerse.exe"

# 3. Copy DLLs
Write-Host "Copying DLLs..." -ForegroundColor Yellow
Get-ChildItem "$buildDir\*.dll" | ForEach-Object {
    Copy-Item $_.FullName -Destination "$packageDir\bin\"
}

# 4. Copy Qt plugins
Write-Host "Copying Qt plugins..." -ForegroundColor Yellow
$qtPluginsPath = "C:\dev\vcpkg\installed\x64-windows\plugins"
if (Test-Path $qtPluginsPath) {
    Copy-Item "$qtPluginsPath\*" -Destination "$packageDir\bin\" -Recurse -Force
}

# 5. Copy data files
Write-Host "Copying data files..." -ForegroundColor Yellow
Copy-Item "C:\dev\SpatioVerseRuntime\data\*" -Destination "$packageDir\data\" -Recurse -Force

# 6. Create README
Write-Host "Creating README..." -ForegroundColor Yellow
@"
SPATIOVERSE v$Version
====================

Installation: Extract and run bin\SpatioVerse.exe

System Requirements: Windows 10/11 (64-bit), OpenGL 2.1

Copyright 2025, Mehedi Hasan
"@ | Out-File -FilePath "$packageDir\README.txt" -Encoding UTF8

# 7. Create ZIP
Write-Host "Creating ZIP package..." -ForegroundColor Yellow
$zipPath = "C:\dev\SpatioVerse_v${Version}_Portable.zip"
Compress-Archive -Path "$packageDir\*" -DestinationPath $zipPath -Force

Write-Host "Package created: $zipPath" -ForegroundColor Green
Write-Host "Package directory: $packageDir" -ForegroundColor Green
```

**Run:**
```powershell
.\BUILD_PACKAGE.ps1 -Version "3.0.0"
```

---

## 📊 STEP 8: TESTING BEFORE PUBLISH

### **Checklist:**
- [ ] Executable runs on clean Windows machine
- [ ] All DLLs are included
- [ ] Data files load correctly
- [ ] Textures display properly
- [ ] No missing dependencies
- [ ] README is clear
- [ ] License files included

### **Test on Clean Machine:**
1. Use **Windows Sandbox** (Windows 10/11 Pro)
2. Or use **Virtual Machine**
3. Install fresh Windows
4. Copy package and test

---

## 🚀 QUICK START SUMMARY

**For Quick Publishing:**

1. **Build Release:**
   ```powershell
   cd C:\dev\Celestia\build
   cmake --build . --config Release -j 8
   ```

2. **Create Package:**
   ```powershell
   .\BUILD_PACKAGE.ps1 -Version "3.0.0"
   ```

3. **Upload to GitHub:**
   - Create release
   - Upload ZIP file
   - Share link

**That's it!** Your application is now published! 🎉

---

## 📝 NOTES

- **File Size:** Expect 50-200MB (with textures)
- **Dependencies:** Bundle all Qt DLLs
- **License:** Must include GPL v2
- **Updates:** Use version numbers (v3.0.0, v3.0.1, etc.)

---

**Good luck with publishing! 🌟**

