# JSON Formatter & Validator — JSON Formatter Studio

A fast, private, and completely free online JSON toolkit. Format, validate, beautify, minify, parse, stringify, and diff JSON — all running **100% client-side**, so no data ever leaves your browser.

🔗 **Live site:** [https://jsonformatterstudio.com](https://jsonformatterstudio.com)

> This is a **documentation-only showcase repository**. The application source code is maintained privately and is not publicly available. See [Source Availability](#-source-availability) below.

---

## Overview

JSON Formatter Studio is a suite of browser-based JSON tools designed to be instant, private, and dependency-free for the user. Every operation — validation, formatting, repair, comparison — happens locally in the browser. Nothing is uploaded to a server.

The site is built as a static, SEO-optimized web app with dedicated pages for each tool, plus supporting content explaining JSON concepts, common errors, and best practices.

---

## ✨ Features

### Tools

- **Beautify / Format** — Pretty-print JSON with configurable indentation.
- **Minify** — Strip all insignificant whitespace to produce the smallest valid payload.
- **Parse** — Convert an escaped/quoted JSON string back into formatted, structured JSON.
- **Stringify** — Wrap JSON into an escaped string literal.
- **Diff** — Compare two JSON documents and view added, removed, and changed lines at a glance.

### Validation

- Real-time, debounced validation as you type.
- Accurate **line and column** error reporting with jump-to-error support.
- **Multi-error scanning** — surfaces all syntax errors in a document, not just the first.
- **Duplicate key detection** — warns when an object contains duplicate keys (which `JSON.parse` silently drops).
- Selectable JSON specification to validate against: **RFC 8259** (current standard), **RFC 7159**, **RFC 4627**, **ECMA-404**, or skip validation.

### JSON Repair

A tolerant repair engine that recovers broken JSON the way a compiler recovers from syntax errors — tokenizing forgiving input and rebuilding a valid value tree. It reports exactly what was fixed, including:

- Removing Markdown code fences
- Removing comments
- Replacing single quotes with double quotes
- Adding quotes to unquoted keys and string values
- Normalizing Python literals (`True` / `False` / `None`)
- Removing trailing commas
- Inserting missing commas and colons
- Closing unterminated strings and unclosed brackets/braces
- Removing trailing content after the JSON value
- Removing duplicate keys

### Formatting options

- Indentation styles: **2 spaces**, **4 spaces**, **Tabs**, or **Compact**.

### Editor & workflow

- Copy to clipboard with visual feedback.
- Download output as a file.
- Upload and **drag-and-drop** files into the editor.
- **Load sample** data to try tools instantly.
- Keyboard shortcuts.
- Share support in the Diff tool.
- Light / dark **theme toggle** with preference persisted in `localStorage`.

### Privacy & performance

- **100% client-side** — no uploads, no server processing, no sign-up.
- Loads in milliseconds; CSS is inlined to eliminate render-blocking requests.
- SEO-ready with an auto-generated sitemap and structured data.

---

## 🖥️ Screenshots

> Screenshots are placeholders. See [`screenshots/README.md`](screenshots/README.md) for what to add and where.

| View | Preview |
| --- | --- |
| Beautify / Formatter | ![Formatter](screenshots/formatter.png) |
| Minify | ![Minify](screenshots/minify.png) |
| Parse | ![Parse](screenshots/parse.png) |
| Stringify | ![Stringify](screenshots/stringify.png) |
| Diff | ![Diff](screenshots/diff.png) |
| Validation & error reporting | ![Validation](screenshots/validation.png) |
| Dark mode | ![Dark mode](screenshots/dark-mode.png) |

---

## 🛠️ Technology Stack

- **[Astro](https://astro.build/)** — static site framework
- **[Tailwind CSS](https://tailwindcss.com/)** — styling
- **TypeScript** — application and service-layer logic
- **[Vitest](https://vitest.dev/)** — unit testing
- **[Cloudflare Workers](https://workers.cloudflare.com/)** (via Wrangler) — hosting/deployment
- **`@astrojs/sitemap`** — automatic sitemap generation
- Web fonts: **Inter** and **JetBrains Mono**

---

## 📦 Source Availability

**Status: Closed Source**

This repository contains documentation only. The application's source code — including the `src/`, `public/`, build configuration, and implementation files — is kept in a **separate private repository** and is not publicly available.

## 💬 Issues & Feature Requests

Issues and feature requests are **welcome** and encouraged. Please open an issue in this repository to report a bug on the live site or suggest a new feature.

Note that while feedback is public and appreciated, the underlying source code is not publicly available and pull requests to the application cannot be accepted.
