# README - **_`@arpadroid/tools`_**

![version](https://img.shields.io/badge/version-1.1.3-lightblue)
![node version](https://img.shields.io/badge/node-%3E%3D22.22.0-lightyellow)
![npm version](https://img.shields.io/badge/npm-%3E%3D10.9.3-pink)

> **_Links:_** 🌐 [Repository](https://github.com/arpadroid/tools) | 📝 [Changelog](CHANGELOG.md) | 🐛 [Issues](https://github.com/arpadroid/tools/issues) | 🤝 [Contributing](#contributing)

> Browser-focused JavaScript utilities for DOM nodes, HTML, events, files, images, page state, search, placement, lazy loading, and custom elements. The package is ESM-only and re-exports the isomorphic utilities and observer API used by the Arpadroid ecosystem.

<details class="toc">
<summary><strong>📑 Table Of Contents</strong></summary>

- [Features](#-features)
- [Installation](#-installation)
- [Quick Start](#-quick-start)
- [API Areas](#-api-areas)
- [Module Format and Types](#-module-format-and-types)
- [Development](#-development)
- [Arpadroid Ecosystem](#-arpadroid-ecosystem)
- [Contributing](#contributing)
- [License](#-license)

</details>

## ✨ Features

🎨 **DOM Utilities** - Attribute, style, content, viewport, and placement helpers<br>
🧰 **Focused Modules** - Root, object, node, and HTML import paths<br>
📘 **TypeScript Ready** - Generated declaration entry points for all documented subpaths<br>
🌳 **Tree-shakeable** - Side-effect-free ES modules<br>
🎯 **Framework Agnostic** - Works with vanilla JavaScript or component frameworks<br>
🧩 **Ecosystem Integration** - Re-exports `@arpadroid/signals` and `@arpadroid/tools-iso`

## 📦 Installation

```bash
npm install @arpadroid/tools
```

Node.js 22.22 or newer and npm 10.9.3 or newer are supported for installation and development. The runtime peer dependencies are `@arpadroid/signals` and `@arpadroid/tools-iso`; npm 7 and newer install compatible peer versions automatically.

## 🚀 Quick Start

### Root Import

```javascript
import { attr, render, rgbToHex } from '@arpadroid/tools';

const button = document.createElement('button');
attr(button, { type: 'button', disabled: false });
button.textContent = 'Save';

const content = render(button.textContent, '<strong>Ready</strong>');
const borderColor = rgbToHex([32, 96, 72]);
```

### Documented Subpaths

Browser object helpers expose `getPropertyValue`, `createFormData`, and `getObjectId`:

```javascript
import { getPropertyValue } from '@arpadroid/tools/object';

const theme = getPropertyValue('appearance.theme', settings, 'system');
```

DOM node and HTML helpers have focused entry points:

```javascript
import { listen } from '@arpadroid/tools/node';
import { renderNode } from '@arpadroid/tools/html';

const panel = renderNode('<section>Loaded</section>');
listen(panel, 'click', () => console.log('clicked'));
```

Isomorphic array, date, string, URL, validation, and object helpers are re-exported from the package root and remain directly available from the dedicated `@arpadroid/tools-iso` package.

## 📖 API Areas

### Object Helpers

`getPropertyValue`, `createFormData`, and `getObjectId` handle browser-oriented object access and form conversion.

### DOM Node Helpers

`attr`, `applyAttributes`, `getAttributes`, `style`, `appendNodes`, `setNodes`, `resolveNode`, `getScrollableParent`, `getOffset`, `isInView`, and `listen` cover common DOM operations.

### HTML Helpers

`render`, `renderNode`, `mapHTML`, `renderAttr`, `removeHTML`, and `processTemplateRegex` render and transform HTML values.

### Files and Images

File helpers provide extension, MIME type, base64, upload-event, and readable-size utilities. Image helpers provide viewport sizing, cropping, upscaling, and maximum-size calculations.

### Events, Page, and Placement

Event helpers normalize browser and touch coordinates. Page helpers register resize and scroll callbacks. Placement helpers position a node above, below, beside, or across from a reference node.

### Search and Lazy Loading

`SearchTool` searches DOM content and applies configurable match markers. Lazy-loading helpers manage image queues, loaded sources, and batch loading.

### Utility and Custom-Element Helpers

The root entry also exports color, device detection, batching, safe HTML ID, and custom-element registration helpers.

## 🎯 Module Format and Types

The package is ESM-only (`"type": "module"`). Runtime imports are available from:

- `@arpadroid/tools`
- `@arpadroid/tools/object`
- `@arpadroid/tools/node`
- `@arpadroid/tools/html`

TypeScript declarations resolve through each export target. The package has no CLI, custom-element manifest entry, CSS entry, or package initialization side effects.

```typescript
import type { AnyEvent } from '@arpadroid/tools';
import { attr } from '@arpadroid/tools/node';

const handler = (event: AnyEvent) => console.log(event);
```

## 🧑‍💻 Development

```bash
npm ci
npm run clean
npm run build
npm run check:types
npm run lint
npm test
```

`prepublishOnly` runs the clean, build, type-check, lint, and test gates against the already-installed environment. The `clean` command removes generated output without deleting dependencies or the lockfile.

## 🌟 Arpadroid Ecosystem

This module is part of the @arpadroid ecosystem of packages:

- `@arpadroid/tools-iso` - Isomorphic JavaScript utilities
- `@arpadroid/signals` - Pub/sub observer mixin
- `@arpadroid/module` - Build and development toolkit
- `@arpadroid/ui` - Core UI components and design system

<div id="contributing"></div>

## 🤝 Contributing

1. Open an [issue](https://github.com/arpadroid/tools/issues/new) describing the proposal or bug.
2. Wait for maintainer feedback before starting implementation work.
3. Run the complete development command sequence above before submitting a pull request.

Bug reports and focused pull requests are welcome.

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.
