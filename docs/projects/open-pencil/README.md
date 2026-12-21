# OpenPencil — Independent Project Overview

> Independent documentation and technical review. This is not the official project, a fork, or an endorsement by its maintainers.

**Reviewed:** 21 December 2026  
**Latest stable release observed:** `v0.18.0` (6 December 2026); newer pre-release: `v0.19.0-beta.2` (20 December 2026)  
**Upstream:** [open-pencil/open-pencil](https://github.com/open-pencil/open-pencil)  
**Website:** [openpencil.dev](https://openpencil.dev)  
**Detailed Persian audit:** [technical-audit-fa.md](technical-audit-fa.md)  
**Deutsche Übersicht:** [README.de.md](README.de.md)

## What it is

OpenPencil is an open-source, AI-native vector design editor intended to make visual design workflows programmable. Its scope goes beyond prompt-to-design: the project combines a visual editor with command-line tooling, MCP, a Figma-compatible Plugin API, an OpenPencil API, document inspection and conversion tools, and a Vue SDK for custom editors.

## Verified capabilities in the upstream README

- Reads and writes native Figma `.fig` files; opens supported `.pen` and `.sketch` documents.
- Built-in AI assistant with 100+ tools and bring-your-own-key provider integrations.
- Headless CLI for inspecting, querying, converting, linting, analyzing, and exporting design documents.
- MCP server and programmable APIs for AI agents and automation.
- Vue SDK, components, variants, design variables, Auto Layout, and CSS Grid.
- Exports including PNG, JPG, WEBP, SVG, PDF, PPTX, HTML, JSX, and Storybook.
- HTML/CSS and webpage import workflows.
- Real-time collaboration through peer-to-peer rooms and optional Cloud documents.
- Desktop application based on Tauri v2, plus web/PWA access.

Support varies by format, model, provider, and environment. File-format support should not be interpreted as complete parity with every Figma feature.

## Architecture

| Layer | Technology |
|---|---|
| UI | Vue 3 |
| Desktop | Tauri v2 / Rust |
| Rendering | Skia / CanvasKit WASM |
| Layout | Taffy WASM |
| Automation | CLI, MCP, Figma Plugin API, OpenPencil API |
| Extensibility | Vue SDK |

## Main risks to validate

1. **Persian, Arabic, and RTL:** upstream issue [#2242](https://github.com/open-pencil/open-pencil/issues/2242) reported RTL auto-direction and Figma paste problems and was open at review time. Older Persian/Arabic and PDF/SVG issues have been closed, but that does not prove every current workflow is correct.
2. **CJK font fallback:** issue [#1956](https://github.com/open-pencil/open-pencil/issues/1956) concerning headless text measurement was closed; regression testing remains advisable.
3. **Figma round-tripping:** test Auto Layout, components, variants, overrides, fonts, text, copy/paste, save/reopen, and exports with representative files.
4. **Large documents and WASM stability:** validate memory use, save/recovery, undo/redo, and export under realistic workloads.
5. **Cross-platform automation:** verify CLI/MCP and file-opening behavior on Windows, macOS, and Linux.
6. **Privacy and telemetry:** the upstream README says official builds send one anonymous ping per day and share usage statistics only with consent. Review the [privacy page](https://openpencil.dev/overview/privacy) and the settings of the exact build before organizational use.
7. **Licensing:** the repository metadata identifies MIT at the top level, while `packages/cloud/LICENSE` contains Apache-2.0 terms. Check the exact package, assets, and dependencies before redistribution.

## Naming clarification

A separate project with a similar name exists at [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil). Do not assume the two repositories, teams, formats, or installation instructions are interchangeable. This review concerns only [open-pencil/open-pencil](https://github.com/open-pencil/open-pencil).

## Release-channel note

At the review date, GitHub's latest stable release endpoint returned `v0.18.0`; `v0.19.0-beta.2` was a newer pre-release. Do not treat a beta as the latest stable version.

## Verdict

OpenPencil is worth evaluating for AI-assisted design, prototyping, and programmable design workflows. It should not be treated as a drop-in replacement for a production Figma workflow until representative files pass import/export, typography, RTL, collaboration, and recovery tests.

For Persian-language work, keep backups and validate the complete text pipeline—canvas rendering, font fallback, copy/paste, PDF, and SVG—before relying on it for delivery.

## Primary sources

- [Upstream repository](https://github.com/open-pencil/open-pencil)
- [Official documentation](https://openpencil.dev)
- [Releases](https://github.com/open-pencil/open-pencil/releases)
- [Roadmap](https://openpencil.dev/development/roadmap)
- [Contributing guide](https://github.com/open-pencil/open-pencil/blob/master/CONTRIBUTING.md)
- [RTL issue #2242](https://github.com/open-pencil/open-pencil/issues/2242)
- [Persian/Arabic issue #365](https://github.com/open-pencil/open-pencil/issues/365)
- [Arabic PDF/SVG issue #1862](https://github.com/open-pencil/open-pencil/issues/1862)
- [CJK fallback issue #1956](https://github.com/open-pencil/open-pencil/issues/1956)

---

*Method: compared the upstream README and license files, GitHub repository metadata and release data, linked issue states, and selected visible source areas. This is not a full source-code audit or hands-on test across all operating systems and Figma files. This is an independent snapshot based on public repository metadata, README documentation, visible source structure, and linked issues as of the review date. Status may change. No changes were made to the upstream source code.*
