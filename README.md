# Hi, I'm Eitan 👋

**AI Engineer & Full-Stack Developer** based in Israel. I build products end to end, from the model calls and the database to the UI, the installer and the release pipeline, and I ship them for real people to use.

🌐 [eitanmakes.com](https://eitanmakes.com) · 💼 [LinkedIn](https://www.linkedin.com/in/eitan-begayev) · ✉️ eitanmakes@gmail.com

---

## What I've shipped

### 🍞 [Breadbox](https://github.com/eitanb4u/breadbox): an AI parts inventory for Android
Snap a photo of an electronics part and an AI identifies it, then fills in its name, category and specs.

- **Works with any model provider:** Claude, OpenAI, Gemini, DeepSeek or any OpenAI-compatible endpoint. Users pick the provider and the model.
- **Built for AI assistants:** the inventory lives in the user's own Supabase project, so Claude, Codex or Gemini can read and update it through Supabase's MCP connector. Every change, whether from the app or from an AI, goes into the History screen and can be undone.
- **No server of its own:** users bring their own database, protected by Postgres row-level security. API keys are stored encrypted on the phone.
- English and Hebrew (right-to-left). The APK is built and released by GitHub Actions.

`Expo` `React Native` `TypeScript` `Supabase` `TanStack Query` `Jest`

### 🧹 [Sorty](https://github.com/eitanb4u/sorty): one-click folder cleanup for Windows · [trysorty.com](https://trysorty.com)
A desktop app that sorts any folder into category folders, with preview, schedules that run from the tray, full history and undo.

- File-sorting engine written in Rust, with the interface in React.
- Self-updating installer that needs no admin rights. Four public releases so far.
- Safe by design: it only moves files and never deletes them, and it refuses to touch system folders.

`Tauri 2` `Rust` `React` `TypeScript` `Cloudflare Workers`

### 🐱 [Scratchpad](https://github.com/eitanb4u/scratchpad): a whiteboard in the browser · [live demo](https://eitanb4u.github.io/scratchpad/)
An endless board for sticky notes, checklists, pictures and drawing, plus a launcher for your apps and sites.

- Written in plain TypeScript with no UI framework: pan, zoom, select tools and full undo and redo.
- Works offline and saves only to your device.

`TypeScript` `Vite` `GitHub Pages`

### 🛠 [eitanmakes.com](https://github.com/eitanb4u/eitanmakes.com): my portfolio
An interactive "workbench" site in English and Hebrew. It picks the visitor's language at the edge, ships with a strict Content-Security-Policy and has a built-in call-booking calendar.

`Astro` `TypeScript` `Cloudflare Workers`

---

## How I build

- **Ship it whole.** Each project comes with a README, a license, CI and real releases. My desktop app updates itself.
- **AI where it earns its place.** I let users choose the model, and I keep their data somewhere they own and their own AI tools can reach.
- **Two languages from day one.** Every product here works fully in English and in Hebrew, right to left.
- **Privacy by default.** User data stays on their device or in their own database.

## Stack

- **AI:** LLM APIs (Claude, OpenAI, Gemini, DeepSeek), vision models, MCP, prompt design
- **Frontend:** React, React Native / Expo, Next.js, Astro, TypeScript
- **Backend & data:** Supabase (Postgres, auth, row-level security), Prisma, Node.js, Cloudflare Workers
- **Desktop:** Tauri, Rust
- **Tooling:** GitHub Actions, Vite, Jest
