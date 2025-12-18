# code-server Mobile Setup Guide

Comprehensive guide to use code-server on mobile devices (phones and tablets).

## Table of Contents

1. [Overview](#overview)
2. [Device Requirements](#device-requirements)
3. [Mobile Setup](#mobile-setup)
4. [Mobile Configuration](#mobile-configuration)
5. [Touch Optimization](#touch-optimization)
6. [Keyboard Shortcuts on Mobile](#keyboard-shortcuts-on-mobile)
7. [Performance on Mobile](#performance-on-mobile)
8. [Mobile Troubleshooting](#mobile-troubleshooting)
9. [Tips for Mobile Development](#tips-for-mobile-development)

---

## Overview

code-server is fully responsive and works on mobile devices including:
- **Tablets**: iPad, Android tablets (excellent experience)
- **Phones**: iPhone, Android phones (good experience with touch optimization)

The editor adapts to smaller screens with:
- Collapsible sidebar
- Touch-friendly UI
- Optimized layouts for portrait and landscape

---

## Device Requirements

### Minimum Requirements

| Aspect | Requirement |
|--------|------------|
| **Browser** | Modern browser (Chrome, Firefox, Safari, Edge) |
| **Screen Size** | 5" minimum (phones), 7"+ recommended for tablets |
| **RAM** | 2GB minimum, 4GB+ recommended |
| **Network** | Stable internet connection (WiFi preferred) |
| **OS** | iOS 12+, Android 6+ |

### Recommended Setup

| Aspect | Recommendation |
|--------|-----------------|
| **Screen** | Tablets (iPad, Android tablets) for best experience |
| **Network** | WiFi 5GHz or better (low latency) |
| **Device** | iPad Pro, Tab S series or newer |
| **Accessories** | Bluetooth keyboard + trackpad for longer sessions |

---

## Mobile Setup

### Step 1: Network Configuration

**Ensure code-server is accessible from mobile device:**

```bash
# Get your computer's IP address
ip addr show
# Look for inet address (e.g., 192.168.1.100)

# Or on macOS
ifconfig
```

### Step 2: Connect Mobile Device

1. **Connect to same WiFi network** as your computer running code-server
2. **Open mobile browser** (Chrome, Safari, Firefox)
3. **Navigate to**:
   ```
   http://[YOUR_IP]:5000
   ```
   Example: `http://192.168.1.100:5000`

### Step 3: Save Bookmark

1. **Bookmark the page** for quick access
   - **iOS**: Tap share → Add Bookmark
   - **Android**: Tap menu → Bookmark or Add to Home Screen

2. **Add to home screen** for app-like access:
   - **iOS**: Share → Add to Home Screen → "code-server"
   - **Android**: Chrome menu → "Install app" or "Add to Home Screen"

### Step 4: Optimize for Mobile

```yaml
# ~/.config/code-server/config.yaml
# Mobile-optimized settings
bind-addr: 0.0.0.0:5000
auth: none
disable-telemetry: true

# Reduce resource usage for better mobile performance
disable-update-check: true
```

---

## Mobile Configuration

### Recommended Mobile Config

Create or edit `~/.config/code-server/config.yaml`:

```yaml
# Network
bind-addr: 0.0.0.0:5000
auth: none

# Performance (mobile optimization)
disable-telemetry: true
disable-update-check: true

# UI/UX
# (VS Code handles responsive design automatically)
```

### Mobile-Specific Environment Setup

```bash
# Start with mobile-optimized settings
export LOG_LEVEL=warn
export NODE_OPTIONS="--max-old-space-size=512"
code-server --bind-addr 0.0.0.0:5000 --auth none
```

---

## Touch Optimization

### VS Code Mobile Gestures

| Gesture | Action |
|---------|--------|
| **Tap** | Click, select text |
| **Long press** | Context menu |
| **Two-finger tap** | Right-click menu |
| **Swipe left** | Go back |
| **Swipe right** | Go forward |
| **Pinch zoom** | Zoom in/out (browser feature) |

### Mobile UI Tips

1. **Sidebar Toggle**: Tap the hamburger icon (≡) to show/hide explorer
   - More screen space for editing

2. **Command Palette**: 
   - Tap ⌘ icon or Ctrl+Shift+P
   - Search commands easily on mobile

3. **Quick File Open**:
   - Tap the file icon at top
   - Or use Ctrl+P to search

4. **Terminal Access**:
   - Swipe up from bottom
   - Integrated terminal for commands

### Touch-Friendly Settings

**File → Preferences → Settings** (search for):

```
"editor.fontSize": 14        # Larger font for mobile
"editor.lineHeight": 24      # Better readability
"editor.tabSize": 2          # Reduces horizontal scrolling
"editor.wordWrap": "on"      # Wraps long lines
"editor.minimap.enabled": false  # Hides minimap (saves space)
"editor.scrollbar.vertical": "auto"  # Hides scrollbar when not needed
```

---

## Keyboard Shortcuts on Mobile

### iPad/Keyboard Combinations

| Shortcut | Action |
|----------|--------|
| **Cmd+P** (iOS) | Quick file open |
| **Cmd+Shift+P** | Command palette |
| **Cmd+K, Cmd+C** | Comment/uncomment |
| **Cmd+//** | Toggle comment |
| **Cmd+S** | Save file |
| **Cmd+Z** | Undo |
| **Cmd+Shift+Z** | Redo |

### Android Keyboard Combinations

| Shortcut | Action |
|----------|--------|
| **Ctrl+P** | Quick file open |
| **Ctrl+Shift+P** | Command palette |
| **Ctrl+/** | Toggle comment |
| **Ctrl+S** | Save file |
| **Ctrl+Z** | Undo |
| **Ctrl+Y** | Redo |

### Recommended Mobile Keyboard

- **Apple Magic Keyboard** (iPad) - Trackpad support
- **Logitech Keyboard + Trackpad** - Android tablets
- **Any Bluetooth keyboard** - Works universally

---

## Performance on Mobile

### Network Optimization

1. **Use 5GHz WiFi if available**
   - Lower latency than 2.4GHz
   - Better responsiveness

2. **Close unused tabs**
   - Each open file uses bandwidth
   - Reduces network traffic

3. **Disable unnecessary extensions**
   - Each extension adds network overhead
   - Extensions → Disable unused ones

### Device Optimization

1. **Close other apps**
   - Frees up RAM and CPU
   - Improves VS Code responsiveness

2. **Reduce quality of life**:
   ```
   Settings:
   - Disable minimap
   - Disable breadcrumbs
   - Disable activity bar
   ```

3. **Use light theme**
   - Slightly better battery life
   - Easier on eyes (lower brightness)

### Reduce Data Usage

1. **Disable telemetry**:
   ```yaml
   disable-telemetry: true
   ```

2. **Disable extensions updates**:
   - Settings → Extensions → Disable Automatic Checking

3. **Use wired connection (USB tethering)**
   - More stable than WiFi
   - Better latency

---

## Mobile Troubleshooting

### Issue: "Can't connect from mobile"

**Symptoms**: Browser shows "Cannot reach server"

**Solutions**:
1. **Check IP address**:
   ```bash
   # Get correct IP
   hostname -I    # Linux/Replit
   ifconfig       # macOS
   ```

2. **Verify same WiFi network**:
   - Both devices on same WiFi
   - Check WiFi name matches

3. **Check firewall**:
   ```bash
   # Allow port 5000
   sudo ufw allow 5000
   ```

4. **Restart code-server**:
   ```bash
   pkill code-server
   code-server --bind-addr 0.0.0.0:5000
   ```

### Issue: "Very slow on mobile"

**Symptoms**: Lag when typing, scrolling slow

**Solutions**:
1. **Close unused files**: Reduces memory usage
2. **Disable extensions**: Each one affects performance
3. **Use lighter theme**: Faster rendering
4. **Check WiFi signal**: Move closer to router
5. **Reduce font size**: Less rendering overhead
6. **Turn on airplane mode**: Eliminates cellular interference

### Issue: "Touch keyboard won't appear"

**Symptoms**: Can't type on mobile keyboard

**Solutions**:
1. **Tap in editor area**: Focus the text input
2. **Try different browser**: Safari, Chrome, Firefox
3. **Clear browser cache**: Tap menu → Clear browsing data
4. **Restart browser**: Close completely and reopen

### Issue: "Disconnects randomly"

**Symptoms**: Connection lost during session

**Solutions**:
1. **Check WiFi stability**:
   - Move closer to router
   - Restart router
   - Switch to 5GHz band

2. **Increase timeout settings**:
   Add to `~/.config/code-server/config.yaml`:
   ```yaml
   # Add connection options (if available in future versions)
   ```

3. **Use mobile data as backup**:
   - Can switch from WiFi to cellular if needed

### Issue: "Screen too small to work efficiently"

**Symptoms**: Hard to see code and UI elements

**Solutions**:
1. **Use tablet instead of phone**
   - Larger screen = better experience

2. **Zoom in browser**:
   - Pinch zoom or browser settings
   - Increases all UI elements

3. **Use landscape mode**:
   - Rotate device for wider view
   - More horizontal space

4. **Use external monitor/TV**:
   - Connect via HDMI or USB-C
   - Full desktop experience

### Issue: "Keyboard doesn't respond"

**Symptoms**: Physical keyboard not typing

**Solutions**:
1. **Pair Bluetooth keyboard**:
   - Settings → Bluetooth → Find keyboard
   - Re-pair if connection lost

2. **Try on-screen keyboard**:
   - Long press input field → Keyboard options

3. **Restart connection**:
   - Disconnect and re-pair Bluetooth

---

## Tips for Mobile Development

### Best Practices

1. **Use tablet for extended work**
   - Larger screen reduces fatigue
   - Better for complex tasks

2. **Use keyboard for frequent typing**
   - Faster than on-screen keyboard
   - More accurate

3. **Keep WiFi connection stable**
   - Close to router
   - Minimize interference

4. **Plan sessions**
   - Quick edits: phone is fine
   - Long work: use tablet + keyboard

### Mobile-Friendly Tasks

**✅ Best for mobile**:
- Quick file edits
- Writing documentation
- Git operations (commit, push, pull)
- Code review
- Running tests
- Viewing logs

**⚠️ Challenging on mobile**:
- Large file editing (>1000 lines)
- Complex refactoring
- Working with multiple files simultaneously
- Debugging complex applications

### Mobile Extensions

**Recommended mobile-friendly extensions**:
- Git Graph
- Live Server
- REST Client
- Markdown Preview
- Prettier
- ESLint
- Thunder Client

**Avoid on mobile** (heavy extensions):
- Docker
- Kubernetes
- Large language model tools
- Memory-intensive debuggers

---

## Advanced Mobile Setup

### SSH Access to code-server

**For remote access (outside home network):**

```bash
# On local machine
ssh -L 5000:localhost:5000 user@remote-server

# Then on mobile, visit:
http://localhost:5000
# (using SSH tunnel)
```

### Mobile VPN Access

**Using VPN for remote code-server:**

1. Set up VPN on device
2. Connect to VPN
3. Access code-server at internal IP:
   ```
   http://192.168.1.100:5000
   ```

### Using ngrok for Public Access

**For temporary public access:**

```bash
# Install ngrok
npm install -g ngrok

# Expose code-server
ngrok http 5000

# Share link with mobile device
# Note: Security consideration - use auth enabled
```

---

## Accessibility on Mobile

### Screen Reader Support

VS Code has accessibility features that work on mobile:
- Screen reader compatible
- High contrast mode available
- Keyboard navigation

**Enable accessibility**:
```
Settings → Accessibility
```

### Dyslexia-Friendly Settings

```
Settings:
- Font: Dyslexia-friendly font (Atkinson Hyperlegible)
- Font Size: 16-18px
- Line Height: 2
- Letter Spacing: 2
- Word Wrap: On
```

---

## Battery & Data Saver Tips

### Extend Battery Life

1. **Reduce screen brightness**
   - Use light theme (less backlight usage)
   - Set brightness to comfortable level

2. **Close unnecessary tabs**
   - Each tab uses CPU

3. **Use ethernet tethering**
   - WiFi uses less battery than cellular
   - USB tethering uses minimal power

4. **Enable device battery saver**
   - Reduces CPU performance
   - Extends session time

### Reduce Data Usage

1. **Disable media-heavy features**
   - Turn off image preview extensions

2. **Compress code view**
   - Disable minimap, breadcrumbs
   - Use compact layout

3. **Cache extensions**
   - Download once, reuse connection

---

## Mobile vs Desktop Comparison

| Feature | Mobile | Desktop |
|---------|--------|---------|
| **UI Responsiveness** | Very responsive | Instant |
| **Large file editing** | Challenging | Easy |
| **Multiple files** | Difficult | Easy |
| **Touch support** | Yes | Limited |
| **Keyboard use** | Optional | Standard |
| **Battery concern** | Yes | No |
| **Portability** | Excellent | Limited |
| **Quick edits** | Best | Good |
| **Long sessions** | Challenging | Ideal |

---

## Useful Mobile Resources

- **VS Code Docs**: https://code.visualstudio.com/docs
- **Keyboard Shortcuts**: https://code.visualstudio.com/shortcuts/keyboard-shortcuts-macos.pdf
- **GitHub on Mobile**: https://github.com/mobile
- **code-server GitHub**: https://github.com/coder/code-server

---

## Summary

✅ **Mobile Setup in 5 Steps:**

1. Get computer's IP: `ip addr show`
2. Connect mobile to same WiFi
3. Open browser: `http://[IP]:5000`
4. Bookmark page
5. Add to home screen

✅ **Best For Mobile:**
- Tablets (better screen size)
- With Bluetooth keyboard
- For quick edits and reviews

✅ **Tips:**
- Use landscape orientation
- Disable unnecessary UI elements
- Close unused files
- Bookmark for quick access

---

## Need Help?

- Check [SETUP.md](./SETUP.md) for general troubleshooting
- Visit: https://coder.com/docs/code-server
- Report issues: https://github.com/coder/code-server/issues

