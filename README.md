# Atlas Drive Studio

**A Python development environment that runs directly in your browser.**

Atlas Drive Studio is a browser-based Python IDE powered by [Pyodide](https://pyodide.org/). It brings Python development tools into a clean workspace without requiring a traditional Python installation.

## Features

- **Python editor** — Write and edit Python code directly in your browser.
- **Pyodide runtime** — Execute Python using WebAssembly.
- **Integrated terminal** — Run code and view output in one workspace.
- **File explorer** — Browse files in your project workspace.
- **Local folder connection** — Connect a local folder using your browser's File System Access API.
- **Package installation** — Install supported Python packages using `micropip`.
- **Draft recovery** — Recover unsaved work when supported by the browser.
- **Workspace synchronisation** — Synchronise changes with connected folders.

## Getting Started

1. Open Atlas Drive Studio in a supported browser.
2. Create or open a Python project.
3. Write your Python code in the editor.
4. Run your code and view the output in the terminal.

No traditional Python installation is required.

## Technology

- HTML
- CSS
- JavaScript
- Pyodide
- WebAssembly
- File System Access API

## Browser Compatibility

Atlas Drive Studio works best in modern browsers with WebAssembly support.

Some features, particularly connecting local folders, depend on browser support and secure-context requirements. Microsoft Edge and Google Chrome are recommended.

## Privacy and Permissions

Python execution happens in the browser through Pyodide.

When connecting a local folder, the browser asks for permission to access it. Only connect folders you trust. Be aware that Python packages and code you run may perform operations within the permissions available to them.

## Project Status

Atlas Drive Studio is an experimental browser-based development environment. Features and compatibility may change as development continues.

## Credits

- [Pyodide](https://pyodide.org/) — Python runtime for the browser.
- [WebAssembly](https://webassembly.org/) — Technology enabling browser-based execution.

---

**Built by Atlas.dev**

*Building websites, web applications and experimental AI.*
