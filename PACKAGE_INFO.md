# Package Configuration Guide

Choose the right package.json for your platform.

## Two Versions Available

### 1. `package.json` (ORIGINAL - DEFAULT)
Use this for **Railway** or if you want to **build from source**

```json
{
  "name": "code-server",
  "dependencies": { /* 16 packages */ },
  "devDependencies": { /* all build tools */ },
  "scripts": { /* build, test, watch, etc */ }
}
```

**Pros:**
- ✅ Build code-server from source
- ✅ Run tests, linting, formatting
- ✅ Access to all development tools
- ✅ Compatible with Railway

**Cons:**
- ❌ ~500 MB when installed (wasteful for pre-built)
- ❌ Slower install

### 2. `package.minimal.json` (NEW - OPTIONAL)
Use this for **Replit** with minimal footprint

```json
{
  "name": "code-server-replit",
  "scripts": {
    "start": "code-server --bind-addr 0.0.0.0:5000 --auth none",
    "start:mobile": "code-server --config ~/.config/code-server/mobile.yaml"
  }
}
```

**Pros:**
- ✅ 0 npm packages (system has pre-built)
- ✅ Fast install (instant)
- ✅ Clean & minimal
- ✅ Just works

**Cons:**
- ❌ Can't build from source
- ❌ No dev tools

---

## How to Use

### For Replit (Production)
Replace with minimal to save space:
```bash
cp package.json package.json.backup
cp package.minimal.json package.json
npm install
npm start
```

### For Railway (Production)
Use original (already set):
```bash
# package.json is original
npm install
npm start
```

### For Local Development
Use original:
```bash
# Build and develop
npm run build
npm run watch
npm run test
```

---

## Summary

| File | Use Case | Size | Speed |
|------|----------|------|-------|
| **package.json** | Railway, building, dev | ~500 MB | ~2-5 min |
| **package.minimal.json** | Replit, minimal | ~2 KB | instant |

**Default:** package.json (works everywhere)  
**Alternative:** package.minimal.json (Replit only, lightweight)

