# Plugin System / 插件系统

## Overview

Lobster Baby supports plugins since v1.8.0. Plugins can add menu items, show notifications, make network requests, and more — all within a sandboxed permission system.

## Plugin Store

Browse and publish plugins at **[lbhub.ai](https://lbhub.ai)**

- GitHub & Google OAuth login
- Star/favorite plugins
- Download tracking
- Plugin detail pages with README, files, and version history

## Installing Plugins

1. Right-click the lobster → 🧩 Plugins
2. Go to "Import" tab
3. Paste a plugin URL or select a .zip file
4. Confirm permissions → Install

## Developing Plugins

A plugin is a folder with two files:

### manifest.json

```json
{
  "id": "my-plugin",
  "name": "My Plugin",
  "version": "1.0.0",
  "description": "What it does",
  "author": "Your Name",
  "entry": "index.js",
  "permissions": ["notification", "network"]
}
```

### index.js

```js
module.exports = {
  activate(lobster) {
    // lobster is the plugin API object
    lobster.menu.add({
      label: '🎉 Hello',
      onClick: () => lobster.ui.toast('Hello!')
    });
  },
  deactivate() {
    // Cleanup
  }
};
```

## Plugin API

| API | Permission | Description |
|-----|-----------|-------------|
| `lobster.menu.add({label, onClick})` | — | Add right-click menu item |
| `lobster.ui.toast(msg, ms?)` | — | Show toast notification |
| `lobster.notify(content, {title})` | notification | System notification |
| `lobster.shell.exec(cmd)` | shell | Execute command (30s timeout, 10KB output) |
| `lobster.fetch(url)` | network | HTTP request (15s timeout, 50MB limit) |
| `lobster.status.get()` | — | Get lobster status/level/tokens |
| `lobster.config.get/set(key, val)` | — | Plugin-scoped config storage |
| `lobster.log(msg)` | — | Debug log to ~/lobster-baby-debug.log |

Full API docs: [lbhub.ai/#api-docs](https://lbhub.ai/#api-docs)

## Security

- Permission declarations checked per API call
- Shell command blacklist (rm -rf, sudo, etc.)
- 30s shell timeout, 10KB stdout cap
- Path traversal prevention
- Private IP blocking in fetch
- HTTPS-only plugin downloads
- 50MB download limit

## Publishing

1. Package your plugin folder as .zip
2. Login to [lbhub.ai](https://lbhub.ai)
3. Click avatar → Publish Plugin
4. Fill in details and upload

Include a `README.md` in the zip for auto-display on the detail page.
