# App Status

This file tracks what the app currently includes and what was added during the current development cycle.

## Current features

- Electron desktop app shell
- React + TypeScript frontend
- Tailwind CSS styling
- VS Code-inspired layout and navigation
- Workspace explorer panel
- File reading and editor pane
- Terminal page with command input
- Open VSX extension search
- VSIX marketplace download flow
- Local extension installation and extraction
- Installed extension listing
- Workspace-local `.codemind` state and extension storage
- Workspace restore on application startup
- Generic icon-theme loading from installed extension manifests
- Material Icon Theme file, folder, and extension associations
- Explorer tree sorting with hidden folders/files grouped separately
- Explorer context menu for creating, deleting, copying, and pasting items
- Inline New File and New Folder creation
- Monaco editor tabs with TypeScript-family language mapping
- `Ctrl+S` workspace file saving
- Settings page for selecting the active file icon theme
- Blue CodeMind workbench accent styling

## What was added today

- Converted the app to TypeScript
- Added secure Electron API typing
- Fixed TypeScript and lint issues
- Enabled Tailwind CSS in the app
- Added Open VSX marketplace search support
- Added VSIX install support for local extension directories
- Added safe ZIP extraction validation for extension archives
- Verified the app passes lint and build checks
- Restored the last workspace from `.codemind/workspace.json`
- Stored workspace extensions under `<workspace>/.codemind/extensions`
- Added workspace-only extension metadata and localization loading
- Added real icon-theme asset resolution for installed VSIX themes
- Removed emoji/default file icons when no icon theme is selected
- Added Explorer file operations and immediate tree refresh
- Added `Ctrl+S` saving through the Electron workspace API
- Added a Settings activity button and icon-theme selector
- Updated the navbar and primary UI accent to blue

## Changelog

### 2026-09-02

- Added TypeScript project setup and type safety
- Added Electron preload bridge typing
- Added Open VSX marketplace search/install flow
- Added local VSIX install support
- Added Tailwind CSS integration
- Fixed build and lint issues

### 2026-09-04

- Added workspace management and persistence
- Added workspace-local extension installation and icon-theme selection
- Added Material Icon Theme association support
- Added Explorer context-menu file operations
- Added TypeScript-family Monaco language mapping and `Ctrl+S` saving
- Added Settings navigation and updated the workbench accent styling
- Latest Git commit: `b9f39ce feat: enhance navbar with settings option and update styles`

## Notes

Update this file whenever new features are added, major fixes are made, or a meaningful milestone is reached.
