Artofix 2.6 — Local Browser Profile Manager
Artofix 2.6 is a desktop application built with Electron and Python for organizing browser profiles and managing the settings used to launch them. It brings profile management, saved launch shortcuts, browser configuration, appearance settings, logs, and component diagnostics into one local workspace.

Core features
Profile management: create and remove profiles, search by name, browser, note, or region, select regional settings, and launch the appropriate browser.
Binds: save reusable launch entries that open a selected browser or application with a chosen profile.
JSON import and export: export and import profiles and binds, validate incoming data, preserve existing profiles, and safely handle duplicate or conflicting entries.
Browser configuration: manage User-Agent, screen resolution, regional options, and profile-specific browser parameters.
Appearance customization: switch between light and dark themes, customize two accent colors, and adjust interface scaling, window appearance, and background images. Accent colors also drive button gradients and hover effects.
Logs and diagnostics: review browser launch logs and access component diagnostics and setup tools.
Profile exports contain application settings and proxy-related metadata where applicable, not the browser’s actual profile data.

Safety and architecture
Artofix uses a sandboxed Electron renderer with context isolation and a restricted preload API. Inputs, file paths, URLs, imports, and application launches are validated before use. Configuration files are written atomically to reduce the risk of corrupted settings, and application data remains local.

Building on Windows x64
PowerShell

npm ci
npm test
npm run build
The Windows installer is generated in the dist directory. To build an unpacked application instead:

PowerShell

npm run build:dir
The executable is then available at dist\win-unpacked\Artofix.exe.

Important: regional and profile settings do not change the device’s external IP address or guarantee access to a particular website or service.
