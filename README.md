# Andrian Leah

**Lead UI Developer at [On Page](https://www.onpage.it)** · Rimini, Italy · [andrianleah.github.io](https://andrianleah.github.io/) · [LinkedIn](https://www.linkedin.com/in/andrian-leah/)

I have been building for the web since 2018. I like making tools that solve real problems, for customers or for myself, and I'm precise about how they look and how they behave. Born in Moldova and raised in Italy, I speak Romanian, Italian and English.

**Open to full-time, fully remote positions as an employee.** I'm based in Rimini and not relocating.

**→ [andrianleah.github.io](https://andrianleah.github.io/)**: the interactive version of this page, with my work, the AI workflow and my projects as field guides.

## At On Page

On Page is a SaaS PIM (product information management) platform with more than 3,000 users at its business customers. In an R&D team of four, I own the whole user interface: requirements, UX analysis, design, implementation and tests. I also bring the UI and UX view to the company's product and planning decisions. Since late 2021 I have made over 10,000 commits to its front end.

- **A design system, and the whole product rebuilt on it.** Starting from an agency's base, I completed a 99-component library for every real case it missed, in eight languages with light and dark themes, and rebuilt every page of the app on it. Every new page follows it.
- **Complex modules beyond the core PIM:** ticketing, Gantt planning, and a visual template builder that renders PIM data with loops, conditions and local data handling. Behind the builder is a separate Vue rendering library that also produces print-ready PDFs.
- **An AI-assisted UI workflow** that I designed, so that colleagues who touch the front end only now and then still ship consistent, well-built pages. All three of my R&D colleagues work this way, and another colleague uses it for their own apps, which now share a coherent look they lacked before.
  1. Analyse the current behaviour and lock it in with characterization tests, unit and end-to-end.
  2. Generate mockups with AI in FigCraft, then refine them by hand. The mockups use a FigCraft copy of the design system, which a generator keeps in step with the code.
  3. Have AI agents implement the new UI from the mockups and the design system. Claude Code skills, a dedicated agent and an automated design-system check keep every edit within the system.
  4. Run the Playwright end-to-end tests, and update them where the UX changes on purpose.
  5. Check edge-case projects by hand and iterate on the mockups after implementation.

  AI agents work with real data through the product's MCP server, and drive the design tools through MCP as well.

### <img src="icons/op-media-downloader.webp" width="28" height="28" alt=""> [On Page Media Downloader](https://github.com/onpage-dev/op-media-downloader)

The one open-source piece of my work: a desktop app for Windows, macOS and Linux that keeps local, network and external-disk folders in sync with the media of an On Page project. On Page's business customers use it.

- I built it from scratch in Electron and TypeScript, then widened it into a full sync tool: incremental syncs, safe removals that need confirmation, folder locks shared between computers, and recovery from full disks and dropped network shares.
- I then led its migration to Tauri with a Rust core. AI agents wrote the Rust code from the logic I had designed and proven in the Electron version.
- Version 2.0 adds a command line, a server mode, and an MCP server so that AI agents can run every operation the app offers. It ships with cross-platform CI, signed and notarized macOS builds, build provenance on every release, and over 200 tests.

## Side projects

Small tools for my own work and hobbies. Evenings are for my family, so they are AI-heavy by design: I set up the workflow and the architecture, agents write most of the code, and I review their choices, often while playing with my daughter. These three are the ones I use every day.

### <img src="icons/one-ai-memory.webp" width="28" height="28" alt=""> [One AI Memory](https://github.com/AndrianLeah/one-ai-memory)

[![Stars](badges/one-ai-memory-stars.svg)](https://github.com/AndrianLeah/one-ai-memory/stargazers) · [Website](https://andrianleah.github.io/one-ai-memory/)

One shared memory for all your AI assistants. I use two Claude accounts, ChatGPT, Gemini and Copilot, each with its own rules and context, and I was tired of repeating myself every time I switched. Now they all read and follow the same notes: how I write code, and how I want an assistant to work with me. The notes are Markdown in a private GitHub repository, served as a remote MCP server from your own Cloudflare account, so the memory follows me between my home and work computers. A web interface and a guided setup make it usable without a terminal. Cloudflare Workers, TypeScript and React.

### <img src="icons/craft-mcp-hub.webp" width="28" height="28" alt=""> [Craft MCP Hub](https://github.com/AndrianLeah/craft-mcp-hub)

[![Stars](badges/craft-mcp-hub-stars.svg)](https://github.com/AndrianLeah/craft-mcp-hub/stargazers) [![Downloads](badges/craft-mcp-hub-downloads.svg)](https://github.com/AndrianLeah/craft-mcp-hub/releases)

One shared MCP server per ArtCraft app, for every AI client. It's how I drive the ArtCraft creative suite from AI agents, and how colleagues set up the whole design workflow in one click. Written in Rust.

### <img src="icons/ai-remove-lightcraft.webp" width="28" height="28" alt=""> [AI Remove](https://github.com/AndrianLeah/ai-remove-lightcraft)

[![Stars](badges/ai-remove-lightcraft-stars.svg)](https://github.com/AndrianLeah/ai-remove-lightcraft/stargazers) [![Downloads](badges/ai-remove-lightcraft-downloads.svg)](https://github.com/AndrianLeah/ai-remove-lightcraft/releases)

Removes objects, people and reflections from photos with local AI models, inside LightCraft and Chromaforge or on its own, and writes the result back into a RAW DNG. I built it for editing my own travel photos. Written in Python.

### Smaller ones

- <img src="icons/meshboard.webp" width="20" height="20" alt=""> [**Meshboard**](https://github.com/AndrianLeah/meshboard): a whiteboard for team calls with no server and no accounts. Sticky notes, frames, connectors and emoji reactions sync browser to browser over WebRTC, as a Yjs CRDT, from a static site ([demo](https://andrianleah.github.io/meshboard/)). Built the way I build UI at work: a FigCraft mockup and its design tokens first, then strict TypeScript on a small design system, with unit and end-to-end tests and CI on every pull request.
- <img src="icons/string-tuner.webp" width="20" height="20" alt=""> [**String Tuner**](https://github.com/AndrianLeah/String-Tuner): a real-time chromatic tuner for the web and Android ([demo](https://andrianleah.github.io/String-Tuner/)), mostly a test of how far AI agents could take an app on their own.

## Stack

**Front end:** Vue 3, React, TypeScript, Vite, Tailwind CSS, Sass, Vue Router, vue-i18n, Angular, design systems
**Rich interfaces:** Konva (canvas), ECharts, Three.js, Tiptap, Monaco Editor, PDF.js
**Testing:** Vitest, Playwright
**Desktop and back end:** Electron, Tauri, Cloudflare Workers, Yjs and WebRTC
**AI and design:** Claude Code (skills and agents), MCP, FigCraft

## Outside work

I'm married, with a daughter born in 2026, so most of my free time is family time. I love travelling and seeing other cultures and landscapes, and I photograph those trips: my wife, landscapes, architecture. I pick up the electric or acoustic guitar now and then, I've assembled four mechanical keyboards and my own PC, and a good dinner with good wine is all I ask from an evening out.
