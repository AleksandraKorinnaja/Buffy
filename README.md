# Buffy Visual Designer Project

Open this folder in Visual Studio Code.
Open index.html with Live Server or a browser.

Suggested structure:
- index.html
- assets/
- css/
- js/

## Exporting To A Mobile App

This project is now scaffolded for Capacitor.

Requirements:
- Install Node.js first, so `npm` is available.
- Open this folder in a terminal.

Commands:
1. `npm install`
2. `npm run cap:add:android`
3. `npm run cap:sync`
4. `npm run cap:open:android`

Notes:
- `capacitor.config.json` uses the current folder as the web source.
- Android export is the Windows-friendly path. iOS export will need macOS and Xcode later.
