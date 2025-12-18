# code-server - VS Code in Browser

## Project Overview
code-server runs VS Code in a browser, allowing remote development access from any device.

**Repository**: https://github.com/coder/code-server  
**Official Site**: https://coder.com/code-server

## Setup Status
✅ **Ready to run on Replit**

### Environment
- **Language**: Node.js 22.17.0
- **Package Manager**: npm 10.9.2
- **Web Server**: code-server 4.91.1
- **Port**: 5000 (0.0.0.0 binding for Replit proxy)

### Workflow
- **Name**: code-server
- **Command**: `code-server --bind-addr 0.0.0.0:5000 --auth none`
- **Status**: ✅ Running
- **Access**: Via web preview on port 5000

## How to Use
1. The workflow is already configured and running
2. Click the web preview to access VS Code in the browser
3. Open folders or create files directly in the editor
4. Extensions can be installed from the VS Code marketplace

## Configuration
code-server creates a config file at: `~/.config/code-server/config.yaml`

To modify settings (auth, SSL, bind address, etc.), edit this file and restart the workflow.

## Building from Source (Optional)
To build code-server from source instead of using the pre-built binary:
```bash
git submodule update --init
quilt push -a  # Apply VS Code patches
npm install
npm run build
```

Note: Building requires significant time and system resources.

## Troubleshooting
- **Port already in use**: Check if another service is running on port 5000
- **WASM warnings**: Non-critical warnings about missing WASM files; VS Code still functions normally
- **Can't access from browser**: Ensure the workflow is running and port 5000 is ready

## Mobile Support

✅ code-server is fully mobile-friendly!

- **Tablets (iPad, Android)**: ✅ Excellent experience
- **Phones**: ✅ Good with touch optimization
- **Recommended**: Use with Bluetooth keyboard for best productivity

### Mobile Quick Start
1. Get server IP: `ip addr show`
2. On mobile: `http://[IP]:5000`
3. Bookmark and add to home screen

### Mobile Documentation
- **Full guide**: See `MOBILE.md`
- **Quick reference**: See `MOBILE_QUICK_REFERENCE.md`
- **Recommended setup**: Tablet + Bluetooth keyboard

