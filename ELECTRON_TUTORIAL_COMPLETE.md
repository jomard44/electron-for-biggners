# Complete Electron.js Tutorial: From Zero to Desktop App

**A comprehensive guide to building desktop applications with Electron.js**

---

## Table of Contents

- [1. What is Electron?](#what-is-electron)
- [2. Project Setup](#project-setup)
- [3. Electron Architecture](#electron-architecture)
- [4. Main Process Deep Dive](#main-process)
- [5. Renderer Process](#renderer-process)
- [6. Preload Scripts - The Security Bridge](#preload-scripts)
- [7. IPC Communication Patterns](#ipc-communication)
- [8. File System Operations](#file-system)
- [9. Common Issues & Solutions](#troubleshooting)
- [10. Security Best Practices](#security)
- [11. Complete Working Example](#complete-example)
- [12. Next Steps](#next-steps)

---

## 1. What is Electron? {#what-is-electron}

### Overview

Electron is a framework that lets you build desktop applications using web technologies like HTML, CSS, and JavaScript. It combines the Chromium rendering engine with the Node.js runtime.

### Popular Apps Built with Electron

- Visual Studio Code
- Discord
- Slack
- WhatsApp Desktop
- Spotify Desktop
- Figma Desktop

### Why Use Electron?

✅ **Cross-platform**: Write once, run on Windows, Mac, Linux  
✅ **Familiar technologies**: Use HTML, CSS, JavaScript  
✅ **Rich ecosystem**: Access to npm packages  
✅ **Native OS integration**: File system, notifications, menus  
✅ **Fast development**: Leverage web development skills

### How Electron Works

```
Web Technologies (HTML/CSS/JS) + Node.js + Chromium = Desktop App
```

---

## 2. Project Setup {#project-setup}

### Step 1: Create Project Directory

```bash
mkdir electron-practice
cd electron-practice
```

### Step 2: Initialize npm Project

```bash
npm init -y
```

### Step 3: Install Electron

```bash
npm install electron --save-dev
```

### Step 4: Configure package.json

```json
{
  "name": "electron-practice",
  "version": "1.0.0",
  "description": "Learning Electron",
  "main": "src/main.js",
  "type": "module",
  "scripts": {
    "start": "electron .",
    "dev": "electron . --dev"
  },
  "devDependencies": {
    "electron": "^latest"
  }
}
```

**Key Configuration Points:**

- `"main"`: Entry point for your app
- `"type": "module"`: Enables ES6 imports in main process
- `"start"` script: Command to launch your app

### Step 5: Create Project Structure

```
electron-practice/
├── package.json
├── src/
│   ├── main.js          # Main process (Node.js)
│   ├── preload.js       # Security bridge
│   ├── index.html       # UI markup
│   └── index.js         # UI logic
└── README.md
```

---

## 3. Electron Architecture {#electron-architecture}

### The Multi-Process Model

Electron uses multiple processes for security and stability:

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Main Process  │    │  Preload Script  │    │ Renderer Process│
│                 │    │                  │    │                 │
│ • Node.js APIs  │◄───┤ • Context Bridge │────┤ • Web APIs      │
│ • File System   │    │ • IPC Bridge     │    │ • DOM           │
│ • OS Integration│    │ • Security Layer │    │ • User Interface│
│ • App Lifecycle │    │ • Safe Exposure  │    │ • Event Handlers│
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

### Process Responsibilities

#### Main Process

- **Purpose**: Controls application lifecycle and creates renderer processes
- **Capabilities**:
  - Full Node.js API access
  - File system operations
  - Native OS APIs
  - Window management
  - Menu creation
  - Security-sensitive operations

#### Renderer Process

- **Purpose**: Displays the user interface using web technologies
- **Capabilities**:
  - HTML/CSS rendering
  - DOM manipulation
  - Web APIs (limited for security)
  - User interactions
- **Restrictions**:
  - No direct Node.js access
  - No file system access
  - Must communicate through preload scripts

#### Preload Script

- **Purpose**: Secure bridge between main and renderer processes
- **Capabilities**:
  - Access to both Node.js and web APIs
  - Context bridge creation
  - API exposure to renderer
- **Security**:
  - Runs before renderer loads
  - Cannot be modified by renderer
  - Provides controlled access

---

## 4. Main Process Deep Dive {#main-process}

### Basic Main Process Structure

```javascript
// src/main.js
import { app, BrowserWindow, ipcMain } from "electron";
import path from "path";
import { fileURLToPath } from "url";
import fs from "fs";

// ES Module compatibility for __dirname
const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

// Create the main application window
const createWindow = () => {
  let win = new BrowserWindow({
    width: 1000,
    height: 700,
    webPreferences: {
      contextIsolation: true, // Security: Isolate context
      nodeIntegration: false, // Security: Disable Node.js in renderer
      preload: path.join(__dirname, "preload.js"), // Load preload script
    },
  });

  // Load the HTML file
  win.loadFile(path.join(__dirname, "index.html"));

  // Open Developer Tools (for development only)
  // win.webContents.openDevTools();
};

// Application lifecycle events
app.whenReady().then(() => {
  createWindow();

  // macOS: Re-create window when dock icon is clicked
  app.on("activate", () => {
    if (BrowserWindow.getAllWindows().length === 0) {
      createWindow();
    }
  });
});

// Quit when all windows are closed (except on macOS)
app.on("window-all-closed", () => {
  if (process.platform !== "darwin") {
    app.quit();
  }
});

// IPC Handlers (covered in detail later)
ipcMain.handle("send-text", (event, text) => {
  console.log("Received text:", text);
  try {
    fs.writeFileSync(path.join(__dirname, "text.txt"), text);
    return { success: true, message: "Text saved successfully" };
  } catch (error) {
    console.error("Error writing text file:", error);
    return { success: false, error: error.message };
  }
});

ipcMain.on("send-num", (event, num) => {
  console.log("Received number:", num);
  try {
    fs.writeFileSync(path.join(__dirname, "num.txt"), num.toString());
  } catch (error) {
    console.error("Error writing number file:", error);
  }
});
```

### Key Concepts Explained

#### ES Module \_\_dirname Fix

```javascript
const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);
```

**Why needed?**: In ES modules, `__dirname` doesn't exist by default  
**What it does**: Recreates the directory path for the current file

#### Security Configuration

```javascript
webPreferences: {
  contextIsolation: true,    // Prevents renderer from accessing Node.js
  nodeIntegration: false,    // Additional security layer
  preload: path.join(__dirname, "preload.js") // Safe communication bridge
}
```

**Security Principles:**

- `contextIsolation: true` - Creates isolated context for renderer
- `nodeIntegration: false` - Prevents renderer from accessing Node.js APIs directly
- `preload` - Provides controlled, secure API access

#### Application Lifecycle

```javascript
// App ready - create initial window
app.whenReady().then(() => {
  createWindow();
});

// All windows closed - quit app (except macOS)
app.on("window-all-closed", () => {
  if (process.platform !== "darwin") {
    app.quit();
  }
});

// macOS - recreate window when clicking dock icon
app.on("activate", () => {
  if (BrowserWindow.getAllWindows().length === 0) {
    createWindow();
  }
});
```

---

## 5. Renderer Process {#renderer-process}

### HTML Structure

```html
<!-- src/index.html -->
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Electron Practice App</title>
    <script src="index.js" defer></script>
    <style>
      body {
        font-family: Arial, sans-serif;
        max-width: 600px;
        margin: 50px auto;
        padding: 20px;
      }

      .input-group {
        margin: 20px 0;
      }

      input {
        width: 100%;
        padding: 10px;
        margin: 5px 0;
        border: 1px solid #ddd;
        border-radius: 4px;
      }

      button {
        background-color: #007bff;
        color: white;
        padding: 10px 20px;
        border: none;
        border-radius: 4px;
        cursor: pointer;
        font-size: 16px;
      }

      button:hover {
        background-color: #0056b3;
      }

      .status {
        margin: 10px 0;
        font-weight: bold;
      }
    </style>
  </head>
  <body>
    <h1>🚀 Electron Desktop App</h1>

    <div class="input-group">
      <label for="input_value">Enter Text:</label>
      <input
        id="input_value"
        type="text"
        placeholder="Type some text here..."
      />
      <p id="new_text" class="status">Ready to save text...</p>
    </div>

    <div class="input-group">
      <label for="num">Enter Number:</label>
      <input id="num" type="number" placeholder="Enter a number..." />
      <p id="new_text2" class="status">Ready to save number...</p>
    </div>

    <button id="btn" type="button">💾 Save Data to Files</button>

    <div id="result" class="status"></div>
  </body>
</html>
```

### JavaScript Logic

```javascript
// src/index.js
// Get DOM elements
const input = document.querySelector("#input_value");
const btn = document.querySelector("#btn");
const pText = document.querySelector("#new_text");
const pText2 = document.querySelector("#new_text2");
const num = document.querySelector("#num");
const result = document.querySelector("#result");

// Button click handler
btn.addEventListener("click", async () => {
  console.log("🔘 Button clicked!");

  // Check if API is available
  if (!window.api) {
    console.error(
      "❌ window.api is not available! Preload script may not be working."
    );
    result.textContent = "❌ API not available!";
    result.style.color = "red";
    return;
  }

  // Get input values
  const textValue = input.value.trim();
  const numValue = num.value.trim();

  // Validate inputs
  if (!textValue && !numValue) {
    result.textContent = "⚠️ Please enter some text or number!";
    result.style.color = "orange";
    return;
  }

  // Update UI
  if (textValue) {
    pText.textContent = `Text to save: "${textValue}"`;
  }
  if (numValue) {
    pText2.textContent = `Number to save: ${numValue}`;
  }

  try {
    // Send text to main process (request-response)
    if (textValue) {
      console.log("📤 Sending text:", textValue);
      const textResult = await window.api.sendText(textValue);
      console.log("📥 Text result:", textResult);

      if (textResult.success) {
        result.textContent = "✅ Text saved successfully!";
        result.style.color = "green";
      } else {
        result.textContent = `❌ Text save failed: ${textResult.error}`;
        result.style.color = "red";
      }
    }

    // Send number to main process (fire-and-forget)
    if (numValue) {
      console.log("📤 Sending number:", numValue);
      window.api.sendNum(parseInt(numValue));

      if (textValue) {
        result.textContent += " | Number saved too!";
      } else {
        result.textContent = "✅ Number saved successfully!";
        result.style.color = "green";
      }
    }
  } catch (error) {
    console.error("❌ Error sending data:", error);
    result.textContent = `❌ Error: ${error.message}`;
    result.style.color = "red";
  }
});

// Debug: Check API availability on page load
window.addEventListener("DOMContentLoaded", () => {
  console.log("🌐 DOM loaded. window.api available:", !!window.api);
  if (window.api) {
    console.log("🔧 Available API methods:", Object.keys(window.api));
    result.textContent = "✅ App loaded successfully!";
    result.style.color = "green";
  } else {
    console.error("❌ window.api not found!");
    result.textContent = "❌ API initialization failed!";
    result.style.color = "red";
  }
});

// Clear result message when user starts typing
input.addEventListener("input", () => {
  if (result.textContent.includes("saved")) {
    result.textContent = "";
  }
});

num.addEventListener("input", () => {
  if (result.textContent.includes("saved")) {
    result.textContent = "";
  }
});
```

### Renderer Process Key Points

1. **No Node.js Access**: Cannot use `require()`, `fs`, `path`, etc.
2. **DOM Manipulation**: Full access to web APIs and DOM
3. **Event Handling**: Standard web event listeners
4. **API Communication**: Must use exposed APIs from preload script
5. **Security Restricted**: Cannot access file system directly

---

## 6. Preload Scripts - The Security Bridge {#preload-scripts}

### Why Preload Scripts Are Essential

Without preload scripts:

- Renderer cannot communicate with main process securely
- Would need to enable `nodeIntegration` (major security risk)
- No controlled API exposure

With preload scripts:

- Secure communication bridge
- Controlled API exposure
- Maintains security boundaries

### Preload Script Implementation

```javascript
// src/preload.js
// CRITICAL: Preload scripts MUST use CommonJS, not ES modules
const { contextBridge, ipcRenderer } = require("electron");

// Wait for DOM to be ready
window.addEventListener("DOMContentLoaded", () => {
  console.log("🔧 Preload script running!");

  // Expose secure API to renderer process
  contextBridge.exposeInMainWorld("api", {
    // Method for request-response communication
    sendText: (text) => {
      console.log("📤 sendText called with:", text);
      // Validate input
      if (typeof text !== "string") {
        throw new Error("Text must be a string");
      }
      return ipcRenderer.invoke("send-text", text);
    },

    // Method for fire-and-forget communication
    sendNum: (num) => {
      console.log("📤 sendNum called with:", num);
      // Validate input
      if (typeof num !== "number" && !Number.isInteger(parseInt(num))) {
        throw new Error("Must be a valid number");
      }
      return ipcRenderer.send("send-num", num);
    },

    // Additional utility methods
    getAppVersion: () => ipcRenderer.invoke("get-app-version"),

    // Event listener for main process messages
    onMainMessage: (callback) => {
      ipcRenderer.on("main-message", callback);
    },
  });

  console.log("✅ API exposed to window.api");
  console.log("🔧 Available methods:", Object.keys(window.api || {}));
});
```

### Critical Preload Script Rules

#### 1. Use CommonJS Syntax

```javascript
// ✅ Correct
const { contextBridge, ipcRenderer } = require("electron");

// ❌ Wrong - Will cause "Cannot use import statement outside a module" error
import { contextBridge, ipcRenderer } from "electron";
```

#### 2. Context Bridge API Exposure

```javascript
// ✅ Correct - Exposes limited, controlled API
contextBridge.exposeInMainWorld("api", {
  saveFile: (data) => ipcRenderer.invoke("save-file", data),
});

// ❌ Wrong - Exposes entire Node.js (security risk)
contextBridge.exposeInMainWorld("node", {
  fs: require("fs"),
  path: require("path"),
});
```

#### 3. Input Validation

```javascript
// ✅ Good - Validates input before sending to main process
sendText: (text) => {
  if (typeof text !== "string" || text.trim().length === 0) {
    throw new Error("Invalid text input");
  }
  return ipcRenderer.invoke("send-text", text.trim());
};
```

### Security Benefits of Preload Scripts

1. **Controlled Access**: Only expose what renderer needs
2. **Input Validation**: Validate data before sending to main process
3. **API Abstraction**: Hide IPC complexity from renderer
4. **Type Safety**: Ensure correct data types
5. **Error Handling**: Centralized error management

---

## 7. IPC Communication Patterns {#ipc-communication}

### Understanding IPC (Inter-Process Communication)

IPC allows secure communication between main and renderer processes. Electron provides two main patterns:

### Pattern 1: Request-Response (invoke/handle)

**Use case**: When you need a response from the main process

```javascript
// 📋 Flow: Renderer → Preload → Main → Preload → Renderer

// 1. Renderer Process (via preload API)
const result = await window.api.sendText("Hello World");
console.log(result); // { success: true, message: "Text saved" }

// 2. Preload Script
sendText: (text) => ipcRenderer.invoke("send-text", text);

// 3. Main Process
ipcMain.handle("send-text", (event, text) => {
  // Process the request
  try {
    fs.writeFileSync("data.txt", text);
    return { success: true, message: "Text saved successfully" }; // ← Returns response
  } catch (error) {
    return { success: false, error: error.message };
  }
});
```

**Characteristics:**

- ✅ Returns a response
- ✅ Can handle errors
- ✅ Uses Promises/async-await
- ✅ Good for operations that need confirmation

### Pattern 2: Fire-and-Forget (send/on)

**Use case**: When you just need to notify the main process

```javascript
// 📋 Flow: Renderer → Preload → Main (no response)

// 1. Renderer Process (via preload API)
window.api.sendNum(42); // No return value

// 2. Preload Script
sendNum: (num) => ipcRenderer.send("send-num", num);

// 3. Main Process
ipcMain.on("send-num", (event, num) => {
  // Process the notification
  console.log("Received number:", num);
  fs.writeFileSync("number.txt", num.toString());
  // ❌ Cannot return values with ipcMain.on()
});
```

**Characteristics:**

- ❌ No return value
- ❌ No error feedback to renderer
- ✅ Faster (no round trip)
- ✅ Good for logging, fire-and-forget operations

### Real-World Example: File Operations

```javascript
// === MAIN PROCESS ===
import fs from "fs";
import path from "path";

// Request-Response: Save and confirm
ipcMain.handle("save-file", async (event, filename, content) => {
  try {
    const filePath = path.join(__dirname, filename);
    await fs.promises.writeFile(filePath, content);
    const stats = await fs.promises.stat(filePath);

    return {
      success: true,
      message: `File saved: ${filename}`,
      size: stats.size,
      path: filePath,
    };
  } catch (error) {
    return {
      success: false,
      error: error.message,
    };
  }
});

// Fire-and-Forget: Log activity
ipcMain.on("log-activity", (event, activity) => {
  const timestamp = new Date().toISOString();
  console.log(`[${timestamp}] ${activity}`);

  // Append to log file (no response needed)
  fs.appendFile("activity.log", `${timestamp}: ${activity}\n`, (err) => {
    if (err) console.error("Log write failed:", err);
  });
});

// === PRELOAD SCRIPT ===
contextBridge.exposeInMainWorld("fileAPI", {
  // Request-Response
  saveFile: (filename, content) => {
    return ipcRenderer.invoke("save-file", filename, content);
  },

  // Fire-and-Forget
  logActivity: (activity) => {
    ipcRenderer.send("log-activity", activity);
  },
});

// === RENDERER PROCESS ===
// Save file with confirmation
async function saveDocument() {
  try {
    const result = await window.fileAPI.saveFile("document.txt", "Hello World");

    if (result.success) {
      console.log("✅", result.message);
      console.log("📊 File size:", result.size, "bytes");
    } else {
      console.error("❌ Save failed:", result.error);
    }
  } catch (error) {
    console.error("❌ Network error:", error);
  }
}

// Log activity (no confirmation needed)
function logUserAction(action) {
  window.fileAPI.logActivity(`User performed: ${action}`);
}
```

### When to Use Each Pattern

| Pattern           | Use Cases                                   | Examples                                     |
| ----------------- | ------------------------------------------- | -------------------------------------------- |
| **invoke/handle** | Need response, error handling, confirmation | File operations, database queries, API calls |
| **send/on**       | Fire-and-forget, logging, notifications     | Analytics, logging, background tasks         |

---

## 8. File System Operations {#file-system}

### Why File Operations Must Happen in Main Process

**Security Principle**: Renderer processes cannot access the file system directly

```javascript
// ❌ This won't work in renderer process
const fs = require("fs"); // Error: require is not defined

// ✅ This works in main process
import fs from "fs";
```

### File Operation Patterns

#### Synchronous Operations (Blocking)

```javascript
// Main Process
ipcMain.handle("save-file-sync", (event, filename, content) => {
  try {
    const filePath = path.join(__dirname, filename);
    fs.writeFileSync(filePath, content); // ← Blocks until complete
    const stats = fs.statSync(filePath);

    return {
      success: true,
      message: "File saved synchronously",
      size: stats.size,
    };
  } catch (error) {
    return {
      success: false,
      error: error.message,
    };
  }
});
```

**Pros**: Simple, immediate result  
**Cons**: Blocks the main process, can freeze UI

#### Asynchronous Operations (Non-blocking)

```javascript
// Main Process
ipcMain.handle("save-file-async", async (event, filename, content) => {
  try {
    const filePath = path.join(__dirname, filename);
    await fs.promises.writeFile(filePath, content); // ← Non-blocking
    const stats = await fs.promises.stat(filePath);

    return {
      success: true,
      message: "File saved asynchronously",
      size: stats.size,
    };
  } catch (error) {
    return {
      success: false,
      error: error.message,
    };
  }
});
```

**Pros**: Non-blocking, better performance  
**Cons**: Slightly more complex

### Complete File Operations Example

```javascript
// === MAIN PROCESS: File Operations ===
import fs from "fs";
import path from "path";
import os from "os";

// Create data directory if it doesn't exist
const dataDir = path.join(__dirname, "data");
if (!fs.existsSync(dataDir)) {
  fs.mkdirSync(dataDir, { recursive: true });
}

// Save text file
ipcMain.handle("save-text", async (event, text) => {
  try {
    const filename = `text_${Date.now()}.txt`;
    const filePath = path.join(dataDir, filename);

    await fs.promises.writeFile(filePath, text, "utf8");
    const stats = await fs.promises.stat(filePath);

    console.log(`✅ Text saved: ${filename}`);
    return {
      success: true,
      message: `Text saved as ${filename}`,
      filename,
      size: stats.size,
      path: filePath,
    };
  } catch (error) {
    console.error("❌ Error saving text:", error);
    return {
      success: false,
      error: error.message,
    };
  }
});

// Save number file
ipcMain.handle("save-number", async (event, number) => {
  try {
    const filename = `number_${Date.now()}.txt`;
    const filePath = path.join(dataDir, filename);

    await fs.promises.writeFile(filePath, number.toString(), "utf8");

    console.log(`✅ Number saved: ${filename}`);
    return {
      success: true,
      message: `Number saved as ${filename}`,
      filename,
      value: number,
    };
  } catch (error) {
    console.error("❌ Error saving number:", error);
    return {
      success: false,
      error: error.message,
    };
  }
});

// Read saved files
ipcMain.handle("list-files", async (event) => {
  try {
    const files = await fs.promises.readdir(dataDir);
    const fileDetails = [];

    for (const filename of files) {
      const filePath = path.join(dataDir, filename);
      const stats = await fs.promises.stat(filePath);
      const content = await fs.promises.readFile(filePath, "utf8");

      fileDetails.push({
        name: filename,
        size: stats.size,
        created: stats.birthtime,
        content: content.substring(0, 50) + (content.length > 50 ? "..." : ""),
      });
    }

    return { success: true, files: fileDetails };
  } catch (error) {
    return { success: false, error: error.message };
  }
});

// Delete file
ipcMain.handle("delete-file", async (event, filename) => {
  try {
    const filePath = path.join(dataDir, filename);
    await fs.promises.unlink(filePath);

    return { success: true, message: `${filename} deleted` };
  } catch (error) {
    return { success: false, error: error.message };
  }
});
```

### File Operation Best Practices

1. **Always use try-catch blocks**
2. **Validate file paths** to prevent directory traversal attacks
3. **Use async operations** when possible
4. **Provide meaningful error messages**
5. **Check file permissions** before operations
6. **Sanitize user input** in filenames

```javascript
// Good: Path validation
ipcMain.handle("save-user-file", async (event, filename, content) => {
  // Sanitize filename
  const safeFilename = filename.replace(/[^a-z0-9.-]/gi, "_");

  // Ensure file stays in safe directory
  const filePath = path.join(dataDir, path.basename(safeFilename));

  // Validate path is within allowed directory
  if (!filePath.startsWith(dataDir)) {
    return { success: false, error: "Invalid file path" };
  }

  // Proceed with file operation...
});
```

---

## 9. Common Issues & Solutions {#troubleshooting}

### Issue 1: "Cannot use import statement outside a module"

**Problem**: Using ES module syntax in preload script

```javascript
// ❌ This causes the error
import { contextBridge, ipcRenderer } from "electron";
```

**Solution**: Use CommonJS syntax in preload scripts

```javascript
// ✅ This works
const { contextBridge, ipcRenderer } = require("electron");
```

**Why**: Preload scripts run in a different context that doesn't support ES modules

---

### Issue 2: "window.api is not available"

**Problem**: Preload script not loading or API not being exposed

**Debugging steps**:

```javascript
// 1. Check preload script path in main.js
const createWindow = () => {
  let win = new BrowserWindow({
    webPreferences: {
      contextIsolation: true,
      nodeIntegration: false,
      preload: path.join(__dirname, "preload.js"), // ← Verify this path
    },
  });
};

// 2. Add logging to preload script
window.addEventListener("DOMContentLoaded", () => {
  console.log("🔧 Preload script loaded!"); // Should appear in DevTools

  contextBridge.exposeInMainWorld("api", {
    test: () => "API is working!",
  });

  console.log("✅ API exposed");
});

// 3. Test in renderer process
window.addEventListener("DOMContentLoaded", () => {
  console.log("API available:", !!window.api);
  if (window.api && window.api.test) {
    console.log("Test result:", window.api.test());
  }
});
```

**Common causes**:

- Incorrect preload script path
- Syntax error in preload script
- Preload script not using CommonJS
- DevTools not showing console errors

---

### Issue 3: Files Not Being Created

**Problem**: File operations appear to work but no files are created

**Debugging approach**:

```javascript
// Add comprehensive logging
ipcMain.handle("save-text", (event, text) => {
  console.log("📤 Received text:", text);
  console.log("📁 Saving to directory:", __dirname);

  const filePath = path.join(__dirname, "text.txt");
  console.log("🗂️ Full file path:", filePath);

  try {
    fs.writeFileSync(filePath, text);
    console.log("✅ File written successfully");

    // Verify file exists
    if (fs.existsSync(filePath)) {
      const content = fs.readFileSync(filePath, "utf8");
      console.log("📖 File content verified:", content);
      return { success: true, message: "File saved and verified" };
    } else {
      console.log("❌ File not found after write");
      return { success: false, error: "File not created" };
    }
  } catch (error) {
    console.error("❌ File write error:", error);
    return { success: false, error: error.message };
  }
});
```

**Check these locations**:

- Same directory as `main.js`
- Project root directory
- User's home directory (if using `os.homedir()`)

---

### Issue 4: IPC Not Working

**Problem**: Button clicks don't trigger IPC calls

**Step-by-step debugging**:

```javascript
// 1. Verify button event listener
btn.addEventListener("click", () => {
  console.log("🔘 Button clicked!"); // Should appear in DevTools

  // 2. Check API availability
  if (!window.api) {
    console.error("❌ window.api not available");
    return;
  }

  // 3. Test API call
  try {
    console.log("📤 Calling API...");
    window.api.sendText("test").then((result) => {
      console.log("📥 API result:", result);
    });
  } catch (error) {
    console.error("❌ API call failed:", error);
  }
});

// 4. Verify IPC handler in main process
ipcMain.handle("send-text", (event, text) => {
  console.log("📨 IPC handler called with:", text); // Should appear in terminal
  return { success: true, received: text };
});
```

---

### Issue 5: Permission Errors

**Problem**: File operations fail due to permissions

```javascript
// Solution: Use user directories instead of app directory
import os from "os";

// Save to user's documents folder
const userDocuments = path.join(os.homedir(), "Documents", "MyElectronApp");

// Create directory if it doesn't exist
if (!fs.existsSync(userDocuments)) {
  fs.mkdirSync(userDocuments, { recursive: true });
}

// Save file to user directory
const filePath = path.join(userDocuments, "data.txt");
```

---

### Debugging Tools & Techniques

#### 1. DevTools Console

```javascript
// Open DevTools programmatically
win.webContents.openDevTools();

// Or use keyboard shortcut: Cmd+Option+I (Mac) / Ctrl+Shift+I (Windows/Linux)
```

#### 2. Main Process Logging

```javascript
// Logs appear in terminal where you ran `npm start`
console.log("Main process log");
console.error("Main process error");
```

#### 3. Renderer Process Logging

```javascript
// Logs appear in DevTools Console
console.log("Renderer process log");
console.error("Renderer process error");
```

#### 4. Network Tab

- Check for failed resource loads
- Verify preload script loading

#### 5. Application Tab

- Check Local Storage
- Inspect Service Workers (if any)

---

## 10. Security Best Practices {#security}

### Essential Security Configuration

```javascript
// ✅ Secure configuration
new BrowserWindow({
  webPreferences: {
    contextIsolation: true, // ✅ Always enable
    nodeIntegration: false, // ✅ Always disable
    enableRemoteModule: false, // ✅ Always disable
    preload: path.join(__dirname, "preload.js"), // ✅ Use preload scripts
  },
});

// ❌ Insecure configuration
new BrowserWindow({
  webPreferences: {
    contextIsolation: false, // ❌ Security risk
    nodeIntegration: true, // ❌ Major security risk
    enableRemoteModule: true, // ❌ Deprecated and insecure
  },
});
```

### Security Principles

#### 1. Never Enable Node Integration

```javascript
// ❌ This gives renderer full Node.js access
webPreferences: {
  nodeIntegration: true  // DON'T DO THIS
}

// ✅ This keeps renderer secure
webPreferences: {
  nodeIntegration: false,
  contextIsolation: true,
  preload: path.join(__dirname, "preload.js")
}
```

#### 2. Always Use Context Isolation

```javascript
// ✅ Isolated context - secure
webPreferences: {
  contextIsolation: true;
}
```

#### 3. Validate All Input

```javascript
// Preload script input validation
contextBridge.exposeInMainWorld("api", {
  saveFile: (filename, content) => {
    // Validate filename
    if (typeof filename !== "string" || filename.trim().length === 0) {
      throw new Error("Invalid filename");
    }

    // Sanitize filename
    const safeFilename = filename.replace(/[^a-z0-9.-]/gi, "_");

    // Validate content
    if (typeof content !== "string") {
      throw new Error("Content must be string");
    }

    return ipcRenderer.invoke("save-file", safeFilename, content);
  },
});

// Main process validation
ipcMain.handle("save-file", (event, filename, content) => {
  // Additional server-side validation
  if (!filename || !content) {
    return { success: false, error: "Missing required parameters" };
  }

  // Path traversal protection
  const safePath = path.join(dataDir, path.basename(filename));
  if (!safePath.startsWith(dataDir)) {
    return { success: false, error: "Invalid file path" };
  }

  // Proceed with file operation...
});
```

#### 4. Minimize API Surface

```javascript
// ✅ Good: Minimal, specific API
contextBridge.exposeInMainWorld("api", {
  saveUserData: (data) => ipcRenderer.invoke("save-user-data", data),
  loadUserData: () => ipcRenderer.invoke("load-user-data"),
});

// ❌ Bad: Exposing entire Node.js modules
contextBridge.exposeInMainWorld("nodeAPI", {
  fs: require("fs"),
  path: require("path"),
  os: require("os"),
});
```

#### 5. Content Security Policy

```html
<!-- Add to index.html -->
<meta
  http-equiv="Content-Security-Policy"
  content="
  default-src 'self';
  script-src 'self' 'unsafe-inline';
  style-src 'self' 'unsafe-inline';
  img-src 'self' data:;
"
/>
```

### Advanced Security Measures

#### 1. Disable Node Integration in Sub-frames

```javascript
new BrowserWindow({
  webPreferences: {
    contextIsolation: true,
    nodeIntegration: false,
    nodeIntegrationInSubFrames: false, // Disable for iframes too
  },
});
```

#### 2. Validate URLs

```javascript
// Prevent navigation to external sites
win.webContents.on("will-navigate", (event, url) => {
  if (!url.startsWith("file://")) {
    event.preventDefault();
  }
});
```

#### 3. Handle External Links Safely

```javascript
// Open external links in default browser
win.webContents.setWindowOpenHandler(({ url }) => {
  shell.openExternal(url);
  return { action: "deny" };
});
```

---

## 11. Complete Working Example {#complete-example}

Here's our complete, working Electron application:

### Project Structure

```
electron-practice/
├── package.json
├── src/
│   ├── main.js          # Main process
│   ├── preload.js       # Security bridge
│   ├── index.html       # User interface
│   ├── index.js         # UI logic
│   ├── text.txt         # Generated file
│   └── num.txt          # Generated file
└── node_modules/
```

### package.json

```json
{
  "name": "electron-practice",
  "version": "1.0.0",
  "description": "Learning Electron.js - Complete Tutorial",
  "main": "src/main.js",
  "type": "module",
  "scripts": {
    "start": "electron .",
    "dev": "electron . --dev",
    "build": "electron-builder"
  },
  "keywords": ["electron", "desktop", "tutorial"],
  "author": "Your Name",
  "license": "MIT",
  "devDependencies": {
    "electron": "^27.0.0"
  }
}
```

### src/main.js (Main Process)

```javascript
import { app, BrowserWindow, ipcMain } from "electron";
import path from "path";
import { fileURLToPath } from "url";
import fs from "fs";

// ES Module compatibility for __dirname
const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

// Create the main application window
const createWindow = () => {
  let win = new BrowserWindow({
    width: 1000,
    height: 700,
    webPreferences: {
      contextIsolation: true, // Security: Isolate context
      nodeIntegration: false, // Security: Disable Node.js in renderer
      preload: path.join(__dirname, "preload.js"), // Load preload script
    },
  });

  // Load the HTML file
  win.loadFile(path.join(__dirname, "index.html"));

  // Open Developer Tools in development
  if (process.env.NODE_ENV === "development") {
    win.webContents.openDevTools();
  }
};

// Application lifecycle events
app.whenReady().then(() => {
  createWindow();

  // macOS: Re-create window when dock icon is clicked
  app.on("activate", () => {
    if (BrowserWindow.getAllWindows().length === 0) {
      createWindow();
    }
  });
});

// Quit when all windows are closed (except on macOS)
app.on("window-all-closed", () => {
  if (process.platform !== "darwin") {
    app.quit();
  }
});

// IPC Handler: Save text file (Request-Response pattern)
ipcMain.handle("send-text", (event, text) => {
  console.log("📨 Received text:", text);
  try {
    const filePath = path.join(__dirname, "text.txt");
    fs.writeFileSync(filePath, text);
    console.log("✅ Text file saved successfully");

    return {
      success: true,
      message: "Text saved successfully",
      path: filePath,
    };
  } catch (error) {
    console.error("❌ Error writing text file:", error);
    return {
      success: false,
      error: error.message,
    };
  }
});

// IPC Handler: Save number file (Fire-and-Forget pattern)
ipcMain.on("send-num", (event, num) => {
  console.log("📨 Received number:", num);
  try {
    const filePath = path.join(__dirname, "num.txt");
    fs.writeFileSync(filePath, num.toString());
    console.log("✅ Number file saved successfully");
  } catch (error) {
    console.error("❌ Error writing number file:", error);
  }
});

// Additional IPC Handler: Get app version
ipcMain.handle("get-app-version", () => {
  return app.getVersion();
});
```

### src/preload.js (Security Bridge)

```javascript
// CRITICAL: Use CommonJS syntax, not ES modules
const { contextBridge, ipcRenderer } = require("electron");

window.addEventListener("DOMContentLoaded", () => {
  console.log("🔧 Preload script running!");

  // Expose secure API to renderer process
  contextBridge.exposeInMainWorld("api", {
    // Request-Response: Send text and get confirmation
    sendText: (text) => {
      console.log("📤 sendText called with:", text);
      // Input validation
      if (typeof text !== "string" || text.trim().length === 0) {
        throw new Error("Text must be a non-empty string");
      }
      return ipcRenderer.invoke("send-text", text.trim());
    },

    // Fire-and-Forget: Send number (no response expected)
    sendNum: (num) => {
      console.log("📤 sendNum called with:", num);
      // Input validation
      const number = parseInt(num);
      if (isNaN(number)) {
        throw new Error("Must be a valid number");
      }
      return ipcRenderer.send("send-num", number);
    },

    // Additional API: Get app version
    getVersion: () => {
      return ipcRenderer.invoke("get-app-version");
    },
  });

  console.log("✅ API exposed to window.api");
});
```

### src/index.html (User Interface)

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Electron Practice App - Complete Tutorial</title>

    <!-- Content Security Policy -->
    <meta
      http-equiv="Content-Security-Policy"
      content="
        default-src 'self';
        script-src 'self' 'unsafe-inline';
        style-src 'self' 'unsafe-inline';
        img-src 'self' data:;
    "
    />

    <script src="index.js" defer></script>

    <style>
      body {
        font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
          sans-serif;
        max-width: 800px;
        margin: 0 auto;
        padding: 40px 20px;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        color: white;
        min-height: 100vh;
      }

      .container {
        background: rgba(255, 255, 255, 0.1);
        padding: 30px;
        border-radius: 15px;
        backdrop-filter: blur(10px);
        box-shadow: 0 8px 32px rgba(31, 38, 135, 0.37);
      }

      h1 {
        text-align: center;
        margin-bottom: 30px;
        font-size: 2.5em;
        text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
      }

      .input-group {
        margin: 25px 0;
        padding: 20px;
        background: rgba(255, 255, 255, 0.1);
        border-radius: 10px;
      }

      label {
        display: block;
        margin-bottom: 8px;
        font-weight: 600;
        font-size: 1.1em;
      }

      input {
        width: 100%;
        padding: 12px;
        border: none;
        border-radius: 8px;
        font-size: 16px;
        background: rgba(255, 255, 255, 0.9);
        box-sizing: border-box;
      }

      input:focus {
        outline: none;
        box-shadow: 0 0 0 3px rgba(255, 255, 255, 0.3);
      }

      button {
        background: linear-gradient(45deg, #ff6b6b, #ee5a24);
        color: white;
        padding: 15px 30px;
        border: none;
        border-radius: 25px;
        cursor: pointer;
        font-size: 18px;
        font-weight: 600;
        display: block;
        margin: 30px auto;
        transition: all 0.3s ease;
        box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
      }

      button:hover {
        transform: translateY(-2px);
        box-shadow: 0 6px 20px rgba(0, 0, 0, 0.3);
      }

      button:active {
        transform: translateY(0);
      }

      .status {
        margin: 15px 0;
        font-weight: 500;
        padding: 10px;
        border-radius: 5px;
        background: rgba(255, 255, 255, 0.1);
      }

      .success {
        background: rgba(46, 204, 113, 0.3);
      }
      .error {
        background: rgba(231, 76, 60, 0.3);
      }
      .warning {
        background: rgba(241, 196, 15, 0.3);
      }

      .footer {
        text-align: center;
        margin-top: 40px;
        opacity: 0.8;
        font-size: 0.9em;
      }
    </style>
  </head>
  <body>
    <div class="container">
      <h1>🚀 Electron Desktop App</h1>
      <p style="text-align: center; margin-bottom: 30px; font-size: 1.2em;">
        Complete Tutorial Implementation
      </p>

      <div class="input-group">
        <label for="input_value">📝 Enter Text:</label>
        <input
          id="input_value"
          type="text"
          placeholder="Type some text to save to file..."
        />
        <p id="new_text" class="status">Ready to save text file...</p>
      </div>

      <div class="input-group">
        <label for="num">🔢 Enter Number:</label>
        <input
          id="num"
          type="number"
          placeholder="Enter a number to save to file..."
        />
        <p id="new_text2" class="status">Ready to save number file...</p>
      </div>

      <button id="btn" type="button">💾 Save Data to Files</button>

      <div id="result" class="status"></div>

      <div class="footer">
        <p>App Version: <span id="version">Loading...</span></p>
        <p>Built with Electron.js | Tutorial Complete ✅</p>
      </div>
    </div>
  </body>
</html>
```

### src/index.js (UI Logic)

```javascript
// Get DOM elements
const input = document.querySelector("#input_value");
const btn = document.querySelector("#btn");
const pText = document.querySelector("#new_text");
const pText2 = document.querySelector("#new_text2");
const num = document.querySelector("#num");
const result = document.querySelector("#result");
const version = document.querySelector("#version");

// Set status style helper
function setStatus(element, message, type = "info") {
  element.textContent = message;
  element.className = `status ${type}`;
}

// Button click handler
btn.addEventListener("click", async () => {
  console.log("🔘 Button clicked!");

  // Check if API is available
  if (!window.api) {
    console.error("❌ window.api is not available!");
    setStatus(result, "❌ API not available! Preload script failed.", "error");
    return;
  }

  // Get input values
  const textValue = input.value.trim();
  const numValue = num.value.trim();

  // Validate inputs
  if (!textValue && !numValue) {
    setStatus(result, "⚠️ Please enter some text or number!", "warning");
    return;
  }

  // Update UI to show what's being saved
  if (textValue) {
    setStatus(pText, `📝 Text to save: "${textValue}"`, "info");
  }
  if (numValue) {
    setStatus(pText2, `🔢 Number to save: ${numValue}`, "info");
  }

  try {
    let resultMessage = "";

    // Save text file (Request-Response pattern)
    if (textValue) {
      console.log("📤 Sending text:", textValue);
      setStatus(result, "💾 Saving text file...", "info");

      const textResult = await window.api.sendText(textValue);
      console.log("📥 Text result:", textResult);

      if (textResult.success) {
        resultMessage += "✅ Text saved successfully!";
        setStatus(pText, "✅ Text file saved!", "success");
      } else {
        resultMessage += `❌ Text save failed: ${textResult.error}`;
        setStatus(pText, "❌ Text save failed!", "error");
      }
    }

    // Save number file (Fire-and-Forget pattern)
    if (numValue) {
      console.log("📤 Sending number:", numValue);

      try {
        window.api.sendNum(parseInt(numValue));

        if (resultMessage) {
          resultMessage += " | ✅ Number saved!";
        } else {
          resultMessage = "✅ Number saved successfully!";
        }
        setStatus(pText2, "✅ Number file saved!", "success");
      } catch (numError) {
        console.error("❌ Number validation error:", numError);
        if (resultMessage) {
          resultMessage += " | ❌ Number save failed!";
        } else {
          resultMessage = `❌ Number save failed: ${numError.message}`;
        }
        setStatus(pText2, "❌ Number save failed!", "error");
      }
    }

    // Show final result
    const finalType = resultMessage.includes("❌") ? "error" : "success";
    setStatus(result, resultMessage, finalType);
  } catch (error) {
    console.error("❌ Error during save operation:", error);
    setStatus(result, `❌ Error: ${error.message}`, "error");
  }
});

// Load app version on startup
async function loadAppVersion() {
  try {
    if (window.api && window.api.getVersion) {
      const appVersion = await window.api.getVersion();
      version.textContent = appVersion;
    }
  } catch (error) {
    console.error("Error loading version:", error);
    version.textContent = "Unknown";
  }
}

// Initialize app when DOM is ready
window.addEventListener("DOMContentLoaded", () => {
  console.log("🌐 DOM loaded");

  // Check API availability
  if (window.api) {
    console.log("✅ window.api available");
    console.log("🔧 Available API methods:", Object.keys(window.api));
    setStatus(
      result,
      "✅ App loaded successfully! Ready to save files.",
      "success"
    );

    // Load app version
    loadAppVersion();
  } else {
    console.error("❌ window.api not found!");
    setStatus(
      result,
      "❌ API initialization failed! Check preload script.",
      "error"
    );
  }
});

// Clear result message when user starts typing
input.addEventListener("input", () => {
  if (
    result.textContent.includes("saved") ||
    result.textContent.includes("failed")
  ) {
    setStatus(result, "Ready to save new data...", "info");
  }
});

num.addEventListener("input", () => {
  if (
    result.textContent.includes("saved") ||
    result.textContent.includes("failed")
  ) {
    setStatus(result, "Ready to save new data...", "info");
  }
});

// Add keyboard shortcuts
document.addEventListener("keydown", (event) => {
  // Ctrl/Cmd + S to save
  if ((event.ctrlKey || event.metaKey) && event.key === "s") {
    event.preventDefault();
    btn.click();
  }

  // Enter key in input fields to save
  if (
    event.key === "Enter" &&
    (event.target === input || event.target === num)
  ) {
    btn.click();
  }
});
```

### Running the Application

```bash
# Install dependencies
npm install

# Start the application
npm start

# Development mode (with DevTools)
npm run dev
```

### What the App Does

1. **User Interface**: Clean, modern interface with text and number inputs
2. **Text Saving**: Saves text to `text.txt` with confirmation (Request-Response)
3. **Number Saving**: Saves numbers to `num.txt` (Fire-and-Forget)
4. **Error Handling**: Comprehensive error handling and user feedback
5. **Security**: Implements all security best practices
6. **Validation**: Input validation in both preload and main process
7. **Feedback**: Real-time status updates and visual feedback

### Generated Files

After using the app, you'll find these files in your `src/` directory:

- `text.txt` - Contains the last saved text
- `num.txt` - Contains the last saved number

---

## 12. Next Steps {#next-steps}

Congratulations! You've successfully built a complete Electron application. Here's what you've learned:

### ✅ Completed Topics

- **Electron Architecture**: Main process, renderer process, preload scripts
- **IPC Communication**: Both request-response and fire-and-forget patterns
- **File System Operations**: Secure file reading and writing
- **Security Best Practices**: Context isolation, input validation
- **Error Handling**: Comprehensive error management
- **Debugging Techniques**: DevTools, logging, troubleshooting

### 🚀 Advanced Topics to Explore Next

#### 1. Application Menus

```javascript
import { Menu } from "electron";

const template = [
  {
    label: "File",
    submenu: [{ role: "quit" }],
  },
];

const menu = Menu.buildFromTemplate(template);
Menu.setApplicationMenu(menu);
```

#### 2. Native Dialogs

```javascript
import { dialog } from "electron";

// File picker
const result = await dialog.showOpenDialog({
  properties: ["openFile"],
  filters: [{ name: "Text", extensions: ["txt"] }],
});
```

#### 3. Notifications

```javascript
import { Notification } from "electron";

new Notification({
  title: "Hello",
  body: "File saved successfully!",
}).show();
```

#### 4. System Tray

```javascript
import { Tray } from "electron";

const tray = new Tray("icon.png");
tray.setContextMenu(
  Menu.buildFromTemplate([
    { label: "Show App", click: () => win.show() },
    { label: "Quit", role: "quit" },
  ])
);
```

#### 5. Auto Updater

```javascript
import { autoUpdater } from "electron-updater";

autoUpdater.checkForUpdatesAndNotify();
```

#### 6. Database Integration

```javascript
// Using SQLite
import Database from "better-sqlite3";
const db = new Database("app.db");
```

#### 7. Package for Distribution

```bash
# Install electron-builder
npm install electron-builder --save-dev

# Add to package.json scripts
"build": "electron-builder",
"dist": "electron-builder --publish=never"

# Build for current platform
npm run build
```

### 📚 Learning Resources

- **Official Docs**: [electronjs.org/docs](https://electronjs.org/docs)
- **API Reference**: [electronjs.org/docs/api](https://electronjs.org/docs/api)
- **Sample Apps**: [github.com/electron/electron-api-demos](https://github.com/electron/electron-api-demos)
- **Community**: [github.com/sindresorhus/awesome-electron](https://github.com/sindresorhus/awesome-electron)

### 🎯 Practice Projects

1. **Note-taking App**: Build a rich text editor with file management
2. **Image Viewer**: Create an app that displays and organizes images
3. **Task Manager**: Build a productivity app with local data storage
4. **Chat Application**: Create a real-time chat app with WebSockets
5. **Music Player**: Build a desktop music player with playlist management

### 🔧 Development Tools

- **DevTools Extensions**: React DevTools, Vue DevTools
- **Hot Reload**: Use `electron-reload` for development
- **Testing**: Implement unit tests with Jest and integration tests with Spectron
- **CI/CD**: Set up automated builds with GitHub Actions

---

## Summary

You've successfully completed a comprehensive Electron.js tutorial! You now have a solid foundation in:

- **Architecture Understanding**: How Electron's multi-process model works
- **Security Implementation**: Best practices for secure desktop apps
- **IPC Mastery**: Communication between processes
- **File Operations**: Safe file system interactions
- **Error Handling**: Robust error management
- **Real-world Application**: A complete, working desktop app

Your journey with Electron has just begun. The skills you've learned here will help you build powerful, cross-platform desktop applications using web technologies you already know.

**Happy coding with Electron!** 🚀✨

---

_Tutorial completed successfully! You're now ready to build amazing desktop applications with Electron.js_
