# Mobile Quick Reference Card

Quick cheat sheet for code-server on mobile devices.

## 🚀 Quick Start (30 seconds)

1. **Get server IP**: `ip addr show` (look for inet address)
2. **On mobile browser**: `http://[IP]:5000`
3. **Bookmark it**: Save for quick access
4. **Add to home screen**: Tap menu → Add to Home Screen

## 📱 Device Setup

| Condition | Recommendation |
|-----------|-----------------|
| **Tablet** (iPad, Android) | ✅ Best experience |
| **Phone** | ⚠️ Good but cramped |
| **With keyboard** | ✅ Highly recommended |
| **WiFi 5GHz** | ✅ Better performance |

## 🎯 Essential Gestures

| Gesture | Result |
|---------|--------|
| **Tap** | Click / Select |
| **Long press** | Context menu |
| **Swipe left** | Back |
| **Swipe right** | Forward |
| **Pinch zoom** | Zoom in/out |

## ⌨️ Essential Keyboard Shortcuts

### File Operations
- **Cmd/Ctrl + P** → Open file
- **Cmd/Ctrl + S** → Save
- **Cmd/Ctrl + N** → New file

### Editing
- **Cmd/Ctrl + /** → Comment/uncomment
- **Cmd/Ctrl + Z** → Undo
- **Cmd/Ctrl + Shift + Z** → Redo
- **Cmd/Ctrl + X** → Cut line
- **Cmd/Ctrl + C** → Copy line

### Search & Replace
- **Cmd/Ctrl + F** → Find
- **Cmd/Ctrl + H** → Replace
- **Cmd/Ctrl + G** → Go to line

### UI
- **Cmd/Ctrl + B** → Toggle sidebar
- **Cmd/Ctrl + J** → Toggle terminal
- **Cmd/Ctrl + Shift + P** → Command palette

## 🔧 Mobile Settings (for better experience)

**Settings → User Settings** (JSON):

```json
{
  "editor.fontSize": 14,
  "editor.lineHeight": 24,
  "editor.wordWrap": "on",
  "editor.minimap.enabled": false,
  "editor.scrollbar.vertical": "auto",
  "editor.renderWhitespace": "none",
  "breadcrumbs.enabled": false,
  "explorer.decorations.enabled": false
}
```

## 🎨 Recommended Mobile Theme

```
File → Preferences → Theme
→ Light+ or Dark+ (default)
```

## 🌐 Network

```bash
# Find your IP (run on server)
ip addr show          # Linux
hostname -I           # Replit
ifconfig              # macOS
```

**Mobile access**: `http://[YOUR_IP]:5000`

## 🔌 Accessories

**Recommended for productivity:**
- Bluetooth keyboard (Apple Magic Keyboard, Logitech)
- Trackpad (optional but nice)
- Stylus (for note-taking in terminal)
- External monitor via USB-C/HDMI

## 📊 Performance Tips

✅ **DO:**
- Use tablet for extended work
- Close unused files
- Disable unnecessary extensions
- Use light theme
- Connect via 5GHz WiFi

❌ **DON'T:**
- Keep many files open
- Use heavy extensions
- Rely on cellular data
- Edit very large files
- Use phone for long sessions

## 🆘 Troubleshooting

| Problem | Quick Fix |
|---------|-----------|
| Can't connect | Check WiFi, verify IP, restart browser |
| Very slow | Close files, disable extensions, check WiFi |
| Touch keyboard won't show | Tap in editor, try different browser |
| Keyboard doesn't work | Re-pair Bluetooth, restart connection |
| Screen too small | Use landscape, zoom in, or get tablet |

## 📝 Best Mobile Tasks

✅ **Quick edits** - Update README, fix typos
✅ **Git operations** - Commit, push, pull  
✅ **Code review** - Read and comment on code
✅ **Writing docs** - Documentation updates
✅ **Running tests** - Execute and view results
✅ **Viewing logs** - Read error messages

❌ **Avoid on mobile:**
- Large file editing (>1000 lines)
- Complex refactoring
- Multiple simultaneous edits
- Intensive debugging

## 🔐 Security Notes

- **Default**: No password required (auth disabled)
- **For production**: Enable authentication
- **Public access**: Use VPN or ngrok with caution
- **Home network**: Safe without additional auth

## 📚 Full Guides

- **Detailed setup**: See `SETUP.md`
- **Mobile specific**: This guide is mobile-focused
- **Troubleshooting**: Check `SETUP.md` troubleshooting section

## 💡 Pro Tips

1. **Landscape mode** → More horizontal space
2. **Hide sidebar** (Cmd/Ctrl+B) → More editor space
3. **Use Command Palette** (Cmd/Ctrl+Shift+P) → Faster access
4. **Bookmark the page** → One-tap access next time
5. **Use keyboard shortcuts** → Much faster than tapping
6. **Close notification panel** → Saves vertical space
7. **Zoom browser in/out** → Pinch to adjust scale

## 🎯 Top 5 Extensions for Mobile

1. **Git Graph** - Visual git history
2. **Prettier** - Code formatter
3. **Live Server** - Web server for testing
4. **REST Client** - API testing
5. **Thunder Client** - Alternative REST client

## ⚡ Performance Tweaks

**For older devices or slow networks:**

```json
{
  "editor.fontSize": 12,
  "editor.renderWhitespace": "none",
  "editor.codeLens": false,
  "editor.folding": false,
  "files.watcherExclude": {
    "**/.git/objects/**": true,
    "**/.git/subtree-cache/**": true,
    "**/node_modules/*/**": true
  }
}
```

## 📞 Quick Reference URLs

- **code-server docs**: https://coder.com/docs/code-server
- **VS Code shortcuts**: https://code.visualstudio.com/shortcuts
- **GitHub Issues**: https://github.com/coder/code-server/issues

---

**Saved as**: MOBILE_QUICK_REFERENCE.md  
**Print friendly**: ✅ Yes (works great on mobile browser)

