# VS Code Language Server Protocol (LSP) Cheat Sheet

A quick reference guide for building Language Server extensions in VS Code.

---

## Table of Contents

- [What is LSP?](#what-is-lsp)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Key Dependencies](#key-dependencies)
- [Features: Included vs. DIY](#features-included-vs-diy)
- [Adding New Features](#adding-new-features)
- [Debugging & Logging](#debugging--logging)
- [Resources](#resources)

---

## What is LSP?

**Language Server Protocol (LSP)** is a standardized JSON-RPC protocol for communication between code editors and language analysis tools.

### Why Use LSP?

| Problem | LSP Solution |
|---------|--------------|
| Language tools written in different languages | Server can be any language, communicates via JSON-RPC |
| Heavy analysis slows down editor | Server runs in separate process |
| M languages × N editors = M×N work | Standardized protocol: M + N implementations |

### Benefits

- ✅ **Performance**: Heavy analysis in isolated process
- ✅ **Language agnostic**: Server can be written in any language
- ✅ **Reusable**: Same server works with any LSP-compliant editor
- ✅ **Maintainable**: Separate concerns between UI and analysis

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        VS Code                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Language Client                         │    │
│  │         (VS Code Extension - TypeScript)             │    │
│  │                                                      │    │
│  │  • Registers with VS Code                           │    │
│  │  • Starts/stops Language Server                     │    │
│  │  • Forwards requests/notifications                  │    │
│  └──────────────────────┬───────────────────────────────┘    │
│                         │ LSP (JSON-RPC)                     │
│                         │ via IPC/stdio/socket               │
└─────────────────────────┼───────────────────────────────────┘
                          │
┌─────────────────────────┼───────────────────────────────────┐
│                         ▼                                    │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Language Server                         │    │
│  │           (Separate Process - Any Language)          │    │
│  │                                                      │    │
│  │  • Parses documents                                 │    │
│  │  • Provides diagnostics, completions, etc.          │    │
│  │  • Responds to LSP requests                         │    │
│  └─────────────────────────────────────────────────────┘    │
│                    Server Process                            │
└─────────────────────────────────────────────────────────────┘
```

---

## Getting Started

### 1. Clone the Official Sample

```bash
git clone https://github.com/microsoft/vscode-extension-samples.git
cd vscode-extension-samples/lsp-sample
npm install
npm run compile
code .
```

### 2. Build & Run

#### Prerequisites

Before building, ensure you have:

| Requirement | Minimum Version | Check Command |
|-------------|-----------------|---------------|
| Node.js | v18.x or later | `node --version` |
| npm | v9.x or later | `npm --version` |
| VS Code | 1.75.0 or later | `code --version` |

#### Option A: VS Code Build Tasks (Recommended)

1. **Open the project in VS Code**
   ```bash
   cd vscode-extension-samples/lsp-sample
   code .
   ```

2. **Run the build task**
   - Press **Ctrl+Shift+B** (or **Cmd+Shift+B** on macOS)
   - If prompted, select **"npm: compile"** or the default build task
   - Wait for "Compiled successfully" in the terminal

3. **Verify build output**
   - Check that `client/out/` and `server/out/` directories exist
   - These contain the transpiled JavaScript files

#### Option B: Manual Terminal Build

```bash
# From the project root directory

# Install all dependencies (client + server)
npm install

# Compile TypeScript to JavaScript
npm run compile

# Or use watch mode for automatic recompilation
npm run watch
```

#### Watch Mode (Development)

For active development, use watch mode to auto-recompile on changes:

```bash
npm run watch
```

This runs `tsc --watch` in both client and server directories simultaneously. You'll see output like:

```
[client] Starting compilation in watch mode...
[server] Starting compilation in watch mode...
[client] Found 0 errors. Watching for file changes.
[server] Found 0 errors. Watching for file changes.
```

> **Tip**: Leave watch mode running in a terminal while developing. Changes to `.ts` files will automatically recompile.

#### Launch the Extension

1. **Open Run and Debug panel**
   - Press **Ctrl+Shift+D** (or **Cmd+Shift+D** on macOS)
   - Or click the "Run and Debug" icon in the Activity Bar

2. **Select launch configuration**
   - From the dropdown at the top, select **"Launch Client"**
   - This configuration is defined in `.vscode/launch.json`

3. **Start debugging**
   - Press **F5** or click the green play button
   - VS Code will open a new **Extension Development Host** window

4. **Test the extension**
   - In the new window, create or open a `.txt` file
   - Type some words in ALL CAPS (e.g., `HELLO WORLD`)
   - You should see yellow warning squiggles under uppercase words

#### Expected Behavior

| Action | Expected Result |
|--------|-----------------|
| Type `hello` | No warnings |
| Type `HELLO` | Yellow squiggle + warning: "HELLO is all uppercase" |
| Hover over `HELLO` | (No hover by default - see "Adding New Features") |
| Trigger completion (Ctrl+Space) | Shows "TypeScript" and "JavaScript" |

#### Troubleshooting Build Issues

| Problem | Solution |
|---------|----------|
| "Cannot find module" errors | Run `npm install` again |
| TypeScript errors on compile | Check `tsconfig.json` paths match your structure |
| Extension doesn't activate | Check `activationEvents` in `package.json` |
| No Extension Host window | Ensure "Launch Client" config exists in `launch.json` |
| Changes not reflecting | Restart Extension Host (Ctrl+Shift+F5) or check watch mode |

### 3. Debug the Server

1. With client running, select **"Attach to Server"** in debug view
2. Press **F5** to attach debugger to server process
3. Set breakpoints in `server/src/server.ts`

---

## Project Structure

```
lsp-sample/
├── package.json              # Extension manifest (capabilities, activation)
├── client/
│   ├── package.json          # Client dependencies
│   └── src/
│       ├── extension.ts      # Client entry point
│       └── test/             # E2E tests
└── server/
    ├── package.json          # Server dependencies
    └── src/
        └── server.ts         # Server entry point
```

---

## Key Dependencies

### Client (`client/package.json`)

```json
{
  "engines": {
    "vscode": "^1.75.0"
  },
  "dependencies": {
    "vscode-languageclient": "^9.0.0"
  }
}
```

### Server (`server/package.json`)

```json
{
  "dependencies": {
    "vscode-languageserver": "^9.0.0",
    "vscode-languageserver-textdocument": "^1.0.0"
  }
}
```

---

## Features: Included vs. DIY

### ✅ Sample Provides (Out of the Box)

| Feature | Description |
|---------|-------------|
| **Diagnostics** | Flags ALL CAPS words as warnings |
| **Code Completion** | Returns "TypeScript" and "JavaScript" |
| **Completion Resolve** | Adds details to selected completion |
| **Configuration Sync** | Syncs VS Code settings to server |
| **Document Sync** | Incremental text synchronization |
| **File Watching** | Watches `.clientrc` files |
| **Logging** | Trace communication via settings |

### ❌ You Must Implement

| Feature | Handler | Capability |
|---------|---------|------------|
| Go to Definition | `onDefinition` | `definitionProvider: true` |
| Find References | `onReferences` | `referencesProvider: true` |
| Hover | `onHover` | `hoverProvider: true` |
| Signature Help | `onSignatureHelp` | `signatureHelpProvider: {...}` |
| Document Symbols | `onDocumentSymbol` | `documentSymbolProvider: true` |
| Workspace Symbols | `onWorkspaceSymbol` | `workspaceSymbolProvider: true` |
| Code Actions | `onCodeAction` | `codeActionProvider: true` |
| CodeLens | `onCodeLens` | `codeLensProvider: {...}` |
| Rename | `onRenameRequest` | `renameProvider: true` |
| Formatting | `onDocumentFormatting` | `documentFormattingProvider: true` |
| Folding | `onFoldingRanges` | `foldingRangeProvider: true` |
| Semantic Tokens | `onDocumentSemanticTokens` | `semanticTokensProvider: {...}` |
| Inlay Hints | `onInlayHint` | `inlayHintProvider: true` |

---

## Adding New Features

### Example: Go to Definition

```typescript
// server.ts

// 1. Declare capability in onInitialize
connection.onInitialize((params): InitializeResult => {
  return {
    capabilities: {
      textDocumentSync: TextDocumentSyncKind.Incremental,
      completionProvider: { resolveProvider: true },
      definitionProvider: true,  // ← Add this
    }
  };
});

// 2. Implement handler
connection.onDefinition((params): Definition | null => {
  const document = documents.get(params.textDocument.uri);
  if (!document) return null;

  const position = params.position;
  const text = document.getText();

  // Your logic: find symbol at position, locate its definition
  const symbolAtPosition = findSymbolAt(text, position);
  const definition = lookupDefinition(symbolAtPosition);

  if (!definition) return null;

  return {
    uri: definition.uri,
    range: {
      start: { line: definition.line, character: 0 },
      end: { line: definition.line, character: definition.length }
    }
  };
});
```

### Example: Hover Information

```typescript
// server.ts

// 1. Declare capability
capabilities: {
  hoverProvider: true,
}

// 2. Implement handler
connection.onHover((params): Hover | null => {
  const document = documents.get(params.textDocument.uri);
  if (!document) return null;

  const word = getWordAtPosition(document, params.position);
  const documentation = lookupDocumentation(word);

  if (!documentation) return null;

  return {
    contents: {
      kind: 'markdown',
      value: `**${word}**\n\n${documentation}`
    }
  };
});
```

### Example: Code Actions (Quick Fixes)

```typescript
// server.ts

capabilities: {
  codeActionProvider: true,
}

connection.onCodeAction((params): CodeAction[] => {
  const document = documents.get(params.textDocument.uri);
  if (!document) return [];

  const actions: CodeAction[] = [];

  // For each diagnostic in range, offer fixes
  for (const diagnostic of params.context.diagnostics) {
    if (diagnostic.code === 'uppercase-warning') {
      actions.push({
        title: 'Convert to lowercase',
        kind: CodeActionKind.QuickFix,
        diagnostics: [diagnostic],
        edit: {
          changes: {
            [params.textDocument.uri]: [{
              range: diagnostic.range,
              newText: document.getText(diagnostic.range).toLowerCase()
            }]
          }
        }
      });
    }
  }

  return actions;
});
```

---

## Debugging & Logging

### Enable Trace Logging

Add to VS Code settings (`settings.json`):

```json
{
  "languageServerExample.trace.server": "verbose"
}
```

Then check **Output** panel → Select **"Language Server Example"** channel.

### Debug Tips

1. **Client breakpoints**: Set in `client/src/extension.ts`, debug via "Launch Client"
2. **Server breakpoints**: Set in `server/src/server.ts`, attach via "Attach to Server"
3. **Timeout errors**: If "cannot connect to runtime process", ensure client started first

### Console Logging (Server)

```typescript
connection.console.log('Info message');
connection.console.warn('Warning message');
connection.console.error('Error message');
```

---

## Building a Real Language Server

For production use (e.g., CK3 modding), you need:

### 1. Error-Tolerant Parser
- Build AST from incomplete/invalid code
- Users type incomplete code constantly
- See: [tolerant-php-parser](https://github.com/microsoft/tolerant-php-parser)

### 2. Symbol Table
- Track all definitions (events, triggers, effects, scopes)
- Enable cross-reference lookups

### 3. Type/Scope System
- Understand what's valid in each context
- Power intelligent completions

### 4. Cross-File Analysis
- Resolve references across workspace
- Handle imports/includes

### 5. Caching & Incremental Updates
- Don't re-parse unchanged files
- Invalidate dependents on change

---

## Resources

### Official Documentation
- [LSP Extension Guide](https://code.visualstudio.com/api/language-extensions/language-server-extension-guide)
- [Language Server Protocol Spec](https://microsoft.github.io/language-server-protocol/)
- [Programmatic Language Features](https://code.visualstudio.com/api/language-extensions/programmatic-language-features)

### Sample Code
- [lsp-sample](https://github.com/microsoft/vscode-extension-samples/tree/main/lsp-sample) - Basic example
- [lsp-multi-server-sample](https://github.com/microsoft/vscode-extension-samples/tree/main/lsp-multi-server-sample) - Multi-root workspace

### NPM Packages
- [vscode-languageserver-node](https://github.com/microsoft/vscode-languageserver-node) - Official Node SDK
- [vscode-languageclient](https://www.npmjs.com/package/vscode-languageclient) - Client library
- [vscode-languageserver](https://www.npmjs.com/package/vscode-languageserver) - Server library

### Help
- [LSP GitHub Issues](https://github.com/microsoft/language-server-protocol/issues)
- [Stack Overflow - vscode tag](https://stackoverflow.com/questions/tagged/vscode)

---

*Last updated: December 2024*
