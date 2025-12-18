# code-server - VS Code in Browser

Run VS Code in your browser on any device, including mobile.

## 🚀 Quick Start

1. **web preview is already running** at port 5000
2. Click the preview button in Replit to access VS Code
3. Start coding!

## 📱 Mobile Users?

Code-server is **fully mobile-friendly**:
- 📖 Start with: [MOBILE_QUICK_REFERENCE.md](./MOBILE_QUICK_REFERENCE.md) (2 min read)
- 📚 Full guide: [MOBILE.md](./MOBILE.md) (comprehensive)

**Quick mobile setup:**
```
1. Get your IP: ip addr show
2. On mobile: http://[YOUR_IP]:5000
3. Bookmark for quick access
```

## 📚 Documentation

| Document | Purpose |
|----------|---------|
| **SETUP.md** | Complete setup, configuration & troubleshooting (11 KB) |
| **MOBILE.md** | Mobile device optimization and usage guide |
| **MOBILE_QUICK_REFERENCE.md** | Quick reference card (print-friendly) |
| **replit.md** | Project overview |

## 🎯 Common Tasks

### Access code-server
- Open the web preview in Replit
- VS Code runs at `http://0.0.0.0:5000`

### Use on mobile
- `http://[YOUR_IP]:5000` on same WiFi
- See [MOBILE_QUICK_REFERENCE.md](./MOBILE_QUICK_REFERENCE.md)

### Customize settings
- Edit `~/.config/code-server/config.yaml`
- Or: File → Preferences → Settings in VS Code

### Troubleshooting
- Desktop: See [SETUP.md](./SETUP.md#troubleshooting) Troubleshooting section
- Mobile: See [MOBILE.md](./MOBILE.md#mobile-troubleshooting)

## ⚙️ Configuration Files

```
~/.config/code-server/
├── config.yaml           # Main configuration
└── mobile.yaml          # Mobile-optimized config
```

## 🔧 Environment

- **code-server**: 4.91.1
- **Node.js**: 22.17.0
- **Platform**: Replit (Ubuntu 24.04.2 LTS)
- **Port**: 5000

## 💡 Key Features

✅ **Full VS Code functionality**
- File explorer, editor, terminal
- Git integration, debugging
- Extensions from marketplace
- Theme customization

✅ **Mobile-optimized**
- Responsive touch interface
- Works on phones and tablets
- Gesture support
- Keyboard friendly

✅ **Easy setup**
- Pre-configured workflow
- No authentication required
- Just open and code

## 🎓 Getting Started

### For Desktop Users
1. Open web preview
2. Start using VS Code
3. See [SETUP.md](./SETUP.md) if you need advanced configuration

### For Mobile Users
1. Read [MOBILE_QUICK_REFERENCE.md](./MOBILE_QUICK_REFERENCE.md) (2 min)
2. Get your server IP: `ip addr show`
3. Visit `http://[IP]:5000` on mobile
4. Bookmark the page

### For Remote Access
```bash
# SSH tunnel to access remotely
ssh -L 5000:localhost:5000 user@server
# Then visit http://localhost:5000 on local machine
```

## 🎨 Customize Experience

### Theme
File → Preferences → Theme → Choose your favorite

### Extensions
Extensions → Search and install from marketplace

### Settings
File → Preferences → Settings → Search and modify

### Mobile optimization
See [MOBILE.md](./MOBILE.md#mobile-configuration)

## 🚨 Troubleshooting

**Can't connect?**
- Ensure web preview is running (green status)
- Restart: `pkill code-server && code-server --bind-addr 0.0.0.0:5000 --auth none`
- See [SETUP.md Troubleshooting](./SETUP.md#troubleshooting)

**Slow performance?**
- Close unused files
- Disable unnecessary extensions
- See [SETUP.md Performance](./SETUP.md#performance-optimization)

**Mobile issues?**
- Check WiFi connection
- Get correct server IP: `ip addr show`
- See [MOBILE.md Troubleshooting](./MOBILE.md#mobile-troubleshooting)

## 📖 Documentation Map

```
README.md (you are here)
├── Setup & Troubleshooting
│   └── SETUP.md (full guide)
├── Mobile Development  
│   ├── MOBILE_QUICK_REFERENCE.md (quick start)
│   └── MOBILE.md (comprehensive)
└── Project Info
    └── replit.md (overview)
```

## 🔗 Useful Links

- **Official**: https://coder.com/code-server
- **GitHub**: https://github.com/coder/code-server
- **Documentation**: https://coder.com/docs/code-server
- **VS Code**: https://code.visualstudio.com

## 💬 Support

- Desktop issues: See [SETUP.md](./SETUP.md#troubleshooting)
- Mobile issues: See [MOBILE.md](./MOBILE.md#mobile-troubleshooting)
- General help: Check documentation above

## ✨ Next Steps

1. **Open web preview** in Replit
2. **Install extensions** you need
3. **Create/edit files** in the editor
4. **Use terminal** for commands
5. **(Mobile)** Bookmark the page for quick access

---

**Ready to code? Open the web preview!** 🎉


## 🎨 Mobile-First UI

code-server is now configured with a **mobile-first user interface**:
- ✅ Optimized for small screens (phones)
- ✅ Responsive to larger screens (tablets/desktops)
- ✅ Touch-friendly interactions
- ✅ Minimal UI clutter
- ✅ Performance optimized

### Mobile-First Features

| Feature | Benefit |
|---------|---------|
| **Large font & spacing** | Easy to read and tap |
| **No minimap** | More editor space |
| **Word wrap enabled** | No horizontal scrolling |
| **Compact mode** | Clean, uncluttered UI |
| **Light theme** | Battery efficient |

### Customize Mobile-First UI

See [MOBILE_UI_CUSTOMIZATION.md](./MOBILE_UI_CUSTOMIZATION.md) for:
- Customizing for your device
- Theme selection
- Layout optimization
- Performance tuning

