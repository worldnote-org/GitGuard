# Changelog

## 0.1.5

- Improve Marketplace description, relevant search keywords, installation guidance and product documentation.
- Clarify behavior and limitations; no changes to runtime functionality or extension IDs.

## 0.1.4

- Repair the WorldNote Commit PNG icon encoding and validate the image.
- No extension behavior changes.

## 0.1.3

- Replace the legacy personal icon with the WorldNote Commit brand mark.
- No command IDs, settings keys, or extension behavior changed.


## WorldNote edition — 0.1.2

- Relaunched GitGuard as WorldNote Commit under `worldnote.worldnote-commit`.
- Existing command IDs and settings keys are retained. Legacy extension users should disable or uninstall the previous edition before switching.

All notable changes to the GitGuard extension will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-02-07

### Added
- 🎉 Initial release of GitGuard
- 🔍 Framework detection for Node.js, Python, and Java projects
- 📋 100+ curated .gitignore rules with explanations
- 🛡️ Pre-commit protection against sensitive file commits
- 👀 Real-time monitoring for risky file creation
- 🎛️ User-friendly configuration with 6 customizable settings
- 🚫 Safe, append-only .gitignore management
- 📝 Comprehensive documentation and examples

### Framework Support
- **JavaScript/TypeScript**: Node.js, React, Next.js, Vue, Angular, Vite, Svelte
- **Python**: Generic Python, Django, Flask, FastAPI
- **Java**: Maven, Gradle

### Key Features
- Critical security warnings for .env files, secrets, and databases
- Debounced notifications to prevent spam
- Pattern suppression and user preference memory
- Monorepo and multi-framework project support
- Detailed output channel logging for debugging

### Commands
- `GitGuard: Scan Workspace for Risky Files`
- `GitGuard: Add Pattern to .gitignore` 
- `GitGuard: Show Detected Frameworks`
- `GitGuard: Suggest .gitignore Rules`

## [0.1.1] - 2026-02-07

### Changed
- Bumped package version to 0.1.1 and prepared new packaged artifact
