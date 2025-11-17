# SpatioVerse

<div align="center">

![SpatioVerse](https://img.shields.io/badge/SpatioVerse-v3.0.0-blue)
![License](https://img.shields.io/badge/License-GPL%20v2-green)
![Platform](https://img.shields.io/badge/Platform-Windows-lightgrey)

**A real-time 3D space simulation application**

[Download](#-download) • [Features](#-features) • [Screenshots](#-screenshots) • [Documentation](#-documentation)

</div>

---

## 🌌 About

SpatioVerse is a real-time 3D space simulation application that brings the universe to your desktop. Explore planets, moons, stars, and other celestial objects with accurate orbital mechanics and a beautiful NASA-style interface.

Based on the open-source [Celestia](https://celestiaproject.space/) project, SpatioVerse provides an enhanced user experience with modern UI improvements and real-time data visualization.

## ✨ Features

- **Real-time 3D Solar System Simulation**
  - Accurate orbital mechanics using Kepler's laws
  - Real-time planet and moon positions
  - Time acceleration (speed up time to see orbits)

- **Interactive Navigation**
  - Click any planet/moon to select
  - Go to any object instantly
  - Follow objects as they orbit
  - Smooth camera controls

- **Information Panel**
  - Real-time distance from observer
  - Current simulation time
  - Physical properties (mass, radius, orbital period)
  - Beautiful NASA-style interface

- **Search & Discovery**
  - Search for any celestial object
  - Auto-complete suggestions
  - Quick navigation to objects

- **Visual Features**
  - High-quality planet textures
  - Orbital path visualization
  - Atmospheric effects
  - Realistic lighting

## 📥 Download

### Latest Release: v3.0.0

**Portable Version (Recommended):**
- [Download ZIP](https://github.com/mash-mehedi02/spatioverse/releases/download/v3.0.0/SpatioVerse_v3.0.0_Portable.zip) (257 MB)
- Extract and run `bin\SpatioVerse.exe`
- No installation required!

## 🎮 Controls

| Action | Key/Button |
|--------|-----------|
| Select object | Click |
| Go to object | `G` |
| Return to Sun | `H` |
| Center selection | `C` |
| Follow object | `F` |
| Rotate view | Mouse drag |
| Zoom | Mouse scroll |
| Rotate camera | Arrow keys |

## 💻 System Requirements

- **OS:** Windows 10/11 (64-bit)
- **Graphics:** OpenGL 2.1 compatible graphics card
- **RAM:** 2GB minimum (4GB recommended)
- **Storage:** 500MB free disk space
- **Display:** 1280x720 minimum resolution

## 🚀 Quick Start

1. **Download** the latest release ZIP file
2. **Extract** to any folder (e.g., `C:\Program Files\SpatioVerse`)
3. **Run** `bin\SpatioVerse.exe`
4. **Explore!** Click on planets, use `G` to go to them, `H` to return to Sun

## 📸 Screenshots

*Screenshots coming soon!*

## 🛠️ Building from Source

### Prerequisites

- Visual Studio 2022 (with C++ desktop development)
- CMake 3.19 or later
- vcpkg (for dependency management)
- Qt6

### Build Steps

```powershell
# 1. Clone repository
git clone https://github.com/mash-mehedi02/spatioverse.git
cd spatioverse

# 2. Install dependencies via vcpkg
vcpkg install qt6 eigen3 --triplet x64-windows

# 3. Configure CMake
cd Celestia
mkdir build
cd build
cmake .. -G "Visual Studio 17 2022" `
    -DCMAKE_TOOLCHAIN_FILE="path/to/vcpkg/scripts/buildsystems/vcpkg.cmake" `
    -DENABLE_QT6=ON `
    -DENABLE_WIN=OFF `
    -A x64

# 4. Build
cmake --build . --config Release -j 8
```

See [BUILD_AND_PUBLISH_GUIDE.md](BUILD_AND_PUBLISH_GUIDE.md) for detailed instructions.

## 📚 Documentation

- [Interview Guide](SPATIOVERSE_INTERVIEW_GUIDE.md) - Technical details about orbital mechanics
- [Build Guide](BUILD_AND_PUBLISH_GUIDE.md) - How to build and publish
- [Release Notes](RELEASE_NOTES.md) - Version history and changelog

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

SpatioVerse is licensed under the **GNU General Public License v2 (GPL v2)**.

This program is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation.

See [LICENSE.txt](LICENSE.txt) for the full license text.

## 🙏 Credits

**Developed by:** [Mehedi Hasan](https://github.com/mash-mehedi02)

- **Email:** mehedihasan110577@gmail.com
- **Website:** https://mehedi-hasans.netlify.app/
- **GitHub:** https://github.com/mash-mehedi02

**Based on Celestia:**
- Original Celestia Project: https://celestiaproject.space/
- Celestia is licensed under GPL v2
- Special thanks to the Celestia development team

## 🔗 Links

- **GitHub Repository:** https://github.com/mash-mehedi02/spatioverse
- **Releases:** https://github.com/mash-mehedi02/spatioverse/releases
- **Issues:** https://github.com/mash-mehedi02/spatioverse/issues
- **Website:** https://mehedi-hasans.netlify.app/

## ⭐ Star History

If you find SpatioVerse useful, please consider giving it a star on GitHub!

---

<div align="center">

**Made with ❤️ by Mehedi Hasan**

*"Think outside the Box" 🤍🌸*

[⬆ Back to Top](#spatioverse)

</div>

