<h1 align="center">Andrian Leah</h1>

<p align="center">
  <strong>Lead UI Developer at <a href="https://www.onpage.it">On Page</a></strong> · Rimini, Italy<br>
  <a href="https://andrianleah.github.io/"><strong>andrianleah.github.io</strong></a> · <a href="https://www.linkedin.com/in/andrian-leah/">LinkedIn</a>
</p>

<p align="center">
  <a href="#at-on-page">At On Page</a> · <a href="#ai-tools">AI tools</a> · <a href="#android-tv">Android TV</a> · <a href="#other">Other</a> · <a href="#stack">Stack</a>
</p>

I have been building for the web since 2018. I like making tools that solve real problems, for customers or for myself, and I'm precise about how they look and behave: at work, a whole product's interface; at home, tools for working with AI and apps for my own TV. I speak Romanian, Italian and English.

> **Open to full-time, fully remote positions as an employee.** I'm based in Rimini and not relocating.

**→ [andrianleah.github.io](https://andrianleah.github.io/)**: the interactive version of this page, on a Swiss grid you can see, with a crosshair that reads out where you point.

## At On Page

On Page is a SaaS PIM (product information management) platform. In an R&D team of four, I own the whole user interface, from requirements and UX analysis to design, implementation and tests, and I bring the UI and UX view to product and planning decisions.

| 10,000+ | 99 | 8 | 3,000+ |
| :---: | :---: | :---: | :---: |
| commits to its front end since late 2021 | components in the design system | languages, in light and dark themes | users at business customers |

- **A design system, and the whole product rebuilt on it:** I completed an agency's base for every real case it missed, then rebuilt every page of the app on it.
- **Complex modules beyond the core PIM:** ticketing, Gantt planning, and a visual template builder with loops and conditions, backed by a Vue rendering library that also produces print-ready PDFs.
- **An AI-assisted UI workflow** I designed, so that colleagues who touch the front end only now and then still ship consistent pages. All my R&D colleagues work this way, and AI agents reach real data and the design tools through MCP.

<details>
<summary><strong>The workflow, step by step</strong></summary>

1. Analyse the current behaviour and lock it in with characterization tests, unit and end-to-end.
2. Generate mockups with AI in FigCraft, then refine them by hand. The mockups use a FigCraft copy of the design system, which a generator keeps in step with the code.
3. Have AI agents implement the new UI from the mockups and the design system. Claude Code skills, a dedicated agent and an automated design-system check keep every edit within the system.
4. Run the Playwright end-to-end tests, and update them where the UX changes on purpose.
5. Check edge-case projects by hand and iterate on the mockups after implementation.

</details>

### <img src="icons/op-media-downloader.webp" width="28" height="28" alt=""> [On Page Media Downloader](https://github.com/onpage-dev/op-media-downloader)

The one open-source piece of my work: a desktop app for Windows, macOS and Linux that keeps local, network and external-disk folders in sync with the media of an On Page project, used by On Page's business customers.

- **Built from scratch** in Electron and TypeScript, then widened into a full sync tool: incremental syncs, confirmed removals, folder locks shared between computers, recovery from full disks and dropped network shares.
- **Moved to Tauri and Rust**, a migration I led: AI agents wrote the Rust from the logic I had designed and proven in Electron.
- **Version 2.0** adds a command line, a server mode and an MCP server for AI agents, with cross-platform CI, signed macOS builds and over 200 tests.

## Side projects

Small tools for my own work and hobbies, AI-heavy by design because evenings are for my family: I set the workflow and the architecture, agents write most of the code, and I review their choices.

### AI tools

<table>
<tr>
<td width="75"><a href="https://github.com/AndrianLeah/one-ai-memory"><img src="icons/one-ai-memory.webp" width="48" height="48" alt=""></a></td>
<td><a href="https://github.com/AndrianLeah/one-ai-memory"><b>One AI Memory</b></a><br><i>Tell one AI, and they all remember.</i> One memory for Claude, ChatGPT, Gemini and Copilot, served as an MCP server from your own Cloudflare account.<br><sub>Cloudflare Workers · TypeScript · React</sub></td>
<td width="160"><a href="https://github.com/AndrianLeah/one-ai-memory/stargazers"><img src="badges/one-ai-memory-stars.svg" alt="Stars"></a><br><a href="https://andrianleah.github.io/one-ai-memory/">Landing page</a></td>
</tr>
<tr>
<td><a href="https://github.com/AndrianLeah/craft-mcp-hub"><img src="icons/craft-mcp-hub.webp" width="48" height="48" alt=""></a></td>
<td><a href="https://github.com/AndrianLeah/craft-mcp-hub"><b>Craft MCP Hub</b></a><br>One shared MCP server per ArtCraft app, for every AI client: how I drive the ArtCraft suite from AI agents.<br><sub>Rust</sub></td>
<td><a href="https://github.com/AndrianLeah/craft-mcp-hub/stargazers"><img src="badges/craft-mcp-hub-stars.svg" alt="Stars"></a><br><a href="https://github.com/AndrianLeah/craft-mcp-hub/releases"><img src="badges/craft-mcp-hub-downloads.svg" alt="Downloads"></a><br><a href="https://andrianleah.github.io/craft-mcp-hub/">Landing page</a></td>
</tr>
<tr>
<td><a href="https://github.com/AndrianLeah/ai-remove-lightcraft"><img src="icons/ai-remove-lightcraft.webp" width="48" height="48" alt=""></a></td>
<td><a href="https://github.com/AndrianLeah/ai-remove-lightcraft"><b>AI Remove</b></a><br>Removes objects, people and reflections from photos with local AI models, in LightCraft, Chromaforge or on its own.<br><sub>Python</sub></td>
<td><a href="https://github.com/AndrianLeah/ai-remove-lightcraft/stargazers"><img src="badges/ai-remove-lightcraft-stars.svg" alt="Stars"></a><br><a href="https://github.com/AndrianLeah/ai-remove-lightcraft/releases"><img src="badges/ai-remove-lightcraft-downloads.svg" alt="Downloads"></a><br><a href="https://andrianleah.github.io/ai-remove-lightcraft/">Landing page</a></td>
</tr>
<tr>
<td><a href="https://github.com/AndrianLeah/ai-account-manager"><img src="icons/ai-account-manager.webp" width="48" height="48" alt=""></a></td>
<td><a href="https://github.com/AndrianLeah/ai-account-manager"><b>AI Account Manager</b></a><br>An unofficial desktop app that keeps several Claude, Codex or VS Code accounts open at the same time, signing in only once for each.<br><sub>Rust · Tauri · TypeScript</sub></td>
<td><a href="https://github.com/AndrianLeah/ai-account-manager/stargazers"><img src="badges/ai-account-manager-stars.svg" alt="Stars"></a><br><a href="https://github.com/AndrianLeah/ai-account-manager/releases"><img src="badges/ai-account-manager-downloads.svg" alt="Downloads"></a></td>
</tr>
</table>

### Android TV

Apps for my NVIDIA Shield on an OLED TV, as one family: Material 3 Expressive on dark screens, designed in FigCraft before any code, driven by the remote.

<table>
<tr>
<td width="75"><a href="https://github.com/AndrianLeah/lanternfish-launcher"><img src="icons/lanternfish-launcher.webp" width="48" height="48" alt=""></a></td>
<td><a href="https://github.com/AndrianLeah/lanternfish-launcher"><b>Lanternfish Launcher</b></a><br><i>Your apps. Your home. Lit up.</i> A launcher with no ads and no recommendations: a dark home with only your apps, each lit in its own colour.<br><sub>Kotlin · Compose for TV · Hilt · 700+ tests</sub></td>
<td width="160"><a href="https://github.com/AndrianLeah/lanternfish-launcher/releases/latest/download/lanternfish-launcher.apk">Download the APK</a><br><a href="https://andrianleah.github.io/lanternfish-launcher/">Landing page</a></td>
</tr>
<tr>
<td><a href="https://github.com/AndrianLeah/lanternfish-icon-pack"><img src="icons/lanternfish-icon-pack.webp" width="48" height="48" alt=""></a></td>
<td><a href="https://github.com/AndrianLeah/lanternfish-icon-pack"><b>Lanternfish Icon Pack</b></a><br><i>Every app's own icon, in one colour.</i> 92 themed icons for the TV apps that never shipped one, for Lanternfish, Nova, ADW and other launchers.<br><sub>Kotlin · Compose for TV · Python</sub></td>
<td><a href="https://github.com/AndrianLeah/lanternfish-icon-pack/releases/latest/download/lanternfish-icon-pack.apk">Download the APK</a><br><a href="https://andrianleah.github.io/lanternfish-icon-pack/">Landing page</a></td>
</tr>
<tr>
<td><a href="https://github.com/AndrianLeah/xtra-tv"><img src="icons/xtra-tv.webp" width="48" height="48" alt=""></a></td>
<td><a href="https://github.com/AndrianLeah/xtra-tv"><b>Xtra TV</b></a><br><i>Twitch, made for the remote.</i> No ad breaks: the stream keeps playing from the channel's recording while the chat stays live. Built on <a href="https://github.com/crackededed/Xtra">Xtra</a>.<br><sub>Kotlin · Jetpack Compose · Media3</sub></td>
<td><a href="https://github.com/AndrianLeah/xtra-tv/releases/latest/download/xtra-tv.apk">Download the APK</a><br><a href="https://andrianleah.github.io/xtra-tv/">Landing page</a></td>
</tr>
<tr>
<td><a href="https://github.com/AndrianLeah/cathode"><img src="icons/cathode.webp" width="48" height="48" alt=""></a></td>
<td><a href="https://github.com/AndrianLeah/cathode"><b>Cathode</b></a><br><i>Sit down. Press play.</i> A video client where comments, the description and live chat open beside the video, never over it. Built on <a href="https://github.com/yuliskov/SmartTube">SmartTube</a>'s engine.<br><sub>Kotlin · Jetpack Compose · Hilt</sub></td>
<td><a href="https://github.com/AndrianLeah/cathode/releases/latest/download/cathode-armeabi-v7a.apk">Download the APK</a><br><a href="https://andrianleah.github.io/cathode/">Landing page</a></td>
</tr>
</table>

### Other

<table>
<tr>
<td width="75"><a href="https://github.com/AndrianLeah/meshboard"><img src="icons/meshboard.webp" width="48" height="48" alt=""></a></td>
<td><a href="https://github.com/AndrianLeah/meshboard"><b>Meshboard</b></a><br>A whiteboard for team calls with no server and no accounts: notes, frames and connectors sync browser to browser.<br><sub>TypeScript · Yjs · WebRTC</sub></td>
<td width="160"><a href="https://andrianleah.github.io/meshboard/">Live demo</a></td>
</tr>
<tr>
<td><a href="https://github.com/AndrianLeah/String-Tuner"><img src="icons/string-tuner.webp" width="48" height="48" alt=""></a></td>
<td><a href="https://github.com/AndrianLeah/String-Tuner"><b>String Tuner</b></a><br>A real-time chromatic tuner for the web and Android, mostly a test of how far AI agents could take an app on their own.<br><sub>Vue · Capacitor</sub></td>
<td><a href="https://andrianleah.github.io/String-Tuner/">Live demo</a></td>
</tr>
</table>

<details>
<summary><strong>The landing pages</strong>: each gets its own idea, never a template</summary>

- **One AI Memory**: a field notebook in the app's own look, paper, hairlines and a serif, that explains the product with its own pictures: each assistant writes in its own ink. Without JavaScript, or with reduced motion, it simply shows its final state.
- **Lanternfish Launcher**: no screenshots. The page draws the launcher live, with its own springs and background shaders, so what you see is what the TV shows; a test fails on any value written outside the app's design tokens.
- **Lanternfish Icon Pack**: the page is the pack. Every icon, searchable by app and filtered by category, with both kept in the address so a search can be shared.
- **Xtra TV**: light in the dark. A pure black page whose only light is the app's mark, two beams drawn live in WebGL that part as you scroll and meet again at Install. The streams are invented low-poly 3D scenes, so no real streamer appears.
- **Cathode**: a dark living room with the TV on. What it shows lights the walls, drawn live in WebGL. Scroll, and you sit down on the sofa, where a copy of the app's player runs a short film and every control on it works.

</details>

## Stack

- **Front end:** Vue 3, React, TypeScript, Vite, Tailwind CSS, Sass, Vue Router, vue-i18n, Angular, design systems
- **Rich interfaces:** Konva (canvas), ECharts, Three.js, Tiptap, Monaco Editor, PDF.js
- **Testing:** Vitest, Playwright
- **Desktop and back end:** Electron, Tauri, Cloudflare Workers, Yjs and WebRTC
- **Android TV:** Kotlin, Jetpack Compose and Compose for TV, Hilt, Media3
- **AI and design:** Claude Code (skills and agents), MCP, FigCraft

## Outside work

Family time comes first. I travel and photograph the trips (my family, landscapes, architecture), pick up the electric or acoustic guitar now and then, have assembled four mechanical keyboards and my own PC, and ask nothing more of an evening out than a good dinner with good wine.
