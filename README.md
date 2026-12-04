# repack

Electron Desktop Application Packaging and Debranding Universal Skill. Fixed the real-world experience of building Electron projects (mainline) and reverse-shell third-party applications (debranding line). Suitable for electron-builder and NSIS+asar two pathways.

## Use Cases

- Use `electron-builder` to pack your own Electron desktop application
- Use `asar` + NSIS to debrand third-party applications
- Handle rcedit, asar string replacement, i18n text, and login screen debranding across four layers
- Pre-release verification and cross-platform packaging instructions

## Skill Directory

| Section | Content |
|---|---|
| I. Determine which line to take first | Mainline (self-built) vs debranding line, avoid taking the wrong path |
| II. Redlines | rcedit usage, asar replacement rules, data isolation and authentication |
| III. Mainline Packaging Flow | electron-builder build + NSIS packaging, with mirror acceleration |
| IV. Debranding Packaging Flow | asar unpack → replace → repack |
| V. Login Screen Debranding Four Layers | Logo image, i18n text, provider displayName, protocol scheme |
| VI. Release Verification Checklist | tsc, tests, real rendering, install/uninstall/upgrade three phases |
| VII. Batch Delete Directories | Windows safe-delete-shim bypass method |
| VIII. Common Pitfalls and Countermeasures | SSL, insteadOf proxy rewrite, safe-delete-shim, etc. |
| IX. Cross-Platform Packaging Notes | Windows/macOS/Linux build environment constraints |

## Quick Start

```bash
# 1. Enter your Electron project directory
cd /path/to/your/project

# 2. Modify version (optional)
node -e "const f=require('fs');const p=JSON.parse(f.readFileSync('package.json'));p.version='0.x.y';f.writeFileSync('package.json',JSON.stringify(p,null,2)+'\n')"

# 3. Build the frontend
npm run build

# 4. Pack Windows NSIS (recommended to specify a new output directory to avoid safe-delete-shim interception)
ELECTRON_MIRROR=https://npmmirror.com/mirrors/electron/ npx electron-builder --win nsis --config.directories.output=release-new
```

More detailed content please refer to [`SKILL.md`](./SKILL.md).

## Contribute

Welcome to submit Issues or Pull Requests to supplement more packing/debranding experience.

## License

MIT