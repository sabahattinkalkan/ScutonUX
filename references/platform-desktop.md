# Desktop Platform Patterns

## Table of Contents
- [Framework Comparison](#framework-comparison)
- [Electron](#electron)
- [Tauri](#tauri)
- [Desktop-Specific UX](#desktop-specific-ux)
- [Window Management](#window-management)
- [Keyboard and Shortcuts](#keyboard-and-shortcuts)
- [System Integration](#system-integration)
- [Anti-Patterns](#anti-patterns)
- [Checklist](#checklist)

## Framework Comparison

| Feature | Electron | Tauri |
|---------|----------|-------|
| Language | JS/TS (Node.js backend) | Rust backend, any frontend |
| Bundle size | ~80-150MB (includes Chromium) | ~2-10MB (uses system webview) |
| Memory | 80-200MB baseline | 20-40MB baseline |
| Native APIs | Via Node.js modules | Via Rust plugins |
| Auto-update | electron-updater | tauri-plugin-updater |
| Best for | Feature-rich apps, VS Code-like | Lightweight tools, performance-critical |
| Security | Process sandboxing | Strict CSP, capability-based |

### When to Choose
- **Electron**: Complex apps needing full Node.js access, consistent rendering across OS, large ecosystem
- **Tauri**: Small fast apps, security-focused, Rust backend capabilities, minimal bundle size

## Electron

### Project Structure
```
src/
├── main/               # Main process (Node.js)
│   ├── index.ts
│   ├── ipc-handlers.ts
│   └── menu.ts
├── preload/            # Preload scripts (bridge)
│   └── index.ts
├── renderer/           # Renderer (React/Vue/Svelte)
│   ├── App.tsx
│   ├── components/
│   └── pages/
└── shared/             # Shared types/utils
    └── types.ts
```

### IPC Communication
```typescript
// preload.ts — expose safe APIs to renderer
contextBridge.exposeInMainWorld('api', {
  readFile: (path: string) => ipcRenderer.invoke('read-file', path),
  onMenuAction: (cb: (action: string) => void) =>
    ipcRenderer.on('menu-action', (_, action) => cb(action)),
});
```

## Tauri

### Project Structure
```
src/           # Frontend (React/Vue/Svelte)
src-tauri/     # Rust backend
├── src/
│   ├── main.rs
│   ├── lib.rs
│   └── commands.rs   # IPC command handlers
├── Cargo.toml
├── tauri.conf.json   # App config, permissions
└── capabilities/     # Capability-based security
```

### Command Pattern
```rust
#[tauri::command]
fn read_file(path: String) -> Result<String, String> {
    std::fs::read_to_string(&path).map_err(|e| e.to_string())
}
```

```typescript
// Frontend invocation
import { invoke } from '@tauri-apps/api/core';
const content = await invoke<string>('read_file', { path: '/path/to/file' });
```

## Desktop-Specific UX

### Multi-Window
- Main window: Primary app content
- Secondary windows: Settings, preferences, detached panels
- Dialogs: Confirmation, file picker, about

### Layout Patterns
| Pattern | Use Case |
|---------|----------|
| Sidebar + Content | File managers, email clients, settings |
| Tab-based | Browsers, editors, terminals |
| Panel-based (resizable) | IDEs, design tools, dashboards |
| Toolbar + Canvas | Image editors, diagram tools |
| Master-Detail | List → detail view (contacts, email) |

### Density
Desktop UIs are denser than mobile:
- **Touch target**: 32px min (vs 44-48px mobile)
- **Font size**: 13-14px body (vs 16px mobile)
- **Spacing**: Tighter padding (8-12px vs 16-24px)
- **Information density**: More visible at once

## Window Management

### Standard Window Controls
```
Windows: Minimize | Maximize | Close (right side)
macOS:   Close | Minimize | Zoom (left side, traffic lights)
Linux:   Varies by DE (usually right side)
```

### Custom Titlebar
```css
/* Frameless window with custom titlebar */
.titlebar {
  -webkit-app-region: drag;      /* Draggable area */
  height: 32px;
  padding: 0 8px;
}
.titlebar button {
  -webkit-app-region: no-drag;   /* Clickable buttons */
}
```

### Responsive to Window Size
```css
/* Adapt layout to window width */
@media (max-width: 800px) { .sidebar { display: none; } }
@media (min-width: 1200px) { .panel { display: grid; grid-template-columns: 1fr 1fr; } }
```

## Keyboard and Shortcuts

### Essential Shortcuts
| Action | Windows/Linux | macOS |
|--------|--------------|-------|
| Save | Ctrl+S | Cmd+S |
| Undo/Redo | Ctrl+Z / Ctrl+Y | Cmd+Z / Cmd+Shift+Z |
| Find | Ctrl+F | Cmd+F |
| New | Ctrl+N | Cmd+N |
| Close | Ctrl+W | Cmd+W |
| Preferences | Ctrl+, | Cmd+, |
| Command palette | Ctrl+Shift+P | Cmd+Shift+P |

### Keyboard Navigation
- **Tab order**: Logical flow through all interactive elements
- **Arrow keys**: Navigate within component groups (tabs, menus, lists)
- **Escape**: Close modal, cancel action, deselect
- **Enter/Space**: Activate focused element
- **Focus visible**: Always show focus ring for keyboard users

### Shortcut Display
Show shortcuts in tooltips and menus:
```
File > Save    Ctrl+S
Edit > Undo    Ctrl+Z
```

## System Integration

### Tray Icon
```
- Minimize to tray (optional)
- Quick actions menu on right-click
- Status indicator (badge, color change)
```

### Notifications
```typescript
// Electron
new Notification({ title: 'Update Available', body: 'v2.1.0' }).show();
// Tauri
import { sendNotification } from '@tauri-apps/plugin-notification';
sendNotification({ title: 'Update Available', body: 'v2.1.0' });
```

### File Association
Register app to open specific file types (.myapp, .json, etc.)

### Auto-Update
Both Electron and Tauri support background auto-updates with user consent.

### Deep Links
Register custom URL scheme: `myapp://action/param`

## Anti-Patterns

- **Mobile patterns on desktop**: Hamburger menus, full-screen modals, oversized touch targets
- **No keyboard shortcuts**: Desktop users expect keyboard efficiency
- **Single window only**: Consider multi-window for complex workflows
- **Ignoring OS conventions**: macOS expects Cmd, Windows expects Ctrl, menus differ
- **Web-only thinking**: Use native file dialogs, system notifications, drag-and-drop
- **Huge bundles**: Electron apps often bloat — audit dependencies, tree-shake
- **No offline mode**: Desktop apps should work without internet when possible

## Checklist

- [ ] Framework selected (Electron vs Tauri) with justification
- [ ] Window management: titlebar, resize, multi-window
- [ ] Keyboard shortcuts defined and documented
- [ ] Tab/focus navigation for all interactive elements
- [ ] System tray integration if applicable
- [ ] Native file dialogs for open/save
- [ ] Auto-update mechanism configured
- [ ] OS-specific conventions respected (macOS/Windows/Linux)
- [ ] Dense layout with appropriate touch targets (32px min)
- [ ] Menu bar with standard shortcuts (File, Edit, View, Help)
