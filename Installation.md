# Installation / 安装

## Mac (Recommended)

### Option 1: Terminal Install (one command)

```bash
curl -fsSL https://raw.githubusercontent.com/abczsl520/lobster-baby/main/install.sh | bash
```

Auto-detects ARM/Intel, downloads latest, installs to /Applications, and opens.

### Option 2: Manual DMG

1. Go to [Releases](https://github.com/abczsl520/lobster-baby/releases/latest)
2. Download `arm64.dmg` (Apple Silicon) or `x64.dmg` (Intel)
3. Open DMG → drag to Applications
4. Double-click to launch

> ✅ v1.9.0+ is Apple signed & notarized — no "damaged" or "unverified developer" warnings.

## Windows

1. Go to [Releases](https://github.com/abczsl520/lobster-baby/releases/latest)
2. Download `win-x64-setup.exe` (installer) or `win-x64-portable.exe` (no install)
3. If SmartScreen warns: click "More info" → "Run anyway"

## From Source

```bash
git clone https://github.com/abczsl520/lobster-baby.git
cd lobster-baby
npm install
npm run dev          # Development
npm run build        # Production build
npx electron-builder --mac --arm64  # Package Mac
npx electron-builder --win --x64    # Package Windows
```
