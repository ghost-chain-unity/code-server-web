# code-server Setup Guide

Complete setup and troubleshooting guide for running code-server on Replit.

## Table of Contents

1. [Quick Start](#quick-start)
2. [Installation](#installation)
3. [Configuration](#configuration)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)
6. [Performance Optimization](#performance-optimization)
7. [Advanced Configuration](#advanced-configuration)

---

## Quick Start

The project is already configured to run code-server. Simply:

1. **Start the server**: The workflow is configured to run `code-server --bind-addr 0.0.0.0:5000 --auth none`
2. **Access VS Code**: Click the web preview button in Replit
3. **Start coding**: VS Code opens in your browser with full IDE capabilities

---

## Installation

### Pre-installed on Replit

code-server is installed as a system package via Nix:

```bash
which code-server
code-server --version
```

### Manual Installation (if needed)

Using the official installer:
```bash
curl -fsSL https://code-server.dev/install.sh | sh
```

Or via npm (requires Node.js 22+):
```bash
npm install -g code-server@latest
```

---

## Configuration

### Config File Location

```
~/.config/code-server/config.yaml
```

### Default Configuration

When code-server starts, it creates a default config at `~/.config/code-server/config.yaml`:

```yaml
bind-addr: 0.0.0.0:5000
auth: password
password: [randomly-generated]
cert: false
```

### Custom Configuration

Edit `~/.config/code-server/config.yaml` to customize:

```yaml
# Network binding
bind-addr: 0.0.0.0:5000          # Listen on all interfaces
# auth: password                  # Require password (password auto-generated)
auth: none                        # No authentication (Replit default)

# HTTPS/SSL
cert: false                       # Disable SSL (HTTP only)
# cert: /path/to/cert.pem
# cert-key: /path/to/key.pem

# Other options
disable-telemetry: true          # Disable telemetry
disable-update-check: true       # Disable update checks
socket: /path/to/socket          # Unix socket instead of TCP
proxy-domain: example.com        # Domain proxying support
```

### Environment Variables

```bash
# Set log level
export LOG_LEVEL=debug

# Set custom data directory
export CODE_SERVER_USER_DATA_DIR=/custom/path

# Disable telemetry
export DISABLE_TELEMETRY=true

# Run code-server
code-server
```

---

## Usage

### Starting the Server

```bash
# Start with default settings
code-server

# Start on custom port
code-server --bind-addr 0.0.0.0:8080

# Start without authentication
code-server --auth none

# Start specific folder
code-server /path/to/project

# Start with custom config
code-server --config /path/to/config.yaml
```

### Accessing VS Code

1. The web preview shows VS Code running at `http://0.0.0.0:5000`
2. VS Code functionality includes:
   - File explorer
   - Text editor with syntax highlighting
   - Integrated terminal
   - Extensions marketplace
   - Debugging
   - Git integration
   - Theme customization

### Common Tasks

**Open a folder:**
- File → Open Folder → Select directory

**Install extensions:**
- Click Extensions icon (left sidebar)
- Search and install from marketplace

**Open terminal:**
- Terminal → New Terminal (Ctrl+`)

**Git operations:**
- Source Control icon (left sidebar)
- Commit, push, pull with Git interface

**Settings:**
- File → Preferences → Settings
- Search for settings or edit settings.json directly

---

## Troubleshooting

### Issue: "Cannot connect to code-server"

**Symptoms**: Browser shows "Connection refused" or loading indefinitely

**Solutions**:
1. Check if workflow is running: Look for green status indicator
2. Restart workflow:
   ```bash
   pkill code-server
   code-server --bind-addr 0.0.0.0:5000 --auth none
   ```
3. Check if port 5000 is in use:
   ```bash
   lsof -i :5000
   ```
4. Clear browser cache: Ctrl+Shift+Delete (Chrome/Firefox) or Cmd+Shift+Delete (Safari)

### Issue: "Port 5000 already in use"

**Symptoms**: Error: "Error: listen EADDRINUSE: address already in use :::5000"

**Solutions**:
1. Kill existing process:
   ```bash
   pkill -f "code-server"
   ```
2. Use different port (change workflow config to different port)
3. Check for zombie processes:
   ```bash
   ps aux | grep code-server
   kill -9 [PID]
   ```

### Issue: "WASM file not found" warnings

**Symptoms**: Console shows warnings about missing `.wasm` files

**Expected behavior**: These are non-critical warnings from the Nix package. VS Code still functions normally.

**Note**: This is a known issue with Nix-packaged code-server and does not affect functionality.

### Issue: "Extensions won't install"

**Symptoms**: Extension installation fails or hangs

**Solutions**:
1. Check internet connection
2. Try using built-in extensions first
3. Restart code-server:
   ```bash
   pkill code-server
   code-server --bind-addr 0.0.0.0:5000 --auth none
   ```
4. Clear extension cache:
   ```bash
   rm -rf ~/.local/share/code-server/extensions
   ```

### Issue: "Terminal not working"

**Symptoms**: Terminal won't open or commands don't execute

**Solutions**:
1. Ensure shell is available:
   ```bash
   echo $SHELL
   ```
2. Try different shell:
   ```bash
   bash
   zsh
   ```
3. Restart code-server
4. Check file permissions:
   ```bash
   ls -la ~/.local/share/code-server/
   ```

### Issue: "Slow performance"

**Symptoms**: Editor lags, scrolling is slow, typing delay

**See**: Performance Optimization section below

### Issue: "Authentication issues"

**Symptoms**: Can't log in, password doesn't work

**Solutions**:
1. Check auth setting in config:
   ```yaml
   auth: none  # Disable auth
   ```
2. Reset password (if auth enabled):
   ```bash
   code-server --bind-addr 0.0.0.0:5000  # Will generate new password
   ```
3. Check browser cookies:
   - Clear site cookies for localhost

### Issue: "Can't access files/folders"

**Symptoms**: Permission denied errors

**Solutions**:
1. Check file permissions:
   ```bash
   ls -la /path/to/file
   chmod 644 /path/to/file
   ```
2. Ensure directory is readable:
   ```bash
   chmod 755 /path/to/directory
   ```

### Issue: "Browser preview not showing code-server"

**Symptoms**: Blank page or different content in preview

**Solutions**:
1. Verify port 5000 in browser address bar
2. Check if Replit proxy is working:
   - Close preview and reopen
   - Try hard refresh: Ctrl+Shift+R (Windows/Linux) or Cmd+Shift+R (Mac)
3. Check workflow logs:
   ```bash
   # View logs in workflow console
   ```
4. Ensure `--bind-addr 0.0.0.0:5000` is set (not localhost:5000)

---

## Performance Optimization

### Memory Usage

1. **Limit workspace memory**:
   ```bash
   export NODE_OPTIONS="--max-old-space-size=1024"
   code-server
   ```

2. **Close unused tabs**: Each open file uses memory

3. **Disable unnecessary extensions**:
   - Extensions → Select installed extension → Disable

### Bandwidth Optimization

1. **Disable telemetry**:
   ```yaml
   disable-telemetry: true
   ```

2. **Disable extensions telemetry**:
   Settings → Extensions → Disable telemetry

3. **Use light theme**: Slightly faster rendering
   - File → Preferences → Theme → Light+ (default light)

### Connection Optimization

1. **Ensure low-latency connection**: Use wired internet if possible

2. **Close other browser tabs**: Reduces overall browser load

3. **Update VS Code**:
   ```bash
   code-server --version  # Check current version
   code-server --update   # Update if available
   ```

### Workspace Optimization

1. **Use `.gitignore` for large directories**:
   - File explorer respects .gitignore
   - Reduces file indexing overhead

2. **Disable file watcher for large projects**:
   Settings → Files: Watcher Exclude → Add large folders

3. **Increase file watch limit**:
   ```bash
   echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf
   sudo sysctl -p
   ```

---

## Advanced Configuration

### Using Unix Socket (instead of TCP)

```yaml
# ~/.config/code-server/config.yaml
socket: /tmp/code-server.sock
```

Then access via:
```bash
ssh -L 127.0.0.1:8080:/tmp/code-server.sock user@host
# Then open http://localhost:8080 in browser
```

### HTTPS/SSL Certificate

```yaml
# Generate self-signed certificate
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes

# Configure code-server
cert: /path/to/cert.pem
cert-key: /path/to/key.pem
```

### Proxy Configuration

```yaml
# If behind reverse proxy
proxy-domain: example.com
```

### Multiple Users (Shared Instance)

```bash
# Create separate config directories per user
mkdir -p /shared/user1/.config/code-server
mkdir -p /shared/user2/.config/code-server

# Run separate instances
code-server --bind-addr 0.0.0.0:5001 --user-data-dir /shared/user1/.local/share
code-server --bind-addr 0.0.0.0:5002 --user-data-dir /shared/user2/.local/share
```

### Building from Source

If you need to build code-server from source:

```bash
# Initialize VS Code submodule
git submodule update --init

# Apply patches
export QUILT_PATCHES=patches
quilt push -a

# Install dependencies
npm install

# Build
npm run build

# Run
./out/node/entry.js --bind-addr 0.0.0.0:5000
```

Note: Building takes significant time and resources. Pre-built binary is recommended.

---

## Tips & Tricks

### Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Command Palette | Ctrl+Shift+P |
| File Search | Ctrl+P |
| Replace | Ctrl+H |
| Terminal | Ctrl+` |
| Split Editor | Ctrl+\ |
| Format Document | Shift+Alt+F |
| Toggle Sidebar | Ctrl+B |

### Settings Sync

code-server supports VS Code Settings Sync:
- File → Preferences → Settings Sync
- Sign in with GitHub/Microsoft account to sync settings across devices

### Workspace Files

Save workspace configuration:
- File → Save Workspace As
- Creates `.code-workspace` file with folder and settings

### Remote Development

Use code-server as remote development environment:
- SSH into the machine running code-server
- Access via browser with appropriate network configuration

---

## Support & Resources

- **Official Documentation**: https://coder.com/docs/code-server
- **GitHub Issues**: https://github.com/coder/code-server/issues
- **VS Code Documentation**: https://code.visualstudio.com/docs
- **Replit Help**: https://replit.com/support

---

## Useful Commands

```bash
# Check version
code-server --version

# Start with specific workspace
code-server ~/my-project

# Start and open browser automatically
code-server --open

# Use custom config
code-server --config ~/.config/code-server/custom.yaml

# List available options
code-server --help

# Kill existing process
pkill -f code-server

# Monitor resource usage
htop
```

---

## Version Information

This guide was created for:
- **code-server**: 4.91.1
- **Node.js**: 22.17.0
- **Platform**: Replit (Ubuntu 24.04.2 LTS)

For updates and changes, check: https://github.com/coder/code-server/releases

